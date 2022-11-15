- Sempre que possível, agrupar colunas em ordem decrescente de cardinalidade. Ou seja, agrupar primeiro por colunas que possuem valores "mais" únicos  (como IDs ou números de telefone) antes de agrupar por colunas com valores "menos" únicos (como estado ou sexo).
 

***

- GROUP BY pode ser usada com ou sem uma função agregada (max, sum, count, avg, ...). Para obter um melhor desempenho, não devemos utilizá-la sem uma função agregada. 

- Se existe um join na mesma instrução select que tem um group by, tente reescrever uma consulta utilizando uma subconsulta em vez de usar o join. Se for possível fazer isso, o desempenho será melhor. Se for necessário usar um join, utilize as colunas do group by com a mesma coluna da tabela em que a função está sendo usada.

- Considere adicionar um order by para a(s) mesma(s) coluna(s) existente(s) no group by. Isso pode fazer com que ele tenha um melhor desempenho.

```SQL
# Ambas as consultas retornam os mesmos resultados, porém a segunda obtém um melhor desempenho.

(1)
SELECT nome_columa1, nome_columa2
   FROM tabela1
   WHERE nome_columa1 > value
   GROUP BY nome_columa1, nome_columa2

(2)
SELECT DISTINCT nome_columa1, nome_columa2
   FROM tabela1
   WHERE nome_columa1 > value
```