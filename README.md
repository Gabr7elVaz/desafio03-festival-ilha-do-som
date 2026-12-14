# Desafio 03 — Festival Ilha do Som 2026: por que os bares deram prejuízo?

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PedroBritoDEV/analise-festival-ilha-do-som/blob/main/desafio03_festival_ilha_do_som.ipynb)

> Evento fictício, para fins educacionais (Trilhas — Automação & Dados).

O festival (São Luís/MA, 14 e 15 de novembro de 2026) esgotou os ingressos, mas teve prejuízo nos bares e na praça de alimentação. Esta análise usa os **49 feedbacks** publicados no site do festival, coletados automaticamente (Make.com → [Google Sheets](https://docs.google.com/spreadsheets/d/1tNIG5wXpiSnC3YhPsaVj9MQHH5gei4nGh8I1tIdR364/edit?usp=sharing)).

## Perguntas
1. O prejuízo veio de **filas**, **falta de estoque** ou **falhas no pagamento**? Qual pesa mais?
2. Em que **horários** e **locais** os problemas se concentram?
3. Qual problema **fez o público desistir de comprar** (venda perdida)?
4. As reclamações de pagamento têm nota menor que as de fila e estoque? (teste de hipótese)

## Principais conclusões
- **Não houve uma causa única: as três hipóteses se confirmam e quase empatam.** Dos 49 feedbacks, 39 (80%) são reclamações: **Fila 14 (29%)**, **Pagamento 13 (27%)** e **Estoque 12 (24%)**. Só 8 são elogios (16%).
- **Pagamento é o problema mais grave.** Nota média de **1,2 estrela** contra **2,1** das reclamações de fila e estoque (teste t de Welch, valor-p < 0,001). Responde por **10 das 12 avaliações de 1 estrela (83%)** e **piorou no segundo dia** (5 → 8 reclamações).
- **Fila é o que mais gerou venda perdida.** Dos **8 comentários com desistência explícita** ("desisti", "fui embora sem comprar", "muita gente saindo da fila"), **6 são de fila** e 2 de pagamento.
- **77% das reclamações acontecem entre 20h e 23h** (30 de 39), em sequência: **filas a partir das 19h** (7 das 14), **estoque acabando depois das 20h** (todas as 12) e **pico de falhas de pagamento às 21h** (6 das 13), no horário do headliner.
- **Locais críticos:** **Bar Central** (12 reclamações, sobretudo fila e estoque), **Praça de Alimentação** (11, sobretudo estoque) e **Bar Palco Principal** (9, sobretudo pagamento).
- Nota média geral: **2,3 de 5**. Os elogios (média 4,8) são sobre shows, palcos e estrutura: o problema é a **operação de vendas**, não o festival.

## Recomendações para a próxima edição
1. **Pagamento:** maquininhas com chip de **duas operadoras + Wi-Fi dedicado**, modo offline na pulseira cashless e **caixa de contingência** em cada bar.
2. **Filas:** mais caixas no **Bar Central** e na **Praça de Alimentação** a partir das **19h**; separar a fila de **pagamento** da fila de **retirada**; sinalizar os bares com menos fila.
3. **Estoque:** reposição programada **antes das 20h** (bebidas, gelo, copos, água e pratos mais pedidos), dimensionada pelo pico de 20h–23h.
4. **Monitoramento em tempo real** de filas, falhas de pagamento e estoque por bar, para agir durante a noite.

## Arquivos
- `desafio03_festival_ilha_do_som.ipynb`: notebook com a análise completa (tabelas, gráficos e teste de hipótese)
- `dados/feedbacks_original.csv`: base original, exportada da planilha sem alterações
- `dados/feedbacks_tratado.csv`: base depois da preparação (data/hora convertidas, colunas `dia`, `hora`, `reclamacao` e `desistencia`)
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver
Clique em `desafio03_festival_ilha_do_som.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador
Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório: botão **Code → Download ZIP** (e descompacte), ou:
   ```
   git clone https://github.com/PedroBritoDEV/analise-festival-ilha-do-som.git
   ```
2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:
   ```
   pip install -r requirements.txt
   ```
3. Abra o Jupyter:
   ```
   python -m jupyter lab
   ```
4. Clique em `desafio03_festival_ilha_do_som.ipynb` e use **Run → Run All Cells**.

### No Google Colab (sem instalar nada)
1. Clique no botão **Abrir no Colab** no topo desta página.
2. No Colab, use **Ambiente de execução → Executar tudo**.

Se a pasta `dados/` não estiver junto, o notebook baixa os dados direto da planilha.
