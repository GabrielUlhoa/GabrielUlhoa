# Gabriel Ulhoa

Estudante de Ciência de Dados. Construo projetos de ponta a ponta, da coleta dos dados à aplicação em uso: pipelines, análises, modelos de previsão e sistemas com LLM.

[LinkedIn](https://www.linkedin.com/in/gabrielulhoa/) · [Repositórios](https://github.com/GabrielUlhoa?tab=repositories)

## Projetos em destaque

### [Pipeline de dados abertos](https://github.com/GabrielUlhoa/pipeline-dados-abertos)

Coleta, valida e modela os preços de combustíveis da ANP: 24 meses e 1,95 milhão de preços válidos em um modelo estrela. Registros rejeitados vão para uma quarentena, com o motivo.

`Python` `DuckDB` `dbt` `Docker`

### [Previsão de demanda](https://github.com/GabrielUlhoa/previsao-demanda)

Prevê quatro semanas de vendas de 50 produtos e sugere quanto comprar. No teste, o LightGBM errou 51,2% (WAPE), contra 54,1% da média móvel. O ganho é pequeno e ainda não conclusivo, e o README explica por quê.

`Python` `LightGBM` `MLflow` `Streamlit`

### [Extrator de PDF](https://github.com/GabrielUlhoa/extrator-pdf)

Transforma notas e comprovantes em dados validados, com regras e OCR, e envia os casos duvidosos para revisão humana. Em 96 documentos fictícios, nenhum foi aprovado com erro. A integração com a Claude está pronta, mas ainda não foi avaliada.

`Python` `Tesseract` `Claude API` `FastAPI`

### [Controle financeiro](https://github.com/GabrielUlhoa/controle-financeiro)

Aplicação web de finanças pessoais que importa extratos CSV e OFX, detecta duplicatas e acompanha orçamentos e metas.

`React` `TypeScript` `FastAPI` `PostgreSQL`

<a href="https://github.com/GabrielUlhoa/controle-financeiro"><img src="https://raw.githubusercontent.com/GabrielUlhoa/controle-financeiro/HEAD/docs/img/painel.png" alt="Painel do Controle financeiro, com saldo, receitas, despesas e evolução mensal" width="700"></a>

## Outras análises

- [Olist E-commerce Analytics](https://github.com/GabrielUlhoa/olist-ecommerce-analytics.): cerca de 100 mil pedidos em PostgreSQL, com painel em Power BI.
- [Atletas do ADCC](https://github.com/GabrielUlhoa/adcc-grappling-eda): o que diferencia os campeões entre 614 competidores de grappling.

## Ferramentas

| Área | Uso nos projetos |
|---|---|
| Dados | Python, SQL, pandas, dbt, DuckDB, PostgreSQL |
| Modelos | LightGBM, statsmodels, MLflow |
| Aplicações | FastAPI, Streamlit, React, TypeScript, Power BI |
| Engenharia | Docker, GitHub Actions, pytest, Playwright |
