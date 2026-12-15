# AGENTS.md

Diretrizes para agentes de IA que trabalham neste repositório.

## 1. Objetivo do trabalho

Este repositório é um desafio do MBA em Engenharia de Software com IA (FullCycle), módulo **Design Docs com IA**.

A tarefa é **puramente documental**. A partir de duas fontes, `TRANSCRICAO.md` (reunião técnica) e o código do OMS existente, produza o pacote de design docs da feature **Sistema de Webhooks de Notificação de Pedidos**: PRD, RFC, FDD, ADRs, Tracker e README do processo.

O pacote precisa ser acionável: um time de engenharia deve conseguir começar a implementação lendo só esses documentos.

## 2. Restrições absolutas

1. **Não altere código nem configuração.** São somente leitura: `src/`, `prisma/`, `tests/`, `package.json`, `package-lock.json`, `tsconfig*.json`, `vitest.config.ts`, `docker-compose.yml`, `.env.example`, `.eslintrc.json`, `.prettierrc` e `.prettierignore`. Não crie arquivos de código, migrations, scripts nem testes.
2. **Não altere `TRANSCRICAO.md`.**
3. **Não invente nada.** Todo requisito, decisão, restrição, métrica, risco ou número precisa ter origem identificável na transcrição (timestamp + falante) ou no código (caminho de arquivo real). Se não houver origem, não escreva. Se a informação fizer falta, registre como questão em aberto ou pergunte ao usuário.
4. **Não cite arquivos que não existem.** Antes de citar um caminho, um método ou uma classe do código, confirme que ele existe (leia o arquivo ou use `grep`/`find`).
5. **Não promova itens descartados ou adiados a requisito.** O que a reunião descartou ou adiou vai para "Fora de escopo", "Alternativas consideradas" ou "Questões em aberto", nunca para os requisitos.

## 3. Fontes de verdade

| Fonte | Uso | Como citar |
|---|---|---|
| `TRANSCRICAO.md` | Decisões, requisitos, restrições, alternativas descartadas, itens adiados, questões em aberto | `[hh:mm] Nome`, por exemplo `[09:02] Marcos`. Use o timestamp e o nome exatamente como aparecem na linha |
| Código (`src/`, `prisma/`, `tests/`) | Pontos de integração, padrões existentes (erros, logger, respostas HTTP, validação, auth, máquina de estados, transações, auditoria), modelo de dados | Caminho relativo à raiz, por exemplo `src/modules/orders/order.service.ts` |

Participantes da reunião: Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma) e Sofia (Segurança).

Ao classificar o conteúdo da transcrição, separe sempre:

- **Decidido**: o grupo fechou a decisão. Vai para ADR, RFC, FDD e PRD.
- **Requisito explícito**: alguém pediu algo e o grupo aceitou. Vai para os requisitos do PRD e o detalhamento no FDD.
- **Restrição**: limite técnico, de prazo, de segurança ou de negócio.
- **Descartado**: proposto e rejeitado, com o motivo. Vai para Alternativas no RFC e nos ADRs e para "Fora de escopo" no PRD.
- **Adiado**: deixado para uma fase futura. Vai para "Fora de escopo" e para "Questões em aberto".
- **Sem decisão**: levantado e não resolvido. Vai para "Questões em aberto" no RFC.
- **Detalhe secundário**: formato de payload, timeouts, headers etc. Vai para o FDD ou para um ADR adicional.

## 4. Entregáveis e fronteiras

```
README.md                 substituído pelo processo de produção
docs/PRD.md
docs/RFC.md
docs/FDD.md
docs/TRACKER.md
docs/adrs/ADR-NNN-titulo-em-kebab-case.md   (5 a 8 arquivos)
```

Cada documento responde a uma pergunta diferente. Se um conteúdo aparece duplicado entre documentos, ele está no lugar errado. Nesse caso, mantenha o conteúdo onde ele pertence e, nos demais, use um link.

