# ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks

**Status:** Aceito  
**Data:** 15-12-2026  
**Relacionado a:** [ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status](./ADR-001-outbox-no-mysql.md), [ADR-002: Worker em processo separado, com polling de 2 segundos](./ADR-002-worker-separado-com-polling.md), [ADR-004: Autenticação das entregas com HMAC-SHA256 e secret por endpoint](./ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)

## Status

Aceito. A decisão foi fechada em "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros." _(fonte: [09:30] Larissa)_ e reconfirmada no resumo final _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

O OMS já tem uma organização consolidada. Cada domínio (autenticação, usuários, clientes, produtos e pedidos) é um módulo com responsabilidades separadas em controller, service, repository, rotas e schemas de validação _(fonte: [09:27] Bruno)_. Os erros de negócio seguem uma hierarquia única, com uma classe base e classes específicas de domínio, cada uma com um código estável, como os de transição de status inválida e de estoque insuficiente _(fonte: [09:28] Bruno)_. O logging usa Pino no projeto inteiro, e um middleware centralizado converte erros da aplicação, de validação e do banco em respostas HTTP padronizadas _(fonte: [09:29] Bruno)_.

A feature de webhooks acrescenta endpoints de configuração, um endpoint administrativo, um processo worker e um ponto de integração dentro da transação de mudança de status. Era preciso decidir se ela seguiria essas convenções ou se teria estrutura, tratamento de erros e infraestrutura próprios. Também era preciso decidir como o módulo de pedidos passaria a registrar eventos sem ficar acoplado ao módulo de webhooks _(fonte: [09:27] Larissa; [09:41] Bruno)_.

## Direcionadores da Decisão

- **DRV-01**: Manter a consistência da base de código, para que o novo módulo seja lido e mantido como os demais _(fonte: [09:27] Bruno; [09:30] Larissa)_.
- **DRV-02**: Não introduzir bibliotecas ou infraestrutura novas para preocupações já resolvidas, como logging e tratamento de erros _(fonte: [09:29] Bruno)_.
- **DRV-03**: Os erros do novo módulo devem chegar ao cliente da API no mesmo formato dos demais, sem alterar o tratamento central _(fonte: [09:29] Bruno)_.
- **DRV-04**: A gravação do evento deve participar da transação corrente da mudança de status, com o menor acoplamento possível entre os módulos _(fonte: [09:41] Bruno; [09:41] Diego)_.
- **DRV-05**: O time é pequeno e precisa entregar em três sprints _(fonte: [09:07] Diego; [09:47] Larissa)_.

## Alternativas Consideradas

1. **ALT-01**: Reuso máximo dos padrões. Webhooks vira um módulo igual aos outros, reaproveita a hierarquia de erros, o logger, o middleware de erros, a validação por schemas e o controle de papéis, e se integra a pedidos por uma função que recebe a transação corrente _(fonte: [09:27] Bruno; [09:30] Larissa; [09:41] Diego)_.
2. **ALT-02**: Integração por injeção de dependência, em que o repositório de webhooks é passado inteiro ao serviço de pedidos _(fonte: [09:41] Bruno)_.
3. **ALT-03**: Estrutura e infraestrutura próprias do módulo, com logger, formato de erro ou tratamento de exceções específicos. É uma alternativa plausível, rejeitada implicitamente em "Não vamos botar nada novo" _(fonte: [09:29] Bruno)_.

## Decisão

Alternativa escolhida: **ALT-01, reuso máximo dos padrões existentes**. Webhooks "fica como módulo igual aos outros". Isso preserva a consistência, evita dependências novas e faz o novo código funcionar com a infraestrutura transversal sem mudar nada nela _(fonte: [09:29] Bruno; [09:30] Larissa)_.

**DEC-01:** O módulo de webhooks segue a mesma divisão dos demais módulos de domínio (controller, service, repository, rotas e schemas). O ponto de entrada do worker fica fora do módulo, mas a lógica de processamento das entregas fica dentro dele _(fonte: [09:27] Bruno; [09:28] Bruno)_.

**DEC-02:** Os erros do módulo estendem a hierarquia existente, a partir de `AppError` e das classes HTTP já definidas, e usam códigos com o prefixo `WEBHOOK_`, no mesmo estilo dos códigos atuais. O middleware de erros centralizado os trata sem nenhuma alteração _(fonte: [09:28] Bruno; [09:29] Larissa; [09:29] Bruno)_.

