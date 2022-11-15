- Ao juntar tabelas com WHERE cria-se uma junção cartesiana (CROSS JOIN), onde todas as combinações possíveis ​​são criadas. 
- Neste exemplo, se tivéssemos 1.000 clientes com 1.000 vendas totais, a consulta geraria primeiro 1.000.000 resultados e, em seguida, filtraria os 1.000 registros nos quais CustomerID está associado corretamente. 
- Isso pode ser evitado usando use INNER JOIN.

```SQL

# [RUIM] - FAZ MAIS COMBINAÇÕES, CARREGA MAIS RESULTADOS, PARA ENTÃO FILTRAR

SELECT Customers.CustomerID, Customers.Name, Sales.LastSaleDate
FROM Customers, Sales
WHERE Customers.CustomerID = Sales.CustomerID

# [BOM]
# O banco de dados tráss apenas os 1.000 registros desejados onde CustomerID é igual.

SELECT Customers.CustomerID, Customers.Name, Sales.LastSaleDate
FROM Customers
   INNER JOIN Sales
   ON Customers.CustomerID = Sales.CustomerID
```

