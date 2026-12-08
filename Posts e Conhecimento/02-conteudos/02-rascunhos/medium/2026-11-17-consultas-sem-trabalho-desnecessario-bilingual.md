🇧🇷 Português

# Como investigar consultas que fazem trabalho desnecessário

*Um roteiro para localizar leituras custosas, entender a causa no SQL e escolher ajustes que preservem o resultado funcional.*

Uma consulta pode retornar os registros esperados e ainda consumir recursos além do necessário. Para investigar esse tipo de problema, siga a evidência da requisição até o banco: localize as operações demoradas, examine o SQL e o plano, avalie a cardinalidade intermediária e confirme se os filtros correspondem ao formato dos dados.

Esse roteiro é útil quando a aplicação apresenta latência ou pressão no banco, mas a regra de negócio parece correta. Ele não pressupõe que a causa seja um índice ausente. A investigação deve identificar qual trabalho é feito, por que ocorre e se a correção mantém os mesmos resultados.

## 1. Use rastreamento para localizar a leitura

Telemetria é a coleta de sinais sobre o funcionamento de uma aplicação. Ela pode incluir métricas, logs e rastreamentos. Métricas mostram tendências agregadas, logs registram eventos e rastreamentos mostram o caminho de uma requisição ou mensagem entre serviços.

No rastreamento distribuído, cada unidade de trabalho é registrada como um *span*. Uma requisição forma um rastreamento (*trace*) composto por spans relacionados, como receber uma mensagem, chamar outro serviço e executar uma consulta. Um span costuma registrar duração e contexto da operação; por isso, spans de banco ajudam a localizar quanto tempo foi gasto em consultas dentro do fluxo.

Filtre esses spans de banco pelo limiar operacional definido pela equipe. Agrupe-os por consulta, rota ou tipo de mensagem para identificar os caminhos frequentes e os que concentram tempo. Compare a duração total da requisição com a parcela atribuída ao banco. Se as consultas explicarem pouco da latência, otimizar SQL pode não tratar o problema principal.

O rastreamento aponta onde investigar; não explica sozinho a causa. Para cada leitura relevante, reúna o SQL gerado pelo ORM, o plano de execução e os parâmetros representativos. Em seguida, verifique quantas linhas são lidas e quantas são produzidas antes da materialização. A diferença entre esses números pode revelar trabalho que a aplicação descarta depois.

## 2. Procure multiplicação entre coleções

Uma consulta que inclui uma coleção relacionada pode ser adequada. O risco muda quando a mesma consulta raiz inclui duas coleções independentes.

Para visualizar o mecanismo, considere uma entidade de domínio chamada `Contrato`, relacionada a duas coleções independentes: serviços e empresas associadas. `Contrato` é o nome usado neste exemplo; isso não afirma que exista uma tabela física com esse nome. O ponto relevante é a consulta raiz carregar as duas coleções.

Se houver `S` serviços e `E` empresas associadas, uma junção pode gerar até `S × E` combinações intermediárias para essa entidade. Com quatro serviços e três empresas, por exemplo, a consulta pode produzir doze combinações antes de o ORM reconstruir os objetos. A cardinalidade real depende das relações e do SQL gerado.

No plano e no SQL, compare as linhas estimadas e observadas nas junções. Verifique se cada serviço é repetido para cada empresa e se essas repetições existem apenas para transportar as duas coleções no mesmo resultado. Dados de teste pequenos podem esconder o custo: aumente a quantidade de itens relacionados e observe como o número de linhas cresce.

Quando a multiplicação for confirmada e as coleções precisarem ser carregadas, `AsSplitQuery()` pode orientar o ORM a emitir consultas separadas para a raiz e para cada coleção. Isso evita a combinação entre dimensões independentes, mas pode aumentar o número de viagens ao banco e exige atenção à consistência dos dados entre consultas. Compare a forma e o custo total de ambas as alternativas no contexto real.

Não divida toda consulta que contém `Include`. Uma única coleção não cria, por si só, a multiplicação entre coleções. Use a forma do SQL e a cardinalidade medida como critério.

