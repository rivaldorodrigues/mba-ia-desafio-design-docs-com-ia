# Inventário de exploração (documento de trabalho)

Base para a produção de ADRs, RFC, FDD, PRD e Tracker. Os itens estão classificados conforme a seção 3 do `AGENTS.md`.

- **Fontes:** `TRANSCRICAO.md` (citada como `[hh:mm] Nome`) e o código do repositório (citado pelo caminho do arquivo).
- **Verificação:** todos os caminhos de código abaixo existem no repositório.

## 1. Decisões fechadas

| # | Decisão | Origem | Destino |
|---|---|---|---|
| D1 | Padrão Outbox no MySQL. O evento é gravado na mesma transação que atualiza `orders` e `order_status_history`. Redis Streams foi descartado | [09:06] Diego; [09:07] Larissa; [09:07] Diego; [09:08] Larissa | ADR principal |
| D2 | Worker em processo separado (nova entry-point ao lado de `src/server.ts`, script `npm run worker`), com polling a cada 2s. Trigger de banco foi descartado | [09:09] Diego; [09:09] Bruno; [09:10] Larissa; [09:11] Diego; [09:11] Larissa; [09:11] Bruno | ADR principal |
| D3 | Retry com backoff exponencial: 5 tentativas, intervalos de 1m/5m/30m/2h/12h. Depois disso o evento vai para a DLQ, na tabela separada `webhook_dead_letter`. Retry indefinido e limite de 3 tentativas foram descartados | [09:15] Diego; [09:16] Bruno; [09:16] Diego; [09:17] Diego; [09:17] Larissa; [09:18] Diego | ADR principal |
| D4 | HMAC-SHA256 sobre o corpo do request, com secret por endpoint e rotação com 24h de carência. Secret global foi descartada | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia | ADR principal |
| D5 | Garantia at-least-once, com `X-Event-Id` (UUID) para o cliente deduplicar. Exactly-once foi descartado | [09:24] Diego; [09:25] Diego; [09:25] Sofia; [09:26] Larissa | ADR principal |
| D6 | Reuso dos padrões do projeto: `AppError`, Pino, error middleware, módulo de webhooks em `src/modules`, schemas Zod, prefixo `WEBHOOK_` e `requireRole` | [09:27] Bruno; [09:28] Bruno; [09:29] Larissa; [09:29] Bruno; [09:30] Larissa; [09:36] Larissa | ADR principal |
| D7 | O payload é salvo como snapshot no momento da inserção, e não renderizado no envio | [09:51] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno | ADR secundário (opcional) |
| D8 | IDs em UUID, seguindo o padrão do projeto | [09:51] Larissa | FDD |
| D9 | Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `tx`, sem injeção de repository | [09:41] Bruno; [09:41] Diego | FDD e ADR de reuso |
| D10 | Filtro de eventos aplicado na inserção da outbox: se nenhum webhook quer aquele status, nada é inserido | [09:33] Marcos; [09:34] Bruno; [09:34] Diego | FDD |
| D11 | A ordem dos eventos só é garantida por `order_id` e enquanto houver um único worker (limitação conhecida) | [09:12] Diego; [09:13] Larissa; [09:14] Marcos | Consequência do ADR do worker |

## 2. Requisitos funcionais

