# Desafio 03: O Mistério do Festival Ilha do Som 🎶

Análise de dados de vendas e relatos dos participantes do **Festival Ilha do Som** (São Luís - MA, 14 e 15 de novembro de 2026) para identificar os principais gargalos operacionais que causaram queda de faturamento nos pontos comerciais.

## 1. Squad

| Integrante | Trilha |
| :--- | :--- |
| Gustavo Coelho Lima | Ciência de Dados |
| Lucas Moraes Martins | Ciência de Dados |
| Alexandre da Silva Santos | Ciência de Dados |
| Anderson Silva dos Santos Dantas | Automação |
| Enos Gustavo da Cruz | Ciência de Dados |
| Ronyelson Soares Alves | Automação |

## 2. Ferramenta usada

- **Python** (Pandas, NumPy, Matplotlib, Seaborn e OpenPyXL), executado no Google Colab.
- O notebook executado com todas as saídas está em [`analise/analise.ipynb`](analise/analise.ipynb) e as dependências em [`analise/requirements.txt`](analise/requirements.txt).

## 3. Link da planilha do squad

Não utilizamos a planilha modelo do Google Sheets, pois todo o tratamento, cruzamento e geração dos gráficos foram feitos diretamente em **Python**. Os 5 campos consolidados do contrato de saída estão salvos em [`dados/resumo.csv`](dados/resumo.csv) e apresentados na seção **Resumo** abaixo.

## 4. Como fizemos

1. **Tratamento das vendas:** Importamos a base da produtora (`134` registros), removemos `6` linhas duplicadas (restando `128` registros válidos: 4 pontos de venda × 2 dias × 16 meias horas), convertemos `valor_vendido` para formato numérico (`R$ 225.993,47` no total: `R$ 113.705,11` em 14/11 e `R$ 112.288,36` em 15/11) e padronizamos os nomes de `setor`, `faixa_horaria` e `estoque_zerado`.
2. **Preparação dos relatos:** Limpamos a base de relatos (`197` linhas brutas), removendo colunas vazias e `147` linhas em branco, o que resultou em **49 relatos reais** (`22` em 14/11 e `27` em 15/11). Extraímos a faixa horária em intervalos de 2 horas e filtramos os **39 relatos de problema** (`Fila`, `Estoque` e `Pagamento`) registrados nos 4 pontos comerciais.
3. **Cruzamento:** Agrupamos o faturamento (`valor_vendido`) e os relatos de problema por setor e faixa horária (consolidado e por dia), calculando a variação percentual do faturamento entre intervalos consecutivos.
4. **Mapas de calor:** Geramos os mapas de calor de faturamento e de relatos por setor e faixa horária para identificar visualmente onde as reclamações coincidem com as quedas de vendas.

## 5. Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

## 6. Respostas às 3 perguntas

**1. Em qual horário e setor houve mais reclamação?**
Na **Praça de Alimentação, das 20h às 22h**, com **10 relatos de problema** (`5` em 14/11 e `5` em 15/11). No festival inteiro, a faixa **20h - 22h** concentrou **22 dos 39** relatos de problema. Somando todo o evento, o setor com mais relatos de problema foi o **Bar Central** (**12 relatos**), seguido pela **Praça de Alimentação** (**11 relatos**), **Bar Palco Principal** (**9 relatos**) e **Bar Lagoa** (**7 relatos**).

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Fila | Estoque | Pagamento | Principal motivo |
| :--- | :---: | :---: | :---: | :--- |
| Bar Central | **5** | 4 | 3 | **Fila** |
| Bar Lagoa | **3** | 1 | **3** | **Fila e Pagamento (empate)** |
| Bar Palco Principal | 3 | 2 | **4** | **Pagamento** |
| Praça de Alimentação | 3 | **5** | 3 | **Estoque** |

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na **Praça de Alimentação, das 20h às 22h**. Esse intervalo concentrou **10 relatos de problema** (`4` de **Estoque**, `3` de **Fila** e `3` de **Pagamento**) acompanhados de queda expressiva de faturamento nos dois dias em comparação à faixa anterior (`18h - 20h`): **-24,17%** em 14/11 (de R$ 16.761,85 para R$ 12.711,23) e **-12,99%** em 15/11 (de R$ 17.041,41 para R$ 14.827,43) — uma retração consolidada de **-18,53%** (de R$ 33.803,26 para R$ 27.538,66). Os dados operacionais confirmam **8 registros de estoque zerado** (todas as meias horas das 20h às 22h nos dois dias) e **58 transações recusadas** (`31` em 14/11 e `27` em 15/11).

## 7. Resumo

| ponto_critico | principal_motivo | qtd_relatos_ponto_critico | variacao_vendas | recomendacoes |
| :--- | :--- | :---: | :--- | :--- |
| Praça de Alimentação - 20h às 22h | Estoque | 10 | 14/11: -24,17%; 15/11: -12,99% | Reforçar reposição de estoque, monitorar produtos críticos e investigar as transações recusadas. |

## 8. Recomendações para a diretoria

1. **Reforçar a reposição e o monitoramento de estoque antes do pico:** dimensionar o estoque da Praça de Alimentação pelo volume da faixa das 18h - 20h (horário de maior venda do festival, com R$ 33.803,26) e realizar reposição preventiva antes das 20h, evitando a ruptura total registrada nas 8 meias horas entre 20h e 22h.
2. **Criar contingência para os meios de pagamento entre 20h e 00h:** disponibilizar maquininhas reserva, conexão dedicada para Pix/pulseira cashless e operação offline na Praça de Alimentação (`58` transações recusadas entre 20h e 22h) e no Bar Palco Principal (onde Pagamento foi o principal motivo de reclamação, com `4` relatos).
3. **Reorganizar filas e dimensionar caixas nos horários críticos:** ampliar o número de caixas ativos e separar filas de pagamento e retirada na Praça de Alimentação (`3` relatos de fila no pico) e no Bar Central (principal queixa do setor, com `5` relatos), acompanhando os indicadores operacionais em tempo real.