## 3. Verifique filtros que aplicam funções às colunas

Observe se o filtro transforma a coluna antes da comparação. Um exemplo é aplicar `UPPER` ou `ToUpper` à coluna e ao parâmetro para comparar valores sem distinguir maiúsculas de minúsculas.

A função pode atender a uma necessidade de consistência, mas também pode impedir que o banco use um índice comum como uma busca direta. O efeito depende do banco, do índice e do plano: confirme a operação escolhida pelo otimizador em vez de presumir que toda função inutiliza todo índice.

Se os valores puderem ser normalizados na entrada, defina a convenção na fronteira de escrita e aplique-a aos dados existentes. Depois, compare a coluna armazenada com um parâmetro normalizado, sem transformar a coluna durante a leitura. Valide registros antigos, regras de comparação e unicidade antes de retirar a transformação. Sem uma convenção consistente, a consulta pode ficar mais rápida e deixar de encontrar correspondências válidas.

## 4. Meça a concorrência junto com o custo de cada consulta

Uma consulta mais eficiente ainda pode pressionar o banco quando muitas mensagens a executam ao mesmo tempo. A concorrência multiplica conexões, CPU, I/O e memória usados no mesmo intervalo.

Ajuste limites de prefetch e de mensagens simultâneas com base em vazão necessária, backlog, latência e recursos do banco. Observe esses sinais antes e depois da mudança. Menos concorrência pode reduzir picos de carga, mas também pode aumentar o tempo para esvaziar a fila. O ajuste busca equilíbrio para aquela capacidade e aquele padrão de tráfego; não é uma regra universal.

## 5. Preserve o comportamento ao otimizar

Antes de alterar a consulta, registre os critérios que definem a elegibilidade: tenant, status, método de verificação, unidade de produto e empresa associada, quando fizerem parte do fluxo. Depois da alteração, compare os identificadores e as relações retornadas nos mesmos cenários funcionais.

Avalie separadamente a forma da leitura e o resultado da regra de negócio. O SQL deve evitar trabalho intermediário que não seja necessário, enquanto a aplicação continua retornando os mesmos contratos elegíveis. Inclua cenários com coleções vazias, coleções maiores e dados com diferentes formatos de capitalização quando isso fizer parte do contrato.

## Uma sequência reutilizável

A investigação pode ser resumida em cinco perguntas:

1. Qual span de banco concentra tempo relevante?
2. O que o SQL e o plano fazem com os dados?
3. As junções multiplicam linhas antes da materialização?
4. Os filtros transformam colunas que poderiam ser comparadas diretamente?
5. A mudança reduz o trabalho sem alterar os resultados funcionais?

As respostas ajudam a escolher entre separar o carregamento, alinhar a normalização dos dados ou ajustar a concorrência. Meça cada alteração no cenário correspondente e mantenha a solução apenas quando a evidência mostrar menos trabalho com comportamento equivalente.

*Nota de origem: este material parte de uma experiência técnica interna anonimizada. Identificadores e detalhes proprietários foram omitidos; os exemplos são explicativos e cada recomendação requer validação no banco e na aplicação em que for usada.*

----------------------------

🇺🇸 English

# How to investigate queries that do unnecessary work

*A practical sequence for locating costly reads, finding the cause in SQL, and choosing changes that preserve functional results.*

A query can return the expected records and still consume more resources than necessary. To investigate this kind of problem, follow the evidence from the request to the database: locate slow operations, inspect the SQL and execution plan, evaluate intermediate cardinality, and check whether filters match the way data is stored.

This sequence applies when an application shows latency or database pressure while its business rule appears correct. It does not assume that the cause is a missing index. The investigation should identify what work is happening, why it happens, and whether a proposed change returns the same results.

## 1. Use tracing to locate the read

Telemetry is the collection of signals about how an application is operating. It can include metrics, logs, and traces. Metrics show aggregated trends, logs record events, and traces show how a request or message moves across services.

