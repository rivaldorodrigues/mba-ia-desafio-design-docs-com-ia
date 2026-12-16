### FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Data: 16-12-2026
Responsável: Larissa (Tech Lead) _(fonte: [09:50] Larissa)_

Documentos relacionados: [PRD](PRD.md) (por que e o quê) · [RFC](RFC.md) (proposta e alternativas) · [ADRs](adrs/README.md) (decisões) · [Tracker](TRACKER.md) (origem de cada item)

**Convenções deste documento**

- Cada item traz a origem: `[hh:mm] Nome` para a transcrição e caminho de arquivo para o código.
- **Hipótese** marca uma escolha de implementação que a reunião não fechou. Cada hipótese aponta para a questão em aberto do RFC que a decide ou, quando o ponto não chegou a ser levantado, para a sessão de revisão do design. Se a questão for resolvida de outro jeito, a hipótese muda e o restante do desenho continua valendo.
- Só são citados caminhos de arquivos que já existem no repositório. Os componentes que a implementação vai criar são descritos pela responsabilidade, sem nome de arquivo (seção 11, "Componentes novos").

---

### 1. Contexto e motivação técnica

**Problema técnico.** Hoje a mudança de status de um pedido acontece numa única transação no service de pedidos (`src/modules/orders/order.service.ts`). O método `changeStatus` lê o pedido, valida a transição na máquina de estados, debita ou repõe estoque, atualiza `orders` e grava `order_status_history`. Não existe nenhum mecanismo que avise sistemas externos dessa mudança. Os clientes B2B descobrem as mudanças por polling na listagem de pedidos _(fonte: [09:00] Marcos)_. A justificativa de negócio está no [PRD](PRD.md).

A feature acrescenta três capacidades:

1. Registrar um evento de forma atômica com a mudança de status.
2. Entregar o evento por HTTP ao endpoint do cliente, com assinatura, retry e DLQ.
3. Expor uma API para o cliente configurar webhooks, consultar o histórico de entregas e, no caso de um ADMIN, reprocessar eventos da DLQ.

**Encaixe na arquitetura.** A arquitetura está no [RFC](RFC.md):

- Outbox no MySQL existente ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
- Worker em processo separado, com polling ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)).
- Retry e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
- HMAC ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)).
- At-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
- Reuso dos padrões do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).
- Payload como snapshot ([ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md)).

Este documento detalha como construir cada uma dessas peças sobre o código atual.

**Atores**

| Ator | Papel na feature | Origem |
|---|---|---|
| Usuário autenticado que representa o cliente (papel `OPERATOR` ou `ADMIN`) | Cadastra, edita, remove e lista webhooks, rotaciona a secret e consulta o histórico de entregas | [09:32] Marcos; [09:36] Marcos; [09:37] Sofia |
| Usuário `ADMIN` | Reprocessa eventos da DLQ | [09:36] Sofia; [09:36] Larissa |
| API do OMS (processo atual) | Grava o evento na outbox durante a mudança de status | [09:40] Bruno |
| Worker de webhooks (processo novo) | Lê a outbox, assina e entrega os eventos, aplica retry e move para a DLQ | [09:11] Diego |
| Endpoint HTTPS do cliente | Recebe o POST, valida a assinatura e deduplica pelo `X-Event-Id` | [09:20] Sofia; [09:25] Diego |

**Restrições**

| ID | Restrição | Origem |
|---|---|---|
| FDD-RES-01 | Webhooks apenas outbound | [09:02] Marcos |
| FDD-RES-02 | Sem infraestrutura nova: só o MySQL e a stack existentes | [09:07] Diego; [09:11] Diego |
| FDD-RES-03 | A mudança de status e a gravação na outbox são atômicas. Se a gravação falhar, a transação inteira é desfeita | [09:40] Bruno; [09:41] Diego |
| FDD-RES-04 | O worker roda em processo separado, mas usa o mesmo banco e a mesma `DATABASE_URL`, com um `PrismaClient` próprio | [09:11] Diego; [09:30] Bruno |
| FDD-RES-05 | Só URLs HTTPS são aceitas | [09:23] Sofia |
| FDD-RES-06 | O payload tem limite de 64KB. Acima disso o envio falha; o payload não é truncado | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| FDD-RES-07 | O código de HMAC e de geração de secret passa por uma revisão de segurança de pelo menos dois dias úteis antes do deploy | [09:46] Sofia |

**Hipóteses** (decisões provisórias para questões que a reunião deixou em aberto)

