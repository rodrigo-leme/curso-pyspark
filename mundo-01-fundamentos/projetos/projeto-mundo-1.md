# 🏆 Projeto do Mundo 1 — "Análise de Filmes"

Hora de juntar tudo que você aprendeu no Mundo 1 num projeto de verdade!

## 🎬 O cenário

Você foi contratado(a) por um streaming brasileiro para organizar o catálogo de filmes nacionais.
Os dados chegaram num CSV (`dados/filmes.csv`) e o time de produto tem perguntas urgentes.

## 📋 Requisitos

1. **Leitura profissional:** leia o CSV com um **schema explícito** (nada de `inferSchema`!);
2. **Colunas derivadas:**
   - `decada` (ex.: 2007 → 2000);
   - `duracao_horas` (duração em horas, 2 casas decimais);
   - `longa_metragem` (booleano: duração ≥ 100 minutos);
3. **Responda às perguntas do time de produto:**
   - Quais os 5 filmes mais bem avaliados?
   - Quantos filmes existem por gênero?
   - Qual a década com mais filmes no catálogo?
   - Quais filmes de Drama dos anos 2000+ têm nota acima de 7.5?
   - Qual a duração média dos filmes por gênero?
4. **Entrega:** salve o DataFrame final (com as colunas derivadas) em **Parquet** numa pasta
   `saida/filmes_tratados/`.

## ✅ Critérios de qualidade

- Schema 100% explícito e correto;
- Method chaining organizado (uma transformação por linha);
- Nenhuma ação desnecessária no meio do caminho (lembre da lazy evaluation!).

## 💡 Dicas

- Releia as aulas 07 (schemas), 08 (select/filter) e 09 (withColumn);
- `orderBy` + `limit` resolve qualquer "top N";
- Confira o resultado final lendo o Parquet de volta.

Boa sorte! 🍀
