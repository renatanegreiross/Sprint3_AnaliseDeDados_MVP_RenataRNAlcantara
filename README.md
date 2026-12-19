# MVP — Análise de Dados e Boas Práticas

## Análise Exploratória da Produção de Petróleo e Gás Natural e da Injeção de Gás no Offshore Brasileiro (2021–2025)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)
![Dados Públicos](https://img.shields.io/badge/Dados_Públicos-ANP-228B22)
![Análise Exploratória](https://img.shields.io/badge/Metodologia-EDA-1F4E79)

**Autora:** Renata Rocha de Negreiros Alcântara  
**Curso:** Pós-graduação em Ciência de Dados e Analytics  
**Disciplina:** Análise de Dados e Boas Práticas  
**Ano:** 2026

---

## 1. Acesso ao notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/renatanegreiross/Sprint3_AnaliseDeDados_MVP_RenataRNAlcantara/blob/main/MVP_AnaliseDeDados_Renata.ipynb)

**Recomenda-se a abertura do notebook pelo Google Colab**, que permite visualizar a documentação, os códigos, as tabelas e os gráficos, além de reproduzir integralmente as análises.

Em razão da quantidade de visualizações e resultados armazenados, a renderização diretamente no GitHub pode apresentar limitações.

---

## 2. Sobre o projeto

Este projeto tem como objetivo investigar o comportamento da produção offshore brasileira de petróleo e gás natural entre 2021 e 2025, utilizando dados públicos disponibilizados pela Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).

O trabalho contempla as etapas de investigação da estrutura dos arquivos, carregamento, diagnóstico de qualidade, análise exploratória, pré-processamento e validação dos dados.

O estudo possui caráter exploratório e descritivo, não contemplando a construção de modelos preditivos ou o estabelecimento de relações de causalidade.

## 3. Perguntas analíticas

| Hipótese | Pergunta investigada |
|---|---|
| H1 — Variabilidade produtiva | A produção mensal de petróleo apresenta diferentes níveis de variabilidade entre os campos offshore brasileiros? |
| H2 — Produção de petróleo e gás natural | A relação entre os volumes produzidos de petróleo e gás natural apresenta comportamentos distintos entre as bacias sedimentares brasileiras? |
| H3 — Produção de petróleo e injeção de gás | Campos offshore com maiores volumes de injeção de gás apresentam maiores volumes de produção de petróleo? Essa associação também é observada ao longo do tempo dentro de um mesmo campo? |

## 4. Conjunto de dados

Os dados utilizados são provenientes do portal de Dados Abertos da ANP, referentes à produção marítima nacional.

| Característica | Descrição |
|---|---|
| Fonte | Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP) |
| Período | Janeiro de 2021 a dezembro de 2025 |
| Cobertura temporal | 60 meses |
| Recorte operacional | Produção marítima (offshore) |
| Arquivos originais | 5 arquivos CSV |
| Registros integrados | 87.117 |
| Atributos originais | 21 |
| Atributos após pré-processamento | 14 |
| Data de obtenção | 28/11/2026 |

Os arquivos originais foram preservados sem tratamentos prévios, permitindo a reprodução das etapas de leitura, integração e transformação.

**Fonte oficial:** [Portal de Dados Abertos da ANP — Fase de Desenvolvimento e Produção](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/fase-de-desenvolvimento-e-producao).

## 5. Organização do repositório

```text
Sprint3_AnaliseDeDados_MVP_RenataRNAlcantara/
│
├── README.md
├── MVP_AnaliseDeDados_Renata.ipynb
│
└── dados/
    └── originais/
        ├── producao-mar-2021.csv
        ├── producao-mar-2022.csv
        ├── producao-mar-2023.csv
        ├── producao_por_poco_2024.csv
        └── producao-mar-2025.csv
```

| Componente | Finalidade |
|---|---|
| `README.md` | Apresentação do projeto e orientação para execução e avaliação. |
| `MVP_AnaliseDeDados_Renata.ipynb` | Relatório completo, contendo documentação, códigos, análises, resultados e validações. |
| `dados/originais/` | Arquivos originais da ANP utilizados no desenvolvimento do estudo. |

## 6. Guia de avaliação — Atendimento aos requisitos do MVP

A tabela a seguir apresenta a localização das evidências relacionadas aos requisitos acadêmicos, facilitando a navegação e a avaliação do trabalho.