| # | Requisito | Origem |
|---|---|---|
| RF1 | Cadastrar webhook (`POST`) com url e lista de status. O sistema gera a secret e a devolve na criação | [09:31] Marcos |
| RF2 | O `customer_id` não vem do JWT; vai no body ou no path. O endpoint é autenticado normalmente | [09:32] Bruno; [09:32] Marcos; [09:32] Larissa |
| RF3 | Editar webhook (`PATCH`) | [09:33] Bruno |
| RF4 | Remover webhook (`DELETE`) | [09:33] Bruno |
| RF5 | Listar os webhooks de um customer (`GET`) | [09:33] Bruno |
| RF6 | Filtro por evento: cada endpoint tem a lista de status que quer receber | [09:33] Marcos |
| RF7 | A configuração guarda url, secret, `customer_id` e estado ativo | [09:21] Bruno; [09:21] Sofia |
| RF8 | Rotação de secret por API, com a secret antiga válida por mais 24h | [09:21] Sofia; [09:22] Sofia |
| RF9 | Histórico de entregas em `GET /webhooks/:id/deliveries`: últimas 100, com sucesso/falha, payload, response e tempo de resposta | [09:34] Marcos |
| RF10 | Replay manual da DLQ em `POST /admin/webhooks/dead-letter/:id/replay`, que devolve o evento à outbox como pendente | [09:18] Diego; [09:35] Diego |
| RF11 | O replay exige role ADMIN e registra quem o executou | [09:36] Sofia; [09:36] Larissa |
| RF12 | O CRUD de configuração aceita qualquer role autenticada | [09:36] Marcos; [09:37] Sofia |
| RF13 | Toda mudança de status gera um evento na outbox, de forma atômica com a transação (rollback se a inserção falhar) | [09:40] Bruno; [09:41] Diego |
| RF14 | Payload JSON com `event_id`, `event_type` (`"order.status_changed"`), timestamp ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`. Sem items | [09:43] Diego; [09:44] Bruno |
| RF15 | Headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | [09:44] Diego; [09:44] Sofia; [09:45] Diego |
| RF16 | Webhooks apenas outbound (do sistema para o cliente) | [09:02] Marcos; [09:03] Sofia |

## 3. Requisitos não funcionais e restrições

| # | Item | Origem |
|---|---|---|
| NF1 | Latência de entrega abaixo de 10s, que os clientes consideram "tempo real" (meta quantitativa para o PRD) | [09:02] Marcos |
| NF2 | Polling de 2s, com pior caso de latência de cerca de 2s, aceito | [09:09] Diego; [09:10] Marcos; [09:10] Larissa |
| NF3 | Timeout de 10s por chamada HTTP; sem resposta, conta como falha e entra em retry | [09:42] Diego; [09:42] Sofia |
| NF4 | Limite de 64KB no payload; acima disso o envio falha, sem truncar | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| NF5 | Apenas HTTPS; URL `http` é recusada na validação Zod | [09:23] Sofia |
| NF6 | Status da outbox: pendente, processando, falhou e entregue. Índices em status e `created_at`. O worker lê os pendentes em batches pequenos | [09:08] Diego |
| NF7 | A DLQ guarda payload, motivo da falha e timestamp | [09:18] Diego |
| NF8 | Mesmo banco e mesma `DATABASE_URL`, mas o worker usa um `PrismaClient` próprio | [09:11] Bruno; [09:11] Diego; [09:30] Bruno |
| NF9 | O processamento segue a ordem de `created_at` da outbox | [09:12] Diego |
| NF10 | Nada de logger novo: continua o Pino | [09:29] Bruno |
| NF11 | Prazo de 3 sprints, com revisão de segurança incluída | [09:46] Larissa; [09:47] Larissa |
| NF12 | Revisão de segurança de pelo menos 2 dias úteis antes do deploy (HMAC e geração de secret) | [09:46] Sofia; [09:49] Sofia |
| NF13 | Payload sem items, para ficar enxuto; para detalhes, o cliente consulta `GET /orders/:id` | [09:43] Diego; [09:44] Bruno |

## 4. Contexto de negócio

| Item | Origem |
|---|---|
| Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram notificação em tempo real | [09:00] Marcos |
| Hoje esses clientes fazem polling em `GET /orders`, o que deixa a integração lenta e cara | [09:00] Marcos |
| Risco de churn: a Atlas pode migrar para um concorrente | [09:00] Marcos |
| Prazo pedido pela Atlas: "fim do trimestre" em [09:00] e "fim de novembro" em [09:45] | [09:00] Marcos; [09:45] Marcos |
| O at-least-once será documentado com destaque no portal de desenvolvedor | [09:26] Marcos |
| A integração via API será documentada no portal | [09:40] Marcos |
| Clientes não pediram ordem global de eventos | [09:14] Marcos |
| Já houve cliente com 2h de indisponibilidade por manutenção | [09:16] Diego |
| Já houve cliente que vazou a secret em log | [09:22] Diego |

## 5. Fora de escopo

| # | Item | Tipo | Origem |
|---|---|---|---|
| OOS1 | Disparo síncrono no service de orders | Descartado | [09:04] Bruno; [09:06] Diego |
| OOS2 | Redis Streams ou Redis Cluster | Descartado | [09:07] Larissa; [09:07] Diego |
| OOS3 | Trigger do MySQL para notificar o worker | Descartado | [09:09] Bruno; [09:09] Diego |
| OOS4 | Exactly-once | Descartado | [09:25] Diego |
| OOS5 | Retry indefinido; limite de 3 tentativas | Descartado | [09:15] Diego; [09:16] Diego |
| OOS6 | Secret global da plataforma | Descartado | [09:21] Sofia |
| OOS7 | Webhooks inbound | Fora de escopo | [09:02] Marcos |
| OOS8 | E-mail de alerta ao cliente | Adiado para a próxima fase | [09:37] Larissa; [09:38] Marcos |
| OOS9 | Dashboard visual para o cliente (é projeto do time de frontend) | Fora de escopo | [09:40] Larissa |
| OOS10 | Arquivamento de linhas entregues após cerca de 30 dias | Fora desta feature | [09:08] Diego |
| OOS11 | Múltiplos workers e ordem global de eventos | Adiado | [09:13] Diego; [09:13] Larissa |
| OOS12 | Truncar payload acima do limite | Descartado (o envio falha) | [09:23] Sofia |
| OOS13 | `customer_id` tirado do JWT | Descartado | [09:32] Larissa |

## 6. Questões em aberto

| # | Questão | Origem |
|---|---|---|
| QA1 | Rate limiting de saída: "observar e decidir depois" | [09:38] Diego; [09:39] Diego; [09:39] Larissa |
| QA2 | `customer_id` no body ou no path: a reunião não escolheu | [09:32] Larissa |
| QA3 | Como escalar para múltiplos workers: particionar por `order_id` ou usar lock pessimista | [09:13] Diego |
| QA4 | Endurecer as permissões do CRUD "mais pra frente" | [09:37] Sofia |
| QA5 | Tamanho do batch do worker (a reunião só diz "batch pequeno") | [09:08] Diego |
| QA6 | O que conta como sucesso na entrega (2xx? 4xx entra em retry?). Não foi discutido | — (lacuna; só o timeout foi definido em [09:42] Diego) |
| QA7 | Armazenamento da secret (texto puro ou criptografada). Não foi discutido; levar para a revisão da Sofia | — (lacuna; revisão citada em [09:46] Sofia) |
| QA8 | Disparar evento na criação do pedido (PENDING inicial). Não foi discutido | — (lacuna; ver ponto de atenção 2) |
| QA9 | Contagem de tentativas: a reunião fala em "5 tentativas", mas lista 5 intervalos (1m/5m/30m/2h/12h ≈ 14,6h, "quase 15 horas entre primeira falha e última tentativa"). **Interpretação aprovada pelo usuário:** 1 envio inicial + 5 reenvios. Registrar como interpretação explícita no RFC e no FDD | [09:17] Larissa; [09:17] Diego |
| QA10 | Como as entregas são assinadas durante as 24h de convivência de secrets (com a nova, com as duas?). Não foi discutido | — (lacuna; rotação definida em [09:21] Sofia) |
| QA11 | A assinatura cobre só o corpo; o X-Timestamp de envio fica fora dela, o que enfraquece a detecção de replay. Levar à revisão da Sofia | — (lacuna; [09:22] Sofia; [09:44] Diego) |
| QA12 | Um evento que atende a vários endpoints do mesmo cliente compartilha o mesmo event_id em todos eles ou recebe um por endpoint? Não foi discutido | — (lacuna; [09:25] Diego; [09:44] Sofia) |

## 7. Pontos de integração com o código

| Arquivo | O que existe | Como os webhooks se integram |
|---|---|---|
| `src/modules/orders/order.service.ts` | `changeStatus` com `prisma.$transaction`: `order.update` seguido de `orderStatusHistory.create`; tipo `TxClient = Prisma.TransactionClient` | Chamar `publishWebhookEvent(tx, …)` dentro da mesma transação, depois do insert no history |
| `src/modules/orders/order.status.ts` | Máquina de estados (`canTransition`, `allowedTransitions`, `isTerminal`) | Define quais `to_status` fazem sentido no filtro de eventos |
| `src/modules/orders/order.schemas.ts` | `updateOrderStatusSchema` com `z.nativeEnum(OrderStatus)` | Padrão para validar a lista de status do filtro |
| `prisma/schema.prisma` | Enums `OrderStatus` e `UserRole { ADMIN, OPERATOR }`; IDs `String @id @default(uuid()) @db.Char(36)`; `@@map` em snake_case; índices com `@@index` | Novos models para configuração do webhook, outbox, dead letter e deliveries, seguindo as mesmas convenções |
| `src/shared/errors/app-error.ts` | `AppError(message, statusCode, errorCode, details)` | Base dos erros `WEBHOOK_*` |
| `src/shared/errors/http-errors.ts` | `NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `ValidationError`; subclasses de domínio como `InvalidStatusTransitionError` e `InsufficientStockError` | Subclasses `Webhook*Error` |
| `src/shared/errors/index.ts` | Barrel de exportação dos erros | Exportar as novas classes |
| `src/middlewares/error.middleware.ts` | Trata `AppError`, `ZodError` e Prisma P2002/P2025; envelope `{ error: { code, message, details } }` | Sem alteração ([09:29] Bruno) |
| `src/middlewares/auth.middleware.ts` | `authenticate` e `requireRole(...roles)`; `AuthUser.role` vale `'ADMIN' \| 'OPERATOR'` | `authenticate` no CRUD; `requireRole('ADMIN')` no replay |
| `src/modules/users/user.routes.ts` | Já usa `requireRole('ADMIN')` | Precedente para a rota de admin |
| `src/middlewares/validate.middleware.ts` | `validate({ body, query, params })` | Schemas Zod do módulo, incluindo a regra de HTTPS |
| `src/shared/logger/index.ts` | Pino com `redactPaths` (password, passwordHash, token, accessToken, authorization) e `base.service` | Logs do worker e do replay. `secret` não está no redact (ver ponto de atenção 4) |
| `src/middlewares/request-logger.middleware.ts` | `X-Request-Id` gerado ou propagado; log `http_request` com `durationMs` | Correlação e tracing |
| `src/shared/http/response.ts` | `paginated()` e `PaginatedResponse<T>` | Listagens de webhooks e de deliveries |
| `src/routes/index.ts` | `buildApiRouter` e o tipo `Controllers` | Registrar `/webhooks` e `/admin/webhooks` |
| `src/app.ts` | `buildControllers(prisma)` e o prefixo `/api/v1` | Instanciar o repository, service e controller de webhooks |
| `src/server.ts` | Bootstrap e graceful shutdown (SIGINT/SIGTERM, `prisma.$disconnect`) | Modelo para a entry-point do worker |
| `src/config/database.ts` | `createPrismaClient()` | O worker cria a própria instância |
| `src/config/env.ts` | Env validado com Zod | Lugar para novas variáveis, se houver |
| `package.json` | Scripts `dev`, `start` e `test`; não existe script de worker; dependência `uuid` já presente | Novo script `worker` ([09:11] Larissa) |
| `tests/setup.ts` | Limpa as tabelas com `deleteMany` no `beforeEach` | Incluir as novas tabelas |
| `tests/orders.test.ts` | Testes de transição de status | Base para testar a gravação na outbox |
| `tests/helpers/factories.ts` | `bootstrapAuthenticatedUser`, `createTestCustomer` etc. | Reuso nos testes do módulo |

