### PRD: OMS (Order Management System) Webhooks de Notificação de Pedidos

Versão: 1.0
Data: 16-12-2026
Responsável: Marcos (Product Manager) _(fonte: [09:00] Marcos)_

Documentos relacionados: [RFC](RFC.md) (proposta técnica) · [FDD](FDD.md) (como construir) · [ADRs](adrs/README.md) (decisões) · [Tracker](TRACKER.md) (origem de cada item)

**Convenções deste documento**

- Cada item traz a origem: `[hh:mm] Nome` para a [transcrição da reunião](../TRANSCRICAO.md) e caminho de arquivo para o código.
- Este documento fica no nível de produto. Contratos, payloads e erros técnicos estão no [FDD](FDD.md), e as justificativas de arquitetura estão nos [ADRs](adrs/README.md).

---

### Resumo e contexto

O OMS passa a notificar os clientes B2B por webhook sempre que o status de um pedido deles mudar. Hoje esses clientes descobrem as mudanças fazendo polling na API de pedidos _(fonte: [09:00] Marcos)_.

A feature entra no sistema existente, sem infraestrutura nova. Ela inclui:

- a entrega confiável e assinada da notificação ao endpoint de cada cliente;
- uma API para o cliente configurar os próprios webhooks e consultar o histórico de entregas;
- um mecanismo para reprocessar notificações que falharam de vez.

A entrega foi estimada em três sprints, incluindo a revisão de segurança _(fonte: [09:47] Larissa)_.

---

### Problema e motivação

**Problemas priorizados**

| ID | Problema | Impacto | Prioridade | Origem |
|---|---|---|---|---|
| PRD-PROB-01 | Os clientes B2B não são avisados quando o status de um pedido muda e precisam consultar a API de pedidos de tempos em tempos | A integração fica "lenta e cara" para eles | Alta | [09:00] Marcos |
| PRD-PROB-02 | Risco de perder cliente: a Atlas Comercial pode migrar para um concorrente se a solução não sair no prazo. O prazo foi citado como "fim do trimestre" e, depois, como "fim de novembro" | Perda de receita e de um cliente B2B | Alta | [09:00] Marcos; [09:45] Marcos |
| PRD-PROB-03 | Quando o cliente fica fora do ar, ele perde informação de forma silenciosa. Já houve cliente com duas horas de indisponibilidade por manutenção planejada | Pedidos desatualizados do lado do cliente | Média | [09:16] Diego |

**Por que agora**

Os três clientes fizeram um pedido formal na semana anterior à reunião, e um deles condicionou a permanência à entrega _(fonte: [09:00] Marcos)_. Marcos vai confirmar o prazo de três sprints com os clientes _(fonte: [09:47] Marcos; [09:49] Marcos)_.

---

### Público-alvo e cenários de uso

**Público-alvo**

- Clientes B2B que pediram a feature: Atlas Comercial, MaxDistribuição e Nova Cargo _(fonte: [09:00] Marcos)_.
- Usuários da plataforma que representam o cliente e acessam a API com JWT do OMS _(fonte: [09:32] Marcos)_.
- Administradores da plataforma (papel ADMIN), que reprocessam notificações que falharam _(fonte: [09:36] Sofia)_.

**Cenários de uso chave**

- O cliente cadastra uma URL HTTPS e escolhe receber só os status que lhe interessam, por exemplo "só quando vira SHIPPED e DELIVERED" _(fonte: [09:33] Marcos)_.
- Um pedido muda de status, e o cliente recebe a notificação em menos de 10 segundos, sem precisar consultar a API _(fonte: [09:02] Marcos)_.
- O cliente verifica que a notificação veio do OMS e não foi adulterada _(fonte: [09:19] Sofia)_.
- O cliente recebe a mesma notificação duas vezes e descarta a duplicata pelo identificador do evento _(fonte: [09:24] Diego; [09:25] Diego)_.
- A secret de um cliente vaza num log. Ele pede uma nova e tem 24 horas para migrar os sistemas _(fonte: [09:21] Sofia; [09:22] Diego)_.
- O cliente investiga uma falha consultando o histórico das últimas entregas, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta _(fonte: [09:34] Marcos)_.
- Um cliente fica fora do ar por mais tempo do que a janela de reenvio. Um ADMIN reprocessa as notificações que falharam depois que o cliente volta _(fonte: [09:17] Marcos; [09:18] Diego)_.

