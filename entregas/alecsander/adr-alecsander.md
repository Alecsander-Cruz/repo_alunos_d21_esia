# ADR: usar o gpt-oss-120b para classificar as manifestações da ouvidoria

Autor: Alecsander D. Cruz · Trio: 1 (simulado) · Data: 29/12/2026 · Status: proposta

## Contexto

A ouvidoria leva em média 4 dias para encaminhar uma manifestação, e as urgentes esperam na mesma fila das demais. Um modelo classifica cada uma em tipo, secretaria e urgência, muito mais rápido que a leitura manual. O pior erro é marcar um urgente como não urgente, o que pode estourar o prazo de 15 minutos. O volume é de 9.000 por mês, com pico de 600 num dia. Há dados de saúde, sensíveis pela LGPD: eles vão ao provedor externo sem nome, CPF e endereço. O uso de dados reais depende de um parecer único do encarregado de dados, emitido antes de o sistema entrar em operação.

## Decisão

Usar o `openai/gpt-oss-120b` na Groq, na modalidade On Demand (pagamento por uso, com preço e limites a confirmar antes da produção), com esforço de raciocínio baixo. Ele passou no critério de aceite (15/15 na medição de escolha, contra 10/15 do gpt-oss-20b) e, com esforço baixo, acertou 30/30 em 2 repetições das mesmas 15 entradas, sem perder urgente.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| `openai/gpt-oss-20b` | Não atingiu o critério: 10/15 (mínimo 12) e um urgente classificado como não urgente. |
| Regras, sem modelo | O texto é livre: as regras ficariam muito complexas e, talvez, não resolvessem o problema. |
| Modelo em servidor próprio | A prefeitura não tem servidor com GPU; a compra ou o aluguel tende a custar muito mais que a nuvem (não estimado), mesmo considerando os cuidados com dados sensíveis. |

## Consequências

- Positivas:
  - Registro e classificação muito mais rápidos (cerca de 1,5 s no caminho normal), a um custo estimado de US$ 1,10 por mês.
  - Menos funcionários dedicados à classificação manual. Ainda há fila de conferência: cerca de 30 por dia, supondo 10% de divergência.
- Negativas e riscos:
  - Dados de saúde vão a um provedor externo, com risco de vazamento, mesmo sem nome, CPF e endereço.
  - Alta dependência da Groq: se sair do ar ou retirar o modelo, a classificação fica manual, pois ainda não há reserva.
  - A escolha se apoia em apenas 15 entradas distintas; o erro em casos reais é desconhecido.

## Modelo e versão

`openai/gpt-oss-120b`, provedor Groq, esforço `low`, temperatura 0. Prompt do caso, versão d0636948. Medições: 23/12/2026 (escolha) e 29/12/2026 (esforço baixo).

## Condição de revisão

Rever se ocorrer qualquer um destes fatos:

- a equipe corrigir mais de 20% das classificações no mês;
- um caso urgente ser classificado como não urgente;
- o custo mensal passar de US$ 5;
- o serviço ficar mais de 1 hora fora do ar, somando o mês;
- o modelo ser retirado de circulação.

---

**Uso de IA:** escrito com o Claude Code (Claude Sonnet 5.6, esforço médio). Respondi às perguntas e tomei a decisão; o assistente sugeriu ajustes e redigiu o texto.
