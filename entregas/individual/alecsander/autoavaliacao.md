# Autoavaliação da atividade integradora · Alecsander D. Cruz

Caso: Ouvidoria de Vila Serena · Cartão: Volume · Data: 30/12/2026

| Nº | Item | Sim ou não | Evidência: trecho, número ou arquivo |
|---|---|---|---|
| 1 | A linha 1 nomeia a caixa das sete que muda, ou diz por que nenhuma muda, e diz quem valida a saída do modelo | sim | impacto-cartao.md, linha 1: "A caixa Aplicação passa a ser uma aplicação com fila de prioridade"; "A Validação continua conferindo a saída do modelo" |
| 2 | A linha 2 diz o degrau mínimo e o critério da aula 2 que decide | sim | linha 2: "degrau 1", "critério da variabilidade da entrada" |
| 3 | A linha 3 diz que medição refazer e por que um ranking público não a substitui | sim | linha 3: "Refazer a medição de latência, agora sob carga" |
| 4 | A linha 4 traz o custo mensal antes e depois, com a conta, e diz se a latência cabe no tempo exigido | sim | "US$ 1,10 antes, US$ 3,29 depois"; 0,000122 × 27.000 |
| 5 | Cada padrão de custo ou latência proposto na linha 4 declara o efeito na qualidade, ou diz "não medido" | sim | linha 4: fila de prioridade e paralelismo, "Efeito na qualidade: não medido" |
| 6 | A linha 5 diz, para a falha mais provável, como o sistema detecta, o que faz e o que o usuário vê | sim | linha 5: "erro da API e tempo de espera na fila"; "urgentes primeiro"; "confirmação do registro" |
| 7 | A seção 6 tem destino declarado para cada dado pessoal ou sensível do README | sim | secao-6.md: 5 linhas (nome, CPF, endereço, identidade do denunciante, saúde) |
| 8 | A seção 6 diz o que cada chamada registra e se o texto da entrada fica guardado | sim | secao-6.md: "Sim, sem nome, CPF e endereço", por 1 ano |
| 9 | Cada "muda" traz o número ou o nome novo, e cada "não muda" traz o motivo | sim | linhas 1, 4, 5 e 6 com nome ou número novo; linhas 2 e 3 com motivo |
| 10 | Um engenheiro de fora consegue contestar cada decisão com os números escritos | sim | número mais frágil: os 10% de divergência, que são suposição e definem o tamanho da fila humana |

O item que você mais quer melhorar antes da Atividade 2: o item 10, medindo a divergência de urgência com manifestações novas em vez de supor 10%.
