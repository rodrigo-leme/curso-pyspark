# 🏆 Projeto do Mundo 2 — "E-commerce Analytics"

O projeto mais importante do curso até aqui: um relatório analítico completo de e-commerce,
do jeito que se faz no mercado.

## 🛒 O cenário

Você é a pessoa de dados de um e-commerce. A diretoria quer um relatório de KPIs construído a
partir de três tabelas em `dados/`:

- `clientes.csv` — cadastro de clientes;
- `produtos.csv` — catálogo de produtos;
- `pedidos.csv` — pedidos realizados (⚠️ contém pedidos órfãos!).

## 📋 Requisitos

### Etapa 1 — Qualidade de dados
1. Identifique e **remova os pedidos órfãos** (id_cliente inexistente no cadastro) — registre quantos eram;
2. Confira duplicatas nas três tabelas.

### Etapa 2 — Enriquecimento
3. Monte a "tabela fato": pedidos + clientes + produtos, com `valor_total` = quantidade × preço;
4. Adicione `mes` (formato `2024-03`) a partir da data do pedido.

### Etapa 3 — KPIs (DataFrame API ou SQL — você escolhe!)
5. Faturamento total por mês;
6. Top 5 clientes por valor gasto;
7. Produto mais vendido (em quantidade) de cada categoria → **window function**;
8. Ticket médio por estado do cliente;
9. Clientes que **nunca compraram** (left_anti);
10. Variação percentual do faturamento mês a mês (window + `lag`).

### Etapa 4 — Entrega
11. Salve a tabela fato em Parquet **particionado por `mes`** em `saida/fato_pedidos/`;
12. Salve cada KPI em `saida/kpis/<nome_do_kpi>/`.

## ✅ Critérios de qualidade

- Joins com o tipo correto (pense: inner? left? anti?);
- Agregações sempre com `.alias()`;
- Pelo menos UM KPI resolvido em Spark SQL puro e UM com window function.

## 💡 Dicas

- Releia as aulas 18–19 (joins), 20 (SQL) e 21 (window functions);
- O ds059 e o ds060 são praticamente um ensaio deste projeto. 😉
