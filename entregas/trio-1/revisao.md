# Revisão do documento · trio 1 (Ouvidoria de Vila Serena)

**Revisão feita por IA, não por outro trio.** Não há outro trio: o checklist foi preenchido pelo modelo Claude Haiku 5.5, em 29/12/2026, sem participar da escrita do documento. A revisão completa está em `revisao-completa-antes-dos-ajustes.md`; ela descreve o documento antes das alterações, e as citações a "esta revisão", "seção" de revisão e "problema 1" da Parte 1 se referem a ela. O prompt medido está em `evidencias/prompt-medido.md`.

## Parte 1: a revisão independente, antes dos ajustes

| # | Item | Sim ou não | Evidência ou lacuna |
|---|---|---|---|
| 1 | O degrau escolhido tem justificativa no problema, não na ferramenta | **Sim** | Seção 2, tabela: "Critério decisivo: Variabilidade da entrada: texto livre", com o exemplo "o posto está sem insulina há duas semanas" para mostrar por que uma regra no código não resolve. |
| 2 | O modelo foi escolhido por medição na tarefa, com arquivo de origem | **Sim, com ressalvas** | Seção 3 cita os dois arquivos de `aula-3/resultados/`. Os CSVs confirmam 15/15 (120b) e 10/15 (20b). Lacunas: (a) as mesmas 15 entradas servem para escolher e para medir, sem conjunto separado; (b) a versão do prompt `d0636948` não está arquivada em `entregas/`, então a medição não pode ser refeita; (c) a diferença 15/15 contra 10/15 é pequena: teste exato de Fisher bicaudal, não pareado, dá p ≈ 0,04 (cálculo desta revisão). |
| 3 | Custo mensal e latência de ponta a ponta fecham com a conta mostrada | **Não** | A aritmética fecha (ver seção 2 desta revisão). Mas a conta descreve a configuração errada: a linha "Arquitetura atual" usa esforço padrão (437/179 tokens, 0,62 s), enquanto a seção 5 fixa o esforço `low`, que é o adotado (US$ 1,10, não US$ 1,56). O preço usado vem de `precos.json` consultado em 26/11/2026 e não foi reconfirmado (ver seção 5). |
| 4 | Cada otimização declara o efeito na qualidade | **Sim** | Seção 4: cache marcado "Não medido", com a medição que falta; esforço baixo marcado "Medido: 30/30". Ressalva: são 15 entradas repetidas duas vezes em temperatura 0; o próprio texto diz "só 15 entradas distintas". |
| 5 | Cada falha tem detecção, ação do sistema e o que o usuário vê | **Sim, com lacunas** | Seção 5 tem 5 linhas completas. Lacunas: (a) a detecção da "resposta plausível e errada" depende de o cidadão responder "seu caso é urgente?", e não há regra para quando ele não responde; (b) a checagem de palavras de risco, citada como rede de proteção, não pega 3 dos 6 casos urgentes de teste (ver problema 1 na seção 7); (c) o caminho de limite de chamadas (429) não tem número de limite nem cálculo do pico de 600. |
| 6 | Cada dado sensível tem destino declarado | **Sim** | Seção 6 tem uma linha para cada dado listado no README (nome, CPF, endereço, saúde, identidade do denunciante), com destino. Lacunas: retenção na prefeitura marcada N/D; "cortado na montagem de contexto, antes do envio" é afirmado como fato sem teste (ver seção 3 desta revisão); "anonimizado" não tem método. |
| 7 | O documento diz o que cada chamada registra | **Sim, com contradição** | Seção 6 lista identificador, data e hora, modelo e versão, versão do prompt, parâmetros, tokens, custo, latência, resposta, validação e texto anonimizado. Atende ao critério da aula 6. Mas a seção 1 (linha "Registro (log)") lista campos diferentes: não tem custo nem parâmetros. |
| 8 | Um engenheiro de fora consegue contestar cada decisão com os números do documento | **Não** | Não é possível refazer só com o documento: (a) não se sabe qual configuração é a "atual"; (b) o preço pode estar desatualizado (seção 5); (c) os tokens de entrada da mesma manifestação mudam de uma execução para outra, entre cerca de 350 e cerca de 610 (ex.: OV05 tem 355 na aula 3 e 611 na aula 4; OV08 tem 608 na aula 3 e 352 na aula 4); o documento diz "sem causa identificada" só sobre a média; (d) o prompt não está arquivado. |

A pergunta que o trio revisado precisa responder primeiro: quando o modelo marcar "não urgente" para um texto como o do telhado rachado, o que o sistema faz?

## Parte 2: o que foi alterado

As alterações foram feitas depois da revisão acima. A avaliação desta parte é do próprio trio; o revisor não viu o documento alterado.

| Item | O que foi alterado | O que continua em aberto |
|---|---|---|
| 1. Degrau justificado | Sem mudança. | Nada. |
| 2. Modelo por medição | O documento informa que o prompt testado é o inicial do caso, sem melhorias. O prompt não foi editado: o código d0636948 corresponde ao `prompt.md` do caso. | As mesmas 15 entradas servem para escolher e medir. |
| 3. Custo e latência | Separadas a arquitetura base e a configuração adotada (esforço baixo, US$ 1,10). "Aproximadamente US$ 2" passou a "US$ 1,56 (menos de US$ 2)". Acrescentados o custo com 3 tentativas (US$ 4,67) e a variação dos tokens de entrada. | O preço precisa ser confirmado. O tempo do código comum é suposição. |
| 4. Efeito das otimizações | Sem mudança. | Cache não medido. |
| 5. Falhas | Termos de risco ampliados; sem resposta do cidadão, valem os termos. Atendimento fora do expediente. Aviso fixo de emergência para todos. Mensagem só com imagem, ou vazia e marcada como urgente, vai para a fila manual. Pico calculado contra o limite de chamadas. Decisão de ter um modelo reserva de outro provedor. | Termos escolhidos olhando as entradas de teste. Limites do plano pago não confirmados. Modelo reserva não medido. |
| 6. Dado sensível | Dados de saúde declarados sensíveis; registro incluído como destino; corte de identificação marcado como não testado; retenção zero; dados reais só após o parecer. | Base legal (art. 11) e transferência para o exterior pendentes. Prazo do protocolo N/D. |
| 7. Registro | Campos das seções 1 e 6 igualados (parâmetros e custo). | Nada. |
| 8. Contestável com números | Acrescentados o volume da fila humana (30 por dia, 60 no pico) e o tempo por conferência, como suposições. | Taxa de divergência e tempo real de atendimento não medidos. |

**Outros apontamentos tratados:** o diagrama passou a mostrar a resposta do cidadão e os caminhos para a fila manual, com legenda; a data do cabeçalho foi atualizada; o argumento de custo contra a cascata foi retirado.

**Pergunta do revisor:** o texto do telhado rachado agora casa com os termos "cair" e "rachad" e vai para a fila manual, mesmo que o modelo diga "não urgente". Um caso escrito de outra forma ainda pode passar, se o cidadão não marcar urgente.
