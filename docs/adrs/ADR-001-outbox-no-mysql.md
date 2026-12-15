# ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status

**Status:** Aceito  
**Data:** 15-12-2026  
**Relacionado a:** [ADR-002: Worker em processo separado, com polling de 2 segundos](./ADR-002-worker-separado-com-polling.md), [ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-007: Payload do evento renderizado como snapshot no momento da inserção no outbox](./ADR-007-payload-como-snapshot-na-insercao.md)

## Status

Aceito. A decisão foi fechada na reunião técnica, com a formulação "Tá decidido então: outbox em MySQL" _(fonte: [09:08] Larissa)_, e reconfirmada no resumo final _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

Três clientes B2B pediram para ser notificados quando o status dos seus pedidos muda. Hoje eles fazem polling na listagem de pedidos, o que deixa a integração lenta e cara. Para esses clientes, qualquer atraso abaixo de 10 segundos já conta como "tempo real" _(fonte: [09:00] Marcos; [09:02] Marcos)_. O OMS não tem nenhum mecanismo de notificação externa, de eventos ou de fila.

A mudança de status é uma operação transacional pesada. Na mesma transação de banco, ela atualiza o pedido, grava o histórico de status e debita ou repõe o estoque dos produtos _(fonte: [09:04] Bruno; `src/modules/orders/order.service.ts`)_.

O problema é registrar a necessidade de notificar o cliente com a mesma garantia da mudança de status. Se a mudança for confirmada, o evento precisa existir. Se ela for desfeita, o evento não pode existir. Além disso, a disponibilidade e a latência dos sistemas dos clientes não podem afetar a operação de pedidos _(fonte: [09:04] Bruno; [09:06] Diego)_.

## Direcionadores da Decisão

- **DRV-01**: A mudança de status e o registro do evento devem ser atômicos: se a gravação do evento falhar, a mudança de status é desfeita _(fonte: [09:06] Diego; [09:40] Bruno; [09:41] Diego)_.
- **DRV-02**: Um cliente lento ou fora do ar não pode travar a mudança de status de outros pedidos nem forçar um rollback _(fonte: [09:04] Bruno)_.
- **DRV-03**: O time é pequeno e não quer operar infraestrutura nova só para esta feature _(fonte: [09:07] Larissa; [09:07] Diego)_.
- **DRV-04**: O tempo entre a mudança de status e a notificação deve ficar abaixo de 10 segundos _(fonte: [09:02] Marcos)_.
- **DRV-05**: A leitura dos eventos pendentes deve continuar eficiente mesmo com acúmulo de registros _(fonte: [09:07] Bruno; [09:08] Diego)_.

## Alternativas Consideradas

1. **ALT-01**: Outbox no MySQL existente. O evento é gravado numa tabela do próprio banco, dentro da transação da mudança de status, e entregue depois por um consumidor separado _(fonte: [09:06] Diego)_.
2. **ALT-02**: Disparo síncrono, com a chamada HTTP ao cliente feita dentro do fluxo de mudança de status _(fonte: [09:03] Larissa; [09:04] Bruno)_.
3. **ALT-03**: Fila em infraestrutura dedicada, como Redis Streams ou Redis Cluster _(fonte: [09:07] Larissa; [09:07] Diego)_.

## Decisão

Alternativa escolhida: **ALT-01, Outbox no MySQL**. Ela é a única das três que garante, com uma só transação de banco, que todo status confirmado tem um evento registrado e que todo status desfeito não deixa evento algum, sem adicionar infraestrutura _(fonte: [09:06] Diego; [09:07] Diego)_.

**DEC-01:** O registro do evento passa a fazer parte da transação de mudança de status. Uma falha ao gravar o evento desfaz a mudança inteira, porque não pode existir status alterado sem evento correspondente _(fonte: [09:40] Bruno; [09:41] Diego)_.

**DEC-02:** Os eventos têm um ciclo de vida explícito (pendente, processando, falhou, entregue) e são indexados por estado e por data de criação, para que o consumidor leia só os pendentes, em lotes pequenos _(fonte: [09:08] Diego)_. A forma de consumir os eventos e as políticas de reentrega ficam no [ADR-002](./ADR-002-worker-separado-com-polling.md) e no [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md).

