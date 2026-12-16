# ADR-003: Retry com backoff exponencial limitado e Dead Letter Queue em tabela separada

**Status:** Aceito  
**Data:** 15-12-2026  
**Depende de:** [ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status](./ADR-001-outbox-no-mysql.md), [ADR-002: Worker em processo separado, com polling de 2 segundos](./ADR-002-worker-separado-com-polling.md)  
**Relacionado a:** [ADR-005: Garantia de entrega at-least-once com deduplicação pelo cliente via X-Event-Id](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007: Payload do evento renderizado como snapshot no momento da inserção no outbox](./ADR-007-payload-como-snapshot-na-insercao.md)

## Status

Aceito. A política de retry foi fechada em "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" _(fonte: [09:17] Larissa)_. A DLQ com replay manual foi registrada na sequência _(fonte: [09:18] Diego; [09:19] Larissa)_, e as duas decisões foram reconfirmadas no resumo final _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

O worker ([ADR-002](./ADR-002-worker-separado-com-polling.md)) entrega cada evento do outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)) com uma chamada HTTP ao endpoint do cliente. Esse endpoint fica fora da infraestrutura da empresa e pode estar lento, fora do ar ou em manutenção. A pergunta levantada na reunião foi direta: "se o cliente tá offline, o que a gente faz?" _(fonte: [09:14] Larissa)_.

Há histórico concreto do problema: um cliente já ficou duas horas indisponível por manutenção planejada _(fonte: [09:16] Diego)_. Ao mesmo tempo, insistir para sempre num cliente que sumiu deixa eventos "pendurados" indefinidamente _(fonte: [09:15] Diego)_. Era preciso definir quanto tempo insistir, em que ritmo, o que acontece quando as tentativas se esgotam e como recuperar um evento que falhou de vez.

## Direcionadores da Decisão

- **DRV-01**: Sobreviver a indisponibilidades reais do cliente, como manutenções de algumas horas _(fonte: [09:16] Diego)_.
- **DRV-02**: Nenhum evento pode ficar pendente para sempre: deve existir um ponto de falha permanente _(fonte: [09:15] Diego)_.
- **DRV-03**: Uma janela total de reentrega de cerca de 15 horas foi considerada aceitável pelo negócio _(fonte: [09:17] Diego; [09:17] Marcos)_.
- **DRV-04**: Eventos que falharam de vez devem ser preservados como evidência para debug e reprocessamento, sem poluir a leitura do outbox _(fonte: [09:18] Diego)_.
- **DRV-05**: O reprocessamento é uma operação sensível e deve ser restrita e auditável _(fonte: [09:36] Sofia)_.

## Alternativas Consideradas

1. **ALT-01**: Backoff exponencial com teto de 5 tentativas (1m, 5m, 30m, 2h, 12h). Depois disso, o evento vai para uma DLQ em tabela separada, com replay manual _(fonte: [09:15] Diego; [09:17] Diego; [09:18] Diego)_.
2. **ALT-02**: Retry indefinido com backoff, sem teto de tentativas _(fonte: [09:15] Diego)_.
3. **ALT-03**: Teto menor, de 3 tentativas, "mais agressivo" _(fonte: [09:16] Bruno)_.

## Decisão

Alternativa escolhida: **ALT-01, backoff exponencial com 5 tentativas e DLQ em tabela separada**. Cinco tentativas espaçadas de forma crescente cobrem indisponibilidades de horas sem manter eventos pendentes para sempre _(fonte: [09:15] Diego; [09:16] Diego; [09:16] Larissa)_.

**DEC-01:** Os intervalos entre tentativas são 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas. Isso dá "quase 15 horas entre primeira falha e última tentativa" _(fonte: [09:17] Diego; [09:17] Larissa)_.

**DEC-02:** Esgotadas as tentativas, o evento é considerado falha permanente e vai para uma DLQ persistida numa tabela própria, separada do outbox. A DLQ guarda o payload, o motivo da falha e o momento em que ela ocorreu _(fonte: [09:15] Diego; [09:18] Diego)_. A outra opção levantada, marcar o evento como falho no próprio outbox, perdeu porque a tabela separada mantém a leitura do outbox mais limpa e funciona como evidência para debug _(fonte: [09:17] Larissa; [09:18] Diego)_.

