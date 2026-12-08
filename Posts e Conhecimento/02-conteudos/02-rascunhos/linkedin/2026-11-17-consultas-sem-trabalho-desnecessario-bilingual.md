🇧🇷 Português

Quando uma leitura retorna os dados corretos, mas aumenta a latência ou a pressão no banco, investigue o trabalho intermediário antes de mudar a regra de negócio.

Telemetria reúne sinais sobre o funcionamento da aplicação: métricas mostram tendências, logs registram eventos e rastreamentos mostram o caminho de uma requisição entre serviços. Nesse rastreamento, cada operação aparece como um span com duração e contexto. Um span de banco representa, por exemplo, a execução de uma consulta.

Uma sequência prática:

1. Use o rastreamento distribuído para localizar spans de banco que concentram tempo relevante. Compare a duração da consulta com a duração total da requisição.
2. Examine o SQL gerado, o plano e as linhas produzidas antes da materialização. Duas coleções independentes na mesma consulta podem multiplicar linhas: `serviços × empresas`.
3. Se essa multiplicação for confirmada, compare a consulta única com `AsSplitQuery()`. Considere também o custo adicional de viagens ao banco.
4. Verifique funções como `UPPER` ou `ToUpper` aplicadas à coluna filtrada. Normalize na escrita antes de comparar diretamente e confirme o efeito no plano.
5. Meça a concorrência. Mais mensagens simultâneas multiplicam conexões e uso de CPU, I/O e memória.

A validação precisa preservar os critérios de elegibilidade e os mesmos resultados funcionais. Uma consulta mais rápida que deixa de encontrar registros não é uma otimização correta.

O critério de decisão é a evidência: menos trabalho no SQL, com resultado equivalente e comportamento aceitável sob a concorrência observada.

#Performance #Database #SoftwareArchitecture

----------------------------

🇺🇸 English

When a read returns the right data but increases latency or database pressure, investigate intermediate work before changing the business rule.

Telemetry collects signals about how an application is operating: metrics show trends, logs record events, and traces show a request's path across services. In a trace, each operation appears as a span with duration and context. A database span represents, for example, a query execution.

A practical sequence:

1. Use distributed tracing to find database spans that account for meaningful time. Compare query duration with total request duration.
2. Inspect the generated SQL, execution plan, and rows produced before materialization. Two independent collections in the same query can multiply rows: `services × companies`.
3. If that multiplication is confirmed, compare a single query with `AsSplitQuery()`. Account for the additional database round trips as well.
4. Check for functions such as `UPPER` or `ToUpper` on filtered columns. Normalize at write time before comparing directly, then confirm the plan's behavior.
5. Measure concurrency. More simultaneous messages multiply connection, CPU, I/O, and memory use.

Validation must preserve eligibility criteria and functional results. A faster query that stops finding records is not a correct optimization.

Use evidence to decide: less work in SQL, equivalent results, and acceptable behavior under the observed concurrency.

#Performance #Database #SoftwareArchitecture

## Publication Notes

- Publish each language block separately.
- Technical recommendations are general guidance; validate them against the target database and workload.
