# Mapa da Distribuição Espacial de Insuficiência Renal no Nordeste

Visualização geoespacial customizada da distribuição de casos de
insuficiência renal por capital do Nordeste do Brasil, combinando estrutura
etária (faixas de 0 a 80+ anos) e total de casos por gênero em um único mapa.

## Destaques
- Uso de `geopandas` + `geobr` (malhas oficiais do IBGE) para geoprocessamento.
- Técnica customizada de fatiamento proporcional de polígonos para
  representar a distribuição etária diretamente dentro de cada estado.
- Painel combinado: mapa + tabela + legenda em uma única figura.

## Ferramentas
`Python` · `geopandas` · `geobr` · `shapely` · `matplotlib` · `numpy`

## Origem
Parte da pesquisa de Iniciação Científica sobre a influência de variáveis
meteorológicas em internações por doenças renais no Nordeste do Brasil
(UFAL, 2023–2025).

## Dados
Contagens agregadas por capital, faixa etária e gênero (DATASUS/SIH-SUS),
sem qualquer identificação individual de pacientes — já embutidas no
notebook para facilitar a reprodução.

## Como executar
Requer conexão à internet para baixar as malhas geográficas via `geobr`
(dados do IBGE). Recomendado rodar no Google Colab ou localmente com
`pip install geopandas geobr shapely`.
