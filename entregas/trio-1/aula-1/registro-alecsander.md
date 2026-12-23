# Registro da prática da aula 1

- Nome: Alecsander D. Cruz
- Trio e caso: trio 1 (simulado), caso 1, Ouvidoria de Vila Serena
- Origem dos resultados (execução real, gravação, execução observada ou simulação): nenhuma execução; a seção 1 é um desenho, feito a partir do README do caso.

## 1. O que o trio produziu e qual foi a minha parte

Seção 1 (componentes). Trio simulado: respondi às perguntas sobre fluxo, validação, registro e decisões; o Claude Code fez as perguntas, sugeriu ajustes e redigiu o documento.

## 2. O que conferi

| Critério | Evidência: trecho, número ou arquivo | Passou? |
|---|---|---|
| Sete componentes | Tabela da seção 1 | Sim |
| Recebe, entrega e quem valida em cada linha | Tabela da seção 1 | Sim |
| Cada componente marcado como regra ou modelo | Coluna de lógica: só a chamada ao modelo é "Modelo" | Sim |
| Validação antes do armazenamento | Diagrama: Validação antes de Protocolo | Sim |
| Propriedade que mais pesa, com motivo | "Saída a validar", abaixo da tabela | Sim |
| Quem consome a saída | Sistema de protocolo, abaixo da tabela | Sim |

## 3. Uma decisão que eu defendo

Até 3 linhas. Esta decisão pode virar o seu ADR da Atividade 2.

Quando o texto tem palavra de risco e o modelo diz que não é urgente, uma pessoa confere, porque avalia melhor o contexto da manifestação. O custo é que, não sendo automático, a pessoa pode estar indisponível e o caso passar do prazo de 15 minutos.

## 4. Minha resposta

No seu caso, qual componente existe só porque o modelo pode errar? Até 5 frases.

A validação: sem possibilidade de erro, não haveria por que conferir a resposta do modelo.
