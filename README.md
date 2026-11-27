# SQL com base de vendas - Módulo 25

Exercício prático do módulo 25 (Operações Básicas SQL) da formação em Ciência de Dados da EBAC. O objetivo é responder perguntas de negócio sobre uma base de vendas usando SQL puro, executado em SQLite dentro de um notebook.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `Profissao_Cientista_de_Dados_M25_Pratique.ipynb` | Notebook com as queries preenchidas e as saídas de cada célula |
| `TB_VENDAS_TAREFA.csv` | Base de vendas usada no exercício (24 registros) |

## Base de dados

A tabela `tb_vendas` tem as seguintes colunas:

| Coluna | Descrição |
|---|---|
| `ID_COMPRA` | Identificador da compra |
| `ID_CLIENTE` | Identificador do cliente |
| `PRODUTO` | Nome do produto (CAMISETA, CALCA, BERMUDA, VESTIDO, MEIA) |
| `VALOR_UNID` | Valor de cada unidade, em reais |
| `UNIDADES` | Quantidade comprada |

## Como funciona

O notebook carrega o CSV com o pandas, cria um banco SQLite em memória e expõe a tabela `tb_vendas`. A função `run_query` executa uma consulta SQL e devolve o resultado como DataFrame.

O CSV usa ponto e vírgula como separador de colunas e vírgula como separador decimal (por exemplo, `34,5`). Por isso a leitura usa `delimiter=';'` e `decimal=','`. Sem o `decimal=','`, a coluna `VALOR_UNID` é lida como texto, e consultas com `WHERE VALOR_UNID >= 50` e `AVG(VALOR_UNID)` retornam resultados errados.

```python
df_vendas = pd.read_csv("TB_VENDAS_TAREFA.csv", delimiter=';', decimal=',')
```

## Consultas

### 1) Produtos distintos

```sql
SELECT DISTINCT PRODUTO
FROM tb_vendas
```

Resultado: CAMISETA, CALCA, BERMUDA, VESTIDO e MEIA.

### 2) Quantidade de clientes distintos

```sql
SELECT COUNT(DISTINCT ID_CLIENTE) AS QTD_CLIENTES_DISTINTOS
FROM tb_vendas
```

Resultado: 22 clientes.

### 3) Produtos com valor unitário maior ou igual a R$ 50

```sql
SELECT DISTINCT PRODUTO, VALOR_UNID
FROM tb_vendas
WHERE VALOR_UNID >= 50
```

Resultado: CALCA (89,90), BERMUDA (79,50) e VESTIDO (102,00).

### 4) Desafio: as 5 compras com maior valor total

```sql
SELECT ID_COMPRA, VALOR_UNID * UNIDADES AS VALOR_TOTAL
FROM tb_vendas
ORDER BY VALOR_TOTAL DESC
LIMIT 5
```

Resultado: a compra 1267 lidera com R$ 204,00, seguida das compras 1253, 1255, 1257 e 1262, com R$ 179,80 cada.

### 5) Preço médio por produto

```sql
SELECT PRODUTO, AVG(VALOR_UNID) AS MEDIA_VALOR_UNID
FROM tb_vendas
GROUP BY PRODUTO
ORDER BY MEDIA_VALOR_UNID DESC
```

Resultado: VESTIDO (102,00), CALCA (89,90), BERMUDA (79,50), CAMISETA (34,50) e MEIA (25,90).

### 6) Os 3 clientes com mais compras

```sql
SELECT ID_CLIENTE, COUNT(ID_COMPRA) AS QTD_COMPRAS
FROM tb_vendas
GROUP BY ID_CLIENTE
ORDER BY QTD_COMPRAS DESC, ID_CLIENTE ASC
LIMIT 3
```

Resultado: os clientes 9081 e 9425 têm 2 compras cada. O terceiro lugar é um empate entre vários clientes com 1 compra, e o critério de desempate `ID_CLIENTE ASC` define o cliente 9481.

## Conceitos praticados

- `DISTINCT` para remover duplicidades
- `COUNT` combinado com `DISTINCT` e renomeação de colunas com `AS`
- `WHERE` para filtrar registros
- `GROUP BY` com funções de agregação (`AVG`, `COUNT`)
- `ORDER BY` e `LIMIT` para rankings
- Expressões aritméticas dentro do `SELECT`

## Como executar

1. Abra o notebook no Google Colab ou no Jupyter.
2. Coloque o arquivo `TB_VENDAS_TAREFA.csv` na mesma pasta do notebook (no Colab, faça o upload na barra lateral de arquivos).
3. Execute todas as células em ordem.

Dependências: `pandas` e `sqlite3` (já incluído no Python).

## Autor

Eduardo Honorato - [LinkedIn](https://www.linkedin.com/in/eduardo-henrique-dias-a47871380) - [GitHub](https://github.com/Eduardo-Honorato)
