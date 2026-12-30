# Estimativa de custo e latência (aula 4)

Volume: 9.000 manifestações por mês (README do caso). Preços de `ferramenta/precos.json`, consultados em 26/11/2026: gpt-oss-120b a US$ 0,15 (entrada), 0,075 (entrada em cache) e 0,60 (saída) por 1 milhão de tokens.

## Arquitetura base (esforço padrão)

(437 × 0,15 + 179 × 0,60) ÷ 1.000.000 = US$ 0,00017295 por manifestação; × 9.000 = US$ 1,56 por mês.
Latência: 0,62 s do modelo (mediana medida; máxima 0,74 s) + até 1 s de contexto, validação e gravação (suposição) = cerca de 1,6 s.
Origem: `caso-1-ouvidoria__openai-gpt-oss-120b__20261223-203051.md`.

## Otimização 1: cache de prefixo (estimada)

Supondo 300 dos 437 tokens de entrada em cache: (300 × 0,075 + 137 × 0,15 + 179 × 0,60) ÷ 1.000.000 = US$ 0,00015045; × 9.000 = US$ 1,35 por mês (13% a menos).
Os 300 tokens são suposição. O cálculo considera que toda chamada aproveita o cache, que expira após 2 horas sem uso. Latência mantida, sem medição.

## Otimização 2: esforço de raciocínio baixo (medida)

US$ 0,000122 por chamada (505 tokens de entrada, 77 de saída) × 9.000 = US$ 1,10 por mês (cerca de 30% a menos). Latência: 0,46 s (máxima 0,58 s) + até 1 s = cerca de 1,5 s. Acerto: 30/30 em 2 repetições.
Origem: `caso-1-ouvidoria__openai-gpt-oss-120b__20261229-170017.md`.

## Limites da estimativa

- **Uma chamada por manifestação.** Mensagens sem conteúdo são resolvidas por regra, sem chamada (conta conservadora). Novas tentativas não entram: se todas as manifestações usassem 3 chamadas, a base iria a US$ 4,67 por mês.
- **Contagem de entrada instável.** A mesma mensagem aparece com cerca de 350 ou cerca de 610 tokens de entrada, sem causa identificada. A média subiu de 437 para 505 na otimização 2.
- **Preço a confirmar.** As páginas da Groq consultadas em 29/12/2026 mostram valores divergentes dos usados.
