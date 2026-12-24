# Registro da prática da aula 3

- Nome: Alecsander D. Cruz
- Trio e caso: trio 1 (simulado), caso 1, Ouvidoria de Vila Serena
- Origem dos resultados (execução real, gravação, execução observada ou simulação): execução real na Groq, em 23/12/2026, rodada por mim.

## 1. O que o trio produziu e qual foi a minha parte

Seção 3 (modelo e provedor). Trio simulado: rodei as duas medições, defini o critério e tomei a decisão; o Claude Code fez as perguntas, leu os resultados, sugeriu ajustes e redigiu o documento.

## 2. O que conferi

| Critério | Evidência: trecho, número ou arquivo | Passou? |
|---|---|---|
| Critério escrito antes da medição | Seção 3: 20:23; medições às 20:29 e 20:30 | Sim |
| Acerto mínimo, campos e latência máxima | Seção 3: 12/15, três campos, 10 s | Sim |
| Uma medição de cada modelo, mesmo prompt | `resultados/`, versão d0636948 | Sim |
| Tabela com as cinco medidas | Seção 3 | Sim |
| Números rastreáveis | `.md` das duas medições; custo mensal calculado a partir deles | Sim |
| Privacidade e dependência preenchidas | Seção 3 | Sim |
| Decisão com modelo, resultado no critério e condição | Seção 3: gpt-oss-120b | Sim |

## 3. Uma decisão que eu defendo

Até 3 linhas. Esta decisão pode virar o seu ADR da Atividade 2.

Usar o gpt-oss-120b: acertou 15/15 contra 10/15 do 20b e não perdeu nenhum urgente. Custa cerca de US$ 2 por mês, o que é viável.

## 4. Minha resposta

Que fato faria o seu trio refazer a medição e talvez trocar de modelo? Até 5 frases.

Erros frequentes em casos reais (mais de 20% corrigidos no mês, ou um urgente perdido). Custo mensal acima de US$ 5. Serviço fora do ar por mais de 1 hora no mês, ou retirada do modelo.
