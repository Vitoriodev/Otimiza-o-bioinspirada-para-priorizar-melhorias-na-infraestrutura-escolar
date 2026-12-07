# Otimização bioinspirada para priorizar melhorias na infraestrutura escolar

Projeto de otimização pura com microdados do Censo Escolar para priorizar melhorias de infraestrutura por município. Avaliamos um único algoritmo genético em duas configurações de taxa de mutação (baixa e alta), executadas com as mesmas cinco seeds para comparar benefício, custo e variação entre execuções. Não há etapa de Machine Learning.

## Como preparar os dados

1. Baixe os microdados do Censo Escolar no portal do [Inep](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-escolar).
2. Extraia os arquivos ZIP (ou deixe os CSVs dentro das pastas extraídas) na pasta `dados/`, na raiz do projeto. Mantenha os nomes originais e a hierarquia de pastas fornecida pelo Inep; o notebook procura recursivamente arquivos CSV dentro dessa pasta.
3. Para cada ano analisado, coloque o CSV de escolas/microdados correspondente em `dados/`. O notebook seleciona arquivos cujo nome/caminho contém o ano. Para 2025, ele procura um arquivo cujo nome contenha `Tabela_Escola`.
4. Abra `notebook_otimizacao_censo_escolar.ipynb` na raiz do projeto (Jupyter ou Google Colab) e execute as células em ordem. Se usar Colab, envie/clonе o projeto e os dados para que a pasta `dados/` esteja junto do notebook.

Exemplo da estrutura esperada:

```text
projeto/
├── notebook_otimizacao_censo_escolar.ipynb
└── dados/
    ├── microdados_censo_escolar_2023.zip
    ├── microdados_censo_escolar_2023/...
    │   └── .../dados/microdados_ed_basica_2023.csv
    └── ...
```

Os arquivos públicos são grandes e não precisam ser versionados no Git. Resultados intermediários e gráficos ficam em `dados_tratados/` e `graficos/`. Execute novamente todas as células do notebook para gerar os resultados atualizados do algoritmo genético; arquivos CSV que já estavam na pasta antes dessa execução podem conter análises antigas e não devem ser usados como resultados atuais.

### Nomes dos Dicentes:
    Vitorio Augusto Moraes Cunha
    João Manoel Medeiros Matos
