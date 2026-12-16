# ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint

**Status:** Aceito  
**Data:** 15-12-2026  
**Relacionado a:** [ADR-005: Garantia de entrega at-least-once com deduplicação pelo cliente via X-Event-Id](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

## Status

Aceito. A decisão foi fechada pela engenheira de segurança: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h" _(fonte: [09:22] Sofia)_. Ela foi reconfirmada no resumo final _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

Os webhooks enviam eventos com dados de pedidos para endpoints fora da infraestrutura da empresa. O cliente precisa conseguir confirmar duas coisas: que a requisição veio de fato da plataforma e que o payload não foi adulterado no caminho _(fonte: [09:19] Sofia)_.

Os eventos são só de saída, da plataforma para o cliente. Por isso, a autenticação de interesse é a das requisições que a plataforma envia, e não a de requisições recebidas _(fonte: [09:02] Marcos; [09:03] Sofia)_.

O risco de vazamento de credenciais é concreto. Um cliente já vazou uma secret em log da própria aplicação _(fonte: [09:22] Diego)_. Isso pesa em duas escolhas: o escopo da secret, isto é, quanto um vazamento compromete, e a possibilidade de trocá-la sem interromper a integração do cliente.

## Direcionadores da Decisão

- **DRV-01**: O cliente deve conseguir verificar a autenticidade e a integridade de cada requisição _(fonte: [09:19] Sofia)_.
- **DRV-02**: Adotar um padrão de mercado, com biblioteca disponível em qualquer stack de cliente _(fonte: [09:20] Sofia)_.
- **DRV-03**: O vazamento de uma secret não pode comprometer os demais clientes _(fonte: [09:21] Sofia)_.
- **DRV-04**: Deve ser possível trocar uma secret vazada sem quebrar a integração do cliente de uma hora para outra _(fonte: [09:21] Sofia; [09:22] Diego)_.
- **DRV-05**: O canal de entrega deve ser cifrado _(fonte: [09:23] Sofia)_.

## Alternativas Consideradas

1. **ALT-01**: Assinatura HMAC-SHA256 do corpo, com secret exclusiva por endpoint e rotação com período de convivência de 24h _(fonte: [09:20] Sofia; [09:21] Sofia; [09:22] Sofia)_.
2. **ALT-02**: Uma secret global da plataforma, compartilhada por todos os endpoints _(fonte: [09:21] Sofia)_.
3. **ALT-03**: Rotação com troca imediata, em que a secret anterior é invalidada no momento da rotação. É uma alternativa plausível, não discutida explicitamente na reunião, mas é exatamente o que o período de convivência evita _(fonte: [09:21] Sofia)_.

## Decisão

Alternativa escolhida: **ALT-01, HMAC-SHA256 com secret por endpoint e rotação com convivência de 24h**. É o padrão de mercado, verificável pelo cliente com bibliotecas comuns, e limita o estrago de um vazamento a um único endpoint _(fonte: [09:20] Sofia; [09:21] Sofia)_.

**DEC-01:** Cada entrega é assinada com HMAC-SHA256 sobre o corpo da requisição, usando a secret do endpoint. A assinatura viaja num header dedicado, `X-Signature`, e o cliente a recalcula do lado dele para verificar _(fonte: [09:20] Sofia; [09:22] Sofia; [09:44] Diego)_.

**DEC-02:** A secret é única por endpoint cadastrado, gerada pela plataforma e devolvida ao cliente na criação do cadastro. Ela fica armazenada junto com a configuração do endpoint (url, cliente e estado ativo) _(fonte: [09:21] Sofia; [09:21] Bruno; [09:31] Marcos)_.

**DEC-03:** O cliente pode pedir uma nova secret pela API a qualquer momento. Depois da rotação, a secret anterior continua válida em paralelo por 24 horas, para que o cliente migre os seus sistemas, e então é descartada _(fonte: [09:21] Sofia)_.

**DEC-04:** O endpoint do cliente precisa ser HTTPS. Um cadastro com URL `http` é recusado com erro de validação. A equipe tratou isso como validação de entrada, não como decisão arquitetural à parte, e o registro fica aqui por complementar a autenticação _(fonte: [09:23] Sofia)_.

## Prós e Contras das Alternativas

### ALT-01 — HMAC-SHA256 com secret por endpoint e rotação com convivência

- Pró: padrão de mercado; todo cliente sério tem biblioteca para verificar _(fonte: [09:20] Sofia)_.
- Pró: um vazamento compromete só o endpoint afetado _(fonte: [09:21] Sofia)_.
- Pró: a rotação com convivência permite reagir a um vazamento sem interromper a integração _(fonte: [09:21] Sofia; [09:22] Diego)_.
- Contra: a plataforma passa a guardar e gerenciar uma secret por endpoint, incluindo o estado de rotação.

### ALT-02 — Secret global da plataforma

- Pró: uma única credencial para gerenciar.
- Contra: "se vaza uma, vaza tudo": um vazamento compromete todos os clientes _(fonte: [09:21] Sofia)_.

### ALT-03 — Rotação com troca imediata

- Pró: a secret comprometida deixa de valer no mesmo instante.
- Contra: as entregas falham na verificação do cliente até que ele atualize os seus sistemas, que é justamente o problema que o período de 24h resolve _(fonte: [09:21] Sofia)_.

## Consequências

**CON-01 (positiva):** Cada cliente consegue rejeitar requisições forjadas ou adulteradas com um mecanismo padrão, sem depender de nada além da secret do seu endpoint e de TLS no transporte. O impacto de um vazamento fica restrito a um endpoint, e a recuperação acontece pela rotação, sem janela de indisponibilidade _(fonte: [09:20] Sofia; [09:21] Sofia; [09:23] Sofia)_.

**CON-02 (negativa):** A plataforma precisa gerar, guardar e rotacionar secrets por endpoint e manter duas secrets válidas durante as 24h de convivência. A reunião não definiu como as entregas são assinadas nesse intervalo, nem como a secret é armazenada, e os dois pontos ficam como questões em aberto no RFC ([RFC-QA-10](../RFC.md#questões-em-aberto) e [RFC-QA-09](../RFC.md#questões-em-aberto)). A assinatura cobre só o corpo. O timestamp de envio, previsto para o cliente detectar replay "se quiser", viaja num header à parte _(fonte: [09:22] Sofia; [09:44] Diego)_. Por ser código sensível, a geração de secrets e o HMAC exigem uma revisão de segurança de pelo menos dois dias úteis antes do deploy _(fonte: [09:46] Sofia)_.

**CON-03 (trade-off):** O time aceitou a complexidade de gerenciar uma secret por endpoint, com rotação e convivência, em troca de isolamento entre clientes e de recuperação sem interrupção após um vazamento. O custo de operação recai sobre a plataforma, e não sobre a segurança dos clientes _(fonte: [09:21] Sofia; [09:22] Diego)_.

## Referências

**Transcrição:** [09:02] Marcos; [09:03] Sofia; [09:19] Sofia; [09:20] Sofia; [09:20] Bruno; [09:21] Sofia; [09:21] Bruno; [09:22] Diego; [09:22] Sofia; [09:23] Sofia; [09:31] Marcos; [09:44] Diego; [09:46] Sofia; [09:48] Larissa.

**Código:**

- **REF-01** `src/middlewares/validate.middleware.ts:11`: padrão de validação de entrada via schemas Zod. A regra de URL HTTPS é um schema Zod do módulo de webhooks; a forma de aplicação e o código de erro estão no [FDD](../FDD.md) (FDD-ERR-02).
- **REF-02** `src/modules/orders/order.schemas.ts:4`: padrão de schemas Zod por módulo, a ser seguido pelo cadastro de webhooks.
- **REF-03** `src/shared/logger/index.ts:4`: lista de campos mascarados nos logs, que hoje não inclui a secret de webhook.
