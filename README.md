# Desafio 03 — O Mistério do Festival Ilha do Som

> Investigação de problemas operacionais por meio da Ciência de Dados e Automação.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

## 1. Identificação do projeto

- **Squad:** NextLab
- **Trilhas:** Ciência de Dados e Automação e IA
- **Evento:** Festival Ilha do Som 2026
- **Local:** São Luís – Maranhão
- **Período:** 14 e 15 de novembro de 2026
- **Ferramenta principal:** Python

### Integrantes

| Integrante | Trilha |
| :--- | :--- |
| Anna Beatriz Dias Cardoso | Ciência de Dados |
| Emilly Ramalho Martins | Ciência de Dados |
| Gabriel Vaz Ferreira | Ciência de Dados |
| Israel Nicolas Amorim Corrêa | Ciência de Dados |
| Ruan Patrick Diniz | Ciência de Dados |
| Pedro Henrique | Automação e IA |

## 2. Contextualização

Apesar do sucesso na venda de ingressos, o Festival Ilha do Som apresentou um prejuízo inesperado de aproximadamente 25% na operação dos bares e da praça de alimentação.

A organização identificou três possíveis fatores associados ao problema:

- Filas excessivas;
- Falta de estoque;
- Falhas nos sistemas de pagamento.

O objetivo deste projeto foi investigar esses problemas por meio do cruzamento dos registros de vendas com os relatos do público, identificando o ponto crítico da operação e propondo recomendações fundamentadas em dados.

> Evento fictício desenvolvido para fins educacionais.

## 3. Tecnologias utilizadas

| Tecnologia | Finalidade |
| :--- | :--- |
| Python | Linguagem principal da análise |
| Pandas | Tratamento e cruzamento dos dados |
| NumPy | Operações numéricas e validações |
| Matplotlib | Construção de gráficos |
| Seaborn | Mapas de calor e visualizações estatísticas |
| SciPy | Análise de correlação |
| OpenPyXL | Leitura e validação da planilha Excel |
| Jupyter Notebook | Desenvolvimento e documentação |
| Google Sheets | Integração entre as trilhas |
| Make | Automação dos processos |
| VS Code | Ambiente de desenvolvimento |
| Git e GitHub | Versionamento e publicação |

## 4. Fontes de dados

