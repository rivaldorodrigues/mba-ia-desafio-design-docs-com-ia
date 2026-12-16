# ADR-002: Worker em processo separado, com polling de 2 segundos

**Status:** Aceito  
**Data:** 15-12-2026  
**Depende de:** [ADR-001: Padrão Outbox no MySQL para registrar eventos de mudança de status](./ADR-001-outbox-no-mysql.md)  
**Relacionado a:** [ADR-003: Retry com backoff exponencial limitado e Dead Letter Queue em tabela separada](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

## Status

Aceito. A decisão foi registrada na reunião técnica: "Worker em polling, 2s. [...] Aceitamos." _(fonte: [09:10] Larissa)_. O requisito de processo separado foi acrescentado logo em seguida _(fonte: [09:11] Diego; [09:11] Larissa)_ e reconfirmado no resumo final _(fonte: [09:48] Larissa)_.

## Contexto e Declaração do Problema

Com o padrão Outbox no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), cada mudança de status grava um evento pendente no banco, dentro da mesma transação. Falta decidir quem lê esses eventos e envia as chamadas HTTP aos clientes, e como esse consumidor fica sabendo que há trabalho a fazer _(fonte: [09:08] Larissa)_. A meta de negócio é notificar em menos de 10 segundos _(fonte: [09:02] Marcos)_.

O MySQL não tem um mecanismo nativo de notificação a processos externos, equivalente ao NOTIFY/LISTEN do Postgres. Triggers de banco só executam SQL, então avisar um processo externo exigiria improvisos como escrever em arquivo ou chamar um endpoint _(fonte: [09:09] Diego)_.

Há também a questão de onde o consumidor roda. Hoje a aplicação tem um único ponto de entrada, o servidor HTTP da API. Um consumidor embutido nesse processo seria interrompido a cada reinício da API _(fonte: [09:11] Diego)_.

## Direcionadores da Decisão

- **DRV-01**: A entrega deve ocorrer em menos de 10 segundos após a mudança de status _(fonte: [09:02] Marcos)_.
- **DRV-02**: O consumo não pode depender do ciclo de vida da API: se a API reiniciar, a entrega não pode parar _(fonte: [09:11] Diego)_.
- **DRV-03**: Usar o mesmo banco e a mesma stack, sem infraestrutura nova _(fonte: [09:11] Bruno; [09:11] Diego)_.
- **DRV-04**: Evitar mecanismos improvisados de notificação, já que o MySQL não oferece um nativo _(fonte: [09:09] Diego)_.
- **DRV-05**: Os eventos de um mesmo pedido devem chegar ao cliente na ordem em que ocorreram _(fonte: [09:12] Larissa; [09:12] Diego)_.

## Alternativas Consideradas

1. **ALT-01**: Worker em processo separado, com polling. Um processo Node independente, com ponto de entrada próprio, lê os eventos pendentes mais antigos a cada 2 segundos _(fonte: [09:09] Diego; [09:11] Diego; [09:11] Larissa)_.
2. **ALT-02**: Consumo reativo via trigger do MySQL, em que o banco avisaria o worker a cada novo evento _(fonte: [09:09] Bruno)_.
3. **ALT-03**: Worker no mesmo processo da API, rodando junto com o servidor HTTP _(fonte: [09:11] Diego)_.

## Decisão

Alternativa escolhida: **ALT-01, worker em processo separado com polling de 2 segundos**. O polling cumpre a meta de menos de 10 segundos com folga e não depende de recursos que o MySQL não tem _(fonte: [09:09] Diego; [09:10] Marcos)_. O processo separado garante que a entrega continue mesmo quando a API reinicia _(fonte: [09:11] Diego)_.

**DEC-01:** O worker é um novo ponto de entrada da aplicação, análogo ao da API e com script próprio de execução _(fonte: [09:11] Larissa; [09:28] Bruno)_. A regra de processamento fica dentro do módulo de webhooks; o ponto de entrada só inicia o loop _(fonte: [09:28] Bruno)_.

**DEC-02:** O worker usa o mesmo banco, a mesma configuração de conexão e a mesma stack, mas com uma instância própria do cliente de banco, porque essa instância é por processo _(fonte: [09:11] Bruno; [09:30] Bruno)_.

