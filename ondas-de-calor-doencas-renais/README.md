# Ondas de Calor e Hospitalizações por Doenças Renais

Investigação da associação entre eventos de calor extremo (percentil 90 da
temperatura máxima) e internações hospitalares por doenças renais em
Aracaju-SE (2008–2024).

## Destaques
- Detecção automática de eventos extremos de temperatura (P90).
- Função reutilizável de análise, aplicada a três grupos de doenças renais.
- Correlação de Pearson com teste de significância estatística entre
  variáveis climáticas e número de internações.
- Visualizações de evolução temporal e dispersão com linha de regressão.

## Ferramentas
`Python` · `pandas` · `numpy` · `scipy.stats` · `matplotlib`

## Origem
Parte da pesquisa de Iniciação Científica *"Influência da temperatura e
outras variáveis meteorológicas nos grupos de doenças renais: tubulo-
intersticiais e Síndrome nefrítica"* (UFAL, 2023–2025), que deu origem à
atual pesquisa de mestrado sobre qualidade do ar com WRF-Chem.

## Dados
Internações agregadas mensalmente por doença (DATASUS/SIH-SUS) e temperatura
diária (INMET) — sem qualquer identificação individual de pacientes. Os
arquivos originais não estão incluídos neste repositório; o notebook
descreve o formato esperado para reprodução.
