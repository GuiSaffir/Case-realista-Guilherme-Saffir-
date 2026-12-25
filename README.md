# Quais créditos comprar com R$ 2 milhões?

Case de estudo: recebi uma lista de créditos judiciais à venda e precisava decidir quais valiam a pena.

O preço de um crédito depende de quando ele vai ser pago. Então usei um histórico de pagamentos para estimar o prazo de cada estado e calcular quanto cada oferta vale hoje.

**Os dados são fictícios.**

## O que encontrei

- Das 23 ofertas que analisei, só 9 estavam baratas
- Eu compraria 7 delas, por R$ 1,76 milhão. Pelas minhas contas, valem R$ 2,12 milhões
- O estado Oeste parecia pagar rápido, mas 57% dos créditos de lá ainda não tinham sido pagos. Deixei de fora
- Se tudo atrasar um ano, só 4 créditos continuam valendo mais do que custam

## Como rodar

Baixe os três arquivos na mesma pasta e abra o notebook no Jupyter ou no Google Colab.

- `case_creditos_judiciais.ipynb`: a análise
- `historico_pagamentos.csv`: histórico de pagamentos
- `ofertas.csv`: créditos à venda

## Premissas

Correção de 4% ao ano e retorno desejado de 20% ao ano. Não considerei impostos nem honorários.
