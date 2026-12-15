# Tracker de Rastreabilidade

Mapeia cada item registrado nos documentos à sua origem na transcrição (`TRANSCRICAO.md`) ou no código.

**Convenções**

- Os IDs locais dos ADRs (`DRV-NN`, `ALT-NN`, `CON-NN`) recebem o prefixo do ADR. Por exemplo, `ALT-02` do ADR-001 vira `ADR-001-ALT-02`.
- Quando um item tem mais de uma origem, as localizações são separadas por `;`. Um item com origem na transcrição e no código tem uma linha para cada fonte.
- Os itens do RFC usam os IDs `RFC-ALT-NN` (alternativas descartadas), `RFC-QA-NN` (questões em aberto e lacunas) e `RFC-RISK-NN` (riscos).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão Outbox no MySQL para registrar eventos de mudança de status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa; [09:48] Larissa |
| ADR-001-DRV-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Mudança de status e registro do evento são atômicos; falha no evento desfaz tudo | TRANSCRICAO | [09:06] Diego; [09:40] Bruno; [09:41] Diego |
| ADR-001-DRV-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Cliente lento ou fora do ar não pode travar nem forçar rollback da mudança de status | TRANSCRICAO | [09:04] Bruno |
| ADR-001-DRV-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Time pequeno, sem infraestrutura nova | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-DRV-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Requisito Não Funcional | Notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| ADR-001-DRV-05 | docs/adrs/ADR-001-outbox-no-mysql.md | Requisito Não Funcional | Leitura eficiente dos pendentes; índices por estado e data de criação | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa escolhida | Outbox no MySQL existente, consumido por processo separado | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Disparo HTTP síncrono no fluxo de mudança de status | TRANSCRICAO | [09:03] Larissa; [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams / Redis Cluster, considerado overengineering | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-DEC-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Evento gravado na transação de mudança de status; falha na gravação desfaz tudo | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-DEC-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Ciclo de vida pendente/processando/falhou/entregue; índices por estado e criação; leitura em lotes pequenos | TRANSCRICAO | [09:08] Diego |
| ADR-001-CON-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Consistência entre status e evento, sem componente novo | TRANSCRICAO | [09:06] Diego; [09:07] Diego |
| ADR-001-CON-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Transação maior, carga extra no MySQL, arquivamento fora de escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-CON-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Garantia transacional e simplicidade no lugar da reatividade de uma fila dedicada | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-001-REF-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração | Transação de `changeStatus` (update do pedido e do histórico) recebe o registro do evento | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-REF-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração | Datasource MySQL e model de histórico de status | CODIGO | prisma/schema.prisma |
| ADR-002 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Worker em processo separado, com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa; [09:11] Diego; [09:48] Larissa |
| ADR-002-DRV-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Requisito Não Funcional | Entrega em menos de 10 segundos após a mudança de status | TRANSCRICAO | [09:02] Marcos |
| ADR-002-DRV-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Restrição | Consumo independente do ciclo de vida da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DRV-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Restrição | Mesmo banco e mesma stack, sem infraestrutura nova | TRANSCRICAO | [09:11] Bruno; [09:11] Diego |
| ADR-002-DRV-04 | docs/adrs/ADR-002-worker-separado-com-polling.md | Restrição | MySQL sem notificação nativa a processos externos | TRANSCRICAO | [09:09] Diego |
| ADR-002-DRV-05 | docs/adrs/ADR-002-worker-separado-com-polling.md | Requisito Não Funcional | Eventos de um mesmo pedido entregues na ordem | TRANSCRICAO | [09:12] Larissa; [09:12] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa escolhida | Worker separado lendo os pendentes mais antigos a cada 2s | TRANSCRICAO | [09:09] Diego; [09:11] Diego; [09:11] Larissa |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa descartada | Trigger do MySQL para notificar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Alternativa descartada | Worker no mesmo processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Novo ponto de entrada com script próprio; regra de processamento dentro do módulo de webhooks | TRANSCRICAO | [09:11] Larissa; [09:28] Bruno |
| ADR-002-DEC-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Decisão | Instância própria do cliente de banco, mesma conexão e mesmo banco | TRANSCRICAO | [09:11] Bruno; [09:30] Bruno |
| ADR-002-DEC-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Restrição | Worker único; ordem garantida só por pedido (limitação conhecida) | TRANSCRICAO | [09:12] Diego; [09:13] Larissa; [09:14] Marcos |
| ADR-002-CON-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Consequência | Entrega desacoplada da API; latência de no máximo cerca de 2s; sem infra nova | TRANSCRICAO | [09:09] Diego; [09:10] Larissa; [09:11] Diego |
| ADR-002-CON-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Consequência | Consulta periódica ao banco; processo extra; escalar quebra a ordem (adiado) | TRANSCRICAO | [09:12] Diego; [09:13] Bruno; [09:13] Diego; [09:30] Bruno |
| ADR-002-CON-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Trade-off | Simplicidade e ordem por pedido no lugar de reatividade e escala horizontal | TRANSCRICAO | [09:02] Marcos; [09:10] Marcos; [09:14] Marcos |
| ADR-002-REF-01 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | Ponto de entrada e encerramento gracioso da API como modelo do worker | CODIGO | src/server.ts |
| ADR-002-REF-02 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | Fábrica do cliente de banco usada para a instância própria do worker | CODIGO | src/config/database.ts |
| ADR-002-REF-03 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | Configuração da conexão compartilhada | CODIGO | src/config/env.ts |
| ADR-002-REF-04 | docs/adrs/ADR-002-worker-separado-com-polling.md | Integração | Scripts de execução; novo script do worker | CODIGO | package.json |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Retry com backoff exponencial limitado e DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa; [09:19] Larissa; [09:48] Larissa |
| ADR-003-DRV-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Restrição | Sobreviver a indisponibilidades de horas (caso real de 2h de manutenção) | TRANSCRICAO | [09:16] Diego |
| ADR-003-DRV-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Restrição | Nenhum evento pendente para sempre | TRANSCRICAO | [09:15] Diego |
| ADR-003-DRV-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Requisito Não Funcional | Janela de reentrega de cerca de 15h aceita pelo negócio | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| ADR-003-DRV-04 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Requisito Não Funcional | Falhas definitivas preservadas como evidência, fora da leitura do outbox | TRANSCRICAO | [09:18] Diego |
| ADR-003-DRV-05 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Restrição | Reprocessamento restrito e auditável | TRANSCRICAO | [09:36] Sofia |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa escolhida | 5 tentativas com backoff exponencial, DLQ separada e replay manual | TRANSCRICAO | [09:15] Diego; [09:17] Diego; [09:18] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Retry indefinido (eventos pendurados para sempre) | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Teto de 3 tentativas (cerca de 30 min, não cobre manutenção de 2h) | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-DEC-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Intervalos de 1m, 5m, 30m, 2h e 12h; quase 15h entre a primeira falha e a última tentativa | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| ADR-003-DEC-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | DLQ em tabela separada com payload, motivo e timestamp (em vez de marcar falha no outbox) | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-DEC-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Replay manual por endpoint administrativo; volta ao outbox como pendente; ADMIN e auditoria | TRANSCRICAO | [09:18] Diego; [09:19] Larissa; [09:36] Sofia; [09:36] Larissa |
| ADR-003-DEC-04 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Sem resposta em 10s conta como falha e entra no retry | TRANSCRICAO | [09:42] Diego; [09:42] Sofia |
| ADR-003-CON-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Consequência | Resiliência sem intervenção humana por cerca de 15h; outbox limpo; DLQ com evidência | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| ADR-003-CON-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Consequência | Atraso de até cerca de 15h; depois, depende de ADMIN; sem aviso por e-mail (adiado); possíveis duplicatas | TRANSCRICAO | [09:37] Larissa; [09:48] Larissa; [09:24] Diego |
| ADR-003-CON-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Insistência limitada em troca de previsibilidade; casos raros vão para a operação manual | TRANSCRICAO | [09:17] Marcos |
| ADR-003-REF-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Integração | requireRole reaproveitado para restringir o replay ao ADMIN | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-003-REF-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Integração | Enum de papéis com ADMIN e OPERATOR | CODIGO | prisma/schema.prisma |
| ADR-003-REF-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Integração | Precedente de rota restrita ao ADMIN | CODIGO | src/modules/users/user.routes.ts |
| ADR-003-REF-04 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Integração | Logger Pino para registrar quem executou o replay | CODIGO | src/shared/logger/index.ts |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | Autenticação das entregas com HMAC-SHA256 e secret por endpoint | TRANSCRICAO | [09:22] Sofia; [09:48] Larissa |
| ADR-004-DRV-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Requisito Não Funcional | Cliente verifica a autenticidade e a integridade de cada requisição | TRANSCRICAO | [09:19] Sofia |
| ADR-004-DRV-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Restrição | Padrão de mercado com biblioteca disponível para o cliente | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DRV-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Restrição | Vazamento de uma secret não compromete outros clientes | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DRV-04 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Requisito Não Funcional | Troca de secret vazada sem quebra imediata da integração | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| ADR-004-DRV-05 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Restrição | Canal de entrega cifrado | TRANSCRICAO | [09:23] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Alternativa escolhida | HMAC-SHA256 do corpo, secret por endpoint, rotação com convivência de 24h | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| ADR-004-ALT-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma ("se vaza uma, vaza tudo") | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada (plausível) | Rotação com troca imediata, o que o período de convivência evita | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, assinatura no header X-Signature, verificada pelo cliente | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia; [09:44] Diego |
| ADR-004-DEC-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret única por endpoint, gerada pela plataforma e devolvida na criação; armazenada com url, cliente e estado ativo | TRANSCRICAO | [09:21] Sofia; [09:21] Bruno; [09:31] Marcos |
| ADR-004-DEC-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | Rotação via API; secret anterior válida por 24h em paralelo | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-04 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Restrição | URL obrigatoriamente HTTPS; http recusado na validação | TRANSCRICAO | [09:23] Sofia |
| ADR-004-CON-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Consequência | Rejeição de requisições forjadas; vazamento isolado; recuperação sem indisponibilidade | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:23] Sofia |
| ADR-004-CON-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Consequência | Gestão de secrets por endpoint; lacunas (assinatura na convivência, armazenamento); revisão de segurança de 2 dias | TRANSCRICAO | [09:22] Sofia; [09:44] Diego; [09:46] Sofia |
| ADR-004-CON-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Complexidade de gestão em troca de isolamento e recuperação sem interrupção | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| ADR-004-REF-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Integração | Middleware de validação Zod aplica a regra de URL HTTPS | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-004-REF-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Integração | Padrão de schemas Zod por módulo | CODIGO | src/modules/orders/order.schemas.ts |
| ADR-004-REF-03 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Integração | redactPaths do logger não inclui a secret de webhook | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com deduplicação pelo cliente via X-Event-Id | TRANSCRICAO | [09:26] Larissa; [09:48] Larissa |
| ADR-005-DRV-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Restrição | Nenhum evento perdido silenciosamente; falhas são reenviadas | TRANSCRICAO | [09:14] Larissa; [09:15] Diego |
| ADR-005-DRV-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Requisito Funcional | Cliente consegue reconhecer evento repetido | TRANSCRICAO | [09:25] Bruno; [09:25] Diego |
| ADR-005-DRV-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Restrição | Seguir o padrão de mercado em webhooks | TRANSCRICAO | [09:25] Diego |
| ADR-005-DRV-04 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Restrição | Evitar coordenação entre os dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-005-DRV-05 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Requisito Não Funcional | Responsabilidade do cliente comunicada de forma explícita | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa escolhida | At-least-once com identificador único por evento | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| ADR-005-ALT-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once (coordenação dos dois lados, muito mais complexo) | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa descartada (plausível) | At-most-once, incompatível com a política de retry | TRANSCRICAO | [09:16] Diego; [09:17] Larissa |
| ADR-005-DEC-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | event_id UUID gerado na entrada no outbox, único por evento | TRANSCRICAO | [09:25] Diego; [09:51] Larissa |
| ADR-005-DEC-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | X-Event-Id enviado em todas as tentativas; event_id também no corpo | TRANSCRICAO | [09:25] Diego; [09:43] Diego; [09:44] Diego |
| ADR-005-DEC-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Deduplicação é responsabilidade do cliente | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| ADR-005-DEC-04 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Garantia documentada com destaque no portal de desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-CON-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Reenvio seguro (retry e replay); chave estável para idempotência no cliente | TRANSCRICAO | [09:25] Diego |
| ADR-005-CON-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Cliente sem dedup processa em duplicidade; event_id com vários endpoints fica indefinido | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos; [09:25] Diego; [09:44] Sofia |
| ADR-005-CON-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Conveniência do cliente trocada por simplicidade e robustez da plataforma | TRANSCRICAO | [09:25] Sofia; [09:25] Diego; [09:26] Larissa |
| ADR-005-REF-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Integração | Biblioteca uuid já é dependência do projeto | CODIGO | package.json |
| ADR-005-REF-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Integração | IDs UUID em todas as entidades | CODIGO | prisma/schema.prisma |
| ADR-005-REF-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Integração | Precedente de UUID propagado por header (X-Request-Id) | CODIGO | src/middlewares/request-logger.middleware.ts |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes; webhooks como módulo igual aos outros | TRANSCRICAO | [09:30] Larissa; [09:48] Larissa |
| ADR-006-DRV-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Consistência da base de código | TRANSCRICAO | [09:27] Bruno; [09:30] Larissa |
| ADR-006-DRV-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Sem bibliotecas ou infraestrutura novas para logging e erros | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DRV-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Requisito Não Funcional | Erros do módulo no mesmo formato, sem alterar o tratamento central | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DRV-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Evento gravado na transação corrente, com acoplamento mínimo | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-DRV-05 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Time pequeno e prazo de três sprints | TRANSCRICAO | [09:07] Diego; [09:47] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa escolhida | Reuso máximo dos padrões, integração por função que recebe a transação | TRANSCRICAO | [09:27] Bruno; [09:30] Larissa; [09:41] Diego |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa descartada | Injeção do repositório de webhooks inteiro no serviço de pedidos | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-ALT-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa descartada (plausível) | Infraestrutura própria do módulo ("Não vamos botar nada novo") | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Módulo com controller, service, repository, rotas e schemas; lógica do worker dentro do módulo | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno |
| ADR-006-DEC-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Erros estendem AppError com prefixo WEBHOOK_; middleware de erro sem alteração | TRANSCRICAO | [09:28] Bruno; [09:29] Larissa; [09:29] Bruno |
| ADR-006-DEC-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Pino, schemas Zod (inclusive a regra HTTPS) e requireRole reaproveitados | TRANSCRICAO | [09:29] Bruno; [09:23] Sofia; [09:36] Larissa |
| ADR-006-DEC-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Função de publicação que recebe a transação, o pedido e os status de origem e destino | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-CON-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Consequência | Erros, logs e rotas consistentes; menor risco para o prazo | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa; [09:47] Larissa |
| ADR-006-CON-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Consequência | Transação de pedidos chama código de webhooks; convenções precisam ser estendidas | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-006-CON-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | Liberdade de desenho trocada por consistência e acoplamento mínimo | TRANSCRICAO | [09:30] Larissa; [09:41] Diego |
| ADR-006-REF-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Integração | Classes de erro de domínio como modelo para os erros WEBHOOK_* | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-REF-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Integração | Middleware de erro centralizado reaproveitado sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-REF-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Integração | Logger Pino compartilhado | CODIGO | src/shared/logger/index.ts |
| ADR-006-REF-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Integração | TxClient recebido pela função de publicação | CODIGO | src/modules/orders/order.service.ts |
| ADR-006-REF-05 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Integração | Registro central de routers | CODIGO | src/routes/index.ts |
| ADR-007 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Decisão | Payload do evento como snapshot no momento da inserção no outbox | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| ADR-007-DRV-01 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Requisito Não Funcional | Evento reflete o estado do pedido no momento da mudança de status | TRANSCRICAO | [09:52] Larissa |
| ADR-007-DRV-02 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Restrição | Evitar casos em que o conteúdo contradiz a transição notificada | TRANSCRICAO | [09:52] Larissa |
| ADR-007-DRV-03 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Requisito Funcional | DLQ e histórico de entregas guardam o payload enviado | TRANSCRICAO | [09:18] Diego; [09:34] Marcos |
| ADR-007-DRV-04 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Requisito Não Funcional | Payload enxuto; detalhes pela consulta existente | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Alternativa escolhida | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Diego |
| ADR-007-ALT-02 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Alternativa descartada | Guardar só a referência ao pedido e renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-DEC-01 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Decisão | Payload montado na transação e gravado pronto no outbox | TRANSCRICAO | [09:52] Larissa; [09:52] Diego |
| ADR-007-DEC-02 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Decisão | Mesmo conteúdo em todas as tentativas, preservado na DLQ | TRANSCRICAO | [09:18] Diego; [09:52] Larissa |
| ADR-007-DEC-03 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Decisão | Snapshot enxuto, sem itens; lista de campos no FDD | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-CON-01 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Consequência | Evento imutável; retries coerentes com a deduplicação; evidência fiel | TRANSCRICAO | [09:18] Diego; [09:25] Diego; [09:52] Larissa |
| ADR-007-CON-02 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Consequência | Mais trabalho na transação; armazenamento cresce; arquivamento fora de escopo | TRANSCRICAO | [09:04] Bruno; [09:08] Diego |
| ADR-007-CON-03 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Trade-off | Armazenamento trocado por fidelidade e consistência entre tentativas | TRANSCRICAO | [09:43] Diego; [09:44] Bruno; [09:52] Larissa |
| ADR-007-REF-01 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Integração | Leitura do pedido na transação de changeStatus fornece os dados do snapshot | CODIGO | src/modules/orders/order.service.ts |
| ADR-007-REF-02 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Integração | Model Order, origem dos campos básicos | CODIGO | prisma/schema.prisma |
| ADR-007-REF-03 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Integração | Precedente de campo Json no schema | CODIGO | prisma/schema.prisma |
| ADR-007-REF-04 | docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md | Integração | GET /orders/:id para detalhes fora do snapshot | CODIGO | src/modules/orders/order.routes.ts |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no service de pedidos: transação pesada e cliente lento travaria outros pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams/Cluster: infraestrutura nova, overengineering para time pequeno | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger do MySQL para acordar o worker: sem listener nativo, exigiria improvisos | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Worker no processo da API: reinício da API derrubaria o worker | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Retry indefinido: evento pendente para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Teto de 3 tentativas: cobre só ~30 min, não sobrevive a indisponibilidade de 2h | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Secret global: um vazamento compromete todos os clientes | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-08 | docs/RFC.md | Alternativa descartada | Exactly-once: coordenação dos dois lados, muito mais complexo | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-09 | docs/RFC.md | Alternativa descartada | Montar o payload no envio: evento deixaria de refletir o estado da mudança | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| RFC-ALT-10 | docs/RFC.md | Alternativa descartada | customer_id a partir do JWT: o JWT identifica o operador, não o cliente | TRANSCRICAO | [09:31] Marcos; [09:32] Bruno; [09:32] Larissa |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:38] Diego; [09:39] Diego; [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | customer_id no corpo ou no path | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Escala para múltiplos workers: particionar por pedido ou lock pessimista | TRANSCRICAO | [09:13] Bruno; [09:13] Diego; [09:13] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Endurecer permissões do CRUD de configuração | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-05 | docs/RFC.md | Questão em aberto | Tamanho do batch de leitura do worker ("batch pequeno") | TRANSCRICAO | [09:08] Diego |
| RFC-QA-06 | docs/RFC.md | Questão em aberto | Aviso ao cliente (e-mail) após falhas seguidas, adiado para a próxima fase | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-QA-07 | docs/RFC.md | Questão em aberto | Arquivamento dos eventos entregues após ~30 dias, fora desta feature | TRANSCRICAO | [09:08] Diego |
| RFC-QA-08 | docs/RFC.md | Lacuna | Quais respostas do cliente contam como sucesso (só o timeout foi definido) | TRANSCRICAO | [09:42] Diego |
| RFC-QA-09 | docs/RFC.md | Lacuna | Armazenamento da secret (texto puro ou criptografada) | TRANSCRICAO | [09:21] Bruno; [09:46] Sofia |
| RFC-QA-10 | docs/RFC.md | Lacuna | Secret usada na assinatura durante as 24h de convivência | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-11 | docs/RFC.md | Lacuna | Timestamp de envio fora da assinatura enfraquece detecção de replay | TRANSCRICAO | [09:22] Sofia; [09:44] Diego |
| RFC-QA-12 | docs/RFC.md | Lacuna | Mesmo identificador de evento ou um por endpoint do mesmo cliente | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| RFC-QA-13 | docs/RFC.md | Lacuna | Evento na criação do pedido: reunião só tratou de mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-QA-13 | docs/RFC.md | Lacuna | Status inicial gravado na criação, fora de changeStatus | CODIGO | src/modules/orders/order.service.ts |
| RFC-QA-14 | docs/RFC.md | Lacuna | Interpretação de "5 tentativas" como envio inicial + 5 reenvios | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| RFC-RISK-01 | docs/RFC.md | Risco | Atraso e perda da Atlas; prazo citado como fim do trimestre e fim de novembro | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa; [09:47] Marcos |
| RFC-RISK-02 | docs/RFC.md | Risco | Cliente processar evento duplicado por não deduplicar | TRANSCRICAO | [09:25] Sofia; [09:25] Diego; [09:26] Marcos |
| RFC-RISK-03 | docs/RFC.md | Risco | Vazamento de secret; cliente já vazou secret em log | TRANSCRICAO | [09:22] Diego; [09:21] Sofia; [09:46] Sofia |
| RFC-RISK-03 | docs/RFC.md | Risco | Logger atual não mascara campos chamados secret | CODIGO | src/shared/logger/index.ts |
| RFC-RISK-04 | docs/RFC.md | Risco | Worker único como gargalo ou ponto único de falha | TRANSCRICAO | [09:12] Diego |
| RFC-RISK-05 | docs/RFC.md | Risco | Endpoint falhando sem percepção por até ~15h até a DLQ | TRANSCRICAO | [09:17] Diego; [09:37] Larissa; [09:18] Diego; [09:34] Marcos |
| RFC-RISK-06 | docs/RFC.md | Risco | Rajadas de entregas para o mesmo cliente | TRANSCRICAO | [09:38] Diego |
