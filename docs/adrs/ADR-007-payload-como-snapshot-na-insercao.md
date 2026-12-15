# ADR-007: Payload do evento renderizado como snapshot no momento da inserção no outbox

**Status:** Aceito  
**Data:** 15-12-2026  
**Depende de:** [ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status](./ADR-001-outbox-no-mysql.md)  
**Relacionado a:** [ADR-003: Retry com backoff exponencial limitado e Dead Letter Queue em tabela separada](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-005: Garantia de entrega at-least-once com deduplicação pelo cliente via X-Event-Id](./ADR-005-entrega-at-least-once-com-x-event-id.md)

## Status

Aceito. A decisão foi fechada em "Beleza, snapshot. Decidido." _(fonte: [09:52] Bruno)_, com a concordância da Tech Lead e do engenheiro de plataforma _(fonte: [09:52] Larissa; [09:52] Diego)_. Ela foi tomada depois do encerramento formal da reunião, quando PM e Segurança já tinham saído da call (registro de saída às [09:50] na transcrição). Por isso convém confirmá-la com os dois na revisão do design doc anunciada pela Tech Lead _(fonte: [09:50] Larissa)_.

## Contexto e Declaração do Problema

Cada mudança de status grava um evento no outbox, na mesma transação ([ADR-001](./ADR-001-outbox-no-mysql.md)). O worker entrega esse evento depois, com um atraso que vai de cerca de 2 segundos ([ADR-002](./ADR-002-worker-separado-com-polling.md)) a quase 15 horas, no caso de retry ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)). O evento pode ainda voltar a ser entregue por replay manual da DLQ. Ao longo desse intervalo, o pedido pode continuar mudando.

A dúvida levantada foi direta: o evento guarda "o payload renderizado já, ou guarda só order_id e renderiza na hora do envio?" _(fonte: [09:51] Bruno)_. A escolha define o que o cliente recebe: o estado do pedido no instante da mudança notificada ou o estado no instante em que a entrega acontece. Ela também afeta o que fica registrado como evidência na DLQ e no histórico de entregas, que precisam mostrar o payload enviado _(fonte: [09:18] Diego; [09:34] Marcos)_.

## Direcionadores da Decisão

- **DRV-01**: O evento deve refletir o estado do pedido no momento em que o status mudou, e não num momento posterior _(fonte: [09:52] Larissa)_.
- **DRV-02**: Evitar casos "esquisitos", em que o conteúdo entregue contradiz a transição notificada _(fonte: [09:52] Larissa)_.
- **DRV-03**: A DLQ e o histórico de entregas precisam guardar o payload efetivamente enviado _(fonte: [09:18] Diego; [09:34] Marcos)_.
- **DRV-04**: O payload deve ser enxuto. Os detalhes do pedido ficam disponíveis na consulta já existente _(fonte: [09:43] Diego; [09:44] Bruno)_.

## Alternativas Consideradas

1. **ALT-01**: Snapshot na inserção. O payload completo é montado e gravado no outbox no momento da mudança de status _(fonte: [09:52] Larissa; [09:52] Diego)_.
2. **ALT-02**: Renderização no envio. O outbox guarda só a referência ao pedido, e o payload é montado a cada tentativa de entrega _(fonte: [09:51] Bruno)_.

## Decisão

Alternativa escolhida: **ALT-01, snapshot na inserção**. "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou" _(fonte: [09:52] Larissa)_.

**DEC-01:** O payload do evento é montado dentro da transação de mudança de status, com os dados do pedido naquele instante, e gravado pronto no outbox _(fonte: [09:52] Larissa; [09:52] Diego)_.

**DEC-02:** O worker envia o conteúdo gravado sem consultar o pedido de novo. O mesmo conteúdo vale para todas as tentativas e é o que a DLQ preserva para análise e replay _(fonte: [09:18] Diego; [09:52] Larissa)_.

**DEC-03:** O snapshot é enxuto. Ele leva os dados que identificam o evento e a transição, mais os campos básicos do pedido, mas não leva os itens. O cliente que precisar de detalhes consulta o pedido pela API existente _(fonte: [09:43] Diego; [09:44] Bruno)_. A lista exata de campos é especificada no FDD.

## Prós e Contras das Alternativas

### ALT-01 — Snapshot na inserção

- Pró: o cliente recebe exatamente o estado da transição notificada, mesmo com entrega atrasada _(fonte: [09:52] Larissa)_.
- Pró: a DLQ e o histórico de entregas mostram o que foi de fato enviado _(fonte: [09:18] Diego; [09:34] Marcos)_.
- Pró: o worker não precisa ler o pedido no envio.
- Contra: os dados do pedido ficam duplicados em cada evento, e a tabela do outbox cresce mais rápido. O arquivamento ficou fora do escopo desta feature _(fonte: [09:08] Diego)_.

### ALT-02 — Renderização no envio

- Pró: cada evento ocupa menos espaço, só com a referência ao pedido _(fonte: [09:51] Bruno)_.
- Contra: uma entrega atrasada mostraria o estado atual do pedido, e não o da transição notificada, gerando casos "esquisitos" _(fonte: [09:52] Larissa)_.
- Contra: tentativas diferentes do mesmo evento poderiam levar conteúdos diferentes, o que contraria o reenvio idempotente identificado pelo mesmo evento ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)).

## Consequências

**CON-01 (positiva):** Cada evento é um registro imutável da transição que notifica. Retries e replays reenviam o mesmo conteúdo, o que é coerente com a deduplicação pelo identificador do evento ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)). O histórico de entregas e a DLQ servem como evidência fiel do que o cliente recebeu ou deveria ter recebido _(fonte: [09:18] Diego; [09:25] Diego; [09:52] Larissa)_.

**CON-02 (negativa):** A transação de mudança de status também monta o payload, além de gravá-lo, o que acrescenta trabalho a uma operação já pesada _(fonte: [09:04] Bruno)_. O armazenamento cresce proporcionalmente ao número de eventos multiplicado pelo tamanho do payload, e o arquivamento continua fora do escopo _(fonte: [09:08] Diego)_. Uma mudança futura no formato do payload não afeta eventos já gravados, que continuam no formato antigo até serem entregues.

**CON-03 (trade-off):** O time troca espaço de armazenamento e uma pequena carga extra na transação pela fidelidade do evento ao momento da transição e pela consistência entre tentativas. O payload enxuto, sem itens, limita o custo dessa troca _(fonte: [09:43] Diego; [09:44] Bruno; [09:52] Larissa)_.

## Referências

**Transcrição:** [09:04] Bruno; [09:08] Diego; [09:18] Diego; [09:25] Diego; [09:34] Marcos; [09:43] Diego; [09:44] Bruno; [09:50] Larissa; [09:51] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno.

**Código:**

- **REF-01** `src/modules/orders/order.service.ts:132`: leitura do pedido dentro da transação de mudança de status, ponto em que os dados do snapshot estão disponíveis.
- **REF-02** `prisma/schema.prisma:74`: entidade de pedido, origem dos campos básicos do snapshot.
- **REF-03** `prisma/schema.prisma:46`: precedente de campo JSON no schema, padrão disponível para armazenar o payload.
- **REF-04** `src/modules/orders/order.routes.ts:17`: consulta de pedido por identificador, usada pelo cliente para obter detalhes que ficam fora do snapshot.