| Documento | Altura | Pergunta | Não deve conter |
|---|---|---|---|
| PRD | Produto / negócio | Por que e o quê? | Detalhes de implementação, nomes de tabelas, código |
| RFC | Arquitetura | O que propomos, quais alternativas, o que está em aberto? | Payloads completos, matriz de erros, passo a passo de implementação |
| ADR | Decisão pontual | Por que decidimos exatamente assim? | Mais de uma decisão por arquivo |
| FDD | Implementação | Como construir, em detalhe? | Justificativa de negócio (isso é link para o PRD) |
| TRACKER | Transversal | De onde veio cada item? | Conteúdo novo que não está nos outros documentos |

## 5. Requisitos por documento

### 5.1 ADRs (`docs/adrs/`)

- Escreva entre 5 e 8 arquivos com nome `ADR-NNN-titulo-em-kebab-case.md`, numerados a partir de `ADR-001`.
- Use o formato MADR, com no mínimo estas seções: **Status**, **Contexto**, **Decisão**, **Alternativas Consideradas** (pelo menos 1, real ou plausível) e **Consequências** (positivas e negativas, com o trade-off explícito).
- O conjunto precisa cobrir pelo menos 5 destas 6 decisões:
  1. Padrão Outbox no MySQL
  2. Política de retry com backoff e DLQ
  3. Autenticação HMAC-SHA256 com secret por endpoint
  4. Garantia at-least-once com `X-Event-Id`
  5. Worker em processo separado, em polling
  6. Reuso dos padrões existentes do projeto
- Pelo menos 1 ADR deve citar arquivos, módulos ou classes reais do código.
- Cada ADR cita, em Contexto ou Decisão, os timestamps da transcrição que sustentam a decisão.

#### Template de ADR

Variante do formato do agente `adr-generator` do plugin `adrs-management` (FullCycle). Os títulos das seções foram ajustados para coincidir com os nomes exigidos pelo critério de aceite.

```markdown
# ADR-NNN: Título da decisão

**Status:** Aceito
**Data:** DD-MM-AAAA
**ADRs Relacionados:** [ADR-NNN: Título](./ADR-NNN-titulo.md) (opcional; preenchido no passo de vinculação)

## Status

Aceito. Uma frase dizendo onde a decisão foi fechada, com a fonte.

## Contexto e Declaração do Problema

2 a 3 parágrafos (até cerca de 300 palavras), com citações inline da fonte.

## Direcionadores da Decisão

- **DRV-01**: uma frase por bullet, com a fonte. Use de 4 a 6 bullets.

## Alternativas Consideradas

1. **ALT-01**: alternativa escolhida
2. **ALT-02**: alternativa descartada, com a fonte
3. **ALT-03**: opcional (no máximo 3)

## Decisão

"Alternativa escolhida: ALT-01, porque…". Use 1 a 2 parágrafos, com a fonte.

## Prós e Contras das Alternativas

### ALT-01 — nome
- Prós e contras: de 3 a 4 bullets por alternativa.

## Consequências

2 a 3 parágrafos: positivas, negativas e o trade-off explícito. Use os IDs CON-01, CON-02…

## Referências

**Transcrição:** lista de `[hh:mm] Nome`.
**Código:** de 0 a 5 caminhos reais, no formato `caminho/arquivo.ext:linha`.
```

Regras (herdadas do plugin):

- Cada ADR tem de 100 a 250 linhas e trata de uma única decisão.
- Não podem aparecer blocos de código, nomes de classe, método ou tabela, nem endpoints no texto. Esses detalhes ficam no FDD; arquivos de código só aparecem em **Referências**. **Exceção:** quando a própria decisão é sobre reusar um elemento existente (por exemplo, o ADR-006), o texto pode nomear esse elemento (`AppError`, Pino), porque ele é o objeto da decisão.
- Não use seções extras, campos extras no cabeçalho nem sugestões de trabalho futuro.
- Não use `[NEEDS INPUT]`. Lacunas viram links para as questões em aberto do RFC.
- As relações entre ADRs (**Depende de**, **Relacionado a**, **Substitui**) são adicionadas num passo final de vinculação, como no `/adr-link`, depois que todos os ADRs existirem. Assim nenhum link aponta para um arquivo que ainda não existe.
- **IDs locais** (`DRV-NN`, `ALT-NN`, `DEC-NN` para os desdobramentos da decisão, `CON-NN` e `REF-NN` para as referências de código) aparecem em negrito no ADR e no tracker com o prefixo do ADR. Por exemplo, `ADR-001-ALT-02`.

