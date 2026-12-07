# Lista 9: Mineração de textos e Métodos de busca

Inteligência Artificial · PUC Minas · Profª Cristiane Neri Nobre · Samuel Ferreira Alves (800772)

| Material | Abrir |
|---|---|
| Parte 1: mineração de textos nas avaliações de companhias aéreas | [notebook](Parte1_Mineracao_Textos_Airlines.ipynb) · [Colab](https://colab.research.google.com/github/Samuelvieria/Lista9-Mineracao-Busca-IA/blob/main/Parte1_Mineracao_Textos_Airlines.ipynb) |
| Parte 2: métodos de busca (conferência das questões 01 a 16 por código) | [notebook](Parte2_Metodos_de_Busca.ipynb) · [Colab](https://colab.research.google.com/github/Samuelvieria/Lista9-Mineracao-Busca-IA/blob/main/Parte2_Metodos_de_Busca.ipynb) |
| Relatório (Parte 1 + respostas das questões 01 a 16) | [PDF](Relatorio_Lista9_Mineracao_Busca_Samuel_Ferreira_Alves.pdf) |

Os notebooks estão salvos já executados, com todas as saídas. Para rodá-los de novo no Colab, basta abrir o link
(a primeira célula da Parte 1 clona este repositório para pegar a base).

## Resultado principal (Parte 1)

| Modelo (Regressão Logística, teste com 1.620 avaliações) | Acurácia | F1 | AUC | Erros |
|---|---|---|---|---|
| 1) Só dados tabulares (sem a nota global) | 90,43% | 0,910 | 0,969 | 155 |
| 2) Só texto (TF-IDF de título + comentário) | 90,93% | 0,915 | 0,966 | 147 |
| 3) Tabular + texto | **93,40%** | **0,937** | **0,982** | **107** |

Somar o texto aos dados tabulares reduziu os erros em 31%. A nota global ficou fora da comparação principal porque
sozinha já acerta 94% ("nota ≥ 6 → recomenda"); os modelos com ela aparecem no notebook como cenário extra.

## Mineração de textos no meu projeto

Eu também uso mineração de textos no [World History Map](https://github.com/Samuelvieria/world-history-map), um
globo 3D em que cada acontecimento histórico vira um ponto que dá pra clicar. Em vez de digitar os eventos na mão,
um pipeline em Python lê livros de história em PDF, quebra o texto em frases e usa o GLiNER pra marcar o que é
evento, data, lugar e pessoa. Aí as datas viram intervalos de anos, os lugares viram coordenadas, e eu reviso
tudo antes de ir pro mapa. Tem mais detalhe na seção 2.7 do relatório.

## Conteúdo

- `dados/airlines_reviews.csv`: base *Airlines Reviews* do Kaggle (8.100 avaliações), sem a coluna `Name`
  (nome do passageiro), removida por ser dado pessoal e não usada na análise.
- `figuras/`: gráficos gerados pelos notebooks e usados no relatório.
- `resultados/resultados_texto.json`: métricas, perfil e as listas de palavras da Parte 1.

## Execução local

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Parte1_Mineracao_Textos_Airlines.ipynb
jupyter nbconvert --to notebook --execute --inplace Parte2_Metodos_de_Busca.ipynb
```

A Parte 1 leva menos de um minuto em CPU.
