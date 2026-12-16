# Desafio 03: O Mistério do Festival Ilha do Som

## Sobre o projeto

Este projeto foi desenvolvido para analisar os dados de vendas e os relatos dos participantes do Festival Ilha do Som, realizado nos dias 14 e 15 de novembro de 2026, em São Luís (MA).

O objetivo foi identificar os principais problemas operacionais que podem ter contribuído para perdas nas operações comerciais do festival.

## Objetivos

- Analisar os dados de vendas dos pontos comerciais.
- Organizar e categorizar os relatos dos participantes.
- Identificar os locais e horários com maior concentração de problemas.
- Cruzar os relatos com os dados de faturamento.
- Apontar possíveis causas e propor melhorias.

## Ferramentas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Metodologia

Foram realizadas etapas de limpeza e organização dos dados, remoção de registros duplicados, padronização de informações e classificação dos relatos por categoria.

Em seguida, os dados de relatos foram cruzados com os dados de vendas, considerando os pontos comerciais e as faixas de horário.

## Principais resultados

A análise identificou a **Praça de Alimentação, entre 20h e 22h**, como o ponto crítico de maior concentração de relatos associados à queda de faturamento.

- Total de relatos: 10.
- Estoque: 4 relatos.
- Fila: 3 relatos.
- Pagamento: 3 relatos.
- Variação do faturamento em 14/11: -24,17%.
- Variação do faturamento em 15/11: -12,99%.
- Registros de estoque zerado: 8.
- Transações recusadas: 58.

O Bar Central também apresentou uma queda expressiva de faturamento, de 48,30%, entre 20h e 22h e 22h e 00h, no dia 15/11.

## Recomendações

- Reforçar a reposição de produtos.
- Monitorar os níveis de estoque durante os horários de maior movimento.
- Melhorar a organização das filas.
- Investigar as transações recusadas.
- Acompanhar o desempenho dos pontos comerciais em tempo real.

## Conclusão

O cruzamento dos relatos dos participantes com os dados de vendas permitiu identificar pontos críticos da operação do festival. Os resultados indicam a necessidade de melhorias no controle de estoque, no atendimento e nos meios de pagamento, buscando reduzir perdas e melhorar a experiência do público.

## Arquivos do projeto

- `analise_festival_ilha_do_som.ipynb`: notebook com o processo completo de análise.
- `Resumo_festival.csv`: tabela resumo com o resultado final.
- `dados-festival-ilha-do-som - (1).xlsx`: base de relatos utilizada na análise.