| ID | Hipótese adotada | Questão que decide |
|---|---|---|
| FDD-HIP-01 | O `customerId` vai no corpo, no cadastro, e na query string, na listagem. É o mesmo padrão do `createOrderSchema` em `src/modules/orders/order.schemas.ts` | [RFC-QA-02](RFC.md#questões-em-aberto) |
| FDD-HIP-02 | Só uma resposta 2xx conta como sucesso. Qualquer outro status, erro de rede ou timeout é tratado como falha e entra em retry | [RFC-QA-08](RFC.md#questões-em-aberto) |
| FDD-HIP-03 | A secret é guardada no banco de forma recuperável, porque o HMAC precisa do valor original. Criptografia em repouso fica para a revisão de segurança | [RFC-QA-09](RFC.md#questões-em-aberto) |
| FDD-HIP-04 | Durante as 24h de convivência, `X-Signature` traz duas assinaturas, uma com a secret nova e outra com a antiga, separadas por vírgula | [RFC-QA-10](RFC.md#questões-em-aberto) |
| FDD-HIP-05 | Uma linha de outbox por webhook destinatário, cada uma com o próprio `eventId` | [RFC-QA-12](RFC.md#questões-em-aberto) |
| FDD-HIP-06 | "5 tentativas" significa um envio inicial e cinco reenvios, um para cada intervalo de backoff. São no máximo 6 chamadas HTTP por evento | [RFC-QA-14](RFC.md#questões-em-aberto) |
| FDD-HIP-07 | O tamanho do batch do worker é configurável. O valor padrão é definido antes da implementação | [RFC-QA-05](RFC.md#questões-em-aberto) |
| FDD-HIP-08 | O payload é snapshot e não muda, então um payload acima de 64KB nunca vai passar. Por isso ele vai direto para a DLQ, sem gastar tentativas | Não discutido; levar à sessão de revisão do design ([09:50] Larissa) |
| FDD-HIP-09 | O replay reaproveita a linha original da outbox, com o mesmo `eventId`. Uma entrada da DLQ só pode ser reprocessada uma vez | Não discutido; levar à sessão de revisão do design ([09:50] Larissa) |
| FDD-HIP-10 | Uma nova rotação de secret é recusada enquanto a carência de 24h da rotação anterior estiver em vigor | [RFC-QA-10](RFC.md#questões-em-aberto) |
| FDD-HIP-11 | Um webhook inativo não recebe novos eventos, porque o filtro da inserção o ignora. Eventos pendentes dele vão para a DLQ sem envio. O `DELETE` remove o webhook e os eventos dele que ainda estão na outbox | Não discutido; levar à sessão de revisão do design ([09:50] Larissa) |
| FDD-HIP-12 | O formato de `X-Signature` é `sha256=<hex>`, e `X-Timestamp` usa ISO 8601 em UTC | [RFC-QA-11](RFC.md#questões-em-aberto) |

---

### 2. Objetivos técnicos

| ID | Objetivo | Medida ou invariante | Origem |
|---|---|---|---|
| FDD-OBJ-01 | Atomicidade entre a mudança de status e o evento | Não existe mudança de status confirmada sem a linha correspondente na outbox (para cada webhook que assina o status). Também não existe linha na outbox de uma transação desfeita | [09:06] Diego; [09:40] Bruno |
| FDD-OBJ-02 | Latência de entrega dentro de "tempo real" | Quando o cliente está disponível, o tempo entre o commit da mudança de status e a primeira tentativa de envio fica abaixo de 10s. O polling contribui com no máximo cerca de 2s | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| FDD-OBJ-03 | Retry limitado e previsível | Até 6 chamadas por evento, nos intervalos de 1m, 5m, 30m, 2h e 12h (cerca de 14h36m no total). Depois disso o evento vai para a DLQ | [09:17] Diego; [09:17] Larissa; FDD-HIP-06 |
| FDD-OBJ-04 | Autenticidade e integridade das entregas | Toda entrega leva um HMAC-SHA256 do corpo exato enviado, calculado com a secret do endpoint | [09:22] Sofia |
| FDD-OBJ-05 | Deduplicação possível do lado do cliente | Toda tentativa do mesmo evento, inclusive as feitas após um replay, leva o mesmo `X-Event-Id` | [09:25] Diego |
| FDD-OBJ-06 | Ordem por pedido | Com um único worker, os eventos de um mesmo pedido são enviados pela primeira vez na ordem de `createdAt` | [09:12] Diego; [09:13] Larissa |
| FDD-OBJ-07 | Nenhuma mudança de contrato nas APIs existentes | `PATCH /api/v1/orders/:id/status` mantém a request, a response e os códigos de erro atuais | [09:29] Bruno; `src/modules/orders/order.routes.ts` |

---

### 3. Escopo e exclusões

**Incluído**

- O evento `order.status_changed` é gravado na outbox dentro de `changeStatus`, com o filtro por status aplicado na inserção _(fonte: [09:34] Bruno)_.
- Um worker separado, com o script `npm run worker`, faz polling a cada 2s _(fonte: [09:11] Larissa)_.
- A entrega HTTP é assinada, com timeout de 10s, retry com backoff e DLQ em tabela separada _(fonte: [09:42] Diego; [09:18] Diego)_.
- O CRUD de webhooks, a rotação de secret e o histórico de entregas _(fonte: [09:31] Marcos; [09:33] Bruno; [09:21] Sofia; [09:34] Marcos)_.
- O replay da DLQ, restrito a ADMIN e auditado _(fonte: [09:35] Diego; [09:36] Sofia)_.
- O modelo de dados, a migration e os testes das tabelas novas.

**Excluído**

| ID | Item | Tipo | Origem |
|---|---|---|---|
| FDD-OOS-01 | Webhooks inbound | Fora de escopo | [09:02] Marcos |
| FDD-OOS-02 | Aviso ao cliente por e-mail quando o webhook falha | Adiado | [09:37] Larissa |
| FDD-OOS-03 | Painel visual para o cliente | Projeto do frontend | [09:40] Larissa |
| FDD-OOS-04 | Rate limiting de saída | Observar e decidir depois ([RFC-QA-01](RFC.md#questões-em-aberto)) | [09:39] Larissa |
| FDD-OOS-05 | Mais de um worker em paralelo | Adiado ([RFC-QA-03](RFC.md#questões-em-aberto)) | [09:13] Diego |
| FDD-OOS-06 | Arquivamento de eventos entregues | Fora desta feature ([RFC-QA-07](RFC.md#questões-em-aberto)) | [09:08] Diego |
| FDD-OOS-07 | Evento na criação do pedido (status inicial `PENDING`, gravado em `create`) | Não discutido ([RFC-QA-13](RFC.md#questões-em-aberto)) | [09:40] Bruno; `src/modules/orders/order.service.ts` |
| FDD-OOS-08 | Itens do pedido no payload | Descartado | [09:43] Diego |
| FDD-OOS-09 | Endpoint de listagem da DLQ. Não foi pedido na reunião; o ADMIN obtém o id pelos logs | Não discutido | [09:35] Diego |

---

### 4. Fluxos detalhados e diagramas

#### Modelo de dados

Os novos models seguem as convenções de `prisma/schema.prisma`:

- ids `String @id @default(uuid()) @db.Char(36)`, porque "tudo é uuid" _(fonte: [09:51] Larissa)_;
- `@@map` em snake_case;
- `createdAt` e `updatedAt`;
- índices declarados com `@@index`.

| Model (tabela) | Campos principais | Índices | Origem |
|---|---|---|---|
| `Webhook` (`webhooks`) | `id`, `customerId` (FK para `customers`), `url`, `events` (`Json`, lista de `OrderStatus`), `secret`, `previousSecret?`, `previousSecretExpiresAt?`, `active` (default `true`), `createdAt`, `updatedAt` | `[customerId]` | [09:21] Bruno; [09:21] Sofia; [09:33] Marcos |
| `WebhookOutbox` (`webhook_outbox`) | `id`, `eventId` (UUID), `webhookId`, `orderId`, `eventType`, `payload` (`Json`, snapshot), `status` (`WebhookOutboxStatus`), `attempts` (default 0), `nextAttemptAt`, `lastError?`, `createdAt`, `updatedAt` | `[status, createdAt]`, `[nextAttemptAt]`, `[eventId]` | [09:06] Diego; [09:08] Diego; [09:25] Diego; [09:52] Larissa |
| `WebhookDeadLetter` (`webhook_dead_letter`) | `id`, `outboxId`, `eventId`, `webhookId`, `payload` (`Json`), `reason`, `failedAt`, `replayedAt?`, `replayedById?` | `[failedAt]` | [09:18] Diego; [09:36] Sofia |
| `WebhookDelivery` (`webhook_deliveries`) | `id`, `webhookId`, `outboxId`, `eventId`, `attempt`, `success`, `statusCode?`, `responseBody?`, `durationMs`, `error?`, `createdAt` | `[webhookId, createdAt]` | [09:34] Marcos |

- `enum WebhookOutboxStatus { PENDING PROCESSING DELIVERED FAILED }` corresponde a pendente, processando, entregue e falhou _(fonte: [09:08] Diego)_. Um evento aguardando retry continua `PENDING`, com `nextAttemptAt` no futuro. `FAILED` é o estado terminal de um evento que foi para a DLQ.
- O campo `Json` segue o precedente de `Customer.address` em `prisma/schema.prisma`. O model `Customer` ganha a relação `webhooks Webhook[]`.
- O payload enviado ao cliente sai de `WebhookOutbox.payload`. Por isso `WebhookDelivery` guarda a referência `outboxId` em vez de copiar o payload a cada tentativa _(fonte: [09:52] Diego; [ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md))_.

#### FDD-FLOW-01: Criação do evento na outbox

**Fluxo principal**

1. `PATCH /api/v1/orders/:id/status` chega ao `OrderController.changeStatus`, como hoje _(fonte: `src/modules/orders/order.controller.ts`)_.
2. `OrderService.changeStatus` abre `prisma.$transaction`, lê o pedido, valida a transição e ajusta o estoque, sem alterações nessa parte _(fonte: `src/modules/orders/order.service.ts`)_.
3. Depois de `tx.order.update` e `tx.orderStatusHistory.create`, o service chama `publishWebhookEvent(tx, order, from, to)`, com o mesmo `tx` _(fonte: [09:41] Bruno; [09:41] Diego)_.
4. `publishWebhookEvent` busca os webhooks com `active = true` do `order.customerId` e filtra em memória os que têm `to` em `events` _(fonte: [09:34] Bruno)_. Um cliente tem poucos webhooks, então o filtro em memória evita depender de consultas sobre JSON no banco.
5. Se nenhum webhook assina o status, a função retorna sem inserir nada _(fonte: [09:34] Bruno)_.
6. Para cada webhook selecionado, a função gera um `eventId` (UUID), monta o payload snapshot (contrato FDD-CONTRATO-08) e insere uma linha em `webhook_outbox` com `status = PENDING`, `attempts = 0` e `nextAttemptAt = now()` _(fonte: [09:25] Diego; [09:52] Larissa; FDD-HIP-05)_.
7. A transação faz commit. A resposta do `PATCH` continua a mesma de hoje.

**Fluxos alternativos e exceções**

- Se qualquer insert em `webhook_outbox` falhar, a exceção se propaga, o Prisma desfaz a transação inteira e o pedido continua no status anterior. O cliente da API recebe `500 INTERNAL_SERVER_ERROR` pelo middleware existente _(fonte: [09:40] Bruno; `src/middlewares/error.middleware.ts`)_.
- Se a transição for inválida, se faltar estoque ou se o pedido não existir, o erro acontece antes do passo 3 e nada é publicado.

```mermaid
sequenceDiagram
    participant C as Cliente da API
    participant OC as OrderController
    participant OS as OrderService
    participant P as publishWebhookEvent
    participant DB as MySQL
    C->>OC: PATCH /orders/:id/status
    OC->>OS: changeStatus(id, input, userId)
    OS->>DB: BEGIN
    OS->>DB: update orders, insert order_status_history
    OS->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: select webhooks ativos do customer
    P->>DB: insert webhook_outbox (1 por webhook filtrado)
    OS->>DB: COMMIT
    OS-->>OC: pedido atualizado
    OC-->>C: 200 (contrato atual)
```

#### FDD-FLOW-02: Processamento pelo worker

**Fluxo principal**

1. A nova entry-point do worker, um arquivo irmão de `src/server.ts`, cria o próprio `PrismaClient` com `createPrismaClient()` e registra os handlers de `SIGINT` e `SIGTERM`, no mesmo modelo de `src/server.ts` _(fonte: [09:11] Larissa; [09:30] Bruno; `src/config/database.ts`)_.
2. Na partida, o worker devolve para `PENDING` os eventos que ficaram em `PROCESSING` por causa de uma parada anterior. Isso é seguro porque só existe um worker _(fonte: [09:12] Diego)_.
3. A cada `WEBHOOK_POLL_INTERVAL_MS` (2000 ms), o worker seleciona até `WEBHOOK_BATCH_SIZE` linhas com `status = PENDING` e `nextAttemptAt <= now()`, ordenadas por `createdAt` _(fonte: [09:09] Diego; [09:08] Diego; [09:12] Diego)_.
4. Ele marca essas linhas como `PROCESSING` _(fonte: [09:08] Diego)_.
5. Os eventos do batch são processados **em sequência**, para preservar a ordem por pedido _(fonte: [09:12] Diego)_. Para cada evento:
   1. carrega o webhook;
   2. serializa o payload e confere o limite de 64KB;
   3. calcula o HMAC;
   4. envia o POST com timeout de 10s (FDD-CONTRATO-09) _(fonte: [09:42] Diego)_;
   5. grava uma linha em `webhook_deliveries` com o resultado, o status HTTP, o corpo da resposta e o `durationMs` _(fonte: [09:34] Marcos)_.
6. Se a resposta for 2xx, a linha da outbox passa a `DELIVERED` _(fonte: [09:08] Diego; FDD-HIP-02)_.
7. Se não for, o evento segue o FDD-FLOW-03.
8. Quando o batch termina, o worker espera o próximo ciclo. Ao receber `SIGTERM`, termina a entrega em andamento, não inicia outro batch, chama `$disconnect` e encerra.

**Fluxos alternativos e exceções**

- **Payload acima de 64KB:** não há envio. O evento vai direto para a DLQ com o motivo `WEBHOOK_PAYLOAD_TOO_LARGE` _(fonte: [09:23] Sofia; [09:24] Larissa; FDD-HIP-08)_.
- **Webhook inativo ou removido:** não há envio. O evento vai para a DLQ com o motivo `WEBHOOK_INACTIVE` (FDD-HIP-11).
- **Erro de banco no meio do ciclo:** o worker registra o log, mantém o processo vivo e tenta de novo no próximo ciclo. As linhas que ficarem em `PROCESSING` são recuperadas no passo 2 da próxima partida.

```mermaid
flowchart TD
    A[Tick a cada 2s] --> B[Seleciona PENDING vencidos por createdAt]
    B --> C{Batch vazio?}
    C -- sim --> A
    C -- não --> D[Marca PROCESSING]
    D --> E[Próximo evento]
    E --> F{Webhook ativo?}
    F -- não --> DLQ[Move para DLQ]
    F -- sim --> G{Payload até 64KB?}
    G -- não --> DLQ
    G -- sim --> H[Assina e envia POST, timeout 10s]
    H --> I[Grava webhook_deliveries]
    I --> J{Resposta 2xx?}
    J -- sim --> K[DELIVERED]
    J -- não --> R[Fluxo de retry]
    K --> L{Mais eventos?}
    R --> L
    DLQ --> L
    L -- sim --> E
    L -- não --> A
```

#### FDD-FLOW-03: Retry com backoff

1. Depois de uma falha, o worker incrementa `attempts` e grava a causa em `lastError`.
2. Se `attempts <= 5`, a linha volta para `PENDING`, com `nextAttemptAt = now() + intervalo[attempts]` _(fonte: [09:17] Diego; FDD-HIP-06)_.
3. Se `attempts = 6`, isto é, se o envio inicial e os cinco reenvios falharam, o evento segue o FDD-FLOW-04.

| Chamada | Momento após a falha anterior | Acumulado desde a 1ª falha |
|---|---|---|
| 1ª (envio inicial) | imediato | |
| 2ª | 1 min | 1 min |
| 3ª | 5 min | 6 min |
| 4ª | 30 min | 36 min |
| 5ª | 2 h | 2 h 36 min |
| 6ª | 12 h | 14 h 36 min |

Os intervalos vêm de [09:17] Diego, que fala em "quase 15 horas". Eles são constantes do módulo, e não variáveis de ambiente, porque foram decididos em reunião. Um reenvio é sempre feito com o mesmo payload e o mesmo `eventId` _(fonte: [09:25] Diego; [09:52] Diego)_.

```mermaid
stateDiagram-v2
    [*] --> PENDING: insert na transação
    PENDING --> PROCESSING: worker seleciona
    PROCESSING --> DELIVERED: 2xx
    PROCESSING --> PENDING: falha e attempts <= 5
    PROCESSING --> FAILED: falha e attempts = 6, payload grande ou webhook inativo
    FAILED --> PENDING: replay por ADMIN
    DELIVERED --> [*]
```

#### FDD-FLOW-04: DLQ e replay manual

**Entrada na DLQ**

1. Numa única transação, o worker:
   - marca a linha da outbox como `FAILED`;
   - insere uma linha em `webhook_dead_letter` com `outboxId`, `eventId`, `webhookId`, `payload`, `reason` e `failedAt` _(fonte: [09:18] Diego)_.
2. O `reason` guarda o código do motivo (por exemplo, `WEBHOOK_MAX_ATTEMPTS_EXCEEDED`) e a última causa registrada.
3. O worker emite o log `webhook_dead_lettered` (seção 7).

**Replay** (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`)

1. `authenticate` e `requireRole('ADMIN')` validam o acesso. Um usuário sem o papel ADMIN recebe `403 FORBIDDEN` _(fonte: [09:36] Larissa; `src/middlewares/auth.middleware.ts`)_.
2. O service busca a entrada da DLQ. Se ela não existir, responde `WEBHOOK_DEAD_LETTER_NOT_FOUND`. Se já tiver `replayedAt`, responde `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` (FDD-HIP-09).
3. Numa transação, o service:
   - devolve a linha original da outbox para `PENDING`, com `attempts = 0`, `nextAttemptAt = now()` e o mesmo `eventId` e payload;
   - grava `replayedAt` e `replayedById` na DLQ _(fonte: [09:18] Diego; [09:36] Sofia)_.
4. O service emite o log de auditoria `webhook_dead_letter_replayed`, com `userId`, `deadLetterId` e `eventId` _(fonte: [09:36] Sofia)_.
5. O worker pega o evento no próximo ciclo, pelo FDD-FLOW-02.

```mermaid
sequenceDiagram
    participant A as ADMIN
    participant API as Webhook admin route
    participant DB as MySQL
    participant W as Worker
    A->>API: POST /admin/webhooks/dead-letter/:id/replay
    API->>API: authenticate + requireRole('ADMIN')
    API->>DB: outbox PENDING, attempts 0; DLQ replayedAt/By
    API-->>A: 200 (evento reenfileirado)
    W->>DB: próximo tick seleciona o evento
    W->>W: entrega com o mesmo X-Event-Id
```

#### FDD-FLOW-05: Rotação de secret

1. `POST /api/v1/webhooks/:id/rotate-secret` gera uma secret nova com o gerador criptográfico do Node (`crypto.randomBytes`). O tamanho fica para a revisão de segurança _(fonte: [09:46] Sofia)_.
2. A secret atual passa para `previousSecret`, com `previousSecretExpiresAt = now() + 24h` _(fonte: [09:21] Sofia)_.
3. A nova secret é devolvida uma única vez, na resposta.
4. Enquanto `previousSecretExpiresAt > now()`, o worker assina cada entrega com as duas secrets (FDD-HIP-04). Depois disso, usa só a atual. A secret antiga não precisa de um job de limpeza, porque o worker ignora uma secret expirada.

---

### 5. Contratos públicos (assinaturas, endpoints, headers, exemplos)

**Regras comuns aos endpoints HTTP**

- Prefixo `/api/v1` _(fonte: `src/app.ts`)_.
- Autenticação por `Authorization: Bearer <jwt>` com o middleware `authenticate`, aceitando qualquer papel. A exceção é o replay, que exige `ADMIN` _(fonte: [09:36] Larissa; [09:37] Sofia; `src/middlewares/auth.middleware.ts`)_.
- A validação de entrada é feita por schemas Zod no middleware `validate` _(fonte: [09:30] Larissa; `src/middlewares/validate.middleware.ts`)_.
- As respostas de sucesso devolvem o recurso direto, sem envelope. As listagens usam `{ data, pagination }` de `paginated()` _(fonte: `src/modules/orders/order.controller.ts`; `src/shared/http/response.ts`)_.
- Os erros usam o envelope `{ "error": { "code", "message", "details?" } }` _(fonte: `src/middlewares/error.middleware.ts`)_.
- Toda resposta leva `X-Request-Id`, gerado ou propagado _(fonte: `src/middlewares/request-logger.middleware.ts`)_.
- A `secret` só aparece nas respostas de criação e de rotação. As demais respostas nunca a devolvem _(fonte: [09:31] Marcos; [09:22] Diego)_.

**FDD-CONTRATO-01: Cadastrar webhook**

- Tipo: endpoint
- Assinatura/Rota: `POST /api/v1/webhooks`
- Método: POST
- Semântica de status e headers:
  - `201`: webhook criado. A secret gerada vem na resposta, uma única vez _(fonte: [09:31] Marcos)_.
  - `400 VALIDATION_ERROR`: o corpo é inválido. Exemplos: `events` vazio ou status fora de `OrderStatus`.
  - `400 WEBHOOK_INVALID_URL`: a URL não é HTTPS _(fonte: [09:23] Sofia; [09:28] Bruno)_.
  - `401 UNAUTHORIZED`: o token está ausente ou é inválido.
  - `404 NOT_FOUND`: o `customerId` não existe. É o mesmo erro do módulo de clientes _(fonte: `src/modules/customers/customer.service.ts`)_.

**Exemplo de requisição**

```json
{
  "customerId": "6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c",
  "url": "https://hooks.atlas.example/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Exemplo de resposta** (`201`)

```json
{
  "id": "0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b",
  "customerId": "6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c",
  "url": "https://hooks.atlas.example/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada, exibida só nesta resposta>",
  "createdAt": "2026-11-20T14:00:00.000Z",
  "updatedAt": "2026-11-20T14:00:00.000Z"
}
```

**FDD-CONTRATO-02: Listar webhooks de um customer**

- Tipo: endpoint
- Assinatura/Rota: `GET /api/v1/webhooks?customerId={uuid}&page=1&pageSize=20`
- Método: GET
- Semântica de status e headers:
  - `200`: lista paginada, sem a `secret`. `page` e `pageSize` seguem os defaults e limites de `listOrdersQuerySchema` (default 20, máximo 100) _(fonte: [09:33] Bruno; `src/modules/orders/order.schemas.ts`)_.
  - `400 VALIDATION_ERROR`: o `customerId` está ausente ou não é UUID.
  - `401 UNAUTHORIZED`.

**Exemplo de requisição**

```http
GET /api/v1/webhooks?customerId=6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c HTTP/1.1
Authorization: Bearer <jwt>
```

**Exemplo de resposta** (`200`)

```json
{
  "data": [
    {
      "id": "0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b",
      "customerId": "6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c",
      "url": "https://hooks.atlas.example/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-11-20T14:00:00.000Z",
      "updatedAt": "2026-11-20T14:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**FDD-CONTRATO-03: Editar webhook**

- Tipo: endpoint
- Assinatura/Rota: `PATCH /api/v1/webhooks/:id`
- Método: PATCH
- Semântica de status e headers:
  - `200`: webhook atualizado, sem a `secret`. O corpo aceita `url`, `events` e `active`, e precisa trazer pelo menos um deles _(fonte: [09:33] Bruno; [09:21] Bruno)_.
  - `400 VALIDATION_ERROR` ou `400 WEBHOOK_INVALID_URL`.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

**Exemplo de resposta** (`200`)

```json
{
  "id": "0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b",
  "customerId": "6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c",
  "url": "https://hooks.atlas.example/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-11-20T14:00:00.000Z",
  "updatedAt": "2026-11-21T09:12:00.000Z"
}
```

**FDD-CONTRATO-04: Remover webhook**

- Tipo: endpoint
- Assinatura/Rota: `DELETE /api/v1/webhooks/:id`
- Método: DELETE
- Semântica de status e headers:
  - `204`: removido, sem corpo. É o mesmo padrão do `DELETE` de pedidos (`src/modules/orders/order.controller.ts`). Os eventos ainda pendentes desse webhook são descartados (FDD-HIP-11) _(fonte: [09:33] Bruno)_.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```http
DELETE /api/v1/webhooks/0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b HTTP/1.1
Authorization: Bearer <jwt>
```

**Exemplo de resposta**

```http
HTTP/1.1 204 No Content
X-Request-Id: 9d2f6c1e-4b3a-4f5d-8e7c-1a2b3c4d5e6f
```

**FDD-CONTRATO-05: Rotacionar secret**

- Tipo: endpoint
- Assinatura/Rota: `POST /api/v1/webhooks/:id/rotate-secret`
- Método: POST
- Semântica de status e headers:
  - `200`: secret nova gerada. A antiga continua válida até `previousSecretExpiresAt`, isto é, por 24h _(fonte: [09:21] Sofia)_.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.
  - `409 WEBHOOK_SECRET_ROTATION_IN_PROGRESS`: ainda está em vigor a carência de uma rotação anterior (FDD-HIP-10).

**Exemplo de requisição**

```http
POST /api/v1/webhooks/0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b/rotate-secret HTTP/1.1
Authorization: Bearer <jwt>
```

**Exemplo de resposta** (`200`)

```json
{
  "id": "0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b",
  "secret": "<nova secret, exibida só nesta resposta>",
  "previousSecretExpiresAt": "2026-11-22T10:00:00.000Z"
}
```

**FDD-CONTRATO-06: Histórico de entregas**

- Tipo: endpoint
- Assinatura/Rota: `GET /api/v1/webhooks/:id/deliveries?page=1&pageSize=100`
- Método: GET
- Semântica de status e headers:
  - `200`: lista paginada das entregas, da mais recente para a mais antiga. O `pageSize` tem default e máximo de 100, então a primeira página traz "os últimos 100" _(fonte: [09:34] Marcos)_.
  - Cada item tem o resultado (`success`), o status HTTP recebido, o corpo da resposta, o tempo de resposta (`durationMs`), a tentativa, o erro e o `payload` do evento, lido da outbox _(fonte: [09:34] Marcos)_.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```http
GET /api/v1/webhooks/0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b/deliveries HTTP/1.1
Authorization: Bearer <jwt>
```

**Exemplo de resposta** (`200`)

```json
{
  "data": [
    {
      "id": "c3d4e5f6-a7b8-4c9d-8e1f-2a3b4c5d6e7f",
      "eventId": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "attempt": 1,
      "success": true,
      "statusCode": 200,
      "durationMs": 184,
      "error": null,
      "responseBody": "{\"received\":true}",
      "payload": { "event_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b", "event_type": "order.status_changed", "to_status": "SHIPPED" },
      "createdAt": "2026-11-20T15:30:02.511Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

O `payload` do exemplo está abreviado. O formato completo é o do FDD-CONTRATO-08.

**FDD-CONTRATO-07: Replay de evento da DLQ**

- Tipo: endpoint
- Assinatura/Rota: `POST /api/v1/admin/webhooks/dead-letter/:id/replay` _(fonte: [09:18] Diego; [09:35] Diego)_
- Método: POST
- Semântica de status e headers:
  - `200`: o evento voltou para a outbox como `PENDING`, e o replay foi registrado com o usuário que o executou _(fonte: [09:36] Sofia)_.
  - `401 UNAUTHORIZED`.
  - `403 FORBIDDEN`: o usuário não é ADMIN _(fonte: [09:36] Larissa)_.
  - `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.
  - `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` (FDD-HIP-09).

**Exemplo de requisição**

```http
POST /api/v1/admin/webhooks/dead-letter/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/replay HTTP/1.1
Authorization: Bearer <jwt de ADMIN>
```

**Exemplo de resposta** (`200`)

```json
{
  "deadLetterId": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "outboxId": "1f2e3d4c-5b6a-4978-8a9b-0c1d2e3f4a5b",
  "eventId": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "status": "PENDING",
  "replayedAt": "2026-11-21T08:00:00.000Z",
  "replayedById": "2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e"
}
```

**FDD-CONTRATO-08: Entrega ao cliente (chamada de saída do worker)**

- Tipo: endpoint, chamado pelo OMS e implementado pelo cliente.
- Assinatura/Rota: `POST {webhook.url}` (sempre HTTPS)
- Método: POST
- Semântica de status e headers:
  - `Content-Type: application/json` _(fonte: [09:44] Diego)_.
  - `X-Event-Id`: UUID do evento. É igual em todas as tentativas e no replay, e serve para deduplicar _(fonte: [09:25] Diego)_.
  - `X-Signature`: `sha256=<hex>` do HMAC-SHA256 calculado sobre os bytes exatos do corpo. Na carência de rotação, traz duas assinaturas separadas por vírgula _(fonte: [09:22] Sofia; FDD-HIP-04; FDD-HIP-12)_.
  - `X-Timestamp`: momento do envio da tentativa, em ISO 8601 UTC. Ele não entra na assinatura ([RFC-QA-11](RFC.md#questões-em-aberto)) _(fonte: [09:44] Diego)_.
  - `X-Webhook-Id`: id do webhook cadastrado que originou a entrega _(fonte: [09:44] Sofia)_.
  - Resposta 2xx: entregue. Qualquer outra resposta, ou falta de resposta em 10s: falha com retry (FDD-HIP-02) _(fonte: [09:42] Diego)_.
  - Limites: corpo de até 64KB e timeout de 10s.

**Exemplo de requisição**

```http
POST /oms HTTP/1.1
Host: hooks.atlas.example
Content-Type: application/json
X-Event-Id: 5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b
X-Webhook-Id: 0b8e4f1a-7c2d-4e5f-9a1b-3c4d5e6f7a8b
X-Timestamp: 2026-11-20T15:30:02.327Z
X-Signature: sha256=<hex do HMAC-SHA256 do corpo>
```

```json
{
  "event_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-20T15:30:00.912Z",
  "order_id": "9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2b9e-3a4d-4c1e-9b7a-2d5e8f0a1b3c",
  "total_cents": 15990
}
```

O payload usa snake_case, como na lista de campos da reunião. Não inclui os itens; para detalhes, o cliente consulta `GET /api/v1/orders/:id` _(fonte: [09:43] Diego; [09:44] Bruno)_. O `timestamp` é o momento da mudança de status, gravado no snapshot. O `X-Timestamp` é o momento do envio de cada tentativa. O `order_number` segue o formato `ORD-NNNNNN` gerado em `src/modules/orders/order.service.ts`.

**Exemplo de resposta esperada do cliente**

```http
HTTP/1.1 200 OK
```

**FDD-CONTRATO-09: Função de publicação (contrato interno entre módulos)**

- Tipo: function
- Assinatura/Rota: `publishWebhookEvent(tx: Prisma.TransactionClient, order: Order, fromStatus: OrderStatus, toStatus: OrderStatus): Promise<void>` _(fonte: [09:41] Bruno; [09:41] Diego)_
- Semântica:
  - Precisa ser chamada dentro da transação de `changeStatus`.
  - Não abre transação própria e não engole exceções; qualquer falha desfaz a mudança de status.
  - Não faz I/O de rede.
  - O tipo `TxClient` já existe em `src/modules/orders/order.service.ts`.
  - O `order` recebido é o que `changeStatus` leu no início da transação. Os campos do snapshot (`id`, `orderNumber`, `customerId`, `totalCents`) não mudam durante uma mudança de status.

---

### 6. Erros, exceções e fallback

#### 6.1 Matriz de erros

Erros da API. Todas as classes novas ficam em `src/shared/errors/http-errors.ts` e são exportadas por `src/shared/errors/index.ts`, como `InsufficientStockError` e `InvalidStatusTransitionError`. O middleware existente converte qualquer `AppError` no envelope padrão sem alteração _(fonte: [09:28] Bruno; [09:29] Bruno; `src/middlewares/error.middleware.ts`)_.

| ID | Código | HTTP | Classe (herda de) | Condição | Tratamento |
|---|---|---|---|---|---|
| FDD-ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | `WebhookNotFoundError` (`AppError`) | O id do webhook não existe nas rotas `PATCH`, `DELETE`, `rotate-secret` e `deliveries` | Retorna o erro. Herda direto de `AppError` porque `NotFoundError` fixa o código `NOT_FOUND` |
| FDD-ERR-02 | `WEBHOOK_INVALID_URL` | 400 | `WebhookInvalidUrlError` (`BadRequestError`) | A URL não é HTTPS ou é malformada no `POST` ou no `PATCH` | A regra é um schema Zod do módulo (`httpsUrlSchema`), aplicado pelo service, que lança a classe com o código `WEBHOOK_` _(fonte: [09:23] Sofia; [09:28] Bruno; [09:29] Larissa)_ |
| FDD-ERR-03 | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | `WebhookSecretRotationInProgressError` (`ConflictError`) | Nova rotação durante a carência de 24h | Retorna o erro com `details.previousSecretExpiresAt` (FDD-HIP-10) |
| FDD-ERR-04 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `WebhookDeadLetterNotFoundError` (`AppError`) | O id da DLQ não existe no replay | Retorna o erro |
| FDD-ERR-05 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `WebhookDeadLetterAlreadyReplayedError` (`ConflictError`) | A entrada já tem `replayedAt` | Retorna o erro com `details.replayedAt` (FDD-HIP-09) |

Erros da API que reaproveitam códigos existentes, sem classe nova:

| Código | HTTP | Condição | Origem |
|---|---|---|---|
| `VALIDATION_ERROR` | 400 | Corpo, query ou params inválidos pelo `validate` | `src/middlewares/validate.middleware.ts` |
| `UNAUTHORIZED` | 401 | Token ausente, inválido ou expirado | `src/middlewares/auth.middleware.ts` |
| `FORBIDDEN` | 403 | Replay chamado por um usuário que não é ADMIN | `src/middlewares/auth.middleware.ts`; [09:36] Larissa |
| `NOT_FOUND` | 404 | O `customerId` do cadastro não existe | `src/modules/customers/customer.service.ts` |
| `INTERNAL_SERVER_ERROR` | 500 | Falha ao gravar na outbox durante `changeStatus`; a mudança de status é desfeita | `src/middlewares/error.middleware.ts`; [09:40] Bruno |

Códigos de motivo do worker. Não são respostas HTTP. Ficam em `webhook_deliveries.error`, em `webhook_outbox.lastError` e em `webhook_dead_letter.reason`, e são constantes do módulo, sem classe `AppError`, porque não atravessam o middleware HTTP.

| ID | Código | Condição | Tratamento |
|---|---|---|---|
| FDD-ERR-06 | `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10s _(fonte: [09:42] Diego)_ | Retry (FDD-FLOW-03) |
| FDD-ERR-07 | `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta fora de 2xx (FDD-HIP-02) | Retry; o status recebido fica no registro da entrega |
| FDD-ERR-08 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | Falha de DNS, conexão ou TLS | Retry |
| FDD-ERR-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Corpo serializado acima de 64KB _(fonte: [09:23] Sofia; [09:24] Larissa)_ | DLQ direto, sem envio (FDD-HIP-08) |
| FDD-ERR-10 | `WEBHOOK_INACTIVE` | O webhook foi desativado depois que o evento entrou na outbox | DLQ direto, sem envio (FDD-HIP-11) |
| FDD-ERR-11 | `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | 6ª chamada falhou (FDD-HIP-06) | DLQ, com a última causa anexada ao `reason` |

O código `WEBHOOK_SECRET_REQUIRED`, citado como exemplo em [09:28] Bruno, não foi adotado, porque a secret é gerada pela plataforma e nunca é enviada pelo cliente _(fonte: [09:31] Marcos)_.

#### 6.2 Estratégias de resiliência

| Estratégia | Valor | Origem |
|---|---|---|
| Timeout por chamada HTTP | 10s, aplicado com `AbortSignal.timeout` no `fetch` nativo do Node 20 | [09:42] Diego |
| Retry | Até 5 reenvios após o envio inicial | [09:15] Diego; [09:17] Larissa; FDD-HIP-06 |
| Backoff | Exponencial com intervalos fixos de 1m, 5m, 30m, 2h e 12h, controlado por `nextAttemptAt` | [09:17] Diego |
| Teto | DLQ depois da última tentativa, sem retry indefinido | [09:15] Diego |
| Isolamento | O worker roda em processo separado, então um cliente lento não afeta a API nem a transação de status | [09:04] Bruno; [09:11] Diego |
| Recuperação de falha do worker | Na partida, os eventos em `PROCESSING` voltam para `PENDING`. O `SIGTERM` termina a entrega em andamento antes de sair | [09:11] Diego; `src/server.ts` |
| Circuit breaker | Não adotado; a reunião não tratou do tema. O backoff por evento e a DLQ cumprem esse papel para um endpoint fora do ar | [09:15] Diego |

#### 6.3 Política de fallback

- Não existe canal alternativo de entrega. O aviso por e-mail foi adiado _(fonte: [09:37] Larissa)_.
- Um evento que falhou de vez fica preservado na DLQ e pode ser reprocessado por um ADMIN _(fonte: [09:18] Diego)_.
- O cliente pode reconciliar o estado consultando `GET /api/v1/orders/:id`, que continua disponível _(fonte: [09:43] Diego; `src/modules/orders/order.routes.ts`)_.
- O cliente vê as falhas no histórico de entregas _(fonte: [09:34] Marcos)_.

#### 6.4 Invariantes

| ID | Invariante | Origem |
|---|---|---|
| FDD-INV-01 | Uma mudança de status confirmada sempre tem as linhas correspondentes na outbox, e uma mudança desfeita nunca tem | [09:06] Diego; [09:41] Diego |
| FDD-INV-02 | O payload de um evento nunca muda depois da inserção, nem em retry nem em replay | [09:52] Larissa |
| FDD-INV-03 | O `X-Event-Id` de um evento é o mesmo em todas as tentativas e no replay | [09:25] Diego |
| FDD-INV-04 | Nenhuma URL `http` é cadastrada ou recebe entregas | [09:23] Sofia |
| FDD-INV-05 | A `secret` nunca aparece em logs nem em respostas de leitura | [09:22] Diego |
| FDD-INV-06 | Todo replay tem o autor registrado | [09:36] Sofia |

---

### 7. Observabilidade

O projeto não tem biblioteca de métricas nem de tracing, e a reunião decidiu não adicionar ferramentas novas: "o logger, que é Pino... Não vamos botar nada novo" _(fonte: [09:29] Bruno)_. Por isso, as métricas abaixo são **propostas**, derivadas dos dados que a reunião definiu (entregas, tempo de resposta, DLQ). Elas são extraídas dos logs estruturados e de consultas às tabelas novas.

**Métricas**

| ID | Métrica | Como obter | Valida |
|---|---|---|---|
| FDD-OBS-01 | Idade do evento `PENDING` mais antigo com `nextAttemptAt <= now()` | Consulta em `webhook_outbox`, logada a cada ciclo do worker | Latência abaixo de 10s _(fonte: [09:02] Marcos)_ |
| FDD-OBS-02 | Entregas com sucesso e com falha, por webhook e por código de motivo | `webhook_deliveries` e o log `webhook_delivery_attempted` | Taxa de sucesso _(fonte: [09:34] Marcos)_ |
| FDD-OBS-03 | Tempo de resposta do cliente (`durationMs`) | `webhook_deliveries` | Histórico de entregas _(fonte: [09:34] Marcos)_ |
| FDD-OBS-04 | Eventos enviados para a DLQ por período e total sem replay | `webhook_dead_letter` | Falha permanente _(fonte: [09:18] Diego)_ |
| FDD-OBS-05 | Volume de eventos por cliente e por minuto | `webhook_outbox` agrupado por `webhookId` | Dado para decidir o rate limiting ([RFC-QA-01](RFC.md#questões-em-aberto)) _(fonte: [09:39] Diego)_ |

**Logs**

- Formato: JSON, com o logger Pino de `src/shared/logger/index.ts`. O worker usa `logger.child({ component: 'webhook-worker' })` para se diferenciar da API, que tem o mesmo `base.service` _(fonte: [09:29] Bruno)_.
- Eventos e campos essenciais:

| Log | Nível | Campos |
|---|---|---|
| `webhook_worker_started` / `webhook_worker_stopped` | info | `pollIntervalMs`, `batchSize`, `recoveredProcessing` |
| `webhook_batch_processed` | debug | `count`, `oldestPendingAgeMs` |
| `webhook_delivery_attempted` | info (sucesso) / warn (falha) | `eventId`, `outboxId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`, `reasonCode`, `nextAttemptAt` |
| `webhook_dead_lettered` | error | `eventId`, `outboxId`, `webhookId`, `deadLetterId`, `reasonCode` |
| `webhook_dead_letter_replayed` | info (auditoria) | `deadLetterId`, `eventId`, `userId` _(fonte: [09:36] Sofia)_ |
| `webhook_secret_rotated` | info | `webhookId`, `userId`, `previousSecretExpiresAt` |

- Proteção de dados: incluir `'*.secret'` e `'*.previousSecret'` em `redactPaths` de `src/shared/logger/index.ts`, que hoje não cobre esses campos. O payload e o corpo de resposta não vão para o log, só para as tabelas _(fonte: [09:22] Diego; `src/shared/logger/index.ts`)_.

**Tracing**

- Não há tracing distribuído. A correlação é feita por chaves:
  - `eventId`, também enviado ao cliente em `X-Event-Id`;
  - `webhookId`, também enviado em `X-Webhook-Id`;
  - `orderId` e `outboxId`.
- Na API, o `requestId` de `src/middlewares/request-logger.middleware.ts` continua identificando a chamada que mudou o status. Ele não chega ao worker, porque `changeStatus` não recebe esse valor. A ligação com o evento é feita pelo `orderId` e pelo horário. Não há amostragem: todo evento é logado.

**Dashboards e alertas**

- Alerta quando FDD-OBS-01 passar de 10s, a meta de "tempo real" _(fonte: [09:02] Marcos)_.
- Alerta para cada novo evento na DLQ, porque exige ação de um ADMIN _(fonte: [09:18] Diego)_.
- Alerta quando o worker passar mais de um ciclo sem emitir `webhook_batch_processed`, o que indica processo parado _(fonte: [09:11] Diego)_.
- Painel mínimo com FDD-OBS-01 a FDD-OBS-05. As ferramentas de painel e alerta ficam a cargo da operação; a reunião não as definiu.

---

### 8. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
|---|---|---|
| Node.js | 20 | `engines.node >= 20` em `package.json`. O `fetch` global, o `AbortSignal.timeout` e o módulo `crypto` (HMAC-SHA256 e `randomBytes`) são nativos, então não entra nenhuma dependência nova |
| MySQL | 8.0 | Imagem de `docker-compose.yml` e mesmo banco da API _(fonte: [09:07] Diego)_ |
| Prisma (`prisma`, `@prisma/client`) | 5.22.0 | Models novos e migration com `npm run db:migrate` (`package.json`) |
| Express | 4.21.1 | Rotas do módulo |
| Zod | 3.23.8 | Schemas do módulo, incluindo a regra HTTPS _(fonte: [09:23] Sofia)_ |
| Pino | 9.5.0 | Logger único _(fonte: [09:29] Bruno)_ |
| uuid | 11.0.3 | Já é dependência. Gera o `eventId` _(fonte: [09:25] Diego)_ |
| Vitest e Supertest | 2.1.4 e 7.0.0 | Testes do módulo e do worker |

**Garantias de compatibilidade**

- `PATCH /api/v1/orders/:id/status` não muda de contrato. O único efeito novo é um `500` possível se a gravação na outbox falhar, e nesse caso o status não muda (FDD-RES-03).
- Nenhuma rota existente muda de caminho, de autenticação ou de envelope.
- A migration só cria tabelas e acrescenta a relação `webhooks` ao `Customer`. Nenhuma coluna existente é alterada.
- O payload de saída tem `event_type` para permitir novos tipos de evento no futuro sem quebrar os clientes atuais _(fonte: [09:43] Diego)_.
- Novas variáveis de ambiente em `src/config/env.ts`, todas com default:
  - `WEBHOOK_POLL_INTERVAL_MS`: default 2000 _(fonte: [09:09] Diego)_;
  - `WEBHOOK_HTTP_TIMEOUT_MS`: default 10000 _(fonte: [09:42] Diego)_;
  - `WEBHOOK_BATCH_SIZE`: default a definir em [RFC-QA-05](RFC.md#questões-em-aberto).
- Novo script `worker` em `package.json` (`npm run worker`), que executa a entry-point do worker com `tsx`, como o script `dev` faz com o servidor. Em produção roda a versão compilada, que o `tsconfig.build.json` já gera, porque compila todo o diretório `src` _(fonte: [09:11] Larissa)_.

---

### 9. Critérios de aceite técnicos

| ID | Critério | Origem |
|---|---|---|
| FDD-CA-01 | Uma mudança de status para um status assinado cria exatamente uma linha `PENDING` em `webhook_outbox` por webhook ativo que assina aquele status | [09:34] Bruno |
| FDD-CA-02 | Uma mudança de status para um status que nenhum webhook assina não cria nenhuma linha | [09:34] Bruno |
| FDD-CA-03 | Se a gravação na outbox falhar (simulado em teste), o pedido continua no status anterior e nada é gravado em `order_status_history` | [09:40] Bruno |
| FDD-CA-04 | Com o endpoint do cliente respondendo 2xx, a primeira tentativa acontece em menos de 10s após o commit | [09:02] Marcos |
| FDD-CA-05 | Com o endpoint sempre falhando, o evento recebe 6 chamadas com os intervalos 1m, 5m, 30m, 2h e 12h (verificados pelo `nextAttemptAt`) e termina em `FAILED`, com uma linha na DLQ | [09:17] Diego; FDD-HIP-06 |
| FDD-CA-06 | Um endpoint que não responde em 10s gera `WEBHOOK_DELIVERY_TIMEOUT` e um retry agendado | [09:42] Diego |
| FDD-CA-07 | O `X-Signature` enviado confere com o HMAC-SHA256 do corpo recebido, calculado com a secret do webhook | [09:22] Sofia |
| FDD-CA-08 | Depois de uma rotação, as entregas das 24h seguintes são verificáveis com a secret antiga e com a nova. Depois disso, só com a nova | [09:21] Sofia; FDD-HIP-04 |
| FDD-CA-09 | `POST` e `PATCH` com URL `http://` retornam `400 WEBHOOK_INVALID_URL` | [09:23] Sofia |
| FDD-CA-10 | Um payload acima de 64KB vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem nenhuma chamada HTTP | [09:24] Larissa |
| FDD-CA-11 | O replay por um `OPERATOR` retorna 403. O replay por um `ADMIN` devolve o evento para `PENDING` com o mesmo `eventId` e registra `replayedById` | [09:36] Sofia; [09:36] Larissa |
| FDD-CA-12 | Os eventos de um mesmo pedido são enviados pela primeira vez na ordem de criação | [09:12] Diego |
| FDD-CA-13 | Nenhuma resposta de leitura e nenhum log contêm a `secret` | [09:22] Diego |
| FDD-CA-14 | O histórico de entregas devolve no máximo 100 itens por página, do mais recente para o mais antigo, com sucesso ou falha, payload, resposta e tempo de resposta | [09:34] Marcos |
| FDD-CA-15 | Todos os testes existentes em `tests/` continuam passando sem alteração de asserções | `tests/orders.test.ts` |
| FDD-CA-16 | A revisão de segurança da Sofia, de pelo menos dois dias úteis, está concluída antes do deploy | [09:46] Sofia |

---

### 10. Riscos e mitigação

A probabilidade e o impacto abaixo são avaliação desta análise, baseada nos fatos citados. A reunião não os quantificou.

### FDD-RISK-01: Gravar na outbox torna a mudança de status mais lenta ou mais frágil

- **Probabilidade:** baixa
- **Impacto:** a transação de status, que já é pesada, ganha uma leitura de webhooks e alguns inserts. Uma falha nesses inserts faz a mudança de status falhar _(fonte: [09:04] Bruno; [09:40] Bruno)_.
- **Mitigação:**
    - O filtro na inserção evita linhas desnecessárias _(fonte: [09:34] Bruno)_.
    - Não há nenhuma chamada de rede dentro da transação (FDD-CONTRATO-09).
    - FDD-CA-03 cobre o rollback.
- **Plano de contingência:** desativar os webhooks do cliente afetado (`active = false`) zera os inserts dele sem deploy.

### FDD-RISK-02: Worker parado ou lento atrasa todas as entregas

- **Probabilidade:** média
- **Impacto:** é um processo único, sem paralelismo, e a meta de 10s deixa de ser cumprida para todos os clientes _(fonte: [09:12] Diego; [09:13] Larissa)_.
- **Mitigação:**
    - O processamento sequencial com timeout de 10s limita o tempo que um cliente lento pode bloquear.
    - Os alertas de FDD-OBS-01 e de ausência de ciclo (seção 7).
    - A recuperação de `PROCESSING` na partida.
- **Plano de contingência:** reiniciar o worker. Os eventos não se perdem, porque ficam na outbox. A escala com mais workers depende de [RFC-QA-03](RFC.md#questões-em-aberto).

### FDD-RISK-03: Ordem por pedido quebrada durante retries

- **Probabilidade:** média
- **Impacto:** se o evento A de um pedido estiver esperando retry, o evento B do mesmo pedido pode ser entregue antes. A reunião garantiu a ordem de processamento com um único worker, mas não tratou do retry _(fonte: [09:12] Diego; [09:13] Larissa)_.
- **Mitigação:**
    - O payload traz `from_status`, `to_status` e o `timestamp` da mudança, para o cliente reordenar ou descartar eventos antigos _(fonte: [09:43] Diego)_.
    - Documentar no portal de desenvolvedor junto com o at-least-once _(fonte: [09:26] Marcos)_.
- **Plano de contingência:** levar à sessão de revisão do design _(fonte: [09:50] Larissa)_ a opção de segurar eventos posteriores do mesmo pedido enquanto houver um anterior pendente.

### FDD-RISK-04: Vazamento de secret

- **Probabilidade:** média
- **Impacto:** quem tiver a secret pode forjar entregas para aquele endpoint. Um cliente já vazou a secret no próprio log _(fonte: [09:22] Diego)_.
- **Mitigação:**
    - Secret por endpoint e rotação com 24h de convivência _(fonte: [09:21] Sofia)_.
    - Redact de `secret` e `previousSecret` no Pino (`src/shared/logger/index.ts`).
    - Secret exibida só na criação e na rotação.
    - Revisão de segurança antes do deploy _(fonte: [09:46] Sofia)_.
- **Plano de contingência:** rotação imediata pelo FDD-CONTRATO-05 e decisão sobre a criptografia em repouso em [RFC-QA-09](RFC.md#questões-em-aberto).

### FDD-RISK-05: Crescimento contínuo de `webhook_outbox` e `webhook_deliveries`

- **Probabilidade:** alta
- **Impacto:** as tabelas crescem a cada mudança de status e a cada tentativa. O arquivamento está fora desta feature _(fonte: [09:08] Diego)_.
- **Mitigação:**
    - Os índices em `status` e `createdAt` mantêm a seleção do worker eficiente _(fonte: [09:08] Diego)_.
    - O worker só lê linhas `PENDING` vencidas.
- **Plano de contingência:** priorizar o arquivamento ([RFC-QA-07](RFC.md#questões-em-aberto)) quando o volume afetar a consulta do worker (FDD-OBS-01).

### FDD-RISK-06: Hipóteses deste FDD contrariadas na revisão

- **Probabilidade:** média
- **Impacto:** mudanças em contratos ou no modelo de dados depois de iniciada a implementação.
- **Mitigação:**
    - Cada hipótese está isolada e ligada a uma questão do RFC (seção 1).
    - Levar as hipóteses de segurança (FDD-HIP-03, FDD-HIP-04 e FDD-HIP-12) à Sofia e as demais à sessão com Bruno e Diego antes de codar _(fonte: [09:50] Larissa; [09:46] Sofia)_.
- **Plano de contingência:** congelar os contratos FDD-CONTRATO-01 a FDD-CONTRATO-08 só depois dessa revisão.

---

### 11. Integração com o sistema existente

**Arquivos existentes que mudam ou são reaproveitados**

| ID | Arquivo | Como o módulo de webhooks se integra | Origem |
|---|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` (transação em `prisma.$transaction`) passa a chamar `publishWebhookEvent(tx, order, from, to)` logo depois de `tx.orderStatusHistory.create`, usando o tipo `TxClient` que já existe. O método `create` não muda (FDD-OOS-07) | [09:40] Bruno; [09:41] Bruno |
| FDD-INT-02 | `prisma/schema.prisma` | Ganha os models `Webhook`, `WebhookOutbox`, `WebhookDeadLetter` e `WebhookDelivery`, o enum `WebhookOutboxStatus` e a relação `webhooks` em `Customer`, com as convenções de id UUID `Char(36)`, `@@map` e `@@index` | [09:06] Diego; [09:18] Diego; [09:51] Larissa |
| FDD-INT-03 | `src/shared/errors/http-errors.ts` | Recebe as classes `Webhook*Error` (FDD-ERR-01 a FDD-ERR-05), herdando de `AppError`, `BadRequestError` e `ConflictError` como as classes de domínio já existentes | [09:28] Bruno; [09:29] Larissa |
| FDD-INT-04 | `src/shared/errors/index.ts` | Exporta as classes novas | [09:30] Larissa |
| FDD-INT-05 | `src/middlewares/error.middleware.ts` | **Sem alteração.** Converte as novas `AppError` no envelope padrão | [09:29] Bruno |
| FDD-INT-06 | `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas do módulo e `requireRole('ADMIN')` no replay, como em `src/modules/users/user.routes.ts` | [09:36] Larissa |
| FDD-INT-07 | `src/middlewares/validate.middleware.ts` | Valida body, query e params com os schemas do módulo | [09:30] Larissa |
| FDD-INT-08 | `src/modules/orders/order.schemas.ts` | Serve de precedente: `z.nativeEnum(OrderStatus)` para validar `events`, `customerId` no corpo e paginação com máximo de 100 | [09:33] Marcos |
| FDD-INT-09 | `src/shared/logger/index.ts` | Logger único da API e do worker. Ganha `'*.secret'` e `'*.previousSecret'` em `redactPaths` | [09:29] Bruno; [09:22] Diego |
| FDD-INT-10 | `src/shared/http/response.ts` | `paginated()` nas listagens de webhooks e de entregas | [09:30] Larissa |
| FDD-INT-11 | `src/routes/index.ts` | `Controllers` ganha `webhooks`. `buildApiRouter` monta `/webhooks` e `/admin/webhooks` | [09:27] Bruno |
| FDD-INT-12 | `src/app.ts` | `buildControllers` instancia `WebhookRepository`, `WebhookService` e `WebhookController`. `OrderService` não recebe nenhuma dependência nova, porque a publicação é uma função que recebe o `tx` | [09:41] Diego |
| FDD-INT-13 | `src/server.ts` | Modelo para a entry-point do worker: bootstrap, log de partida e shutdown com `SIGINT`/`SIGTERM` e `$disconnect` | [09:11] Larissa |
| FDD-INT-14 | `src/config/database.ts` | O worker chama `createPrismaClient()` para ter a própria instância | [09:30] Bruno |
| FDD-INT-15 | `src/config/env.ts` | Recebe `WEBHOOK_POLL_INTERVAL_MS`, `WEBHOOK_HTTP_TIMEOUT_MS` e `WEBHOOK_BATCH_SIZE` no schema Zod | [09:09] Diego; [09:42] Diego |
| FDD-INT-16 | `package.json` | Recebe o script `worker`. Nenhuma dependência nova | [09:11] Larissa |
| FDD-INT-17 | `tests/setup.ts` | O `beforeEach` passa a limpar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhook`, nessa ordem e antes de `order` e `customer`, por causa das FKs | `tests/setup.ts` |
| FDD-INT-18 | `tests/helpers/factories.ts` | `createTestUser`, `loginAndGetToken` e `getTestApp` são reaproveitados nos testes do módulo | `tests/helpers/factories.ts` |

**Componentes novos**

A implementação cria um módulo de webhooks em `src/modules`, com a mesma divisão dos módulos existentes (por exemplo, `src/modules/orders`), e uma entry-point para o worker ao lado de `src/server.ts` _(fonte: [09:27] Bruno; [09:28] Bruno; [09:11] Larissa)_. Os nomes de arquivo seguem a convenção `<domínio>.<camada>.ts` que o projeto já usa e ficam a cargo de quem implementar.

| Componente (novo) | Responsabilidade | Origem |
|---|---|---|
| Rotas do módulo | Rotas `/webhooks` e `/admin/webhooks` | [09:27] Bruno |
| Controller do módulo | Handlers dos contratos FDD-CONTRATO-01 a 07 | [09:27] Bruno |
| Service do módulo | CRUD, rotação, histórico e replay | [09:27] Bruno |
| Repository do módulo | Acesso às quatro tabelas | [09:27] Bruno |
| Schemas do módulo | Schemas Zod, incluindo `httpsUrlSchema` | [09:23] Sofia; [09:27] Bruno |
| Publicador | `publishWebhookEvent` e a montagem do snapshot | [09:41] Bruno |
| Processador do worker | Ciclo do worker, entrega, retry e DLQ. Fica dentro do módulo, como propôs Bruno | [09:28] Bruno |
| Assinatura | Geração de secret e HMAC-SHA256 | [09:20] Sofia |
| Entry-point do worker | Bootstrap do processo separado, acionado por `npm run worker` | [09:11] Larissa; [09:28] Bruno |
| Testes do módulo e do worker | Critérios FDD-CA-01 a FDD-CA-15, no mesmo formato de `tests/orders.test.ts` | [09:46] Larissa |
