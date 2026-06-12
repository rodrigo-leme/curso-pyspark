# 🔥 Curso de PySpark — Estilo Curso em Vídeo

> **"Pequenos passos, grandes dados."** 🚀
>
> Curso completo de PySpark inspirado na didática do **Gustavo Guanabara (Curso em Vídeo)**:
> aulas curtas e progressivas, analogias do cotidiano, desafios numerados em TODA aula,
> gabaritos comentados e projetos práticos.

## 🗺️ Estrutura

| Mundo | Tema | Aulas | Desafios |
|---|---|---|---|
| [🌍 Mundo 1](mundo-01-fundamentos/) | Fundamentos do Spark | 01–11 | ds001–ds025 |
| [🌎 Mundo 2](mundo-02-dataframes-sql/) | DataFrames Profundos & Spark SQL | 12–23 | ds026–ds060 |
| [🌏 Mundo 3](mundo-03-big-data/) | Big Data de Verdade | 24–36 | ds061–ds090 |
| [🏆 Projeto Final](projeto-final/) | Pipeline de Dados Completo (Medalhão) | — | — |

Cada mundo tem:
- **Notebooks de aula** (`aula-XX-*.ipynb`) com teoria, exemplos executáveis e desafios;
- **Gabaritos comentados** em `gabaritos/` — só olhe DEPOIS de tentar! 😉
- **Projeto de mundo** em `projetos/`.

Os dados de exemplo estão em [`dados/`](dados/).

## ⚙️ Como começar

```bash
# 1. Clone o repositório
git clone https://github.com/rodrigo-leme/curso-pyspark.git
cd curso-pyspark

# 2. Instale as dependências (Python 3.9+)
pip install -r requirements.txt

# 3. Abra os notebooks
jupyter lab
```

💡 **Alternativa sem instalar nada:** abra os notebooks no [Google Colab](https://colab.research.google.com)
e rode `%pip install pyspark` na primeira célula (lembre de subir a pasta `dados/`).

## 📏 As regras do jogo (método Guanabara)

1. **Não pule desafios!** Só avance de aula depois de fazer todos os desafios da aula atual;
2. **Tente antes de olhar o gabarito.** Errar faz parte — é assim que se aprende;
3. **Digite o código.** Não copie e cole os exemplos: digitar cria memória muscular;
4. **Faça os projetos.** Os desafios ensinam as peças; os projetos ensinam a montar o quebra-cabeça.

## 📅 Cronograma sugerido

| Ritmo | Mundo 1 | Mundo 2 | Mundo 3 | Total |
|---|---|---|---|---|
| Intensivo (2h/dia) | 1,5 semana | 2 semanas | 2,5 semanas | ~6 semanas |
| Normal (1h/dia) | 3 semanas | 4 semanas | 5 semanas | ~3 meses |

## 📚 Materiais de apoio

- [Documentação oficial do PySpark](https://spark.apache.org/docs/latest/api/python/)
- [Spark SQL — referência de funções](https://spark.apache.org/docs/latest/api/sql/)
- Livro: *Spark: The Definitive Guide* (Chambers & Zaharia)
- Datasets para praticar mais: [Kaggle](https://www.kaggle.com/datasets) (MovieLens, Olist/Brazilian E-commerce)

Bons estudos! 💪
