# Cinco problemas: degrau mínimo · trio 1 (simulado)

| Problema | Degrau mínimo | Critério decisivo | Por que o degrau abaixo não resolve |
|---|---|---|---|
| 1. Rede de academias | 1: chamada única ao modelo | Variabilidade da entrada (o custo do erro é baixo) | Uma regra no código não interpreta texto livre: em "horário do professor", não diferencia qual é o problema. |
| 2. Transportadora | 0: sem modelo | Variabilidade da entrada: nenhuma, o XML segue o leiaute oficial | Não se aplica (degrau 0): o código busca os campos direto no XML. |
| 3. Secretaria da universidade | 4: workflow de etapas fixas | Verificabilidade da saída: cada etapa pode ser conferida antes da seguinte | Uma só chamada faria listagem, comparação e parecer de uma vez, sem conferência entre as etapas; um erro na lista passaria para o parecer. |
| 4. Escritório de advocacia | 3: RAG | Conhecimento externo: 40.000 pareceres, com cerca de 100 novos por semana | O degrau 2 exigiria pôr a base no prompt, que ficaria grande demais. A busca traz só os pareceres relevantes e permite citar a origem. |
| 5. Distribuidora de energia | 2: chamada com contexto montado | Conhecimento externo: consumo dos últimos 6 meses e tarifa do cliente | No degrau 1 o prompt só tem instruções fixas e a pergunta; o modelo não saberia o consumo nem a tarifa do cliente. |
