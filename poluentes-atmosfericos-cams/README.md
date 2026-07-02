# Distribuição Horária e Anual de Poluentes Atmosféricos (CAMS)

Análise da variação horária e da evolução anual de poluentes atmosféricos
(CO, PM10, entre outros) em capitais do Nordeste do Brasil, usando dados do
modelo **CAMS** (Copernicus Atmosphere Monitoring Service).

## Destaques
- Processamento de séries horárias de longo prazo (2003–2024).
- Boxplots segmentados por horário do dia, evidenciando o ciclo diurno da
  Camada Limite Planetária sobre as concentrações de poluentes.
- Base para validação de simulações de qualidade do ar (ex: WRF-Chem) contra
  dados de reanálise.

## Ferramentas
`Python` · `pandas` · `seaborn` · `matplotlib`

## Origem
Parte do trabalho *"Distribuição horária e anual dos poluentes atmosféricos
com dados do modelo CAMS"*, apresentado no XIV Workshop Brasileiro de
Micrometeorologia (2025).

## Dados
Os dados brutos (extrações do Copernicus ADS) não estão incluídos por serem
arquivos extensos — o notebook indica exatamente o formato esperado para
reprodução com seus próprios dados.
