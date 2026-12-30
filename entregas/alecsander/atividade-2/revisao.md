# Revisão do documento · trio 1 (Ouvidoria de Vila Serena)

**Revisão feita por IA, não por outro trio.** Não há outro trio: o checklist foi preenchido pelo modelo Claude Haiku 5.5, em 29/12/2026, sem participar da escrita do documento.

## Checklist preenchido (antes dos ajustes)

| # | Item | Sim ou não | Evidência ou lacuna |
|

A pergunta que o trio revisado precisa responder primeiro: quando o modelo marcar "não urgente" para um texto como o do telhado rachado, o que o sistema faz?

## Respostas do trio

| Item | Resposta |
|---|---|
| 1. Degrau justificado | Sem mudança. |
| 2. Modelo por medição | Mantido. O prompt medido é o `prompt.md` original do caso, sem edição (o código d0636948 corresponde a ele). Continua válida a ressalva: as mesmas 15 entradas escolhem e medem. |
| 3. Custo e latência | A linha inicial passou a se chamar "arquitetura base", e a configuração adotada (esforço baixo, US$ 1,10) está indicada. O preço fica a confirmar no console da Groq. |
| 4. Efeito das otimizações | Sem mudança. O cache continua não medido. |
| 5. Falhas | Termos de risco ampliados, pergunta de urgência ao cidadão, orientação de emergência, atendimento fora do expediente, volume da fila humana e decisão por um modelo reserva. Os termos foram escolhidos olhando as entradas de teste e precisam de teste com manifestações novas. O pico pelo limite de chamadas continua sem cálculo próprio. |
| 6. Dado sensível | Dados de saúde declarados sensíveis; corte de identificação marcado como previsto e não testado; retenção zero ativada; dados reais só após o parecer. A hipótese legal do art. 11 da LGPD e a transferência internacional ficam para o parecer. Prazo do protocolo segue N/D. |
| 7. Registro | Campos das seções 1 e 6 igualados (parâmetros e custo). |
| 8. Contestável com números | Parcial. Incluídos o volume da fila e o tempo por conferência, ambos como suposição. Faltam medir a taxa de divergência e o tempo real de atendimento. |

Pergunta do revisor: o caso do telhado agora casa com os termos "cair" e "rachad" e vai para conferência humana, mesmo que o modelo diga "não urgente".
