# 🧠 Projeto de ETL — Superstore Data Project

Este documento descreve o processo completo de limpeza, transformação e modelagem dos dados do dataset **Superstore**, incluindo etapas de inspeção, tratamento e criação de tabelas dimensionais e fato para uso analítico.

---

## 🔵 1. Conectar e Importar Dados para Ferramentas

```python
import pandas as pd

df = pd.read_csv('superstore.csv')
```

---

## 🔵 2. Identificar e Tratar Valores Nulos

Nenhum valor nulo foi encontrado:

```python
null_values = df.isnull().sum()

print("Number of null values per column:")
print(null_values)
```

---

## 🔵 3. Identificar e Tratar Valores Duplicados

Nenhuma linha idêntica foi identificada:

```python
num_duplicate_rows = df.duplicated().sum()
print(f"Number of duplicate rows: {num_duplicate_rows}")
```

Entretanto, foram observados **pedidos feitos pelo mesmo cliente**, o que gera duplicidade esperada:

```python
id_columns = [col for col in df.columns if 'ID' in col.upper()]

print("\nChecking for duplicate IDs in identified columns:")
for col in id_columns:
    num_duplicate_ids = df[col].duplicated().sum()
    print(f"Number of duplicate IDs in '{col}': {num_duplicate_ids}")
```

---

## 🔵 4. Identificar e Tratar Dados Discrepantes — Variáveis Categóricas

### Identificação

```python
categorical_cols = df.select_dtypes(include=['object']).columns

print("Checking for inconsistencies in categorical variables:")
for col in categorical_cols:
    print(f"\nColumn: {col}")
    display(df[col].value_counts())
```

### Tratamento (padronização de maiúsculas)

```python
df['market'] = df['market'].str.upper()
df['market2'] = df['market2'].str.upper()

print("Value counts for 'market' after converting to uppercase:")
display(df['market'].value_counts())

print("\nValue counts for 'market2' after converting to uppercase:")
display(df['market2'].value_counts())
```

---

## 🔵 5. Identificar e Tratar Dados Discrepantes — Variáveis Numéricas

Não foram encontradas inconsistências nas variáveis numéricas.

Foi identificada uma **coluna constante** (todos os valores iguais a 1).  
Como não há histórico nem documentação sobre sua origem e ela não agrega valor analítico, **foi removida** para manter a qualidade e evitar ruído nos dados.

---

## 🔵 6. Pesquisa de Dados em Outras Fontes

Planilha complementar com lista de concorrentes (via Wikipedia):

```excel
=IMPORTHTML("https://en.wikipedia.org/wiki/List_of_supermarket_chains";"table")
```

> A coluna `map` foi excluída, pois a importação não permite trazer imagens.  
Os dados serviram como **referência contextual** para a análise de mercado.

---

## 🔵 7. Modelagem — Estrutura de Base de Dados