**DEC-03:** O logging usa o logger Pino existente, e nenhuma biblioteca nova é adicionada. A validação de entrada usa schemas Zod, incluindo a regra de URL HTTPS. A restrição do endpoint administrativo ao papel ADMIN reaproveita o controle de papéis que já existe _(fonte: [09:29] Bruno; [09:23] Sofia; [09:36] Larissa)_.

**DEC-04:** O serviço de pedidos não recebe o repositório de webhooks. Em vez disso, chama uma função de publicação de evento que recebe o cliente da transação corrente, o pedido e os status de origem e destino. Essa função grava o evento dentro da mesma transação _(fonte: [09:41] Bruno; [09:41] Diego)_.

## Prós e Contras das Alternativas

### ALT-01 — Reuso máximo dos padrões

- Pró: qualquer engenheiro do time reconhece a estrutura do módulo de imediato _(fonte: [09:27] Bruno)_.
- Pró: os erros do módulo saem no formato padrão da API sem mudar o tratamento central _(fonte: [09:29] Bruno)_.
- Pró: a integração com pedidos se reduz a uma chamada dentro da transação existente _(fonte: [09:41] Diego)_.
- Contra: o módulo herda as limitações dos padrões atuais. Por exemplo, os campos mascarados do logger não contemplam secrets de webhook e precisam ser estendidos.

### ALT-02 — Injeção do repositório de webhooks no serviço de pedidos

- Pró: segue a forma de composição por construtor que os módulos já usam.
- Contra: acopla o serviço de pedidos a todo o repositório de webhooks, quando ele só precisa gravar um evento _(fonte: [09:41] Diego)_.

### ALT-03 — Infraestrutura própria do módulo

- Pró: liberdade para otimizar logging e erros para o caso das entregas.
- Contra: duplica preocupações já resolvidas e quebra a uniformidade de logs e respostas de erro _(fonte: [09:29] Bruno)_.

## Consequências

**CON-01 (positiva):** O módulo nasce consistente com o resto do OMS. Os erros `WEBHOOK_*` aparecem para o cliente da API no mesmo envelope de erro dos demais. Os logs do worker e da API saem no mesmo formato estruturado, e as rotas seguem a mesma autenticação e validação. A curva de aprendizado e o risco de revisão ficam menores, o que favorece o prazo de três sprints _(fonte: [09:29] Bruno; [09:30] Larissa; [09:47] Larissa)_.

**CON-02 (negativa):** A integração toca o coração do domínio de pedidos. A transação de mudança de status passa a chamar código do módulo de webhooks, e uma falha nessa chamada desfaz a mudança de status, o que é intencional ([ADR-001](./ADR-001-outbox-no-mysql.md)), mas aumenta a superfície de erro dessa operação _(fonte: [09:40] Bruno; [09:41] Diego)_. Além disso, o novo módulo fica preso às convenções atuais, e qualquer limitação delas, como a lista de campos mascarados nos logs, precisa ser estendida em vez de contornada.

**CON-03 (trade-off):** O time abriu mão de liberdade de desenho no módulo novo em troca de consistência, menor custo de manutenção e nenhuma dependência nova. No ponto de integração, escolheu o menor acoplamento possível: uma função que recebe a transação, em vez de injetar um repositório inteiro _(fonte: [09:30] Larissa; [09:41] Diego)_.

## Referências

**Transcrição:** [09:07] Diego; [09:23] Sofia; [09:27] Larissa; [09:27] Bruno; [09:28] Bruno; [09:29] Larissa; [09:29] Bruno; [09:30] Larissa; [09:36] Larissa; [09:40] Bruno; [09:41] Bruno; [09:41] Diego; [09:47] Larissa; [09:48] Larissa.

**Código:**

- **REF-01** `src/shared/errors/http-errors.ts:45`: classes de erro de domínio (transição inválida, estoque insuficiente), modelo para os erros `WEBHOOK_*`.
- **REF-02** `src/middlewares/error.middleware.ts:14`: tratamento centralizado de erros, reaproveitado sem alteração.
- **REF-03** `src/shared/logger/index.ts:32`: logger Pino compartilhado.
- **REF-04** `src/modules/orders/order.service.ts:24`: tipo de cliente transacional que a função de publicação recebe.
- **REF-05** `src/routes/index.ts:21`: registro central dos routers dos módulos, onde entram as rotas de webhooks.
