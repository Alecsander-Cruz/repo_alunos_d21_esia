# Registro individual da atividade integradora · Alecsander D. Cruz

Caso: Ouvidoria de Vila Serena · Cartão: Volume · Data: 30/12/2026

| Pergunta | Sua resposta |
|---|---|
| 1. Qual decisão de arquitetura você vai defender no ADR? | Usar o `openai/gpt-oss-120b` na Groq, na modalidade On Demand (pagamento por uso), com esforço baixo. Com o triplo do volume ele continua, a um custo estimado de US$ 3,29 por mês, agora com fila de prioridade e chamadas em paralelo |
| 2. Que fato observável obrigaria a rever essa decisão? | Um urgente marcado como não urgente; mais de 20% de correções no mês; custo acima de US$ 5 no mês; mais de 1 hora fora do ar no mês; retirada do modelo; ou o limite da conta não permitir classificar um urgente dentro dos 15 minutos no pico |
| 3. O que dessa decisão vira código na D2.2, Integração de Modelos com APIs, Dados e Sistemas? | A chamada ao modelo atrás de uma camada própria, com modelo e parâmetros por configuração; a fila de prioridade com controle de taxa e repetição; a validação dos três campos; e o registro, com o tempo de espera na fila |
