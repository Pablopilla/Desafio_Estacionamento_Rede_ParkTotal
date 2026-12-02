# ParkTotal | Análise Estatística de Tarifa, Permanência e Faturamento

Análise exploratória e estatística da operação da Rede ParkTotal (51 unidades), feita em Python para apoiar a revisão da política de precificação (`tarifa_hora`). Projeto desenvolvido como desafio do bootcamp de Análise de Dados da Generation Brasil.

## Tecnologias e Ferramentas Utilizadas
- **Linguagem de Programação:** Python 3
- **Manipulação e Análise de Dados:** `pandas` e `numpy`
- **Visualização de Dados:** `matplotlib` e `seaborn`
- **Ambientes de Desenvolvimento:** Google Colaboratory (`.ipynb`) e Jupyter Notebook
- **Versionamento e Documentação:** Git, GitHub e Markdown

## Contexto de negócio

A diretoria quer revisar a política de tarifa e entender como se comportam a permanência dos veículos e o faturamento por estadia. Este projeto responde com estatística descritiva (tendência central e dispersão) e termina em recomendações práticas.

### Perguntas respondidas

- Os dados são confiáveis? A chave `vaga_id` está íntegra entre as duas tabelas?
- O que representam os registros sem `data_hora_saida` e como eles distorcem a média de `valor_pago`?
- Como se distribuem `valor_pago`, `duracao_min` e `tarifa_hora`?
- O valor pago muda conforme o `tipo_vaga` ou a `forma_pagamento`?
- Por que a média de `valor_pago` é maior que a mediana e o que isso indica sobre permanências longas?

## Dados

| Arquivo | Linhas | Descrição |
| :--- | :--- | :--- |
| `vagas.csv` | 10.200 | Cadastro de vagas: unidade, cidade, setor, andar, tipo_vaga e tarifa_hora |
| `movimentacoes.csv` | 42.000 | Entradas e saídas de veículos, valor_pago e forma_pagamento |

Chave de ligação: `vaga_id` (`movimentacoes` → `vagas`, relação muitos-para-um).

Os arquivos foram fornecidos pelo curso. Coloque-os na pasta `data/` para rodar o notebook.

## Metodologia

1. Carga dos dois arquivos e conferência de tipos com `df.info()`.
2. Validação da chave: 0 `vaga_id` órfãos; o merge manteve as 42.000 linhas.
3. Investigação dos 584 registros sem `data_hora_saida` (veículos ainda estacionados, todos com `valor_pago` = 0).
4. Conversão de `data_hora_entrada` e `data_hora_saida` para `datetime` e criação de `duracao_min` apenas para movimentações finalizadas (41.416).
5. Média, mediana, moda, desvio padrão, variância e amplitude de `valor_pago` (geral e finalizadas), `duracao_min` e `tarifa_hora`.
6. Comparação de `valor_pago` por `tipo_vaga` e por `forma_pagamento`, usando só as finalizadas.
7. Visualização da assimetria (histogramas, boxplots e dispersão).

## Principais resultados

### Qualidade dos dados

- 0 `vaga_id` órfãos em `movimentacoes`.
- 584 movimentações (1,4%) sem `data_hora_saida`, todas com `valor_pago` igual a R$ 0,00.
- Sem tratamento, essas linhas puxam a média de R$ 17,91 para R$ 17,66.

### Estatísticas descritivas

| Métrica | `valor_pago` (geral) | `valor_pago` (finalizadas) | `duracao_min` | `tarifa_hora` |
| :--- | :--- | :--- | :--- | :--- |
| Média | R$ 17,66 | R$ 17,91 | 119,41 min | R$ 9,01 |
| Mediana | R$ 13,39 | R$ 13,61 | 100,00 min | R$ 9,07 |
| Moda | 0,00 | 5,18 | 10,00 min | 7,22 |
| Desvio padrão | 15,26 | 15,22 | 85,24 | 3,47 |
| Variância | 232,95 | 231,78 | 7.266,66 | 12,03 |
| Mínimo | 0,00 | 0,50 | 10,00 | 3,00 |
| Máximo | 173,99 | 173,99 | 777,00 | 15,00 |
| Amplitude | 173,99 | 173,49 | 767,00 | 12,00 |

### `valor_pago` por tipo de vaga (finalizadas)

| `tipo_vaga` | Movimentações | Média | Mediana | Desvio padrão |
| :--- | :--- | :--- | :--- | :--- |
| comum | 29.681 | 18,00 | 13,68 | 15,24 |
| elétrico | 1.688 | 17,54 | 13,76 | 14,96 |
| idoso | 3.543 | 17,49 | 13,01 | 15,55 |
| moto | 3.914 | 17,48 | 13,23 | 14,94 |
| pcd | 2.590 | 18,26 | 13,96 | 15,13 |

### `valor_pago` por forma de pagamento (finalizadas)

| `forma_pagamento` | Movimentações | Média | Mediana | Desvio padrão |
| :--- | :--- | :--- | :--- | :--- |
| app | 8.224 | 17,98 | 13,67 | 15,22 |
| cartão | 14.517 | 17,80 | 13,40 | 15,29 |
| dinheiro | 4.198 | 17,69 | 13,44 | 15,16 |
| pix | 14.477 | 18,03 | 13,84 | 15,18 |

A correlação entre `duracao_min` e `valor_pago` é de 0,83.

## Gráficos

- Distribuição do valor pago
- Distribuição da duração
- Boxplots por tipo de vaga e forma de pagamento
- Duração x valor pago
- Efeito dos registros abertos
- Tipo de vaga: participação, média e mediana
- Forma de pagamento: participação, média e mediana
- Média vs mediana

## Insights e recomendações

1. **Tarifa para estadias longas.** A média de `valor_pago` (R$ 17,91) fica 32% acima da mediana (R$ 13,61), e a duração chega a 777 min. Recomendação: testar tarifa escalonada ou teto diário acima de um tempo de corte definido por percentis (P90 ou P95) de `duracao_min`, com piloto em algumas unidades.
2. **Meios de pagamento.** Cartão (35%) e pix (35%) lideram, seguidos de app (20%) e dinheiro (10%), e o ticket é igual entre eles (R$ 17,69 a R$ 18,03). Recomendação: incentivar pix e app por eficiência operacional (fila, manuseio de dinheiro), não por receita.
3. **Alocação de `tipo_vaga`.** A vaga comum concentra 71,7% das estadias, e o ticket médio é muito próximo entre os tipos (R$ 17,48 a R$ 18,26). Recomendação: decidir a alocação por giro por vaga e demanda, não por ticket; vagas elétricas e de moto só justificam expansão se o giro for alto.
4. **Tarifa por hora.** A `tarifa_hora` varia de R$ 3 a R$ 15 (desvio padrão de cerca de 38% da média). Recomendação: analisar a dispersão por unidade, setor e andar e padronizar em faixas se não houver justificativa.
5. **Registros em aberto.** Os 584 registros sem saída (1,4%) reduzem a média de R$ 17,91 para R$ 17,66. Recomendação: criar alerta de veículos sem saída além de 777 min (maior estadia finalizada) e excluí-los dos indicadores de faturamento.