**Onde essa feature será implantada**

- Sistema existente: a API REST do OMS (Node.js, Express, Prisma e MySQL), mais um processo worker novo, que usa o mesmo banco e o mesmo código _(fonte: [09:11] Diego; [09:11] Larissa; `package.json`; `prisma/schema.prisma`)_.

---

### Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem da meta |
|---|---|---|---|---|
| PRD-OBJ-01 | Notificar o cliente "em tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | Menos de 10 segundos | [09:02] Marcos: "qualquer coisa abaixo de 10 segundos já é tempo real" |
| PRD-OBJ-02 | Nunca deixar uma mudança de status sem notificação | Percentual de mudanças de status, para status assinados, que geram evento de notificação | 100% | [09:40] Bruno: "Não pode ter caso de status mudar e evento não sair" |
| PRD-OBJ-03 | Sobreviver a indisponibilidades reais do cliente | Janela de reenvio automático antes de a notificação ser considerada falha definitiva | Cerca de 15 horas (14h36m) | [09:17] Diego; [09:17] Marcos |
| PRD-OBJ-04 | Atender os clientes que pediram a feature | Clientes solicitantes que conseguem receber notificações | 3 de 3 (Atlas Comercial, MaxDistribuição e Nova Cargo) | [09:00] Marcos |
| PRD-OBJ-05 | Entregar dentro do prazo combinado | Sprints até o deploy, com a revisão de segurança incluída | 3 sprints | [09:46] Larissa; [09:47] Larissa |

---

### Escopo

**Incluso**

- Notificação de mudança de status de pedido, com filtro por status escolhido pelo cliente _(fonte: [09:33] Marcos)_.
- Cadastro, edição, remoção e listagem de webhooks pela API _(fonte: [09:31] Marcos; [09:33] Bruno)_.
- Assinatura das notificações com secret por endpoint e rotação da secret _(fonte: [09:22] Sofia)_.
- Reenvio automático em caso de falha e guarda das falhas definitivas para reprocessamento manual por ADMIN _(fonte: [09:17] Larissa; [09:18] Diego)_.
- Histórico das entregas por webhook _(fonte: [09:34] Marcos)_.
- Documentação da integração e da garantia de entrega no portal de desenvolvedor _(fonte: [09:26] Marcos; [09:40] Marcos)_.

**Fora de escopo**