In distributed tracing, each unit of work is recorded as a *span*. A request forms a *trace* made up of related spans, such as receiving a message, calling another service, and running a database query. A span commonly records an operation's duration and context, so database spans help locate how much time queries take within the overall flow.

Filter database spans using the operational threshold set by the team. Group them by query, route, or message type to identify frequent paths and cases that account for meaningful time. Compare total request duration with the portion attributed to the database. If queries explain little of the latency, SQL tuning may not address the main problem.

Tracing points to where to investigate; it does not explain the cause on its own. For each relevant read, collect the SQL generated by the ORM, the execution plan, and representative parameters. Then check how many rows are read and how many are produced before materialization. A gap between those numbers can reveal work that the application later discards.

## 2. Look for multiplication across collections

A query that includes one related collection can be appropriate. The risk changes when the same root query includes two independent collections.

To make the mechanism concrete, consider a domain entity called `Contract` with two independent collections: services and associated companies. `Contract` is the name used in this example; it does not claim that a physical table has that exact name. What matters is that the root query loads both collections.

If there are `S` services and `E` associated companies, a join can produce up to `S × E` intermediate combinations for that entity. With four services and three companies, for example, the query can produce twelve combinations before the ORM reconstructs the objects. Actual cardinality depends on the relationships and generated SQL.

In the plan and SQL, compare estimated and observed rows at each join. Check whether every service repeats for every company and whether those repetitions exist only to carry both collections in one result. Small test datasets can hide the cost: increase the number of related items and observe how the row count grows.

When multiplication is confirmed and both collections are needed, `AsSplitQuery()` can direct the ORM to issue separate queries for the root and each collection. This avoids combining independent dimensions, but may increase round trips and requires attention to data consistency across queries. Compare the shape and total cost of both options in the real context.

Do not split every query that contains an `Include`. A single collection does not, by itself, create cross-collection multiplication. Use generated SQL and measured cardinality as the criteria.

## 3. Check filters that apply functions to columns

Check whether a filter transforms a column before comparing it. One example is applying `UPPER` or `ToUpper` to both the column and parameter to compare values without case sensitivity.

The function may meet a consistency requirement, but it can also prevent the database from using a conventional index for a direct lookup. The effect depends on the database, index, and execution plan: verify the operation selected by the optimizer instead of assuming every function disables every index.

If values can be normalized on input, define the convention at the write boundary and apply it to existing data. Then compare the stored column with a normalized parameter without transforming the column during the read. Validate legacy records, comparison rules, and uniqueness before removing the transformation. Without a consistent convention, the query may become faster while missing valid matches.

## 4. Measure concurrency alongside per-query cost

Even a more efficient query can pressure the database when many messages run it at once. Concurrency multiplies connection, CPU, I/O, and memory use in the same interval.

Adjust prefetch and simultaneous-message limits based on required throughput, backlog, latency, and database resources. Observe these signals before and after the change. Lower concurrency may reduce load spikes, but it can also increase the time needed to drain a queue. The adjustment balances a specific capacity and traffic pattern; it is not a universal rule.

## 5. Preserve behavior while tuning

Before changing the query, record the eligibility criteria: tenant, status, verification method, product unit, and associated company when they are part of the flow. After the change, compare returned identifiers and relationships across the same functional scenarios.

Evaluate the read shape separately from the business rule result. SQL should avoid unnecessary intermediate work while the application continues to return the same eligible contracts. Include cases with empty collections, larger collections, and different capitalization formats when those are part of the contract.

## A reusable sequence

The investigation can be summarized in five questions:

1. Which database span accounts for meaningful time?
2. What do the SQL and execution plan do with the data?
3. Do joins multiply rows before materialization?
4. Do filters transform columns that could be compared directly?
5. Does the change reduce work without changing functional results?

The answers help choose between splitting the load, aligning data normalization, or adjusting concurrency. Measure each change in the relevant scenario and keep it only when evidence shows less work with equivalent behavior.

*Source note: this material draws on an anonymized internal technical experience. Identifiers and proprietary details have been omitted; examples are explanatory, and each recommendation needs validation in the database and application where it is applied.*