**DEC-03:** A operação é feita com **um único worker**, processando os eventos em ordem de criação. A ordem fica garantida apenas por pedido e só enquanto houver um único worker. A ordem global não é garantida, e isso foi aceito como limitação conhecida _(fonte: [09:12] Diego; [09:13] Larissa; [09:14] Marcos)_.

## Prós e Contras das Alternativas

### ALT-01 — Worker separado com polling

- Pró: simples, sem dependência de recurso que o banco não oferece _(fonte: [09:09] Diego)_.
- Pró: o ciclo de vida é independente da API, então reinícios da API não interrompem as entregas _(fonte: [09:11] Diego)_.
- Contra: o intervalo de polling soma até cerca de 2 segundos de latência, aceita explicitamente pelo time _(fonte: [09:10] Larissa)_.
- Contra: passa a existir um segundo processo para implantar e operar _(fonte: [09:11] Larissa)_.

### ALT-02 — Trigger do MySQL

- Pró: seria mais reativo, sem a espera do intervalo de polling _(fonte: [09:09] Bruno)_.
- Contra: triggers do MySQL só executam SQL e não notificam processos externos _(fonte: [09:09] Diego)_.
- Contra: exigiria improvisos (escrever em arquivo, chamar um endpoint), considerados "esquisitos" _(fonte: [09:09] Diego)_.

### ALT-03 — Worker no processo da API

- Pró: nenhum processo adicional para implantar.
- Contra: um reinício da API derruba o worker junto _(fonte: [09:11] Diego)_.
- Contra: foi descartado na reunião ("Só não pode ser o mesmo processo") _(fonte: [09:11] Diego)_.

## Consequências

**CON-01 (positiva):** Entrega e API ficam desacopladas em tempo de execução. A latência fica previsível, no máximo cerca de 2 segundos por causa do polling, dentro da meta de 10 segundos. Nenhum componente de infraestrutura novo é introduzido: o worker reaproveita o banco, a configuração e o padrão de inicialização já usados pela API _(fonte: [09:09] Diego; [09:10] Larissa; [09:11] Diego)_.

**CON-02 (negativa):** O banco passa a receber uma consulta periódica, mesmo quando não há eventos. Também surge um segundo processo com a própria conexão ao banco, que precisa ser implantado e monitorado. Por fim, enquanto houver um único worker, toda a vazão de entrega depende dele. Escalar para vários workers quebra a garantia de ordem por pedido. Particionar por pedido ou usar lock pessimista foram citados como caminhos possíveis, mas tratados como "problema do futuro" e registrados como questão em aberto ([RFC-QA-03](../RFC.md#questões-em-aberto)) _(fonte: [09:12] Diego; [09:13] Bruno; [09:13] Diego; [09:30] Bruno)_.

**CON-03 (trade-off):** O time troca reatividade imediata e escalabilidade horizontal por simplicidade, ausência de infraestrutura nova e ordem por pedido. A troca é aceitável porque os clientes não pediram ordem global, só querem saber quando cada pedido mudou, e porque 2 segundos ficam bem abaixo do limite que eles consideram "tempo real" _(fonte: [09:02] Marcos; [09:10] Marcos; [09:14] Marcos)_.

## Referências

**Transcrição:** [09:02] Marcos; [09:08] Larissa; [09:09] Diego; [09:09] Bruno; [09:10] Marcos; [09:10] Larissa; [09:11] Diego; [09:11] Larissa; [09:11] Bruno; [09:12] Larissa; [09:12] Diego; [09:13] Bruno; [09:13] Diego; [09:13] Larissa; [09:14] Marcos; [09:28] Bruno; [09:30] Bruno; [09:48] Larissa.

**Código:**

- **REF-01** `src/server.ts:6`: ponto de entrada atual da API, modelo para o novo ponto de entrada do worker.
- **REF-01** `src/server.ts:13`: encerramento gracioso (sinais e desconexão do banco), padrão a replicar no worker.
- **REF-02** `src/config/database.ts:4`: fábrica do cliente de banco, usada para criar a instância própria do worker.
- **REF-03** `src/config/env.ts:7`: configuração da conexão compartilhada entre a API e o worker.
- **REF-04** `package.json:10`: scripts de execução; o worker ganha um script próprio.