## Prós e Contras das Alternativas

### ALT-01 — Outbox no MySQL

- Pró: atomicidade garantida pelo próprio banco, sem caminho que gere inconsistência entre status e evento _(fonte: [09:06] Diego)_.
- Pró: reaproveita o MySQL e a stack existentes, sem infraestrutura nova para operar _(fonte: [09:07] Diego)_.
- Pró: a indisponibilidade do cliente fica isolada da transação de pedidos _(fonte: [09:04] Bruno)_.
- Contra: acrescenta uma escrita à transação de mudança de status, que já é pesada, e gera leitura periódica no mesmo banco _(fonte: [09:04] Bruno; [09:07] Bruno)_.

### ALT-02 — Disparo síncrono

- Pró: é o caminho mais direto, sem componentes adicionais.
- Contra: um cliente lento prende a transação e trava a mudança de status de outros pedidos _(fonte: [09:04] Bruno)_.
- Contra: com o cliente fora do ar, não há saída aceitável, porque desfazer a mudança de status por causa disso não é admissível _(fonte: [09:04] Bruno)_.
- Contra: foi descartado de forma unânime ("Síncrono está fora de questão") _(fonte: [09:04] Larissa; [09:06] Diego)_.

### ALT-03 — Fila em infraestrutura dedicada (Redis Streams / Redis Cluster)

- Pró: é um mecanismo próprio para mensagens, com consumo potencialmente mais reativo.
- Contra: exige subir e operar infraestrutura nova _(fonte: [09:07] Larissa)_.
- Contra: foi classificado como overengineering para o tamanho do time _(fonte: [09:07] Diego)_.
- Contra: gravar no MySQL e publicar na fila deixariam de ser uma única transação, perdendo a garantia que motivou o outbox _(fonte: [09:06] Diego)_.

## Consequências

**CON-01 (positiva):** A notificação deixa de competir com a operação de pedidos. Status confirmado implica evento registrado, e rollback implica ausência de evento, o que elimina a inconsistência entre os dois. O banco e o acesso a dados continuam os mesmos, então o time não ganha nenhum componente novo para operar _(fonte: [09:06] Diego; [09:07] Diego)_.

**CON-02 (negativa):** A transação de mudança de status fica maior e passa a falhar também quando a gravação do evento falha. O MySQL assume uma carga extra de escrita, na transação, e de leitura, no consumo periódico. A tabela de eventos cresce de forma contínua, e o arquivamento de eventos entregues (sugerido para cerca de 30 dias) ficou explicitamente fora do escopo desta feature _(fonte: [09:08] Diego)_.

**CON-03 (trade-off):** O time troca a latência mínima e a reatividade de uma fila dedicada pela garantia transacional e pela simplicidade operacional de usar o banco que já existe. A latência passa a depender da frequência com que o consumidor lê o outbox, que é decidida no [ADR-002](./ADR-002-worker-separado-com-polling.md). Essa frequência foi considerada compatível com a meta de menos de 10 segundos _(fonte: [09:09] Diego; [09:10] Larissa)_.

## Referências

**Transcrição:** [09:00] Marcos; [09:02] Marcos; [09:03] Larissa; [09:04] Bruno; [09:04] Larissa; [09:06] Diego; [09:07] Larissa; [09:07] Diego; [09:07] Bruno; [09:08] Diego; [09:08] Larissa; [09:40] Bruno; [09:41] Diego; [09:48] Larissa.

**Código:**

- **REF-01** `src/modules/orders/order.service.ts:131`: transação de mudança de status que passa a incluir o registro do evento.
- **REF-01** `src/modules/orders/order.service.ts:158`: atualização do status e gravação do histórico dentro da mesma transação.
- **REF-02** `prisma/schema.prisma:6`: o datasource MySQL que hospedará o outbox.
- **REF-02** `prisma/schema.prisma:116`: o histórico de status, gravado na mesma transação do evento.
