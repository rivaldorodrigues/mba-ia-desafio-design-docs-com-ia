# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead), responsável por abrir o documento de design da feature _(fonte: [09:50] Larissa)_ |
| **Status** | Em revisão |
| **Data** | 15-12-2026 |
| **Revisores** | Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Marcos (Product Manager), Sofia (Engenheira de Segurança) |
| **Fontes** | [Transcrição da reunião técnica](../TRANSCRICAO.md) e código do OMS |
| **Documentos relacionados** | [ADRs](adrs/README.md) · [FDD](FDD.md) · [PRD](PRD.md) · [Tracker](TRACKER.md) |

A revisão do design com Bruno e Diego acontece antes do início da implementação _(fonte: [09:50] Larissa)_. A revisão de segurança da Sofia, de pelo menos dois dias úteis, acontece antes do deploy _(fonte: [09:46] Sofia; [09:49] Sofia)_.

## Resumo executivo (TL;DR)

Propomos notificar os clientes B2B por webhook HTTP sempre que o status de um pedido mudar. Hoje esses clientes fazem polling na API de pedidos _(fonte: [09:00] Marcos)_. A proposta tem cinco pontos:

- O evento é gravado numa **outbox no MySQL**, na mesma transação da mudança de status.
- Um **worker em processo separado** lê a outbox por **polling a cada 2 segundos** e faz a entrega.
- Cada entrega é assinada com **HMAC-SHA256**, usando uma **secret por endpoint**.
- A entrega segue a garantia **at-least-once**, com `X-Event-Id` para o cliente deduplicar.
- Falhas entram em **retry com backoff exponencial** e, esgotadas as tentativas, vão para uma **DLQ** com replay manual por ADMIN.

A solução não adiciona infraestrutura nova e reaproveita os padrões do projeto _(fonte: [09:48] Larissa)_. O prazo estimado é de três sprints, incluindo a revisão de segurança _(fonte: [09:47] Larissa)_.

## Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos mudar. Hoje eles consultam a listagem de pedidos de tempos em tempos, o que torna a integração "lenta e cara". A Atlas sinalizou que pode migrar para um concorrente se a entrega não sair no prazo _(fonte: [09:00] Marcos)_. Para os clientes, "tempo real" significa uma notificação em menos de 10 segundos _(fonte: [09:02] Marcos)_. Os webhooks vão apenas da plataforma para o cliente (outbound) _(fonte: [09:02] Marcos; [09:03] Sofia)_.

A mudança de status hoje acontece numa única transação no service de pedidos. Essa transação atualiza o pedido, grava o histórico de status e mexe no estoque _(fonte: [09:04] Bruno; `src/modules/orders/order.service.ts`)_. Ela já é pesada, e uma chamada HTTP para um sistema externo não pode entrar nela. Também não faz sentido desfazer a mudança de status porque o cliente está fora do ar _(fonte: [09:04] Bruno)_.

O problema, portanto, tem três lados:

1. Registrar o evento com a mesma garantia da mudança de status: se uma é confirmada, o outro também é.
2. Entregar o evento de forma confiável a um endpoint fora da infraestrutura da empresa, que pode estar lento ou indisponível.
3. Permitir que o cliente confirme que a requisição veio da plataforma e não foi adulterada _(fonte: [09:19] Sofia)_.

## Proposta técnica

### Visão geral

```mermaid
flowchart LR
    A[API: mudança de status do pedido] -->|mesma transação| B[(Outbox no MySQL)]
    W[Worker separado, polling a cada 2s] -->|lê pendentes| B
    W -->|POST HTTPS assinado com HMAC| C[Endpoint do cliente]
    W -->|tentativas esgotadas| D[(DLQ)]
    E[ADMIN] -->|replay manual| D
    D -->|volta como pendente| B
```

### Componentes da proposta

**1. Registro do evento na outbox ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).** O evento é gravado na outbox dentro da transação que já atualiza o pedido e o histórico de status. Se a gravação falhar, a mudança de status é desfeita, porque não pode haver mudança de status sem evento _(fonte: [09:06] Diego; [09:40] Bruno; [09:41] Diego)_. O evento só é gravado quando algum webhook do cliente assina aquele status. Esse filtro acontece na inserção, e não no envio _(fonte: [09:33] Marcos; [09:34] Bruno; [09:34] Diego)_. O conteúdo enviado ao cliente é montado nesse momento e guardado como snapshot do pedido ([ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md)). Ele é enxuto e não inclui os itens; para detalhes, o cliente consulta o pedido pela API _(fonte: [09:43] Diego; [09:52] Larissa)_.

