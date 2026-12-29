# Engenharia de Dados na Prática | Arquitetura Medallion

Projeto acadêmico desenvolvido nas disciplinas de **Fundamentos de Engenharia de Dados** e **Engenharia de Dados na Prática**, da pós-graduação em Engenharia de Dados e Inteligência Artificial da Anhanguera.

O projeto demonstra a construção de um pipeline local de tratamento de dados de produtos, desde a ingestão de arquivos CSV até a criação de uma dimensão para consumo analítico, utilizando Python, SQL e DuckDB.

## Objetivo

Aplicar os fundamentos de Engenharia de Dados em um cenário prático, organizando o processamento em camadas de qualidade e refinamento progressivos, com foco em:

- Ingestão e preservação dos registros de origem;
- Rastreabilidade por arquivo e data de ingestão;
- Deduplicação e aplicação de uma regra de negócio;
- Padronização de nomes e tipos de dados;
- Preparação de uma dimensão de produtos para análises;
- Versionamento e documentação do projeto.

## Arquitetura do projeto

O pipeline é inspirado na arquitetura **Medallion**, com as camadas Bronze, Silver e Gold, precedidas pela área de Landing.

```mermaid
flowchart LR
    A["LANDING<br/>Arquivos CSV"] --> B["BRONZE<br/>bronze_z0019<br/>Dados brutos e metadados"]
    B --> C["SILVER<br/>silver_produtos<br/>Deduplicação e tipagem"]
    C --> D["GOLD<br/>dim_produtos<br/>Dimensão de produtos"]
    style A fill:#edf2f7,stroke:#64748b,color:#172033
    style B fill:#f3d5b5,stroke:#a66b31,color:#44280f
    style C fill:#e7ebef,stroke:#7a8792,color:#263238
    style D fill:#fff0b3,stroke:#b58a16,color:#4d3800
```

O armazenamento das tabelas é realizado localmente em um banco DuckDB (`dados_duckdb.db`). A camada Gold é representada pela dimensão final; não há, nesta versão, uma camada de relatórios ou dashboards integrada.

| Camada | Notebook | Principais atividades | Saída |
| --- | --- | --- | --- |
| Landing | — | Recebimento dos arquivos CSV de exemplo | Dados de origem |
| Bronze | `ingestao.ipynb` | Leitura dos CSVs, inclusão do nome do arquivo e timestamp de ingestão, persistência dos registros brutos | `bronze_z0019` |
| Silver | `enriquecimento.ipynb` | Seleção do registro mais recente por produto, renomeação de colunas e definição de tipos | `silver_produtos` |
| Gold | `refinamento.ipynb` | Seleção dos atributos necessários à dimensão e persistência da tabela final | `dim_produtos` |

## Regra de negócio

Quando um produto aparece em mais de um arquivo, o pipeline seleciona o registro com a data de ingestão mais recente.

Para isso, o notebook de enriquecimento utiliza uma função de janela SQL, particionando os registros pelo identificador do produto e ordenando-os pelo timestamp de ingestão:

```sql
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY NATBR
               ORDER BY data_ingestao DESC
           ) AS row_num
    FROM bronze_z0019
) AS registros
WHERE row_num = 1;
```

A consulta acima apresenta a lógica central de seleção, sem o filtro de data fixo presente no notebook original.

### Exemplo prático

Na amostra utilizada, o produto **PREGO (ID 1003)** aparece em dois arquivos:

| Produto | Arquivo de origem | Preço |
| --- | --- | ---: |
| PREGO | `z0019_1.csv` | 50 |
| PREGO | `z0019_2.csv` | 60 |

Como o segundo arquivo foi ingerido posteriormente, o preço 60 é selecionado na camada Silver e levado à dimensão final. A camada Bronze preserva os dois registros.

| Indicador | Resultado demonstrado nos notebooks |
| --- | ---: |
| Arquivos CSV de exemplo | 2 |
| Registros brutos na Bronze | 6 |
| Produtos distintos na Silver | 5 |
| Produtos na dimensão final (Gold) | 5 |

## Estrutura do repositório

```text
myproject_eng_ia_01/
├── landing/
│   ├── z0019_1.csv
│   └── z0019_2.csv
├── scripts/
│   ├── ingestao.ipynb
│   ├── enriquecimento.ipynb
│   └── refinamento.ipynb
├── Dicionario.xlsx
└── README.md
```

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Python | Implementação do pipeline |
| Pandas | Leitura, manipulação e tipagem dos dados |
| DuckDB | Banco de dados analítico local e persistência das tabelas |
| SQL | Consultas, regras de negócio e operações de banco de dados |
| Jupyter Notebook | Desenvolvimento e documentação dos experimentos |
| Git e GitHub | Controle de versão do código |
| Excel | Dicionário de dados |

## Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/Lucgd97/myproject_eng_ia_01.git
cd myproject_eng_ia_01
```

### 2. Prepare o ambiente Python (Windows / Git Bash)

O ambiente utilizado no desenvolvimento foi o Python 3.13.1. Para isolar as dependências, recomenda-se criar um ambiente virtual:

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install pandas duckdb jupyter ipykernel
```

No VS Code, selecione o interpretador/kernel do ambiente `.venv` antes de executar os notebooks. Em Linux ou macOS, o comando de ativação é `source .venv/bin/activate`.

### 3. Execute as etapas na ordem

Abra os notebooks da pasta `scripts/` no VS Code ou no Jupyter e execute as etapas:

1. [Ingestão — Bronze](scripts/ingestao.ipynb)
2. [Enriquecimento — Silver](scripts/enriquecimento.ipynb)
3. [Refinamento — Gold](scripts/refinamento.ipynb)

Use a pasta `scripts/` como diretório de trabalho para que os caminhos relativos dos CSVs funcionem e os três notebooks acessem o mesmo banco local.

> **Atenção:** esta é uma versão acadêmica, desenvolvida de forma exploratória. Na ingestão, crie a tabela, insira os dois arquivos e renomeie `bronze_produtos` para `bronze_z0019` antes de consultá-la. No enriquecimento, ajuste ou retire o filtro de data fixo para incluir os registros recém-ingeridos. Para repetir o exercício sem duplicar registros, use um banco de teste novo ou limpe conscientemente as tabelas do exercício antes de novas inserções.

### 4. Consulte o resultado

A dimensão final contém os atributos `id`, `nome` e `preço`. Após a execução, ela pode ser consultada no DuckDB:

```sql
SELECT *
FROM dim_produtos
ORDER BY id;
```

## Documentação

O arquivo [Dicionario.xlsx](Dicionario.xlsx) complementa a documentação do projeto.

## Próximas evoluções

- [ ] Parametrizar caminhos e datas de processamento;
- [ ] Automatizar a ingestão de todos os arquivos da Landing;
- [ ] Tornar as cargas idempotentes (sem duplicação em reexecuções);
- [ ] Implementar testes de qualidade e tratamento de erros;
- [ ] Adicionar logs de execução e métricas de processamento;
- [ ] Criar um arquivo `requirements.txt` com versões das dependências;
- [ ] Evoluir a modelagem e explorar integração com ferramentas de BI.

## Autor

**Lucas Gilio Ducci**

Profissional de Business Intelligence, Inteligência Comercial e Analytics, ampliando a atuação em Engenharia de Dados e Inteligência Artificial.

- [LinkedIn](https://www.linkedin.com/in/lucas-gilio-ducci/)
- [GitHub](https://github.com/Lucgd97)

Projeto acadêmico com dados de exemplo, voltado ao aprendizado e à aplicação prática dos conceitos de Engenharia de Dados.
