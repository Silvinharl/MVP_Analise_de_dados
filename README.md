# O Rio de Janeiro como porta de entrada do turismo internacional (2023–2025)

MVP de Análise de Dados e Boas Práticas da pós-graduação em Ciência de Dados e Analytics da PUC-Rio. O projeto analisa as chegadas de turistas internacionais ao Brasil pelo estado do Rio de Janeiro entre janeiro de 2023 e dezembro de 2025.

## Perguntas da análise

- **H1** — Quais meses concentram o maior volume de chegadas internacionais pelo Rio de Janeiro em cada ano, e quais países de residência mais contribuem para esses picos? O padrão se repete de 2023 a 2025?
- **H2** — Em um mesmo mês e ano, como a participação dos países de residência varia entre as chegadas por via aérea e por via marítima?

## Análise e preparação dos dados

O notebook apresenta um diagnóstico dos atributos dos três arquivos, incluindo tipos, ausências, valores distintos, frequências e duplicidades. As estatísticas descritivas resumem os totais mensais de chegadas pelo Rio de Janeiro e os totais mensais por país de residência, separadamente por ano.

Os rótulos de mês e via de entrada foram padronizados. A agregação reduziu as 7.896 linhas do recorte para 5.348 combinações de UF de entrada, ano, mês, país de residência e via de entrada, preservando os totais anuais de chegadas.

## Principais resultados

- Fevereiro foi o mês de maior movimento em 2023 (137.200 chegadas) e 2025 (262.108). Em 2024, o pico ocorreu em dezembro (176.121). Argentina, Chile e Estados Unidos lideraram os três picos, nessa ordem.
- Em fevereiro de 2025, residentes na Argentina representaram 79,29% das chegadas marítimas e 34,75% das aéreas. Cada percentual usa o total de chegadas da respectiva via naquele mês.
- Ao longo dos três anos, o desvio-padrão amostral da participação mensal da Argentina foi de 32,41 pontos percentuais por mar, em 27 meses com registro, e de 4,63 pontos percentuais por ar, em 36 meses.

## Limitações

Os dados representam chegadas ao Brasil pelo estado do Rio de Janeiro. O destino final da viagem e a identificação de pessoas únicas ficam fora do alcance da base.

O nível de detalhe dos países varia entre os arquivos. Combinações sem registro permanecem identificadas como ausentes. Os padrões observados se referem ao período de 2023 a 2025.

## Fonte e acesso

Os dados são do Ministério do Turismo. O notebook carrega os três CSVs diretamente do GitHub. [Chegadas de Turistas Internacionais](https://dados.turismo.gov.br/dataset/chegada-de-turistas-internacionais)

- [Abrir o notebook no GitHub](./MVP_Turismo_Internacional_RJ.ipynb)
- [Executar no Google Colab](https://colab.research.google.com/drive/1cM8nK034Gwz8gJMxH9Yv8cRCgNP090W7?usp=sharing)
- [Consultar os arquivos CSV](./dados)