**2. Worker de entrega ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)).** É uma nova entry-point, no mesmo modelo do bootstrap atual da API (`src/server.ts`). O worker roda num processo próprio, com o próprio cliente de banco, e acessa o mesmo MySQL _(fonte: [09:11] Diego; [09:11] Larissa; [09:30] Bruno)_. A cada 2 segundos ele lê os eventos pendentes mais antigos, em batches pequenos, e os entrega. Assim, o polling acrescenta no máximo cerca de 2 segundos de latência, dentro da meta de 10 segundos _(fonte: [09:09] Diego; [09:10] Larissa)_. Com um único worker, a ordem de entrega é garantida por pedido. Não há ordem global entre pedidos, e os clientes não pediram essa garantia _(fonte: [09:12] Diego; [09:13] Larissa; [09:14] Marcos)_.

**3. Entrega autenticada ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)).** Cada entrega é um POST HTTPS com o corpo assinado por HMAC-SHA256. A secret é única por endpoint e pode ser rotacionada pela API. Depois de uma rotação, a secret antiga continua válida por mais 24 horas _(fonte: [09:20] Sofia; [09:21] Sofia; [09:22] Sofia)_. URLs que não são HTTPS são recusadas no cadastro _(fonte: [09:23] Sofia)_. Os headers e o formato da mensagem ficam no [FDD](FDD.md).

**4. Garantia de entrega ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).** A entrega é at-least-once: um mesmo evento pode chegar mais de uma vez. Cada evento leva um identificador único, gerado na entrada na outbox, para que o cliente descarte as duplicatas. Esse comportamento será destacado no portal de desenvolvedor _(fonte: [09:24] Diego; [09:25] Diego; [09:26] Marcos)_.

