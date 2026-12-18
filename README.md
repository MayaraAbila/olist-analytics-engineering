# olist-analytics-engineering

Pipeline analítico com dbt + DuckDB sobre o dataset público Olist (e-commerce brasileiro): camadas staging → marts, testes e documentação.

> 🚧 Projeto em construção, como parte dos meus estudos de Analytics Engineering.

## Dados
Brazilian E-Commerce Public Dataset by Olist, disponível no Kaggle.
Os arquivos CSV não são versionados neste repositório.

## Fluxo de dados
![Fluxo do ticket médio](docs/fluxo_ticket_medio.png)

## Stack
- dbt
- DuckDB
- SQL

## Roadmap
- [ ] Camada staging
- [ ] Testes e documentação
- [ ] Modelo dimensional (fato de vendas + dimensões)
- [ ] Modelo incremental
- [ ] Orquestração e CI