## 8. Pontos de atenção

1. **Prazo divergente.** Marcos fala em "fim do trimestre" em [09:00] e em "fim de novembro" em [09:45]. Citar os dois, ou adotar o mais específico ([09:45]).
2. **A criação do pedido não está coberta.** O estado inicial PENDING é gravado em `create()`, e não em `changeStatus()` (`src/modules/orders/order.service.ts`). A reunião só tratou de mudança de status. Não inventar um evento de criação: registrar como exclusão ou questão em aberto (QA8).
3. **Métricas e tracing não foram discutidos.** O código só tem logs Pino e `X-Request-Id`. No FDD, derivar as métricas dos dados definidos na reunião (deliveries, tempo de resposta, DLQ, tentativas) e marcá-las como proposta. Para tracing, usar `event_id`, `X-Webhook-Id` e `requestId` como chaves de correlação.
4. **Secret pode vazar em log.** Os `redactPaths` de `src/shared/logger/index.ts` não incluem `secret`, e em [09:22] Diego conta que um cliente já vazou a secret em log. O FDD pode recomendar incluir `secret` no redact, citando as duas origens.
5. **Uma linha na outbox por webhook ou por evento?** A transcrição sugere uma por webhook (filtro por webhook na inserção [09:34]; `X-Webhook-Id` em cada envio [09:44]; deliveries por webhook [09:34]), mas não diz isso explicitamente. Tratar como interpretação de design, citando essas falas.
6. **Armazenamento da secret** não foi discutido (QA7).
7. **Inconsistência sem efeito nos documentos:** em [09:27] Larissa diz "Estamos a uma hora de reunião", mas a reunião tinha começado às 09:00.

## 9. Proposta de ADRs

| ADR | Arquivo | Cobre |
|---|---|---|
| ADR-001 | `ADR-001-outbox-no-mysql.md` | D1 |
| ADR-002 | `ADR-002-worker-separado-com-polling.md` | D2, D11 |
| ADR-003 | `ADR-003-retry-com-backoff-exponencial-e-dlq.md` | D3 |
| ADR-004 | `ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md` | D4 |
| ADR-005 | `ADR-005-entrega-at-least-once-com-x-event-id.md` | D5 |
| ADR-006 | `ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | D6, D9 |
| ADR-007 | `ADR-007-payload-como-snapshot-na-insercao.md` | D7 |
