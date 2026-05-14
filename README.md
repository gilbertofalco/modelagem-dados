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
