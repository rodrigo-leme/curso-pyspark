# 🏆 PROJETO FINAL — Pipeline de Dados Completo (Arquitetura Medalhão)

Chegou a hora de provar que você domina o PySpark de ponta a ponta! Você vai construir um
pipeline com a **arquitetura medalhão** (Bronze → Silver → Gold), o padrão usado nos data lakes
de mercado.

## 🥉🥈🥇 O cenário

A diretoria do e-commerce quer um pipeline confiável e reexecutável que transforme os dados crus
de `dados/` em tabelas prontas para o negócio.

## 📋 Requisitos

### Camada Bronze — ingestão crua
1. Leia `clientes.csv`, `produtos.csv`, `pedidos.csv` e `api_aninhada.json` com **schemas explícitos**;
2. Adicione a cada tabela as colunas técnicas `data_ingestao` (`current_timestamp`) e `origem` (nome do arquivo);
3. Grave tudo em Parquet em `lake/bronze/<tabela>/`, sem nenhuma limpeza.

### Camada Silver — limpeza e conformidade
4. Padronize strings (trim, capitalização) e converta datas para `DateType`;
5. Remova duplicatas e pedidos órfãos; trate nulos com regras documentadas em comentários;
6. Achate o JSON aninhado (explode de `compras`) numa tabela `compras_app`;
7. Grave em `lake/silver/<tabela>/`, particionando pedidos por mês.

### Camada Gold — visão de negócio
8. Tabela `gold_faturamento_mensal`: faturamento, qtd de pedidos e ticket médio por mês;
9. Tabela `gold_clientes_360`: por cliente — total gasto, qtd de pedidos, último pedido, ranking de gasto (window!);
10. Tabela `gold_top_produtos`: top 3 produtos por categoria (window function);
11. Grave em `lake/gold/<tabela>/`.

### Engenharia (o que separa o júnior do pleno!)
12. Organize o código em **funções** (`ingestao_bronze()`, `transforma_silver()`, ...) num script
    `pipeline.py` executável via `spark-submit`;
13. Use `mode("overwrite")` para o pipeline ser **idempotente** (rodar 2x = mesmo resultado);
14. Imprima logs de progresso (linhas processadas por etapa);
15. **Bônus 1:** grave as tabelas Gold em **Delta Lake** e demonstre um MERGE incremental;
16. **Bônus 2:** faça a ingestão da Bronze com **Structured Streaming** (`trigger(availableNow=True)`).

## ✅ Critérios de avaliação

| Critério | Peso |
|---|---|
| Pipeline roda de ponta a ponta sem erro | ⭐⭐⭐ |
| Schemas explícitos e limpeza correta | ⭐⭐⭐ |
| Uso correto de joins e window functions | ⭐⭐ |
| Particionamento e idempotência | ⭐⭐ |
| Organização do código e logs | ⭐⭐ |
| Bônus (Delta / Streaming) | ⭐ |

## 💡 Dicas finais

- Construa camada por camada — valide a Bronze antes de partir para a Silver;
- `explain()` é seu amigo: confira se os filtros estão sendo empurrados;
- Releia a aula 35 (produção) antes de estruturar o `pipeline.py`.

**Terminou? Parabéns — você completou o curso! 🎓🔥**
Publique o projeto no seu GitHub e adicione ao seu portfólio.