### 5.2 RFC (`docs/RFC.md`)

- Concisão: 2 a 4 páginas. Fala em decisão, não em implementação.
- Seções obrigatórias: Metadados (autor, status, data e revisores, que são os participantes da reunião), Resumo executivo (TL;DR), Contexto e problema, Proposta técnica (visão geral), Alternativas consideradas, Questões em aberto, Impacto e riscos, Decisões relacionadas.
- Liste pelo menos 2 alternativas **realmente discutidas e descartadas** na reunião, cada uma com o trade-off que levou ao descarte.
- Liste pelo menos 2 questões em aberto **levantadas na reunião** e não decididas ou adiadas.
- Inclua links relativos para pelo menos 2 ADRs, por exemplo `[ADR-001](adrs/ADR-001-....md)`.

### 5.3 FDD (`docs/FDD.md`)

- Seções obrigatórias: Contexto e motivação técnica, Objetivos técnicos, Escopo e exclusões, Fluxos detalhados (criação do evento na outbox, processamento pelo worker, retry, DLQ), Contratos públicos, Matriz de erros, Estratégias de resiliência (timeouts, retries, backoff, fallback), Observabilidade (métricas, logs e tracing), Dependências e compatibilidade, Critérios de aceite técnicos, Riscos e mitigação, e **Integração com o sistema existente**.
- **Contratos públicos**: pelo menos 4 endpoints HTTP, cada um com request e response de exemplo, headers e status codes. Siga o envelope de resposta, a validação e a autenticação que já existem no código.
- **Matriz de erros**: todos os códigos com prefixo `WEBHOOK_`. Mostre como eles se encaixam nas classes de erro existentes.
- **Integração com o sistema existente**: pelo menos 4 caminhos de arquivo reais, cada um com a descrição de como o módulo de webhooks se integra a ele (por exemplo, a extensão de `changeStatus` e o reuso das classes de erro e do logger).
- Valores numéricos (timeouts, tentativas, intervalos, limites) só entram se tiverem origem na transcrição. Sem origem, registre como questão em aberto.

### 5.4 PRD (`docs/PRD.md`)

- Seções obrigatórias: Resumo e contexto, Problema e motivação, Público-alvo e cenários de uso, Objetivos e métricas de sucesso, Escopo (incluso e fora de escopo), Requisitos funcionais, Requisitos não funcionais, Decisões e trade-offs principais, Dependências, Riscos e mitigação, Critérios de aceitação, Estratégia de testes e validação.
- Pelo menos 8 requisitos funcionais vindos da reunião, com IDs (`PRD-FR-01`...).
- Pelo menos 1 objetivo com métrica e meta quantitativa, com a origem da meta indicada.
- "Fora de escopo" com pelo menos 2 itens descartados ou adiados na reunião.
- Pelo menos 2 riscos com probabilidade, impacto e mitigação.
- Em "Decisões e trade-offs", resuma e aponte para os ADRs. Não reescreva os ADRs.

### 5.5 Tracker (`docs/TRACKER.md`)

Use exatamente este formato de tabela:

```markdown
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | ... | TRANSCRICAO | [09:02] Marcos |
| FDD-INT-01 | docs/FDD.md | Integração | ... | CODIGO | src/modules/orders/order.service.ts |
```

- **Fonte**: apenas `TRANSCRICAO` ou `CODIGO`.
- **Localização**: `[hh:mm] Nome` para a transcrição e o caminho real do arquivo para o código. Se um item tiver mais de uma origem, use uma linha por origem ou separe as origens com `;`.
- Metas de cobertura:
  - pelo menos 80% dos itens identificáveis dos documentos têm uma linha no tracker;
  - pelo menos 70% das linhas têm Fonte `TRANSCRICAO` com timestamp válido;
  - pelo menos 5 linhas têm Fonte `CODIGO` com caminho real.