| Nº | Requisito | Localização no notebook |
|---|---|---|
| 01 | Definição do problema, objetivo, unidade de observação e perguntas analíticas | Seção 1 |
| 02 | Proveniência, período, recortes, condições de uso e dicionário de dados | Seção 2 |
| 03 | Dimensões, tipos de dados e estatísticas descritivas | Seções 3.6, 4.1 e 5.2 |
| 04 | Diagnóstico de ausências, duplicidades, inconsistências e valores extremos | Seções 4.2 a 4.7 |
| 05 | Análise de distribuições e relações entre variáveis | Seções 4.6 e 5.2 a 5.6 |
| 06 | Interpretação das visualizações, evidências e limitações | Seções 4.6 e 5.3 a 5.6 |
| 07 | Registro das decisões metodológicas D1–D3 e comparação de alternativas | Seção 6.3 |
| 08 | Pré-processamento, preservação dos dados originais e validação das transformações | Seções 5.1, 6.2 e 6.4 |
| 09 | Prevenção de vazamento de dados ou justificativa de não aplicabilidade | Seção 6.1 |
| 10 | Respostas às perguntas, conclusão, limitações e próximos passos | Seções 7.1 e 7.2 |
| 11 | Referências bibliográficas e declaração de uso de IA | Seções 7.3 e 7.4 |
| 12 | Disponibilização dos dados, configuração do ambiente e acesso ao notebook | Cabeçalho e seção 3 |

O checklist acadêmico completo também está disponível na seção 8 do notebook.

**Não aplicabilidade:** os requisitos relacionados à divisão entre conjuntos de treinamento e teste, prevenção de vazamento em modelos preditivos e análise de classes-alvo não se aplicam à natureza exploratória e descritiva deste estudo.

## 7. Decisões metodológicas

As principais decisões metodológicas foram documentadas com suas respectivas evidências, alternativas avaliadas, justificativas, validações e limitações.

| Decisão | Tema |
|---|---|
| D1 | Consolidação analítica dos campos petrolíferos. |
| D2 | Seleção da produção total de gás natural para a análise da H2. |
| D3 | Definição dos critérios de elegibilidade para a análise da H3. |

O detalhamento das decisões e das comparações quantitativas entre alternativas está disponível na seção 6.3 do notebook.

## 8. Boas práticas e reprodutibilidade

Durante o desenvolvimento do projeto, foram adotadas as seguintes práticas:

- Preservação dos arquivos originais da fonte.
- Centralização das importações e documentação das versões das bibliotecas.
- Organização do código em etapas documentadas.
- Utilização de funções reutilizáveis para leitura e integração dos arquivos.
- Investigação e tratamento de particularidades estruturais dos arquivos CSV.
- Distinção entre valores ausentes e volumes iguais a zero.
- Preservação das versões original, exploratória e tratada dos dados.
- Fundamentação das decisões metodológicas por evidências quantitativas.
- Validação da integridade dos dados antes e após as transformações.
- Verificação da equivalência entre as agregações analíticas das bases exploratória e tratada.
- Documentação das limitações e oportunidades de melhoria.

## 9. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem de programação. |
| Pandas | Manipulação, integração e transformação dos dados. |
| NumPy | Operações numéricas e estatísticas. |
| SciPy | Análises estatísticas e medidas de correlação. |
| Matplotlib | Construção e personalização de visualizações. |
| Seaborn | Visualização estatística dos dados. |
| Google Colab | Ambiente de desenvolvimento e execução. |
| GitHub | Versionamento, armazenamento e disponibilização do projeto. |

As versões das bibliotecas utilizadas estão documentadas na seção 3.2 do notebook.

## 10. Instruções para execução

1. Acessar o notebook pelo botão **Open in Colab**, disponível no início deste README.
2. Iniciar um ambiente de execução no Google Colab.
3. Selecionar **Ambiente de execução → Executar tudo**.
4. Aguardar a conclusão das etapas de carregamento, diagnóstico, análise, pré-processamento e validação.

O notebook realiza automaticamente a clonagem do repositório e o acesso aos arquivos originais.

Não é necessário realizar o download manual dos dados, configurar caminhos locais ou fornecer credenciais pessoais.

## 11. Referências e transparência acadêmica

As referências bibliográficas utilizadas no desenvolvimento do estudo estão disponíveis na seção 7.3 do notebook.

A declaração de uso de Inteligência Artificial, incluindo a descrição das atividades apoiadas pela ferramenta, encontra-se na seção 7.4.

---

**Projeto acadêmico desenvolvido para a disciplina de Análise de Dados e Boas Práticas — 2026.**
