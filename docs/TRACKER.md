# Tracker de Rastreabilidade

Mapeia cada item registrado nos documentos à sua origem na transcrição (`TRANSCRICAO.md`) ou no código.

**Convenções**

- Os IDs locais dos ADRs (`DRV-NN`, `ALT-NN`, `CON-NN`) recebem o prefixo do ADR. Por exemplo, `ALT-02` do ADR-001 vira `ADR-001-ALT-02`.
- Quando um item tem mais de uma origem, as localizações são separadas por `;`. Um item com origem na transcrição e no código tem uma linha para cada fonte.
- Os itens do RFC usam os IDs `RFC-ALT-NN` (alternativas descartadas), `RFC-QA-NN` (questões em aberto e lacunas) e `RFC-RISK-NN` (riscos).
- Os itens do FDD usam `FDD-RES` (restrições), `FDD-HIP` (hipóteses), `FDD-OBJ`, `FDD-OOS`, `FDD-FLOW`, `FDD-CONTRATO`, `FDD-ERR`, `FDD-INV` (invariantes), `FDD-OBS`, `FDD-CA` (critérios de aceite), `FDD-RISK` e `FDD-INT`.
- Os itens do PRD usam `PRD-PROB` (problemas), `PRD-OBJ`, `PRD-OOS`, `PRD-FR`, `PRD-NFR`, `PRD-DEC` (decisões, com link para o ADR), `PRD-DEP` (dependências), `PRD-RISK`, `PRD-CA` (critérios de aceitação) e `PRD-TST` (testes).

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
| ADR-004-REF-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Integração | Padrão de validação por schemas Zod, base da regra de URL HTTPS do módulo | CODIGO | src/middlewares/validate.middleware.ts |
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
| FDD-RES-01 | docs/FDD.md | Restrição | Webhooks apenas outbound | TRANSCRICAO | [09:02] Marcos |
| FDD-RES-02 | docs/FDD.md | Restrição | Sem infraestrutura nova, só MySQL e stack existentes | TRANSCRICAO | [09:07] Diego; [09:11] Diego |
| FDD-RES-03 | docs/FDD.md | Restrição | Mudança de status e outbox atômicas, rollback se a gravação falhar | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| FDD-RES-04 | docs/FDD.md | Restrição | Worker em processo separado, mesmo banco, PrismaClient próprio | TRANSCRICAO | [09:11] Diego; [09:30] Bruno |
| FDD-RES-05 | docs/FDD.md | Restrição | Apenas URLs HTTPS | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-06 | docs/FDD.md | Restrição | Limite de 64KB, envio falha sem truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| FDD-RES-07 | docs/FDD.md | Restrição | Revisão de segurança de pelo menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-HIP-01 | docs/FDD.md | Hipótese | customerId no corpo e na query (RFC-QA-02) | TRANSCRICAO | [09:32] Larissa |
| FDD-HIP-01 | docs/FDD.md | Hipótese | Precedente de customerId no corpo em createOrderSchema | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-HIP-02 | docs/FDD.md | Hipótese | Só 2xx é sucesso; demais respostas, rede e timeout entram em retry (RFC-QA-08) | TRANSCRICAO | [09:42] Diego |
| FDD-HIP-03 | docs/FDD.md | Hipótese | Secret armazenada de forma recuperável; criptografia na revisão (RFC-QA-09) | TRANSCRICAO | [09:21] Bruno; [09:46] Sofia |
| FDD-HIP-04 | docs/FDD.md | Hipótese | Duas assinaturas em X-Signature durante a carência (RFC-QA-10) | TRANSCRICAO | [09:21] Sofia |
| FDD-HIP-05 | docs/FDD.md | Hipótese | Uma linha de outbox por webhook, eventId próprio (RFC-QA-12) | TRANSCRICAO | [09:25] Diego; [09:44] Sofia; [09:34] Bruno |
| FDD-HIP-06 | docs/FDD.md | Hipótese | 5 tentativas = envio inicial + 5 reenvios (RFC-QA-14) | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-HIP-07 | docs/FDD.md | Hipótese | Batch configurável, default a definir (RFC-QA-05) | TRANSCRICAO | [09:08] Diego |
| FDD-HIP-08 | docs/FDD.md | Hipótese | Payload acima de 64KB vai direto para a DLQ | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa; [09:52] Larissa |
| FDD-HIP-09 | docs/FDD.md | Hipótese | Replay reaproveita a linha da outbox, uma vez por entrada da DLQ | TRANSCRICAO | [09:18] Diego; [09:25] Diego; [09:50] Larissa |
| FDD-HIP-10 | docs/FDD.md | Hipótese | Nova rotação recusada durante a carência | TRANSCRICAO | [09:21] Sofia; [09:50] Larissa |
| FDD-HIP-11 | docs/FDD.md | Hipótese | Webhook inativo não recebe eventos; DELETE descarta pendentes | TRANSCRICAO | [09:21] Bruno; [09:33] Bruno; [09:50] Larissa |
| FDD-HIP-12 | docs/FDD.md | Hipótese | X-Signature sha256=<hex> e X-Timestamp ISO 8601 UTC (RFC-QA-11) | TRANSCRICAO | [09:44] Diego; [09:43] Diego |
| FDD-OBJ-01 | docs/FDD.md | Objetivo técnico | Atomicidade entre mudança de status e evento | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo técnico | Primeira tentativa abaixo de 10s; polling contribui com ~2s | TRANSCRICAO | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| FDD-OBJ-03 | docs/FDD.md | Objetivo técnico | Até 6 chamadas com 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-OBJ-04 | docs/FDD.md | Objetivo técnico | HMAC-SHA256 do corpo exato em toda entrega | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-05 | docs/FDD.md | Objetivo técnico | Mesmo X-Event-Id em todas as tentativas e no replay | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-06 | docs/FDD.md | Objetivo técnico | Ordem por pedido com worker único | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-OBJ-07 | docs/FDD.md | Objetivo técnico | Sem mudança de contrato em PATCH /orders/:id/status | TRANSCRICAO | [09:29] Bruno |
| FDD-OBJ-07 | docs/FDD.md | Objetivo técnico | Rota de mudança de status existente | CODIGO | src/modules/orders/order.routes.ts |
| FDD-OOS-01 | docs/FDD.md | Fora de escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| FDD-OOS-02 | docs/FDD.md | Fora de escopo | E-mail de alerta ao cliente, adiado | TRANSCRICAO | [09:37] Larissa |
| FDD-OOS-03 | docs/FDD.md | Fora de escopo | Painel visual, projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| FDD-OOS-04 | docs/FDD.md | Fora de escopo | Rate limiting de saída, observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| FDD-OOS-05 | docs/FDD.md | Fora de escopo | Múltiplos workers, adiado | TRANSCRICAO | [09:13] Diego |
| FDD-OOS-06 | docs/FDD.md | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| FDD-OOS-07 | docs/FDD.md | Fora de escopo | Evento na criação do pedido, não discutido | TRANSCRICAO | [09:40] Bruno |
| FDD-OOS-07 | docs/FDD.md | Fora de escopo | Status inicial PENDING gravado em create() | CODIGO | src/modules/orders/order.service.ts |
| FDD-OOS-08 | docs/FDD.md | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| FDD-OOS-09 | docs/FDD.md | Fora de escopo | Listagem da DLQ via API não foi pedida | TRANSCRICAO | [09:35] Diego |
| FDD-FLOW-01 | docs/FDD.md | Fluxo | Criação do evento na outbox dentro de changeStatus, filtro na inserção | TRANSCRICAO | [09:40] Bruno; [09:41] Bruno; [09:34] Bruno |
| FDD-FLOW-01 | docs/FDD.md | Fluxo | Transação de changeStatus estendida | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLOW-02 | docs/FDD.md | Fluxo | Worker: polling 2s, batch por createdAt, PROCESSING, entrega sequencial | TRANSCRICAO | [09:09] Diego; [09:08] Diego; [09:12] Diego |
| FDD-FLOW-02 | docs/FDD.md | Fluxo | Bootstrap e shutdown do worker no modelo do server | CODIGO | src/server.ts |
| FDD-FLOW-03 | docs/FDD.md | Fluxo | Retry com backoff 1m/5m/30m/2h/12h via nextAttemptAt | TRANSCRICAO | [09:17] Diego; [09:15] Diego |
| FDD-FLOW-04 | docs/FDD.md | Fluxo | DLQ em tabela separada e replay por ADMIN com auditoria | TRANSCRICAO | [09:18] Diego; [09:35] Diego; [09:36] Sofia; [09:36] Larissa |
| FDD-FLOW-05 | docs/FDD.md | Fluxo | Rotação de secret com 24h de convivência | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks: cadastro com url, events, secret devolvida | TRANSCRICAO | [09:31] Marcos; [09:23] Sofia |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks?customerId: listagem paginada | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | Envelope paginado reaproveitado | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id: editar url, events, active | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id: remover, 204 | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries: últimos 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay, ADMIN | TRANSCRICAO | [09:18] Diego; [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Entrega ao cliente: payload e headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | publishWebhookEvent(tx, order, fromStatus, toStatus) | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND 404 | TRANSCRICAO | [09:28] Bruno; [09:29] Larissa |
| FDD-ERR-01 | docs/FDD.md | Erro | Herda de AppError; NotFoundError fixa NOT_FOUND | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL 400, regra HTTPS em schema Zod | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_ROTATION_IN_PROGRESS 409 | TRANSCRICAO | [09:21] Sofia; [09:29] Larissa |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND 404 | TRANSCRICAO | [09:35] Diego; [09:29] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED 409 | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT, retry | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_HTTP_ERROR, retry | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_NETWORK_ERROR, retry | TRANSCRICAO | [09:14] Larissa; [09:15] Diego |
| FDD-ERR-09 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE, DLQ sem envio | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-ERR-10 | docs/FDD.md | Erro | WEBHOOK_INACTIVE, DLQ sem envio | TRANSCRICAO | [09:21] Bruno |
| FDD-ERR-11 | docs/FDD.md | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED, DLQ | TRANSCRICAO | [09:15] Diego; [09:17] Larissa |
| FDD-INV-01 | docs/FDD.md | Invariante | Status confirmado sempre com evento; desfeito nunca | TRANSCRICAO | [09:06] Diego; [09:41] Diego |
| FDD-INV-02 | docs/FDD.md | Invariante | Payload imutável após inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-INV-03 | docs/FDD.md | Invariante | X-Event-Id constante entre tentativas e replay | TRANSCRICAO | [09:25] Diego |
| FDD-INV-04 | docs/FDD.md | Invariante | Nenhuma URL http cadastrada ou usada | TRANSCRICAO | [09:23] Sofia |
| FDD-INV-05 | docs/FDD.md | Invariante | Secret fora de logs e leituras | TRANSCRICAO | [09:22] Diego |
| FDD-INV-06 | docs/FDD.md | Invariante | Todo replay com autor registrado | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Idade do PENDING mais antigo vs meta de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Entregas com sucesso e falha por webhook e motivo | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Tempo de resposta do cliente | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Eventos na DLQ por período e sem replay | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Volume por cliente/minuto para decidir rate limiting | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Métricas extraídas dos logs estruturados do Pino existente | CODIGO | src/shared/logger/index.ts |
| FDD-CA-01 | docs/FDD.md | Critério de aceite | Uma linha PENDING por webhook ativo que assina o status | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Nenhuma linha quando nenhum webhook assina | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Falha na outbox mantém status anterior | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Primeira tentativa em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | 6 chamadas com os intervalos definidos e DLQ | TRANSCRICAO | [09:17] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Timeout de 10s gera retry | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de aceite | X-Signature confere com HMAC do corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | Duas secrets verificáveis por 24h após rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | URL http retorna 400 WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Payload acima de 64KB vai para a DLQ sem chamada | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-11 | docs/FDD.md | Critério de aceite | Replay 403 para OPERATOR; ADMIN reenfileira com mesmo eventId | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| FDD-CA-12 | docs/FDD.md | Critério de aceite | Ordem de primeiro envio por pedido | TRANSCRICAO | [09:12] Diego |
| FDD-CA-13 | docs/FDD.md | Critério de aceite | Secret ausente de leituras e logs | TRANSCRICAO | [09:22] Diego |
| FDD-CA-14 | docs/FDD.md | Critério de aceite | Histórico com até 100 itens, mais recentes primeiro | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-15 | docs/FDD.md | Critério de aceite | Testes existentes continuam passando | CODIGO | tests/orders.test.ts |
| FDD-CA-16 | docs/FDD.md | Critério de aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-01 | docs/FDD.md | Risco | Outbox deixa a transação de status mais lenta ou frágil | TRANSCRICAO | [09:04] Bruno; [09:40] Bruno; [09:34] Bruno |
| FDD-RISK-02 | docs/FDD.md | Risco | Worker parado ou lento atrasa todas as entregas | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-RISK-03 | docs/FDD.md | Risco | Ordem por pedido quebrada durante retries | TRANSCRICAO | [09:12] Diego; [09:43] Diego; [09:26] Marcos |
| FDD-RISK-04 | docs/FDD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego; [09:21] Sofia; [09:46] Sofia |
| FDD-RISK-04 | docs/FDD.md | Risco | redactPaths não cobre secret | CODIGO | src/shared/logger/index.ts |
| FDD-RISK-05 | docs/FDD.md | Risco | Crescimento das tabelas, arquivamento fora de escopo | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-06 | docs/FDD.md | Risco | Hipóteses contrariadas na revisão | TRANSCRICAO | [09:50] Larissa; [09:46] Sofia |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent com o tx | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Novos models e enum seguindo convenções do schema | CODIGO | prisma/schema.prisma |
| FDD-INT-03 | docs/FDD.md | Integração | Classes Webhook*Error nas hierarquias existentes | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Exportação das novas classes | CODIGO | src/shared/errors/index.ts |
| FDD-INT-05 | docs/FDD.md | Integração | Error middleware sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | authenticate e requireRole(ADMIN) | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | validate com schemas do módulo | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Precedente de nativeEnum, customerId e paginação | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Logger único e redact de secret | CODIGO | src/shared/logger/index.ts |
| FDD-INT-10 | docs/FDD.md | Integração | paginated() nas listagens | CODIGO | src/shared/http/response.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Montagem de /webhooks e /admin/webhooks | CODIGO | src/routes/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração | buildControllers instancia o módulo | CODIGO | src/app.ts |
| FDD-INT-13 | docs/FDD.md | Integração | Modelo de bootstrap e shutdown para o worker | CODIGO | src/server.ts |
| FDD-INT-14 | docs/FDD.md | Integração | createPrismaClient() no worker | CODIGO | src/config/database.ts |
| FDD-INT-15 | docs/FDD.md | Integração | Novas variáveis no schema de env | CODIGO | src/config/env.ts |
| FDD-INT-16 | docs/FDD.md | Integração | Script worker, sem dependência nova | CODIGO | package.json |
| FDD-INT-17 | docs/FDD.md | Integração | Limpeza das tabelas novas no beforeEach | CODIGO | tests/setup.ts |
| FDD-INT-18 | docs/FDD.md | Integração | Reuso das factories de teste | CODIGO | tests/helpers/factories.ts |
| PRD-PROB-01 | docs/PRD.md | Problema | Clientes fazem polling na API de pedidos; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Problema | Risco de churn da Atlas; prazo fim do trimestre / fim de novembro | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-PROB-03 | docs/PRD.md | Problema | Cliente fora do ar perde informação; caso de 2h de manutenção | TRANSCRICAO | [09:16] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Primeira tentativa em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | 100% das mudanças de status assinadas geram evento | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Janela de reenvio de ~15h (14h36m) | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | 3 de 3 clientes solicitantes recebendo notificações | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Entrega em 3 sprints com revisão de segurança | TRANSCRICAO | [09:46] Larissa; [09:47] Larissa |
| PRD-OOS-01 | docs/PRD.md | Fora de escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-02 | docs/PRD.md | Fora de escopo | E-mail de alerta, adiado | TRANSCRICAO | [09:37] Larissa; [09:38] Marcos |
| PRD-OOS-03 | docs/PRD.md | Fora de escopo | Painel visual, projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de escopo | Rate limiting, observar e decidir depois | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| PRD-OOS-05 | docs/PRD.md | Fora de escopo | Exactly-once, descartado | TRANSCRICAO | [09:25] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de escopo | Ordem global de eventos | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| PRD-OOS-07 | docs/PRD.md | Fora de escopo | Itens do pedido na notificação | TRANSCRICAO | [09:43] Diego |
| PRD-OOS-08 | docs/PRD.md | Fora de escopo | Arquivamento de notificações antigas | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-09 | docs/PRD.md | Fora de escopo | Notificação na criação do pedido, não discutido | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Notificar mudança de status, atômico com a mudança, em menos de 10s | TRANSCRICAO | [09:40] Bruno; [09:02] Marcos; [09:34] Bruno; [09:12] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Fluxo de mudança de status existente | CODIGO | src/modules/orders/order.service.ts |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL HTTPS, status e secret gerada | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa; [09:21] Sofia; [09:23] Sofia; [09:44] Sofia |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook (URL, status, ativo) | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Assinar notificações com HMAC-SHA256 e rotacionar secret com 24h | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Identificador único de evento e de webhook para deduplicação | TRANSCRICAO | [09:25] Diego; [09:44] Sofia; [09:26] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Reenvio automático 1m/5m/30m/2h/12h, timeout de 10s | TRANSCRICAO | [09:17] Diego; [09:17] Larissa; [09:42] Diego; [09:15] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Guardar falhas definitivas e reprocessar por ADMIN com auditoria | TRANSCRICAO | [09:18] Diego; [09:35] Diego; [09:36] Sofia; [09:36] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Notificação enxuta como retrato do pedido na mudança | TRANSCRICAO | [09:43] Diego; [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Primeira tentativa em menos de 10s; polling acrescenta ~2s | TRANSCRICAO | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Cliente lento não trava mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s por tentativa | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Entregas continuam se a API reiniciar; sem meta numérica | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256, secret por endpoint, rotação 24h | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Apenas HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | CRUD para autenticados; replay só ADMIN | TRANSCRICAO | [09:36] Larissa; [09:37] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Logs estruturados no logger existente | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Logger Pino existente | CODIGO | src/shared/logger/index.ts |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Registro e mudança de status atômicos | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | At-least-once com identificador para deduplicação | TRANSCRICAO | [09:24] Diego; [09:26] Larissa |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB sem truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Contratos atuais inalterados | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Rotas versionadas em /api/v1 | CODIGO | src/app.ts |
| PRD-NFR-14 | docs/PRD.md | Requisito Não Funcional | Auditoria de quem reprocessou | TRANSCRICAO | [09:36] Sofia |
| PRD-DEC-01 | docs/PRD.md | Decisão | Outbox no banco existente (ADR-001) | TRANSCRICAO | [09:06] Diego; [09:07] Diego |
| PRD-DEC-02 | docs/PRD.md | Decisão | Worker separado com polling de 2s (ADR-002) | TRANSCRICAO | [09:09] Diego; [09:11] Diego; [09:10] Larissa; [09:13] Larissa |
| PRD-DEC-03 | docs/PRD.md | Decisão | Reenvios limitados e falhas definitivas (ADR-003) | TRANSCRICAO | [09:15] Diego; [09:16] Diego; [09:17] Marcos; [09:18] Diego |
| PRD-DEC-04 | docs/PRD.md | Decisão | HMAC-SHA256 com secret por endpoint (ADR-004) | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| PRD-DEC-05 | docs/PRD.md | Decisão | At-least-once (ADR-005) | TRANSCRICAO | [09:25] Diego; [09:25] Sofia |
| PRD-DEC-06 | docs/PRD.md | Decisão | Reuso dos padrões do projeto (ADR-006) | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Decisão | Payload como retrato na mudança (ADR-007) | TRANSCRICAO | [09:52] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança da Sofia | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação de prazo com os clientes | TRANSCRICAO | [09:47] Marcos; [09:49] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Sessão de revisão do design com Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-05 | docs/PRD.md | Dependência | Clientes expõem HTTPS, validam HMAC e deduplicam | TRANSCRICAO | [09:20] Sofia; [09:23] Sofia; [09:25] Diego |
| PRD-RISK-01 | docs/PRD.md | Risco | Atraso e perda da Atlas | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa; [09:47] Marcos; [09:48] Larissa |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente processar notificação duplicada | TRANSCRICAO | [09:25] Sofia; [09:25] Diego; [09:26] Marcos |
| PRD-RISK-03 | docs/PRD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego; [09:21] Sofia; [09:46] Sofia |
| PRD-RISK-04 | docs/PRD.md | Risco | Cliente fora do ar por muito tempo sem perceber | TRANSCRICAO | [09:17] Diego; [09:37] Larissa; [09:34] Marcos; [09:18] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Rajadas de notificações para um cliente | TRANSCRICAO | [09:38] Diego; [09:39] Larissa; [09:39] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Notificação para status assinado em menos de 10s | TRANSCRICAO | [09:02] Marcos; [09:40] Bruno |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Sem registro, sem mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Webhook só recebe status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | URL não HTTPS recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Secret exibida só no cadastro e rotação; antiga vale 24h | TRANSCRICAO | [09:21] Sofia; [09:31] Marcos |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | Assinatura HMAC validável pelo cliente | TRANSCRICAO | [09:22] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | Mesmo identificador em todas as tentativas | TRANSCRICAO | [09:25] Diego |
| PRD-CA-08 | docs/PRD.md | Critério de aceite | Reenvios nos intervalos definidos e falha definitiva | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| PRD-CA-09 | docs/PRD.md | Critério de aceite | Reprocessamento só por ADMIN, com autor registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de aceite | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-11 | docs/PRD.md | Critério de aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-CA-12 | docs/PRD.md | Critério de aceite | Integração documentada no portal | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-TST-01 | docs/PRD.md | Teste | Testes de integração da API no formato existente | CODIGO | tests/orders.test.ts |
| PRD-TST-01 | docs/PRD.md | Teste | Reuso das factories de teste | CODIGO | tests/helpers/factories.ts |
| PRD-TST-02 | docs/PRD.md | Teste | Integração da mudança de status com registro da notificação | TRANSCRICAO | [09:40] Bruno; [09:46] Larissa |
| PRD-TST-03 | docs/PRD.md | Teste | Testes ponta a ponta do fluxo de entrega | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-04 | docs/PRD.md | Teste | Testes de permissão do reprocessamento | TRANSCRICAO | [09:36] Sofia |
| PRD-TST-05 | docs/PRD.md | Teste | Revisão de segurança de HMAC e secret | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-06 | docs/PRD.md | Teste | Regressão dos testes existentes | CODIGO | tests/orders.test.ts |
