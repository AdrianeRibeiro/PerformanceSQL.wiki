- Usado para obter registros únicos, removendo duplicadas.
- SELECT DISTINCT funciona **agrupando** todos os campos na consulta para criar resultados distintos. Para atingir esse objetivo, no entanto, é necessária uma grande quantidade de processamento.
- Para evitar o uso de **SELECT DISTINCT**, selecione mais campos para criar resultados exclusivos.

```SQL

# [RUIM]

SELECT DISTINCT FirstName, LastName, State FROM Customers

# [BOM]

SELECT FirstName, LastName, Address, City, State, Zip FROM Customers
```