- [Site do Festival Ilha do Som](https://ilha-do-som.lovable.app/)
- [Página de relatos do público](https://ilha-do-som.lovable.app/feedback)
- [Base original de vendas](https://docs.google.com/spreadsheets/d/14GR12s0WB86Ew1_jHdAqYQtolxg8VNIOZexwCBgcTms/edit)
- [Tutorial oficial — Cruzamento e mapa de calor](https://docs.google.com/document/d/1N8gQRSoQBSlCUoH-7ikBx_m9QqNeC7B6GphtRxZPOew/edit)

### Planilha compartilhada do Squad NextLab

[Acessar a planilha compartilhada](https://docs.google.com/spreadsheets/d/1zSsAL16UfOH-z37vwOm8p7Y0pkRoFSsBwvtAD2SEByI/edit?usp=sharing)

A planilha contém os relatos, os registros de vendas, o cruzamento das bases, os mapas de calor e o resumo da investigação, representando o ponto de integração entre Ciência de Dados e Automação.

## 5. Metodologia

### 5.1 Tratamento das vendas

A base original continha 134 registros.

Foram realizados os seguintes procedimentos:

- Remoção de seis registros duplicados;
- Padronização dos nomes dos setores e das faixas horárias;
- Conversão dos valores monetários para formato numérico;
- Normalização da coluna de estoque zerado;
- Preservação dos valores ausentes na quantidade de vendas;
- Validação dos números oficiais de conferência;
- Exportação da base tratada.

Após o tratamento, foram obtidos 128 registros.

### 5.2 Preparação dos relatos

A base disponibilizada pela equipe de Automação continha 49 relatos.

Foram realizadas a validação dos identificadores, a padronização das categorias, a conversão das datas e a criação das faixas horárias utilizando `pd.cut()`.

Foram identificadas 39 reclamações operacionais relacionadas a filas, estoque e pagamento.

### 5.3 Cruzamento das bases

As bases foram agrupadas utilizando `groupby()` e integradas por meio da função `merge()` do Pandas.

As chaves de cruzamento foram `setor` e `faixa_horaria`.

A integração resultou em 16 combinações entre quatro setores comerciais e quatro faixas horárias, considerando os dois dias do festival.

### 5.4 Visualização e identificação do ponto crítico

Foram construídos mapas de calor utilizando `pivot_table()`, Matplotlib e Seaborn.

Também foi calculada a variação percentual das vendas em relação à faixa horária anterior de cada setor.

O ponto crítico foi definido como a combinação com maior quantidade de reclamações entre aquelas que apresentaram queda nas vendas, conforme a metodologia oficial.

## 6. Indicadores gerais

| Indicador | Resultado |
| :--- | ---: |
| Registros originais de vendas | 134 |
| Duplicatas removidas | 6 |
| Registros tratados | 128 |
| Setores comerciais | 4 |
| Faixas horárias | 4 |
| Faturamento total | R$ 225.993,47 |
| Transações recusadas | 339 |
| Registros com estoque zerado | 30 |
| Total de relatos | 49 |
| Reclamações operacionais | 39 |
| Combinações após o cruzamento | 16 |

Os números oficiais de conferência foram reproduzidos e validados durante a execução do notebook.

## 7. Mapas de calor

### 7.1 Mapa de calor de vendas

![Mapa de calor de vendas](imagens/mapa_vendas.png)

A Praça de Alimentação apresentou seu maior faturamento entre 18h e 20h, atingindo R$ 33.803,26, seguido de uma redução na faixa horária posterior.

### 7.2 Mapa de calor de reclamações

![Mapa de calor de reclamações](imagens/mapa_relatos.png)

A maior concentração de reclamações ocorreu na Praça de Alimentação, entre 20h e 22h, com dez registros de problemas operacionais.

## 8. Respostas às perguntas de investigação

### Pergunta 1 — Em qual horário e setor houve mais reclamação?

A maior concentração simultânea de reclamações ocorreu na **Praça de Alimentação, entre 20h e 22h**, com dez registros, correspondendo a 25,64% das 39 reclamações do festival.

Considerando todos os setores, a faixa de 20h a 22h concentrou 22 reclamações.

### Pergunta 2 — Qual foi o principal motivo das reclamações em cada local?

| Setor | Fila | Estoque | Pagamento | Total | Principal motivo |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Bar Central | 5 | 4 | 3 | 12 | Fila |
| Bar Lagoa | 3 | 1 | 3 | 7 | Fila / Pagamento |
| Bar Palco Principal | 3 | 2 | 4 | 9 | Pagamento |
| Praça de Alimentação | 3 | 5 | 3 | 11 | Estoque |
| **Total** | **14** | **12** | **13** | **39** | — |

Embora as filas tenham sido o problema mais frequente no festival como um todo, a falta de estoque foi o principal motivo identificado no ponto crítico.

### Pergunta 3 — Onde e quando as reclamações coincidem com a queda nas vendas?

O ponto crítico foi identificado na **Praça de Alimentação, entre 20h e 22h**.

| Indicador | Resultado |
| :--- | ---: |
| Faturamento na faixa anterior | R$ 33.803,26 |
| Faturamento no ponto crítico | R$ 27.538,66 |
| Redução do faturamento | R$ 6.264,60 |
| Variação das vendas | -18,53% |
| Total de reclamações | 10 |
| Reclamações de estoque | 4 |
| Reclamações de fila | 3 |
| Reclamações de pagamento | 3 |
| Registros com estoque zerado | 8 de 8 |
| Transações recusadas | 58 |
| Média de estrelas das reclamações | 1,60 |

A falta de estoque foi identificada como o principal problema no ponto crítico, sendo também observada nos registros operacionais de vendas.

Essa associação indica uma prioridade de intervenção, mas não permite atribuir integralmente o prejuízo financeiro do festival a uma única causa.

## 9. Análises complementares — Bônus

### 9.1 Média de estrelas por setor e horário

![Mapa de avaliação média do público](imagens/mapa_estrelas.png)

A menor avaliação média foi registrada no Bar Palco Principal, entre 22h e 00h, com 1,33 estrela.

A Praça de Alimentação apresentou avaliação média de 1,60 estrela no ponto crítico.

### 9.2 Concentração de reclamações por autor

| Indicador | Resultado |
| :--- | ---: |
| Total de reclamações | 39 |
| Nomes de autores distintos | 39 |
| Autores com mais de uma reclamação | 0 |
| Maior quantidade de reclamações por autor | 1 |

Não foi identificada concentração das reclamações em poucos nomes de autores.

### 9.3 Evolução das vendas ao longo da noite

![Evolução das vendas](imagens/evolucao_vendas.png)

A Praça de Alimentação apresentou redução no faturamento antes dos demais setores comerciais.

### 9.4 Correlação entre reclamações e variação das vendas

![Correlação entre reclamações e vendas](imagens/correlacao_vendas_relatos.png)

| Indicador | Resultado |
| :--- | ---: |
| Observações | 12 |
| Coeficiente de Pearson | -0,3549 |
| Valor-p | 0,2576 |
| Nível de significância | 5% |

Foi observada uma associação linear negativa na amostra. Entretanto, o valor-p obtido não indica significância estatística ao nível de 5%.

A análise possui caráter exploratório e não estabelece uma relação de causalidade.

## 10. Resumo — Contrato de saída

Os resultados foram organizados conforme o contrato de dados estabelecido no enunciado e validados com a aba Resumo da planilha do squad.

| Campo | Resultado |
| :--- | :--- |
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18,53% |
| `recomendacoes` | 1) Dimensionar o estoque mínimo e garantir a reposição contínua de alimentos e insumos na Praça de Alimentação antes das 20h, considerando os 4 relatos de problemas de estoque e a queda de 18,53% nas vendas. <br><br> 2) Implementar redundância de conexão e alternativas de pagamento para reduzir as falhas nas transações, considerando as 58 recusas na Praça de Alimentação e as 51 no Bar Palco Principal entre 20h e 22h. <br><br> 3) Separar as filas de compra e retirada, ampliar a capacidade de atendimento e reforçar a disponibilidade de caixas nos horários de maior demanda. |

## 11. Recomendações para a diretoria

### 1. Gestão de estoque

Dimensionar o estoque mínimo e garantir a reposição contínua de alimentos e insumos na Praça de Alimentação antes das 20h, considerando os 4 relatos de problemas de estoque e a queda de 18,53% nas vendas.

### 2. Infraestrutura de pagamento

Implementar redundância de conexão e alternativas de pagamento para reduzir as falhas nas transações, considerando as 58 recusas na Praça de Alimentação e as 51 no Bar Palco Principal entre 20h e 22h.

### 3. Otimização do atendimento

Separar as filas de compra e retirada, ampliar a capacidade de atendimento e reforçar a disponibilidade de caixas nos horários de maior demanda.

## 12. Integração com a Automação

O projeto integra as responsabilidades das duas trilhas.

**Automação e IA:**

- Coleta dos relatos do público;
- Alimentação da planilha compartilhada;
- Desenvolvimento dos cenários de automação;
- Envio automatizado dos resultados à diretoria.

**Ciência de Dados:**

- Tratamento e validação das bases;
- Cruzamento dos dados;
- Construção dos mapas de calor;
- Identificação do ponto crítico;
- Desenvolvimento das análises complementares;
- Documentação dos resultados.

Os cinco campos do contrato de saída foram validados e disponibilizados para a equipe de Automação.

## 13. Estrutura principal do repositório

```text
desafio03-festival-ilha-do-som/
│
├── analise/
│   ├── analise.ipynb
│   ├── planilha_squad.xlsx
│   └── requirements.txt
│
├── dados/
│   ├── relatos.csv
│   ├── vendas_original.csv
│   └── vendas_tratada.csv
│
├── imagens/
│   ├── mapa_vendas.png
│   ├── mapa_relatos.png
│   ├── mapa_estrelas.png
│   ├── evolucao_vendas.png
│   └── correlacao_vendas_relatos.png
│
├── .gitignore
└── README.md
```

## 14. Como executar o projeto

O notebook foi desenvolvido e validado utilizando Python 3.14.2.

### Visualização direta

[Acessar o notebook principal](analise/analise.ipynb)

É possível visualizar os códigos, as tabelas e os gráficos diretamente pelo GitHub, sem instalar as bibliotecas.

### Execução local

**1. Clonar o repositório:**

```bash
git clone https://github.com/Gabr7elVaz/desafio03-festival-ilha-do-som.git
cd desafio03-festival-ilha-do-som
```

**2. Criar o ambiente virtual:**

```bash
python -m venv .venv
```

**3. Ativar o ambiente virtual no Windows:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**4. Instalar as dependências:**

```bash
python -m pip install -r analise/requirements.txt
```

**5. Executar o notebook:**

```bash
python -m notebook analise/analise.ipynb
```

Também é possível utilizar o VS Code, selecionar o ambiente virtual como kernel e executar todas as células com Run All.

## 15. Considerações finais

A investigação identificou a Praça de Alimentação, entre 20h e 22h, como o ponto crítico do Festival Ilha do Som.

A redução de 18,53% no faturamento, acompanhada de dez reclamações operacionais e oito registros com estoque zerado, evidenciou a necessidade de priorizar melhorias no abastecimento, sem desconsiderar os problemas de atendimento e pagamento.

Os resultados obtidos demonstram a importância da integração de diferentes fontes de dados para a identificação de problemas operacionais e a elaboração de estratégias fundamentadas em evidências.

O trabalho desenvolvido pelo Squad NextLab reforça o potencial da integração entre Ciência de Dados e Automação e IA na transformação de dados em informações estratégicas, contribuindo para a eficiência operacional e a melhoria dos processos de tomada de decisão.

---

**NextLab | Ciência de Dados e Automação e IA | 2026**

Projeto desenvolvido para fins educacionais no programa Trilhas.