- Os IDs do tracker são os mesmos usados nos documentos.
- Se um item não tem origem que possa ser registrada no tracker, remova o item ou reescreva-o. O tracker é a defesa contra alucinação.

### 5.6 README (`README.md`)

Substitua o enunciado pelo relato do processo, com estas seções: Sobre o desafio, Ferramentas de IA utilizadas, Workflow adotado, Prompts customizados (pelo menos 2, em blocos de código), Iterações e ajustes (pelo menos 2 correções concretas e o número de iterações principais) e Como navegar a entrega (caminhos e ordem de leitura). Opcionalmente, inclua um link para o enunciado original.

Use apenas fatos reais do processo. Não invente iterações, prompts ou ferramentas. Na dúvida, pergunte ao usuário.

## 6. Convenções

- **Idioma**: português do Brasil. Mantenha em inglês os termos técnicos consagrados (outbox, webhook, retry, backoff, DLQ, at-least-once, worker, polling) e os identificadores de código.
- **Formato**: Markdown. Use tabelas para matrizes e listas de requisitos e blocos de código com linguagem (`json`, `http`, `ts`) para contratos e exemplos.
- **IDs estáveis**: use prefixos por documento. Exemplos: `PRD-FR-NN`, `PRD-NFR-NN`, `PRD-OOS-NN`, `PRD-RISK-NN`, `RFC-ALT-NN`, `RFC-QA-NN`, `FDD-FLOW-NN`, `FDD-CONTRATO-NN`, `FDD-ERR-NN`, `FDD-INT-NN`, `ADR-NNN`. Não renumere IDs depois que o tracker já os referencia.
- **Links**: relativos entre os documentos (`../TRANSCRICAO.md`, `adrs/ADR-001-...md`).
- **Citação inline**: depois de afirmações relevantes, indique a origem de forma curta, por exemplo _(fonte: [09:02] Marcos)_ ou _(fonte: `src/modules/orders/order.service.ts`)_.

## 7. Ordem de trabalho

1. **Exploração**: leia a transcrição inteira e mapeie o código (módulos, padrões de erro, logger, resposta HTTP, middlewares, máquina de estados, schema Prisma). Monte uma lista de itens classificados conforme a seção 3.
2. **ADRs**: escreva as decisões principais primeiro.
3. **RFC**: escreva a proposta em cima dos ADRs, com alternativas e questões em aberto.
4. **FDD**: escreva o detalhamento de implementação e a integração com o código.
5. **PRD**: consolide no nível de produto.
6. **Tracker**: preencha em paralelo ou ao final, varrendo os documentos prontos.
7. **README**: escreva por último, com o processo real.
8. **Revisão final**: confira a checklist da seção 8.

Trabalhe em ciclos de gerar, revisar criticamente e corrigir. Prefira entregar um documento por vez para revisão do usuário em vez do pacote inteiro de uma só vez.

## 8. Checklist de verificação (antes de considerar concluído)

- [ ] Nenhum arquivo fora de `README.md`, `AGENTS.md` e `docs/` foi alterado (`git status`).
- [ ] Todo caminho de código citado existe (confira com `ls` ou `find`).
- [ ] Todo timestamp citado existe em `TRANSCRICAO.md` com o mesmo falante (confira com `grep`).
- [ ] Nenhum item descartado ou adiado aparece como requisito.
- [ ] Nenhum documento contradiz outro nem contradiz a transcrição ou o código.
- [ ] O RFC não repete o detalhamento do FDD, e o PRD não repete os ADRs.
- [ ] Todos os critérios mínimos das seções 5.1 a 5.6 foram atendidos (contagens de RFs, endpoints, ADRs, alternativas, questões em aberto, riscos, linhas `CODIGO` e percentuais do tracker).
