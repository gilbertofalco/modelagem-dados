# Modelagem de Dados

Material simples para uma aula introdutoria de SQL usando MySQL Workbench.

## Aula SQL

Os arquivos da aula estao na pasta [Aula SQL](Aula%20SQL/):

- `01_criacao_tabelas.sql`: cria o banco `aula_sql` e 5 tabelas.
- `02_insercao_dados.sql`: insere dados para praticar consultas.

## Como usar no MySQL Workbench

1. Abra o MySQL Workbench.
2. Abra e execute o arquivo `Aula SQL/01_criacao_tabelas.sql`.
3. Depois abra e execute o arquivo `Aula SQL/02_insercao_dados.sql`.
4. Use o banco criado:

```sql
USE aula_sql;
```

## Tabelas criadas

- `clientes`
- `categorias`
- `produtos`
- `pedidos`
- `itens_pedido`

A tabela `itens_pedido` e uma tabela associativa. Ela liga `pedidos` e `produtos`, permitindo que um pedido tenha varios produtos e que um produto apareca em varios pedidos.

As chaves primarias aparecem na primeira linha de cada tabela, e as chaves estrangeiras foram nomeadas com `CONSTRAINT`.

## Quantidade de registros

O arquivo de insercao cria 768 registros no total:

- 8 categorias
- 50 clientes
- 60 produtos
- 150 pedidos
- 500 itens de pedido

## Consultas para testar

Listar todos os clientes:

```sql
SELECT * FROM clientes;
```

Listar produtos com suas categorias:

```sql
SELECT
    produtos.nome AS produto,
    produtos.preco,
    categorias.nome AS categoria
FROM produtos
INNER JOIN categorias
    ON produtos.id_categoria = categorias.id_categoria;
```

Listar pedidos com nome do cliente:

```sql
SELECT
    pedidos.id_pedido,
    pedidos.data_pedido,
    pedidos.status_pedido,
    clientes.nome AS cliente
FROM pedidos
INNER JOIN clientes
    ON pedidos.id_cliente = clientes.id_cliente;
```

Calcular o valor de cada item vendido:

```sql
SELECT
    itens_pedido.id_pedido,
    produtos.nome AS produto,
    itens_pedido.quantidade,
    produtos.preco,
    itens_pedido.quantidade * produtos.preco AS total_item
FROM itens_pedido
INNER JOIN produtos
    ON itens_pedido.id_produto = produtos.id_produto;
```

Somar o valor total de cada pedido:

```sql
SELECT
    pedidos.id_pedido,
    clientes.nome AS cliente,
    SUM(itens_pedido.quantidade * produtos.preco) AS total_pedido
FROM pedidos
INNER JOIN clientes
    ON pedidos.id_cliente = clientes.id_cliente
INNER JOIN itens_pedido
    ON pedidos.id_pedido = itens_pedido.id_pedido
INNER JOIN produtos
    ON itens_pedido.id_produto = produtos.id_produto
GROUP BY pedidos.id_pedido, clientes.nome;
```
