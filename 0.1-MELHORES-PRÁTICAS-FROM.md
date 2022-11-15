### Juntar Tabelas
- Embora seja possível juntar duas tabelas usando WHERE, o melhor é utilizar [JOIN](https://github.com/AdrianeRibeiro/PerformanceSQL/wiki/Crie-jun%C3%A7%C3%B5es-com-INNER-JOIN-(n%C3%A3o-WHERE)).
```SQL
# [RUIM]

SELECT * FROM a,b WHERE a.foo = b.bar

# [BOM]

SELECT
  o.id,
  o.total,
  p.vendor
FROM
  orders AS o
  JOIN products AS p ON o.product_id = p.id
```

### Alias
Ao consultar várias tabelas, utilizar alias e os empregue na instrução select, para que o banco de dados (e seu leitor) não precise analisar qual coluna pertence a qual tabela. 

```SQL

# [RUIM]

SELECT
  title,
  last_name,
  first_name
FROM fiction_books
  LEFT JOIN fiction_authors
  ON fiction_books.author_id = fiction_authors.id

# [BOM]

SELECT
  books.title,
  authors.last_name,
  authors.first_name
FROM fiction_books AS books
  LEFT JOIN fiction_authors AS authors
  ON books.author_id = authors.id
```