**5. Falhas, retry e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).** Uma entrega sem resposta em até 10 segundos conta como falha _(fonte: [09:42] Diego)_. Quais respostas do cliente contam como sucesso ainda está em aberto ([RFC-QA-08](#questões-em-aberto)). Depois de uma falha, o evento é reenviado com backoff exponencial, nos intervalos de 1m, 5m, 30m, 2h e 12h. A janela total é de quase 15 horas _(fonte: [09:17] Diego; [09:17] Larissa)_.

Adotamos a seguinte interpretação de "5 tentativas": um envio inicial seguido de cinco reenvios, um para cada intervalo. A confirmação está em [RFC-QA-14](#questões-em-aberto). Esgotadas as tentativas, o evento vai para uma DLQ em tabela separada, que guarda o conteúdo, o motivo da falha e o horário. Um ADMIN pode devolver o evento à outbox pelo replay manual, e o replay fica registrado para auditoria _(fonte: [09:18] Diego; [09:36] Sofia; [09:36] Larissa)_.

**6. API de configuração e consulta ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).** O cliente gerencia os próprios webhooks pela API, com usuários autenticados que representam o cliente _(fonte: [09:32] Marcos)_. A API permite:

- cadastrar, editar, remover e listar webhooks, com o filtro de status de cada um _(fonte: [09:31] Marcos; [09:33] Bruno)_;
- rotacionar a secret _(fonte: [09:21] Sofia)_;
- consultar as últimas 100 entregas de cada webhook _(fonte: [09:34] Marcos)_.

O replay da DLQ exige o papel ADMIN; as demais operações aceitam qualquer papel autenticado _(fonte: [09:36] Larissa; [09:37] Sofia)_.

O módulo segue a mesma estrutura dos módulos existentes e reaproveita o tratamento de erros, o logger, a validação de entrada e o controle de papéis que o projeto já tem. Os códigos de erro novos usam o prefixo `WEBHOOK_` _(fonte: [09:27] Bruno; [09:29] Larissa; [09:30] Larissa; `src/middlewares/auth.middleware.ts`)_. Os contratos e a matriz de erros ficam no [FDD](FDD.md).

### Fora do escopo desta proposta

- Webhooks inbound _(fonte: [09:02] Marcos)_.
- Aviso por e-mail ao cliente quando o webhook falha, adiado para a próxima fase _(fonte: [09:37] Larissa)_.
- Painel visual para o cliente, que é um projeto do time de frontend _(fonte: [09:40] Larissa)_.
- Arquivamento dos eventos entregues _(fonte: [09:08] Diego)_.

## Alternativas consideradas

As alternativas abaixo foram colocadas na mesa e descartadas durante a reunião. O ADR de cada decisão traz a análise completa.

| ID | Alternativa | Trade-off que levou ao descarte | Origem | ADR |
|---|---|---|---|---|
| **RFC-ALT-01** | Disparar o webhook de forma síncrona, dentro do service de pedidos | A chamada HTTP entraria numa transação que já é pesada, e um cliente lento travaria as mudanças de status de outros pedidos. Se o cliente estivesse fora do ar, a única saída seria desfazer a mudança de status | [09:04] Bruno; [09:06] Diego | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| **RFC-ALT-02** | Usar Redis Streams ou Redis Cluster como fila | Exigiria subir e operar infraestrutura nova, o que foi considerado overengineering para um time pequeno. A outbox no MySQL existente resolve o problema | [09:07] Larissa; [09:07] Diego | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| **RFC-ALT-03** | Usar um trigger do MySQL para acordar o worker | O MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres. Um trigger só executa SQL, então avisar o worker exigiria improvisos. O polling de 2s já atende à meta de 10s | [09:09] Bruno; [09:09] Diego | [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| **RFC-ALT-04** | Rodar o worker dentro do processo da API | Cada reinício da API derrubaria também o worker | [09:11] Diego | [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| **RFC-ALT-05** | Retry indefinido, com backoff | Um evento de cliente que sumiu ficaria pendente para sempre | [09:15] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| **RFC-ALT-06** | Teto de 3 tentativas | Três tentativas cobririam só cerca de 30 minutos. Isso não sobrevive a indisponibilidades reais, como a manutenção de duas horas que um cliente já teve | [09:16] Bruno; [09:16] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| **RFC-ALT-07** | Uma secret global da plataforma | O vazamento de uma única secret comprometeria todos os clientes | [09:21] Sofia | [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) |
| **RFC-ALT-08** | Garantia exactly-once | Exigiria coordenação entre os dois lados e seria muito mais complexa. At-least-once com identificador de evento é o padrão de mercado | [09:25] Diego | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| **RFC-ALT-09** | Montar o conteúdo do evento no momento do envio | Se o pedido mudar depois, o evento deixaria de refletir o estado do momento da mudança de status | [09:51] Bruno; [09:52] Larissa | [ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md) |
| **RFC-ALT-10** | Obter o `customer_id` a partir do JWT | O JWT atual identifica o usuário operador, e não o cliente | [09:31] Marcos; [09:32] Bruno; [09:32] Larissa | — |

## Questões em aberto

### Levantadas na reunião e não decididas ou adiadas

| ID | Questão | Origem | Encaminhamento |
|---|---|---|---|
| **RFC-QA-01** | Rate limiting de saída: o que fazer quando um cliente tem dezenas de pedidos mudando de status no mesmo minuto? | [09:38] Diego; [09:39] Diego | "Observar e decidir depois" _(fonte: [09:39] Larissa)_ |
| **RFC-QA-02** | O `customer_id` vai no corpo da requisição ou no path? | [09:32] Larissa | A reunião não escolheu |
| **RFC-QA-03** | Como escalar para mais de um worker sem perder a ordem por pedido: particionar por pedido ou usar lock pessimista? | [09:13] Bruno; [09:13] Diego | Adiado e registrado como limitação conhecida _(fonte: [09:13] Larissa)_ |
| **RFC-QA-04** | Endurecer as permissões do CRUD de configuração, que hoje aceita qualquer papel autenticado | [09:37] Sofia | "Mais pra frente" |
| **RFC-QA-05** | Tamanho do batch de leitura do worker. A reunião só diz "batch pequeno" | [09:08] Diego | A definir no FDD |
| **RFC-QA-06** | Avisar o cliente, por exemplo por e-mail, quando o webhook dele falhar várias vezes seguidas | [09:37] Marcos; [09:37] Larissa | Adiado para a próxima fase, depois de medir o impacto |
| **RFC-QA-07** | Arquivamento dos eventos entregues, "depois de 30 dias ou assim" | [09:08] Diego | Fora do escopo desta feature |

### Lacunas identificadas na análise da reunião

Estes pontos não foram discutidos na reunião, mas a implementação precisa deles. Eles serão levados à sessão de revisão do design _(fonte: [09:50] Larissa)_. Os pontos de segurança serão levados também à revisão da Sofia _(fonte: [09:46] Sofia)_.

| ID | Questão | Base |
|---|---|---|
| **RFC-QA-08** | Quais respostas do cliente contam como sucesso? Só 2xx? Um 4xx também entra em retry? Só o timeout de 10s foi definido como falha | [09:42] Diego |
| **RFC-QA-09** | Como a secret é armazenada: em texto puro ou criptografada? | [09:21] Bruno; [09:46] Sofia |
| **RFC-QA-10** | Durante as 24h de convivência após a rotação, as entregas são assinadas com a secret nova ou com as duas? | [09:21] Sofia |
| **RFC-QA-11** | A assinatura cobre só o corpo, e o timestamp de envio vai num header à parte. Isso enfraquece a detecção de replay que o timestamp deveria permitir | [09:22] Sofia; [09:44] Diego |
| **RFC-QA-12** | Um evento entregue a vários endpoints do mesmo cliente usa o mesmo identificador em todos eles ou um por endpoint? | [09:25] Diego; [09:44] Sofia |
| **RFC-QA-13** | A criação do pedido, que grava o status inicial fora do fluxo de mudança de status, também deve gerar evento? A reunião só tratou de mudança de status | [09:40] Bruno; `src/modules/orders/order.service.ts` |
| **RFC-QA-14** | Confirmar a interpretação de "5 tentativas" como um envio inicial mais cinco reenvios. A reunião fala em 5 tentativas, mas lista 5 intervalos | [09:17] Diego; [09:17] Larissa |

## Impacto e riscos

### Impacto no sistema existente

- **Transação de mudança de status.** A transação ganha uma escrita a mais e passa a falhar se o evento não puder ser gravado. Esse comportamento é intencional _(fonte: [09:40] Bruno; `src/modules/orders/order.service.ts`)_.
- **Operação.** Surge um segundo processo para implantar e monitorar, com a própria conexão ao banco _(fonte: [09:11] Diego; [09:30] Bruno)_.
- **Banco de dados.** Entram novas tabelas para a configuração dos webhooks, a outbox, a DLQ e o histórico de entregas. O banco também passa a receber a consulta periódica do worker _(fonte: [09:08] Diego; [09:18] Diego; [09:21] Bruno; [09:34] Marcos)_.
- **Clientes.** Os clientes precisam validar a assinatura e deduplicar eventos _(fonte: [09:20] Sofia; [09:25] Sofia)_.

### Riscos

| ID | Risco | Origem | Mitigação |
|---|---|---|---|
| **RFC-RISK-01** | Atrasar a entrega e perder a Atlas para um concorrente. A reunião cita "fim do trimestre" e depois "fim de novembro" como prazo | [09:00] Marcos; [09:45] Marcos | Estimativa de três sprints, com a revisão de segurança incluída. Marcos confirma o prazo com os clientes _(fonte: [09:47] Larissa; [09:47] Marcos)_ |
| **RFC-RISK-02** | Um cliente processar o mesmo evento duas vezes por não deduplicar | [09:25] Sofia | Identificador único por evento e destaque no portal de desenvolvedor _(fonte: [09:25] Diego; [09:26] Marcos)_ |
| **RFC-RISK-03** | Vazamento de secret. Já houve um cliente que vazou a secret no próprio log. Do lado da plataforma, a configuração atual do logger não mascara campos chamados `secret` | [09:22] Diego; `src/shared/logger/index.ts` | Secret por endpoint, rotação com 24h de convivência e revisão de segurança antes do deploy _(fonte: [09:21] Sofia; [09:46] Sofia)_. Mascarar a secret nos logs fica para o FDD |
| **RFC-RISK-04** | O único worker virar gargalo de vazão ou ponto único de falha da entrega | [09:12] Diego | Limitação aceita. O caminho de escala fica em [RFC-QA-03](#questões-em-aberto) |
| **RFC-RISK-05** | Um endpoint do cliente falhar de vez sem que ninguém perceba por até cerca de 15 horas, até o evento cair na DLQ | [09:17] Diego; [09:37] Larissa | DLQ com replay manual e histórico de entregas consultável pelo cliente _(fonte: [09:18] Diego; [09:34] Marcos)_. O aviso proativo fica em [RFC-QA-06](#questões-em-aberto) |
| **RFC-RISK-06** | Rajadas de entregas para o mesmo cliente | [09:38] Diego | Observar em produção ([RFC-QA-01](#questões-em-aberto)) |

## Decisões relacionadas

| ADR | Decisão |
|---|---|
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação da mudança de status |
| [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) | Worker em processo separado, com polling de 2 segundos |
| [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial limitado e DLQ em tabela separada |
| [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com 24h de convivência |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once, com deduplicação pelo cliente via `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do projeto no módulo de webhooks |
| [ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md) | Payload renderizado como snapshot na inserção na outbox |
