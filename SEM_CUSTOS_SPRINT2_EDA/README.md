# SEM + CUSTOS — Sprint 2 | Análise Exploratória de Dados

Projeto de estudo em **Machine Learning & Modelling (FIAP)** com foco na compreensão dos custos operacionais de uma frota e na preparação de uma base histórica para modelagem futura.

> **Importante:** toda a base é **simulada**. Os dados, indicadores e resultados não são registros reais de clientes ou operações da Sem Parar Empresas. O projeto não é uma ferramenta oficial da empresa.

## Integrantes

| Nome | RM |
|---|---|
| Caio Nicolav | 574784 |
| Leonardo Ferreira | 566554 |
| Guilherme Gianini | 576746 |
| Guilherme Stefani | 574442 |

## Objetivo

Investigar a composição e a evolução do custo operacional por quilômetro de veículos de diferentes categorias, validando a qualidade dos registros e documentando padrões relevantes para uma futura previsão do custo do mês seguinte.

## Base simulada

- **30 veículos:** 10 carros, 10 vans e 10 caminhões.
- **12 meses:** novembro de 2025 a outubro de 2026.
- **360 registros:** um veículo por mês.
- **15 colunas**, incluindo quilômetros rodados, consumo, combustível, manutenção, pedágios, multas, provisão de impostos, custo total e custo por quilômetro.
- Sorteios com `NumPy` e semente definida no notebook para reprodução dos resultados.

Os valores de consumo, preços, manutenção, pedágios, multas e impostos são **premissas didáticas**, não estimativas de mercado ou alíquotas reais.

## Resultados do notebook

| Indicador | Resultado |
|---|---:|
| Despesa operacional acumulada (12 meses) | **R$ 2.739.655,41** |
| Combustível | R$ 2.025.624,46 |
| Manutenção | R$ 373.468,00 |
| Pedágios | R$ 211.262,95 |
| Multas | R$ 9.300,00 |
| Provisão de impostos | R$ 120.000,00 |

Custo médio mensal por quilômetro, calculado a partir da média dos registros veículo-mês:

| Categoria | Custo médio |
|---|---:|
| Caminhão | R$ 2,67/km |
| Van | R$ 1,10/km |
| Carro | R$ 0,87/km |

**Qualidade:** não foram encontrados valores ausentes, pares veículo/mês duplicados, quilometragens inválidas, custos negativos ou divergências na soma dos componentes de custo.

**Outliers:** o critério de intervalo interquartil (IQR), aplicado separadamente por categoria, sinalizou cinco registros (três de caminhões e dois de carros). Eles foram investigados e mantidos, pois não havia indicação suficiente de erro.

## Etapas realizadas

1. Construção da frota e da série de meses com `pandas`.
2. Simulação de quilômetros percorridos e despesas.
3. Consolidação de `custo_total` e `custo_por_km`.
4. Estatísticas descritivas por categoria e gráficos de distribuição e evolução mensal.
5. Investigação de valores atípicos e validações de qualidade e consistência financeira.
6. Síntese dos resultados e limitações.

## Execução

1. Abra [**SEM_CUSTOS_SPRINT2_EDA.ipynb**](./SEM_CUSTOS_SPRINT2_EDA.ipynb) no Jupyter Notebook ou Google Colab.
2. Utilize um ambiente Python com `pandas`, `numpy` e `matplotlib`.
3. Execute as células em ordem, do início ao fim. A base é gerada pelo próprio notebook e **não exige CSV externo**.

## Limites e próximos passos

Esta entrega contempla a **análise exploratória e a preparação inicial da base**. Ela **não inclui treinamento ou validação de um modelo preditivo**.

Uma evolução proposta é construir atributos históricos e comparar uma referência simples, Regressão Linear e KNN Regressor, com divisão temporal de treino/teste e métricas de erro. A avaliação com dados reais dependeria de acesso autorizado e de uma validação específica das hipóteses de negócio.