**DEC-03:** Não há reprocessamento automático da DLQ. O replay é manual, feito por um endpoint administrativo que devolve o evento ao outbox como pendente _(fonte: [09:18] Diego; [09:19] Larissa)_. Esse endpoint exige o papel ADMIN, reaproveitando o controle de papéis que já existe, e registra quem executou o replay, para auditoria _(fonte: [09:36] Sofia; [09:36] Larissa)_.

**DEC-04:** Uma chamada que não responde em 10 segundos conta como falha e entra na política de retry _(fonte: [09:42] Diego; [09:42] Sofia)_.

## Prós e Contras das Alternativas

### ALT-01 — 5 tentativas com backoff e DLQ separada

- Pró: cobre a indisponibilidade de 2 horas já observada e janelas maiores, até cerca de 15 horas _(fonte: [09:16] Diego; [09:17] Diego)_.
- Pró: todo evento tem um desfecho, entregue ou na DLQ, e nenhum fica pendurado _(fonte: [09:15] Diego)_.
- Pró: a DLQ separada preserva a evidência da falha e permite reprocessar _(fonte: [09:18] Diego)_.
- Contra: depois de cerca de 15 horas, o evento só volta a ser entregue com ação humana _(fonte: [09:18] Diego)_.

### ALT-02 — Retry indefinido

- Pró: nenhum evento é abandonado enquanto o cliente não voltar.
- Contra: eventos de clientes que sumiram ficam pendurados para sempre _(fonte: [09:15] Diego)_.

### ALT-03 — Teto de 3 tentativas

- Pró: falha mais rápido e libera o evento mais cedo _(fonte: [09:16] Bruno)_.
- Contra: três tentativas se esgotam em cerca de 30 minutos e não cobrem uma indisponibilidade de uma manhã ou uma manutenção de 2 horas _(fonte: [09:16] Diego)_.

## Consequências

**CON-01 (positiva):** A entrega fica resiliente a indisponibilidades temporárias do cliente sem intervenção humana, dentro de uma janela previsível de cerca de 15 horas. O outbox contém só eventos em andamento. As falhas definitivas ficam isoladas na DLQ, com payload e motivo, prontas para análise e replay _(fonte: [09:17] Diego; [09:18] Diego)_.

**CON-02 (negativa):** Um evento pode chegar ao cliente até cerca de 15 horas depois da mudança de status. Passado esse prazo, depende de um ADMIN para ser reentregue. O cliente não é avisado automaticamente de que o seu endpoint está falhando, porque o aviso por e-mail foi adiado para uma próxima fase _(fonte: [09:37] Larissa; [09:48] Larissa)_. Reenvios, sejam automáticos ou manuais, podem entregar o mesmo evento mais de uma vez. Esse efeito é tratado pela garantia at-least-once com identificador de evento, no [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md) _(fonte: [09:24] Diego)_. Também não foi definido se respostas de erro do cliente (além do timeout) contam como falha, e o ponto fica registrado como questão em aberto no RFC ([RFC-QA-08](../RFC.md#questões-em-aberto)).

**CON-03 (trade-off):** O time aceitou um limite de insistência em troca de previsibilidade e de nunca deixar eventos pendurados. A cobertura dos casos raros, de clientes fora do ar por mais de cerca de 15 horas, foi transferida para a operação manual. O negócio considerou essa troca aceitável: "se um cliente meu cair por 15 horas, ele já tá com problema sério dele" _(fonte: [09:17] Marcos)_.

## Referências

**Transcrição:** [09:14] Larissa; [09:15] Diego; [09:16] Bruno; [09:16] Diego; [09:16] Larissa; [09:17] Diego; [09:17] Marcos; [09:17] Larissa; [09:18] Diego; [09:19] Larissa; [09:24] Diego; [09:36] Sofia; [09:36] Larissa; [09:37] Larissa; [09:42] Diego; [09:42] Sofia; [09:48] Larissa.

**Código:**

- **REF-01** `src/middlewares/auth.middleware.ts:49`: controle de papéis reaproveitado para restringir o replay ao ADMIN.
- **REF-02** `prisma/schema.prisma:11`: papéis existentes (ADMIN e OPERATOR).
- **REF-03** `src/modules/users/user.routes.ts:15`: precedente de rota já restrita ao ADMIN.
- **REF-04** `src/shared/logger/index.ts:32`: logger estruturado usado para registrar quem executou o replay.
