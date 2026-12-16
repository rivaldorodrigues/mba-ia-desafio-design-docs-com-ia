# ADR-005: Garantia de entrega at-least-once com deduplicação pelo cliente via X-Event-Id

**Status:** Aceito  
**Data:** 15-12-2026  
**Depende de:** [ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status](./ADR-001-outbox-no-mysql.md)  
**Relacionado a:** [ADR-003: Retry com backoff exponencial limitado e Dead Letter Queue em tabela separada](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint](./ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md), [ADR-007: Payload do evento renderizado como snapshot no momento da inserção no outbox](./ADR-007-payload-como-snapshot-na-insercao.md)

## Status

Aceito. A decisão foi fechada em "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." _(fonte: [09:26] Larissa)_ e reconfirmada no resumo final como "Idempotência por X-Event-Id, garantia at-least-once" _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

A entrega dos eventos tem três partes. O outbox registra o evento ([ADR-001](./ADR-001-outbox-no-mysql.md)), um worker o envia por HTTP ([ADR-002](./ADR-002-worker-separado-com-polling.md)) e, quando o cliente não confirma, a mesma chamada é repetida ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)). Uma chamada que passa de 10 segundos sem resposta conta como falha e volta para retry _(fonte: [09:42] Diego)_, mesmo que o cliente já a tenha processado. Nesse arranjo, o mesmo evento pode chegar ao cliente mais de uma vez _(fonte: [09:24] Diego)_.

Era preciso decidir qual garantia de entrega a plataforma oferece e, se duplicatas são possíveis, como o cliente reconhece que um evento já foi recebido _(fonte: [09:25] Bruno)_. Também havia uma questão de responsabilidade, levantada pela segurança: qualquer solução que dependa do cliente transfere trabalho para ele _(fonte: [09:25] Sofia)_.

## Direcionadores da Decisão

- **DRV-01**: Nenhum evento pode ser perdido silenciosamente: falhas de entrega são reenviadas ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) _(fonte: [09:14] Larissa; [09:15] Diego)_.
- **DRV-02**: O cliente precisa de um meio inequívoco de reconhecer um evento repetido _(fonte: [09:25] Bruno; [09:25] Diego)_.
- **DRV-03**: Seguir o padrão adotado pelo mercado em webhooks _(fonte: [09:25] Diego)_.
- **DRV-04**: Evitar a complexidade de coordenação entre os dois lados da integração _(fonte: [09:25] Diego)_.
- **DRV-05**: A responsabilidade transferida ao cliente deve ser comunicada de forma explícita _(fonte: [09:25] Sofia; [09:26] Marcos)_.

## Alternativas Consideradas

1. **ALT-01**: Garantia at-least-once, com um identificador único por evento enviado em todo request, para o cliente deduplicar _(fonte: [09:24] Diego; [09:25] Diego)_.
2. **ALT-02**: Garantia exactly-once, assumida pela plataforma _(fonte: [09:25] Diego)_.
3. **ALT-03**: Garantia at-most-once, com uma única tentativa e sem reenvio. É uma alternativa plausível, não discutida explicitamente, e incompatível com a política de retry já decidida ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) _(fonte: [09:17] Larissa)_.

## Decisão

Alternativa escolhida: **ALT-01, at-least-once com deduplicação pelo cliente via X-Event-Id**. É o padrão de mercado ("Stripe faz assim, GitHub faz assim") e "resolve 99% dos casos" sem a coordenação entre as partes que o exactly-once exigiria _(fonte: [09:25] Diego)_.

**DEC-01:** Cada evento recebe um identificador UUID, gerado no momento em que entra no outbox e único por evento _(fonte: [09:25] Diego)_. O formato UUID segue o padrão de identificadores do projeto _(fonte: [09:51] Larissa)_.

**DEC-02:** O identificador é enviado em todas as tentativas de entrega do mesmo evento, no header `X-Event-Id`. Ele também aparece no corpo do evento _(fonte: [09:25] Diego; [09:43] Diego; [09:44] Diego)_.

**DEC-03:** A deduplicação é responsabilidade do cliente, que deve estar preparado para receber o mesmo evento mais de uma vez e descartar repetições pelo identificador _(fonte: [09:24] Diego; [09:25] Diego)_.

**DEC-04:** A garantia e a responsabilidade do cliente são documentadas com destaque no portal de desenvolvedor _(fonte: [09:26] Marcos)_.

## Prós e Contras das Alternativas

### ALT-01 — At-least-once com X-Event-Id

- Pró: nenhum evento é perdido por falha transitória; o reenvio é seguro _(fonte: [09:24] Diego)_.
- Pró: é o padrão de mercado, conhecido pelos clientes _(fonte: [09:25] Diego)_.
- Pró: implementação simples do lado da plataforma, sem coordenação com o cliente _(fonte: [09:25] Diego)_.
- Contra: transfere ao cliente a responsabilidade de deduplicar _(fonte: [09:25] Sofia)_.

### ALT-02 — Exactly-once

- Pró: o cliente nunca veria duplicatas.
- Contra: "exigiria coordenação dos dois lados e fica muito mais complexo" _(fonte: [09:25] Diego)_.

### ALT-03 — At-most-once

- Pró: elimina duplicatas sem esforço do cliente.
- Contra: qualquer falha transitória perde o evento, o que contradiz a política de retry decidida para cobrir indisponibilidades de horas _(fonte: [09:16] Diego; [09:17] Larissa)_.

## Consequências

**CON-01 (positiva):** A plataforma pode reenviar eventos com segurança, seja pelo retry automático, seja pelo replay manual da DLQ, sem se preocupar com entregas parciais ou respostas perdidas. O cliente recebe uma chave estável para tornar o seu processamento idempotente, num modelo que ele já conhece de outros provedores _(fonte: [09:25] Diego)_.

**CON-02 (negativa):** Os clientes que não implementarem deduplicação podem processar o mesmo evento duas vezes. O risco é mitigado pela documentação no portal, mas não é eliminado pela plataforma _(fonte: [09:25] Sofia; [09:26] Marcos)_. A reunião também não definiu se um evento que atende a vários endpoints do mesmo cliente compartilha o mesmo identificador em todos eles ou recebe um por endpoint. O ponto fica como questão em aberto no RFC ([RFC-QA-12](../RFC.md#questões-em-aberto)), já que cada entrega também identifica o endpoint de destino _(fonte: [09:25] Diego; [09:44] Sofia)_.

**CON-03 (trade-off):** O time trocou a conveniência do cliente, que não precisaria deduplicar, pela simplicidade e robustez da plataforma, que não precisa coordenar nada entre as partes. A troca foi aceita depois da objeção explícita da segurança, porque é o padrão de mercado e cobre a grande maioria dos casos _(fonte: [09:25] Sofia; [09:25] Diego; [09:26] Larissa)_.

## Referências

**Transcrição:** [09:14] Larissa; [09:15] Diego; [09:16] Diego; [09:17] Larissa; [09:24] Diego; [09:25] Bruno; [09:25] Diego; [09:25] Sofia; [09:26] Marcos; [09:26] Larissa; [09:42] Diego; [09:43] Diego; [09:44] Diego; [09:44] Sofia; [09:48] Larissa; [09:51] Larissa.

**Código:**

- **REF-01** `package.json:32`: a biblioteca de UUID já é dependência do projeto.
- **REF-02** `prisma/schema.prisma:26`: padrão de identificadores UUID usado em todas as entidades.
- **REF-03** `src/middlewares/request-logger.middleware.ts:6`: precedente de identificador UUID gerado e propagado por header (`X-Request-Id`).