A modelagem foi realizada no **[drawSQL](https://drawsql.app)** com base em arquitetura **Star Schema** (modelo estrela).

### Tabelas de Dimensão
- `dim_product` — Produtos  
- `dim_market` — Mercados  
- `dim_date` — Datas  
- `dim_customer` — Clientes  
- `dim_ship` — Entregas  

### Tabela Fato
- `fact_order` — Pedidos/Vendas  
  Contém métricas como quantidade, lucro, desconto e vendas.

### Relacionamentos
A `fact_order` se conecta a todas as dimensões via chaves estrangeiras:  
`product_id`, `market_id`, `customer_id`, `ship_id`, `location_id`.

---

## 🔵 8. Criação de Estrutura no Banco de Dados (BigQuery)

### Dimensões

```sql
-- 1. dim_product
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_product AS
WITH produtos_unicos AS (
  SELECT
    product_id,
    ANY_VALUE(product_name) AS product_name,
    ANY_VALUE(category) AS category,
    ANY_VALUE(sub_category) AS sub_category
  FROM etl-projeto5.superstore.superstore_completa
  WHERE product_id IS NOT NULL
  GROUP BY product_id
)
SELECT * FROM produtos_unicos;
```

```sql
-- 2. dim_market
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_market AS
SELECT
  ROW_NUMBER() OVER (ORDER BY market, market2) AS market_id,
  market,
  market2
FROM (
  SELECT DISTINCT market, market2
  FROM etl-projeto5.superstore.superstore_completa
  WHERE market IS NOT NULL
);
```

```sql
-- 3. dim_location
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_location AS
SELECT
  ROW_NUMBER() OVER (ORDER BY region, city, state, country) AS location_id,
  region, city, state, country
FROM (
  SELECT DISTINCT region, city, state, country
  FROM etl-projeto5.superstore.superstore_completa
  WHERE region IS NOT NULL AND city IS NOT NULL
);
```

```sql
-- 4. dim_customer
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_customer AS
SELECT DISTINCT
  customer_id,
  customer_name,
  segment
FROM etl-projeto5.superstore.superstore_completa
WHERE customer_id IS NOT NULL;
```

```sql
-- 5. dim_ship
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_ship AS
SELECT
  ROW_NUMBER() OVER (ORDER BY ship_mode, shipping_cost, ship_date, order_priority) AS ship_id,
  ship_mode,
  shipping_cost,
  ship_date,
  order_priority
FROM (
  SELECT DISTINCT ship_mode, shipping_cost, ship_date, order_priority
  FROM etl-projeto5.superstore.superstore_completa
  WHERE ship_mode IS NOT NULL
);
```

```sql
-- 6. dim_date
CREATE OR REPLACE TABLE etl-projeto5.superstore.dim_date AS
SELECT
  ROW_NUMBER() OVER (ORDER BY order_date) AS date_id,
  order_date,
  year,
  weeknum
FROM (
  SELECT DISTINCT order_date, year, weeknum
  FROM etl-projeto5.superstore.superstore_completa
  WHERE order_date IS NOT NULL
);
```

---

### Validação das Dimensões

```sql
SELECT 'dim_product - registros' AS tabela, COUNT(*) AS total FROM etl-projeto5.superstore.dim_product
UNION ALL SELECT 'dim_product - unicidade', COUNT(DISTINCT product_id) FROM etl-projeto5.superstore.dim_product
UNION ALL SELECT 'dim_market - registros', COUNT(*) FROM etl-projeto5.superstore.dim_market
UNION ALL SELECT 'dim_market - unicidade', COUNT(DISTINCT market_id) FROM etl-projeto5.superstore.dim_market
UNION ALL SELECT 'dim_location - registros', COUNT(*) FROM etl-projeto5.superstore.dim_location
UNION ALL SELECT 'dim_customer - registros', COUNT(*) FROM etl-projeto5.superstore.dim_customer
UNION ALL SELECT 'dim_customer - unicidade', COUNT(DISTINCT customer_id) FROM etl-projeto5.superstore.dim_customer;
```

---

### Criação da Tabela Fato

```sql
CREATE OR REPLACE TABLE etl-projeto5.superstore.fact_order AS
SELECT
  o.order_id,
  o.row_id,
  o.product_id,
  o.customer_id,
  o.quantity,
  o.sales,
  o.profit,
  o.discount,
  m.market_id,
  l.location_id,
  d.date_id,
  s.ship_id
FROM etl-projeto5.superstore.superstore_completa o
LEFT JOIN etl-projeto5.superstore.dim_market m
  ON o.market = m.market AND o.market2 = m.market2
LEFT JOIN etl-projeto5.superstore.dim_location l
  ON o.region = l.region AND o.city = l.city AND o.state = l.state AND o.country = l.country
LEFT JOIN etl-projeto5.superstore.dim_date d
  ON o.order_date = d.order_date
LEFT JOIN etl-projeto5.superstore.dim_ship s
  ON o.ship_mode = s.ship_mode AND o.shipping_cost = s.shipping_cost AND o.ship_date = s.ship_date AND o.order_priority = s.order_priority;
```

---

### Validação Final

```sql
SELECT 'Total na fact_order' AS descricao, COUNT(*) AS valor
FROM etl-projeto5.superstore.fact_order
UNION ALL
SELECT 'Total na superstore_completa', COUNT(*) FROM etl-projeto5.superstore.superstore_completa
UNION ALL
SELECT 'Diferença',
(SELECT COUNT(*) FROM etl-projeto5.superstore.fact_order) -
(SELECT COUNT(*) FROM etl-projeto5.superstore.superstore_completa);
```

---

## 🔵 9. Agendamento de Atualizações das Tabelas

⚠️ **Atenção com dependências circulares!**

Ordem recomendada para execução e atualização:

1. Dimensões independentes  
2. Dimensões dependentes  
3. Tabela fato  

---

🧩 **Status:** Estrutura ETL finalizada com sucesso e validada.
