# Design Docs com IA: Sistema de Webhooks de Notificação de Pedidos

Entrega do desafio do módulo **Design Docs com IA** do MBA em Engenharia de Software com IA (FullCycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

O ponto de partida é a transcrição de uma reunião técnica de cerca de 55 minutos ([`TRANSCRICAO.md`](TRANSCRICAO.md)). Nela, tech lead, PM, dois engenheiros e a engenheira de segurança decidem como um OMS (Order Management System) em produção vai notificar clientes B2B por webhook quando o status de um pedido mudar. Nada dessa reunião tinha sido registrado. A tarefa foi transformar a conversa e o código existente (Node.js, Express, Prisma e MySQL) num pacote de design docs que permita ao time começar a implementação: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade.

O trabalho é só de documentação, com duas regras que guiaram todo o processo:

- o código da aplicação não podia ser alterado;
- nada podia ser inventado: cada requisito, decisão, número ou risco precisava apontar para um trecho da transcrição (`[hh:mm] Nome`) ou para um arquivo real do código.

O papel da IA foi produzir. O meu foi definir as regras, revisar cada documento e decidir os pontos ambíguos.

## Ferramentas de IA utilizadas

| Ferramenta | Papel no processo |
|---|---|
| **Claude Code** (modelo Claude Opus 5.5), no terminal | Ferramenta principal. Fez a leitura da transcrição e do código, o inventário, a redação de todos os documentos e as validações automáticas por script: timestamps, links, caminhos de arquivo e cobertura do tracker. Também fez os commits por etapa |
| **`AGENTS.md`** (instruções do repositório para o agente) | Escrito no início com a IA. Define as restrições absolutas, as fontes de verdade, a fronteira de cada documento, a convenção de IDs, a ordem de trabalho e a checklist final. O agente lê esse arquivo em toda sessão |
| **Plugin `adrs-management`** (FullCycle) | Forneceu o formato dos ADRs, que é o modelo do agente `adr-generator` (MADR com direcionadores, alternativas, prós e contras e consequências), e o processo de vinculação entre ADRs do `/adr-link`. As etapas `/adr-map` e `/adr-identify` não foram usadas, porque servem para extrair decisões de código já construído, e aqui as decisões vinham da reunião |
| **Plugin `diagrams-generator`** (FullCycle) | Consultado antes do FDD. Não gera o FDD, mas o agente `mermaid-diagram-generator` mostra o que um FDD precisa ter para virar diagrama: fluxos externos, processos internos, variações e contratos. Isso orientou a estrutura dos fluxos, e os diagramas Mermaid foram escritos direto no FDD |
| **Prompts de entrevista do curso** (FDD e PRD) | Base de estrutura do FDD e do PRD: esqueleto de seções, regra de marcar hipóteses e proibição de travessões. Foram adaptados para gerar o documento a partir das fontes, em vez de entrevistar o usuário (ver "Prompts customizados") |

## Workflow adotado

1. **Regras antes do conteúdo.** Primeiro escrevi o `AGENTS.md` com a IA, para fixar o que ela não podia fazer: mexer no código, inventar ou citar arquivos inexistentes. Também alinhei a convenção de nomes do `docs/adrs/README.md` ao formato exigido.
2. **Exploração.** A IA leu a transcrição inteira e mapeou o código. O resultado foi o [`docs/_inventario.md`](docs/_inventario.md), um documento de trabalho com:
   - 11 decisões, 16 requisitos funcionais, 13 não funcionais e 13 itens fora de escopo;
   - 12 questões em aberto;
   - 22 pontos de integração com o código;
   - os pontos de atenção, como o prazo citado de duas formas e o evento de criação de pedido não discutido.

   Todos os documentos seguintes foram escritos a partir desse inventário.
3. **Um documento por vez, na ordem do enunciado:** ADRs, depois RFC, FDD e PRD. Cada um foi gerado, validado por script, revisado por mim e só então commitado. A IA não avançava para o próximo documento sem a minha confirmação.
4. **Tracker em paralelo.** A cada documento, as linhas correspondentes entraram no [`docs/TRACKER.md`](docs/TRACKER.md). Em toda etapa a IA conferiu que cada ID do documento tem linha no tracker, que cada timestamp existe na transcrição com o mesmo falante e que cada caminho de código existe no repositório.
5. **Vinculação.** Depois dos 7 ADRs, um passo próprio adicionou as relações "Depende de" e "Relacionado a" entre eles. Quando o RFC ficou pronto, as lacunas citadas nos ADRs viraram links para as questões em aberto do RFC.
6. **Commits por etapa** numa branch própria (`docs/design-docs-webhooks`), para manter o histórico de cada iteração.

## Prompts customizados

**1. Instrução inicial para criar o `AGENTS.md`.** Restringe o agente ao trabalho documental. Pedido original, resumido aos trechos principais:

```text
Crie o AGENTS.md com diretrizes para a produção da documentação.
Não serão realizadas alterações no código. Sendo assim, não é necessário
adicionar no arquivo diretivas de linguagem ou scripts relacionados ao projeto.
Você não deve mexer no código da aplicação (src/, prisma/, tests/, configurações).
Toda informação registrada nos documentos deve ser rastreável à transcrição ou ao
código fonte da aplicação. Não é permitido inventar requisitos, decisões ou
restrições sem origem identificável.
```

Ele gerou a seção de restrições absolutas do `AGENTS.md`, que ficou assim:

```markdown
## 2. Restrições absolutas

1. Não altere código nem configuração. [...]
2. Não altere TRANSCRICAO.md.
3. Não invente nada. Todo requisito, decisão, restrição, métrica, risco ou número
   precisa ter origem identificável na transcrição (timestamp + falante) ou no
   código (caminho de arquivo real). Se não houver origem, não escreva. Se a
   informação fizer falta, registre como questão em aberto ou pergunte ao usuário.
4. Não cite arquivos que não existem. [...]
5. Não promova itens descartados ou adiados a requisito. [...]
```

**2. Pesquisa das skills antes de escrever.** Usei esse tipo de prompt antes dos ADRs e antes do FDD, para que a IA seguisse os padrões do curso em vez de um formato próprio. Texto original, só com a digitação corrigida:

```text
Antes de iniciar com as ADRs, verifique se você tem acesso às skills relacionadas
a ADRs. Elas mostram um padrão que devemos seguir.
```

```text
Antes de iniciar, verifique o que temos em termos de skill sobre o FDD.
Há algum esqueleto do documento ou algo que possa ajudar?
```

**3. Template de ADR adaptado do plugin.** Registrado no `AGENTS.md` (seção 5.1). Os títulos foram ajustados para coincidir com as seções exigidas no critério de aceite, e as regras do plugin foram mantidas:

```markdown
## Status
## Contexto e Declaração do Problema
## Direcionadores da Decisão        (DRV-01..06, com fonte)
## Alternativas Consideradas        (ALT-01 escolhida; ALT-02/03 descartadas, com fonte)
## Decisão                          ("Alternativa escolhida: ALT-01, porque...", DEC-NN)
## Prós e Contras das Alternativas
## Consequências                    (CON-NN positivas, negativas e trade-off explícito)
## Referências                      (Transcrição [hh:mm] Nome; Código caminho:linha)

Regras: uma decisão por ADR; sem nomes de classe, tabela ou endpoint no texto
(exceto quando a decisão é reusar o elemento); sem [NEEDS INPUT] (lacunas viram
links para as questões em aberto do RFC); relações entre ADRs só no passo final
de vinculação.
```

**4. Verificação dos critérios de aceite.** Colei a checklist do enunciado junto com o pedido de vinculação, para a IA conferir cada item com script e não apenas declarar que estava pronto. A checklist abaixo está resumida:

```text
Faça a vinculação e o commit dos ADRs. Verifique se os seguintes pontos foram contemplados:
- Pasta docs/adrs/ contém entre 5 e 8 arquivos no formato ADR-NNN-titulo-em-kebab-case.md
- Cada ADR contém as seções Status, Contexto, Decisão, Alternativas Consideradas, Consequências
- O conjunto cobre pelo menos 5 das 6 decisões principais listadas no requisito 4
- Pelo menos 1 ADR referencia explicitamente arquivos, módulos ou classes do código base
- Tracker: pelo menos 80% dos itens com linha; pelo menos 70% das linhas com TRANSCRICAO
  e timestamp válido; pelo menos 5 linhas CODIGO com caminho real
```

**5. Prompts do curso para FDD e PRD, adaptados.** Os dois foram escritos para uma entrevista, com uma pergunta por vez. Como as respostas já estavam na transcrição e no código, a adaptação manteve o esqueleto de saída e as regras de estilo e trocou a entrevista pelas fontes. As regras abaixo consolidam o que foi combinado nas mensagens que acompanharam cada prompt:

```text
Use o prompt do curso como base [esqueleto de FDD/PRD colado na íntegra], com estas adaptações:
- as respostas da "entrevista" vêm da TRANSCRICAO.md e do código, sempre com a fonte;
- mantenha o esqueleto, mas acrescente as seções obrigatórias do desafio
  (Matriz de erros, Estratégias de resiliência, Integração com o sistema existente);
- o que a reunião não decidiu vira hipótese marcada e ligada a uma questão em aberto do RFC;
- não use os "defaults inteligentes" sem origem (p95 150 ms, 99.9%);
- não use travessões.
```

## Iterações e ajustes

Foram **6 iterações principais**, uma por etapa:

1. `AGENTS.md` e exploração;
2. 7 ADRs e vinculação;
3. RFC;
4. FDD, em duas rodadas;
5. PRD;
6. este README.

Cada uma seguiu o ciclo gerar, validar por script, revisar e corrigir, antes do commit. Os principais momentos em que a IA errou, ficou superficial ou precisou de uma decisão minha:

- **Regra contraditória no `AGENTS.md`.** Uma frase dizia que o padrão de nomes `0001-...` do `docs/adrs/README.md` não valia, mas o README já tinha sido alinhado ao formato `ADR-NNN-...`. Pedi a remoção da frase antes de começar os ADRs.
- **Pipeline do plugin inadequado ao caso.** O `adrs-management` foi pensado para descobrir decisões em código existente (`/adr-map` e `/adr-identify`), mas aqui as decisões vinham de uma reunião sobre uma feature ainda não construída. Decidimos usar só o formato do gerador e o processo de vinculação.
- **Caminho de código no corpo do ADR.** O ADR-002 citava um arquivo no texto da decisão, o que viola a regra do template (código só em "Referências"). A frase foi corrigida.
- **IDs que só existiam no tracker.** Na primeira versão, os desdobramentos de decisão (`DEC`) e as referências de código (`REF`) tinham linha no tracker, mas não estavam marcados nos ADRs. Eles foram marcados em negrito em cada ADR, e a convenção foi registrada no `AGENTS.md`.
- **Ambiguidade das "5 tentativas".** A reunião fala em "5 tentativas", mas lista 5 intervalos de backoff (1m, 5m, 30m, 2h e 12h). A IA apontou a contradição em vez de escolher sozinha. Aprovei a interpretação "1 envio inicial + 5 reenvios", que ficou registrada como questão a confirmar (`RFC-QA-14`).
- **Afirmação sem fonte no RFC.** O texto dizia que a entrega falha quando "o cliente responde com erro". A reunião só definiu o timeout de 10s, então a frase foi reescrita e o ponto virou a questão em aberto `RFC-QA-08`.
- **Hipóteses ligadas a questões erradas no FDD.** Três hipóteses apontavam para questões do RFC que não tratavam delas. Elas passaram a indicar "não discutido; levar à sessão de revisão do design".
- **Arquivos novos citados no FDD.** O FDD listava arquivos que ainda não existem, como a entry-point do worker e os arquivos do módulo. Isso conflitava com o critério "nenhum arquivo de código mencionado é inexistente". Optei por descrever esses componentes pela responsabilidade, sem caminho.
- **Tensão entre duas falas sobre erro de validação.** Sofia queria a regra de HTTPS "no schema Zod", mas o middleware existente sempre devolve `VALIDATION_ERROR`, enquanto Larissa pediu o prefixo `WEBHOOK_` "pra tudo do módulo". A IA explicitou o conflito, e mantive a proposta: o schema Zod é do módulo, e o erro devolvido é `WEBHOOK_INVALID_URL`.
- **Esqueletos do curso e seções do desafio.** Os prompts de FDD e PRD do curso não têm todas as seções exigidas no enunciado, por exemplo "Integração com o sistema existente" e "Problema e motivação". Essas seções foram acrescentadas sem descartar o esqueleto.
- **Metas inventadas evitadas.** O prompt de PRD sugere defaults como p95 de 150 ms e 99.9% de disponibilidade. Eles foram recusados por não terem origem na reunião. O PRD registra que a reunião não definiu meta numérica de disponibilidade.

## Como navegar a entrega

Ordem sugerida de leitura, do porquê para o como:

| # | Documento | O que responde |
|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que a feature existe, para quem, o que precisa fazer e como saber que está pronta |
| 2 | [`docs/RFC.md`](docs/RFC.md) | A proposta técnica, as alternativas descartadas na reunião e as questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/) | Uma decisão por arquivo, com contexto, alternativas e consequências |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e integração com o código |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | A origem de cada item dos documentos, na transcrição ou no código |

Os ADRs:

- [ADR-001: Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker separado com polling](docs/adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007: Payload como snapshot na inserção](docs/adrs/ADR-007-payload-como-snapshot-na-insercao.md)

Material de apoio:

- [`TRANSCRICAO.md`](TRANSCRICAO.md): a reunião, fonte primária, sem alterações.
- [`docs/_inventario.md`](docs/_inventario.md): inventário da exploração, com a classificação de cada item da reunião e o mapa de integração com o código. É a base de todos os documentos.
- [`AGENTS.md`](AGENTS.md): as regras dadas ao agente de IA durante a produção.

Para conferir a rastreabilidade de um item, procure o ID dele (por exemplo `PRD-FR-08` ou `ADR-003-ALT-02`) no [`docs/TRACKER.md`](docs/TRACKER.md) e siga o timestamp até a [`TRANSCRICAO.md`](TRANSCRICAO.md) ou o caminho até o arquivo de código.