| ID | Item | Tipo | Origem |
|---|---|---|---|
| PRD-OOS-01 | Webhooks recebidos pelo OMS (inbound). Os clientes só querem receber | Fora de escopo | [09:02] Marcos |
| PRD-OOS-02 | Aviso por e-mail ao cliente quando o webhook falha várias vezes seguidas | Adiado para a próxima fase | [09:37] Larissa; [09:38] Marcos |
| PRD-OOS-03 | Painel visual para o cliente ver os webhooks | Projeto separado do time de frontend | [09:40] Larissa |
| PRD-OOS-04 | Limite de envio por cliente (rate limiting) | Observar e decidir depois | [09:39] Diego; [09:39] Larissa |
| PRD-OOS-05 | Garantia de entrega exatamente uma vez (exactly-once) | Descartado | [09:25] Diego |
| PRD-OOS-06 | Garantia de ordem global de eventos entre pedidos | Descartado; os clientes não pediram | [09:13] Larissa; [09:14] Marcos |
| PRD-OOS-07 | Itens do pedido na notificação. O cliente consulta o pedido pela API se precisar | Descartado | [09:43] Diego |
| PRD-OOS-08 | Arquivamento de notificações antigas | Fora desta feature | [09:08] Diego |
| PRD-OOS-09 | Notificação na criação do pedido. A reunião tratou só de mudança de status ([RFC-QA-13](RFC.md#questões-em-aberto)) | Não discutido | [09:40] Bruno |

---

### Requisitos funcionais

#### PRD-FR-01 Notificar mudança de status do pedido
Quando um pedido muda de status, o OMS envia uma notificação para cada webhook ativo do cliente que assina o novo status.

**Fluxo principal**
- Um usuário muda o status de um pedido pela API, como já acontece hoje.
- O OMS registra a notificação junto com a mudança de status: as duas são confirmadas juntas ou não acontecem _(fonte: [09:40] Bruno)_.
- O OMS envia a notificação ao endpoint do cliente em menos de 10 segundos _(fonte: [09:02] Marcos; [09:09] Diego)_.
- O cliente responde confirmando o recebimento.

**Fluxos alternativos e exceções**
- Se nenhum webhook do cliente assina o novo status, nenhuma notificação é criada _(fonte: [09:34] Bruno)_.
- Se a notificação não puder ser registrada, a mudança de status também não acontece _(fonte: [09:40] Bruno)_.
- Os eventos de um mesmo pedido são processados na ordem em que aconteceram. Não há ordem garantida entre pedidos diferentes _(fonte: [09:12] Diego; [09:13] Larissa)_.

**Erros previstos**
- Falha ao registrar a notificação: a mudança de status é recusada com erro interno e o pedido continua no status anterior.

**Prioridade:** alta

---

#### PRD-FR-02 Cadastrar webhook
O cliente cadastra uma URL para receber notificações e escolhe os status de interesse. O OMS gera a secret e a devolve no cadastro.

**Fluxo principal**
- O usuário autenticado informa o cliente, a URL e a lista de status _(fonte: [09:31] Marcos; [09:32] Larissa)_.
- O OMS valida os dados, gera uma secret exclusiva para esse endpoint e devolve o cadastro com a secret _(fonte: [09:21] Sofia; [09:31] Marcos)_.

**Fluxos alternativos e exceções**
- Um mesmo cliente pode ter vários webhooks, e cada notificação identifica de qual cadastro ela veio _(fonte: [09:44] Sofia)_.
- O cliente é indicado na requisição e não vem do token, porque o token identifica o usuário operador _(fonte: [09:32] Bruno; [09:32] Larissa)_. Se ele vai no corpo ou no caminho da requisição ainda está em aberto ([RFC-QA-02](RFC.md#questões-em-aberto)).

**Erros previstos**
- URL que não é HTTPS: recusada com erro de validação _(fonte: [09:23] Sofia)_.
- Status desconhecido ou lista vazia: recusado com erro de validação.
- Cliente inexistente: recusado.
- Usuário não autenticado: recusado.

**Prioridade:** alta

---

#### PRD-FR-03 Listar webhooks de um cliente
O usuário consulta os webhooks cadastrados de um cliente.

**Fluxo principal**
- O usuário autenticado informa o cliente _(fonte: [09:33] Bruno)_.
- O OMS devolve a lista paginada de webhooks, com URL, status assinados e estado (ativo ou inativo), sem a secret _(fonte: [09:21] Bruno)_.

**Fluxos alternativos e exceções**
- Cliente sem webhooks: lista vazia.

**Erros previstos**
- Cliente não informado: erro de validação.
- Usuário não autenticado: recusado.

**Prioridade:** média

---

#### PRD-FR-04 Editar webhook
O usuário altera a URL, os status assinados ou o estado ativo de um webhook.

**Fluxo principal**
- O usuário autenticado envia os campos a alterar _(fonte: [09:33] Bruno)_.
- O OMS valida e salva. As próximas mudanças de status já usam a nova configuração.

**Fluxos alternativos e exceções**
- Desativar um webhook interrompe o envio de novas notificações para ele, sem apagar o cadastro _(fonte: [09:21] Bruno)_.

**Erros previstos**
- URL que não é HTTPS: erro de validação _(fonte: [09:23] Sofia)_.
- Webhook inexistente: não encontrado.

**Prioridade:** média

---

#### PRD-FR-05 Remover webhook
O usuário remove um webhook que não quer mais usar.

**Fluxo principal**
- O usuário autenticado pede a remoção _(fonte: [09:33] Bruno)_.
- O OMS remove o cadastro, e o endpoint deixa de receber notificações.

**Fluxos alternativos e exceções**
- Notificações pendentes do webhook removido não são enviadas (hipótese do [FDD](FDD.md), FDD-HIP-11).

**Erros previstos**
- Webhook inexistente: não encontrado.

**Prioridade:** média

---

#### PRD-FR-06 Assinar notificações e rotacionar a secret
Toda notificação é assinada com a secret do endpoint, e o cliente pode pedir uma secret nova a qualquer momento.

**Fluxo principal**
- O OMS assina cada notificação com HMAC-SHA256 sobre o conteúdo enviado _(fonte: [09:20] Sofia; [09:22] Sofia)_.
- O cliente confere a assinatura com a secret dele _(fonte: [09:20] Sofia)_.
- Para rotacionar, o cliente pede uma secret nova pela API e passa a usá-la _(fonte: [09:21] Sofia)_.

**Fluxos alternativos e exceções**
- Depois de uma rotação, a secret antiga continua válida por 24 horas, para o cliente migrar os sistemas. Depois disso, deixa de valer _(fonte: [09:21] Sofia)_.

**Erros previstos**
- Rotação pedida para um webhook inexistente: não encontrado.

**Prioridade:** alta

---

#### PRD-FR-07 Identificar cada evento para deduplicação
Cada notificação leva um identificador único do evento, que se repete em todos os reenvios, e o identificador do webhook de origem.

**Fluxo principal**
- O OMS gera o identificador quando registra o evento _(fonte: [09:25] Diego)_.
- O identificador vai em todas as tentativas de entrega, junto com o identificador do webhook _(fonte: [09:25] Diego; [09:44] Sofia)_.
- O cliente descarta notificações com um identificador que já processou _(fonte: [09:25] Diego)_.

**Fluxos alternativos e exceções**
- A entrega é "pelo menos uma vez", então o cliente pode receber o mesmo evento mais de uma vez. Isso será destacado no portal de desenvolvedor _(fonte: [09:24] Diego; [09:26] Marcos)_.

**Erros previstos**
- Não se aplica do lado do OMS. A deduplicação é responsabilidade do cliente _(fonte: [09:25] Sofia)_.

**Prioridade:** alta

---

#### PRD-FR-08 Reenviar automaticamente em caso de falha
Se o cliente não confirmar o recebimento, o OMS tenta de novo em intervalos crescentes.

**Fluxo principal**
- Uma entrega sem resposta em 10 segundos é tratada como falha _(fonte: [09:42] Diego)_.
- O OMS reenvia depois de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas _(fonte: [09:17] Diego; [09:17] Larissa)_.
- Se o cliente confirmar numa dessas tentativas, a notificação é considerada entregue.

**Fluxos alternativos e exceções**
- Esgotados os reenvios, a notificação vai para a lista de falhas definitivas (PRD-FR-09) _(fonte: [09:15] Diego)_.
- Quais respostas do cliente contam como sucesso ainda está em aberto ([RFC-QA-08](RFC.md#questões-em-aberto)). Também está em aberto se "5 tentativas" significa um envio inicial e cinco reenvios ([RFC-QA-14](RFC.md#questões-em-aberto)).

**Erros previstos**
- O cliente não responde, responde com erro ou está inacessível: um novo reenvio é agendado.
- Notificação maior que 64KB: não é enviada e vai direto para as falhas definitivas _(fonte: [09:23] Sofia; [09:24] Larissa)_.

**Prioridade:** alta

---

#### PRD-FR-09 Guardar falhas definitivas e reprocessar por ADMIN
As notificações que esgotaram os reenvios ficam guardadas para investigação e podem ser reenviadas manualmente por um administrador.

**Fluxo principal**
- O OMS guarda a notificação que falhou, com o conteúdo, o motivo da falha e o horário _(fonte: [09:18] Diego)_.
- Um ADMIN pede o reprocessamento daquela notificação _(fonte: [09:18] Diego; [09:35] Diego)_.
- A notificação volta para a fila de entrega, e o OMS registra quem pediu o reprocessamento _(fonte: [09:36] Sofia)_.

**Fluxos alternativos e exceções**
- A notificação reprocessada mantém o mesmo identificador de evento, então o cliente pode deduplicá-la (hipótese do [FDD](FDD.md), FDD-HIP-09).

**Erros previstos**
- Usuário sem papel ADMIN: acesso negado _(fonte: [09:36] Sofia; [09:36] Larissa)_.
- Notificação inexistente ou já reprocessada: recusado.

**Prioridade:** alta

---

#### PRD-FR-10 Consultar o histórico de entregas
O cliente consulta as últimas entregas de um webhook para acompanhar e investigar problemas.

**Fluxo principal**
- O usuário autenticado pede o histórico de um webhook _(fonte: [09:34] Marcos)_.
- O OMS devolve as últimas 100 entregas, com sucesso ou falha, conteúdo enviado, resposta recebida e tempo de resposta _(fonte: [09:34] Marcos)_.

**Fluxos alternativos e exceções**
- Webhook sem entregas: lista vazia.

**Erros previstos**
- Webhook inexistente: não encontrado.

**Prioridade:** média

---

#### PRD-FR-11 Enviar notificação enxuta com o retrato do pedido
A notificação traz os dados essenciais do pedido no momento da mudança de status, sem os itens.

**Fluxo principal**
- A notificação informa o tipo do evento, o horário, o pedido (identificador e número), o status anterior, o novo status, o cliente e os valores básicos, como o total _(fonte: [09:43] Diego)_.
- O conteúdo é montado no momento da mudança e não muda depois, nem nos reenvios _(fonte: [09:52] Larissa; [09:52] Diego; [09:52] Bruno)_.

**Fluxos alternativos e exceções**
- Para ver os itens e outros detalhes, o cliente consulta o pedido pela API _(fonte: [09:43] Diego)_.

**Erros previstos**
- Conteúdo acima do limite de 64KB: a notificação não é enviada (PRD-FR-08) _(fonte: [09:24] Larissa)_.

**Prioridade:** alta

---

### Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
|---|---|---|---|
| PRD-NFR-01 | Performance | Primeira tentativa de entrega em menos de 10s após a mudança de status. O mecanismo de leitura acrescenta no máximo cerca de 2s | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| PRD-NFR-02 | Performance | Uma notificação não pode deixar a mudança de status mais lenta para outros pedidos: um cliente lento não pode travar a operação | [09:04] Bruno |
| PRD-NFR-03 | Performance | Tempo máximo de espera pela resposta do cliente de 10s por tentativa | [09:42] Diego |
| PRD-NFR-04 | Disponibilidade | As entregas continuam mesmo quando a API reinicia, porque o envio roda num processo separado. A reunião não definiu meta numérica de disponibilidade | [09:11] Diego |
| PRD-NFR-05 | Segurança | Notificações assinadas com HMAC-SHA256, secret exclusiva por endpoint e rotação com 24h de convivência | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| PRD-NFR-06 | Segurança | Só URLs HTTPS | [09:23] Sofia |
| PRD-NFR-07 | Segurança | Cadastro e consulta liberados para qualquer usuário autenticado. Reprocessamento só para ADMIN | [09:36] Larissa; [09:37] Sofia |
| PRD-NFR-08 | Segurança | Revisão de segurança de pelo menos 2 dias úteis antes do deploy, com foco em HMAC e geração de secret | [09:46] Sofia |
| PRD-NFR-09 | Observabilidade | Logs estruturados no logger já usado pelo projeto, sem ferramenta nova | [09:29] Bruno; `src/shared/logger/index.ts` |
| PRD-NFR-10 | Confiabilidade | O registro da notificação e a mudança de status são atômicos | [09:40] Bruno; [09:41] Diego |
| PRD-NFR-11 | Confiabilidade | Garantia de entrega pelo menos uma vez, com identificador para deduplicação | [09:24] Diego; [09:26] Larissa |
| PRD-NFR-12 | Confiabilidade | Limite de 64KB por notificação. Acima disso a entrega falha; o conteúdo não é truncado | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-NFR-13 | Compatibilidade | Nenhuma mudança nos contratos atuais da API de pedidos. Novas rotas seguem o padrão REST JSON versionado em `/api/v1` | [09:29] Bruno; `src/app.ts` |
| PRD-NFR-14 | Compliance | Todo reprocessamento registra quem o executou, para auditoria | [09:36] Sofia |

**Acessibilidade no frontend consumidor:** não se aplica. A feature não tem interface; o painel visual está fora de escopo (PRD-OOS-03) _(fonte: [09:40] Larissa)_.

---

### Arquitetura e abordagem

**Abordagem**

A feature entra no monólito existente. A comunicação com o cliente é assíncrona: a mudança de status só registra a notificação, e um processo separado faz a entrega, sem fila ou mensageria externa _(fonte: [09:06] Diego; [09:07] Diego)_. Os detalhes estão no [RFC](RFC.md) e no [FDD](FDD.md).

**Componentes**

- API do OMS: registra a notificação junto com a mudança de status e expõe a API de configuração e consulta _(fonte: [09:40] Bruno)_.
- Banco MySQL existente: guarda as notificações pendentes, as configurações, o histórico de entregas e as falhas definitivas _(fonte: [09:07] Diego; `prisma/schema.prisma`)_.
- Worker de entrega: processo separado que envia as notificações e cuida dos reenvios _(fonte: [09:11] Diego)_.

**Integrações**

- Endpoints HTTPS dos clientes, que recebem as notificações _(fonte: [09:23] Sofia)_.
- O fluxo de mudança de status de pedidos existente _(fonte: [09:40] Bruno; `src/modules/orders/order.service.ts`)_.
- A autenticação e os papéis de usuário existentes _(fonte: [09:36] Larissa; `src/middlewares/auth.middleware.ts`)_.

---

### Decisões e trade-offs

Resumo das decisões. A análise completa está em cada ADR.

#### PRD-DEC-01 Decisão: registrar a notificação no próprio banco, junto com a mudança de status ([ADR-001](adrs/ADR-001-outbox-no-mysql.md))
- **Justificativa:** garante que toda mudança de status gera notificação, sem subir infraestrutura nova _(fonte: [09:06] Diego; [09:07] Diego)_.
- **Trade-off:** o banco passa a guardar e servir as notificações pendentes.

#### PRD-DEC-02 Decisão: entregar por um processo separado que verifica pendências a cada 2 segundos ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md))
- **Justificativa:** um reinício da API não interrompe as entregas, e 2s cabem na meta de 10s _(fonte: [09:09] Diego; [09:11] Diego)_.
- **Trade-off:** até cerca de 2s de atraso e um processo a mais para operar. A ordem só é garantida por pedido _(fonte: [09:10] Larissa; [09:13] Larissa)_.

#### PRD-DEC-03 Decisão: reenvios limitados com intervalos crescentes e guarda das falhas definitivas ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md))
- **Justificativa:** cobre indisponibilidades reais do cliente sem deixar notificações pendentes para sempre _(fonte: [09:15] Diego; [09:16] Diego)_.
- **Trade-off:** depois de cerca de 15h, a entrega depende de ação manual de um ADMIN _(fonte: [09:17] Marcos; [09:18] Diego)_.

#### PRD-DEC-04 Decisão: assinatura HMAC-SHA256 com secret por endpoint ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md))
- **Justificativa:** é o padrão de mercado, e o vazamento de uma secret afeta só um endpoint _(fonte: [09:20] Sofia; [09:21] Sofia)_.
- **Trade-off:** o cliente precisa validar a assinatura e gerenciar a rotação.

#### PRD-DEC-05 Decisão: garantia de entrega pelo menos uma vez ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md))
- **Justificativa:** é o padrão adotado por Stripe e GitHub; garantir entrega exatamente uma vez exigiria coordenação dos dois lados _(fonte: [09:25] Diego)_.
- **Trade-off:** o cliente precisa deduplicar as notificações _(fonte: [09:25] Sofia)_.

#### PRD-DEC-06 Decisão: reaproveitar os padrões existentes do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md))
- **Justificativa:** consistência com o resto do sistema e menos código novo _(fonte: [09:30] Larissa)_.
- **Trade-off:** a feature herda as limitações dos padrões atuais.

#### PRD-DEC-07 Decisão: o conteúdo da notificação é um retrato do pedido no momento da mudança ([ADR-007](adrs/ADR-007-payload-como-snapshot-na-insercao.md))
- **Justificativa:** a notificação reflete o estado de quando o status mudou, mesmo que o pedido mude depois _(fonte: [09:52] Larissa)_.
- **Trade-off:** cada notificação guarda uma cópia dos dados do pedido.

---

### Dependências

#### Organizacional: PRD-DEP-01 Revisão de segurança
Sofia (Segurança) precisa revisar o código de HMAC e de geração de secret, com pelo menos dois dias úteis reservados antes do deploy _(fonte: [09:46] Sofia; [09:49] Sofia)_.

#### Organizacional: PRD-DEP-02 Documentação no portal de desenvolvedor
Marcos (Produto) documenta no portal como integrar via API e destaca a garantia "pelo menos uma vez" e a necessidade de deduplicar _(fonte: [09:26] Marcos; [09:40] Marcos)_.

#### Organizacional: PRD-DEP-03 Confirmação de prazo com os clientes
Marcos confirma com os clientes o prazo de três sprints e os atualiza sobre a solução _(fonte: [09:47] Marcos; [09:49] Marcos)_.

#### Técnica: PRD-DEP-04 Sessão de revisão do design
Larissa revisa o documento de design com Bruno e Diego antes do início da implementação. Nessa sessão devem ser resolvidas as questões em aberto do [RFC](RFC.md#questões-em-aberto) que afetam os contratos _(fonte: [09:50] Larissa)_.

#### Externa: PRD-DEP-05 Preparação dos clientes
Cada cliente precisa expor um endpoint HTTPS, validar a assinatura HMAC e deduplicar pelo identificador do evento _(fonte: [09:20] Sofia; [09:23] Sofia; [09:25] Diego)_.

---

### Riscos e mitigação

A probabilidade de cada risco é avaliação desta análise, baseada nos fatos citados. A reunião não quantificou os riscos.

#### PRD-RISK-01 Atraso na entrega e perda da Atlas Comercial para um concorrente
- **Probabilidade:** média
- **Impacto:** perda de um cliente B2B. O prazo do cliente foi citado de duas formas ("fim do trimestre" e "fim de novembro") _(fonte: [09:00] Marcos; [09:45] Marcos)_.
- **Mitigação:**
  - Escopo enxuto, com e-mail, painel e rate limiting fora desta fase _(fonte: [09:48] Larissa)_.
  - Estimativa de três sprints com a revisão de segurança já incluída _(fonte: [09:47] Larissa)_.
  - Confirmação do prazo com os clientes _(fonte: [09:47] Marcos)_.
- **Plano de contingência:** Marcos renegocia o prazo com a Atlas a partir do andamento das sprints.

#### PRD-RISK-02 Cliente processar a mesma notificação duas vezes
- **Probabilidade:** média
- **Impacto:** ações duplicadas no sistema do cliente, como atualizar o mesmo pedido duas vezes _(fonte: [09:25] Sofia)_.
- **Mitigação:**
  - Identificador único por evento em todas as tentativas _(fonte: [09:25] Diego)_.
  - Destaque da garantia "pelo menos uma vez" no portal de desenvolvedor _(fonte: [09:26] Marcos)_.
- **Plano de contingência:** orientar o cliente afetado a deduplicar pelo identificador e usar o histórico de entregas para reconciliar.

#### PRD-RISK-03 Vazamento da secret de um cliente
- **Probabilidade:** média
- **Impacto:** terceiros podem forjar notificações para aquele endpoint. Um cliente já vazou a secret no próprio log _(fonte: [09:22] Diego)_.
- **Mitigação:**
  - Secret exclusiva por endpoint, que limita o alcance do vazamento _(fonte: [09:21] Sofia)_.
  - Rotação pela API com 24h de convivência _(fonte: [09:21] Sofia)_.
  - Revisão de segurança antes do deploy _(fonte: [09:46] Sofia)_.
- **Plano de contingência:** rotação imediata da secret pelo cliente.

#### PRD-RISK-04 Cliente fora do ar por muito tempo sem perceber
- **Probabilidade:** baixa
- **Impacto:** depois de cerca de 15 horas de falhas, as notificações param de ser reenviadas automaticamente, e o aviso por e-mail foi adiado _(fonte: [09:17] Diego; [09:37] Larissa)_.
- **Mitigação:**
  - Histórico de entregas consultável pelo cliente _(fonte: [09:34] Marcos)_.
  - Falhas definitivas guardadas para reprocessamento _(fonte: [09:18] Diego)_.
- **Plano de contingência:** um ADMIN reprocessa as falhas definitivas depois que o cliente volta.

#### PRD-RISK-05 Excesso de notificações para um mesmo cliente
- **Probabilidade:** baixa
- **Impacto:** um cliente com muitos pedidos mudando de status ao mesmo tempo recebe uma rajada de chamadas, como 50 em um minuto _(fonte: [09:38] Diego)_.
- **Mitigação:**
  - Observar o volume por cliente em produção _(fonte: [09:39] Larissa)_.
- **Plano de contingência:** decidir e implementar o rate limiting ([RFC-QA-01](RFC.md#questões-em-aberto)) _(fonte: [09:39] Diego)_.

---

### Critérios de aceitação
Checklist objetivo que define se a feature está pronta. Os critérios técnicos detalhados estão na seção 9 do [FDD](FDD.md).

| ID | Critério | Origem |
|---|---|---|
| PRD-CA-01 | Toda mudança de status para um status assinado gera uma notificação, e a primeira tentativa de entrega acontece em menos de 10 segundos | [09:02] Marcos; [09:40] Bruno |
| PRD-CA-02 | Se a notificação não puder ser registrada, a mudança de status não acontece | [09:40] Bruno |
| PRD-CA-03 | Um webhook só recebe notificações dos status que escolheu | [09:33] Marcos |
| PRD-CA-04 | O cadastro com URL que não é HTTPS é recusado | [09:23] Sofia |
| PRD-CA-05 | A secret só é exibida no cadastro e na rotação, e a secret antiga continua válida por exatamente 24 horas após a rotação | [09:21] Sofia; [09:31] Marcos |
| PRD-CA-06 | Toda notificação traz uma assinatura HMAC-SHA256 que o cliente consegue validar com a secret do endpoint | [09:22] Sofia |
| PRD-CA-07 | Todas as tentativas de uma notificação levam o mesmo identificador de evento | [09:25] Diego |
| PRD-CA-08 | Com o cliente fora do ar, os reenvios seguem os intervalos de 1m, 5m, 30m, 2h e 12h, e depois a notificação fica guardada como falha definitiva | [09:17] Diego; [09:18] Diego |
| PRD-CA-09 | Só um ADMIN consegue reprocessar uma falha definitiva, e o reprocessamento fica registrado com o autor | [09:36] Sofia |
| PRD-CA-10 | O histórico mostra as últimas 100 entregas de um webhook, com sucesso ou falha, conteúdo, resposta e tempo de resposta | [09:34] Marcos |
| PRD-CA-11 | A revisão de segurança foi concluída antes do deploy | [09:46] Sofia |
| PRD-CA-12 | A integração e a garantia "pelo menos uma vez" estão documentadas no portal de desenvolvedor | [09:26] Marcos; [09:40] Marcos |

---

### Estratégia de testes e validação

**Tipos de teste obrigatórios**

- PRD-TST-01: Testes automatizados de integração da API (cadastro, listagem, edição, remoção, rotação, histórico e reprocessamento), no mesmo formato dos testes existentes de pedidos _(fonte: `tests/orders.test.ts`; `tests/helpers/factories.ts`)_.
- PRD-TST-02: Testes de integração da mudança de status, verificando o registro da notificação e o comportamento em caso de falha _(fonte: [09:40] Bruno; [09:46] Larissa)_.
- PRD-TST-03: Testes ponta a ponta do fluxo de entrega, incluindo assinatura, reenvios e falha definitiva _(fonte: [09:46] Larissa)_.
- PRD-TST-04: Testes de permissão: reprocessamento negado para quem não é ADMIN _(fonte: [09:36] Sofia)_.
- PRD-TST-05: Revisão de segurança do código de HMAC e de geração de secret _(fonte: [09:46] Sofia)_.
- PRD-TST-06: Regressão: todos os testes existentes continuam passando _(fonte: `tests/orders.test.ts`)_.

Teste de carga não foi discutido. O volume real será observado em produção antes de decidir sobre o rate limiting ([RFC-QA-01](RFC.md#questões-em-aberto)) _(fonte: [09:39] Larissa)_.

**Estratégia de validação**

- O design passa pela revisão com Bruno e Diego antes de codar _(fonte: [09:50] Larissa)_.
- Os testes automatizados rodam no padrão do projeto, com Vitest e Supertest sobre o MySQL (`package.json`).
- A revisão de segurança da Sofia acontece no fim da terceira sprint, antes do deploy _(fonte: [09:47] Larissa)_.
- Os critérios de aceitação acima são conferidos item a item antes da liberação para os clientes.
