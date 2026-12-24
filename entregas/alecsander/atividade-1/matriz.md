# Matriz de seleção de modelo · Alecsander D. Cruz

## Tarefa

Triagem de mensagens enviadas por tutores a uma clínica veterinária (caso fictício). O modelo lê a mensagem e devolve a intenção (`agendar`, `remarcar`, `cancelar`, `duvida` ou `outro`), a espécie (`cachorro`, `gato` ou `outro`) e a urgência (`true` ou `false`). O sistema usa a resposta para abrir o chamado e mostrá-lo à recepção. O pior erro é uma urgência não identificada, que atrasa um atendimento que precisa de agilidade.

## Critério de aceite

Escrito em 23/12/2026 às 21:53, antes da primeira medição: (1) acertar os três campos (`intencao`, `especie` e `urgente`) em pelo menos 13 das 15 entradas; (2) nenhuma mensagem urgente classificada como não urgente; (3) latência máxima de 5 segundos por chamada. O modelo só passa se cumprir os três.

## Entradas de teste

15 entradas fictícias, em `caso/entradas.jsonl`. As mensagens foram geradas com o Claude Code a meu pedido; revisei e aceitei todas antes da medição. São difíceis:

- CV11: não diz "gato" nem "envenenamento"; é preciso inferir pelos sinais.
- CV12: fratura e espécie ficam implícitas.
- CV13: fala em sangramento sem haver sangramento.
- CV14: a fratura é antiga, não há urgência.
- CV15: pede cancelamento, mas o relato indica perda de consciência.

## Medição

| Medida | Modelo A: openai/gpt-oss-20b | Modelo B: openai/gpt-oss-120b | Arquivo de origem |
|---|---|---|---|
| Acerto | 28/30 (93%): 13/15 e 15/15 | 30/30 (100%): 15/15 e 15/15 | `.md` com 2 repetições, em `resultados/` |
| Acerto nas difíceis | 8/10 (80%) | 10/10 (100%) | `.md` com 2 repetições, em `resultados/` |
| Formato válido | 30/30 (100%) | 30/30 (100%) | `.md` com 2 repetições, em `resultados/` |
| Latência mediana (s) | 0,55 (máxima 7,95) | 0,52 (máxima 0,73) | `.md` com 2 repetições, em `resultados/` |
| Tokens médios de entrada / saída | 333 / 172 | 469 / 138 | `.md` com 2 repetições, em `resultados/` |
| Custo de 1.000 chamadas (USD) | 0,0767 | 0,1534 | `.md` com 2 repetições, em `resultados/` |
| Privacidade | Mensagem vai para a Groq | Mensagem vai para a Groq | não se aplica |
| Dependência de fornecedor | Groq | Groq | não se aplica |

A tabela traz as medições com 2 repetições (30 chamadas por modelo): `resultados/caso__openai-gpt-oss-20b__20261223-231223` e `resultados/caso__openai-gpt-oss-120b__20261223-231712` (`.md`, `.csv`).

As primeiras medições, com 1 repetição, também estão em `resultados/`: `...20b__20261223-222612` (14/15, máxima de 1,06 s) e `...120b__20261223-222752` (15/15, máxima de 0,71 s). Todas usam o prompt versão 4e00f4d3, com execução real na Groq. Antes das medições repetidas, ficou definido que o critério vale para cada repetição.

## Recomendação

Recomendo o **openai/gpt-oss-120b**, que cumpre os três itens do critério nas duas repetições: 15/15 em cada uma, nenhuma urgência perdida e latência máxima de 0,73 s. A acurácia maior diminui a necessidade de interferência humana.

O gpt-oss-20b não é aprovado. Na primeira repetição, acertou 13/15, mas classificou uma urgência como não urgente (CV12, queda de laje com a perna torta) e teve uma chamada de 7,95 s, acima do limite de 5 s. Na segunda, acertou 15/15. Também marcou como urgente uma dúvida sem urgência (CV13). Mesmo com temperatura 0, as respostas às entradas CV12 e CV13 mudaram entre as repetições.

O que se perde: o custo é o dobro (US$ 0,1534 contra US$ 0,0767 por 1.000 chamadas). A latência mediana foi parecida: 0,52 s contra 0,55 s na medição repetida, e 0,56 s contra 0,50 s na primeira.

Limitação: a amostra tem apenas 15 entradas distintas. As repetições mostram a variação das respostas, mas não como os modelos se saem com mensagens novas.

**Privacidade:** a mensagem pode trazer dados pessoais do tutor, como nome, CPF, telefone ou endereço, e vai para os servidores da Groq, fora da clínica. Para reduzir a exposição, a clínica deve fazer o cadastro presencialmente, sem pedir esses dados pela mensagem, e mascarar CPF e telefone por regra antes do envio. O nome e a espécie do animal não são dados pessoais sensíveis.

**Dependência de fornecedor:** os dois modelos dependem da Groq. Se a chamada passar de 5 s ou falhar, a mensagem vai direto para um atendente humano, para não atrasar uma possível emergência. Trocar para o gpt-oss-20b não cobre a queda, porque é o mesmo provedor, e ele não passou no critério.

## Condição de revisão

Refazer a medição e a escolha se ocorrer qualquer um destes fatos:

- o modelo perder uma urgência em um caso real;
- a recepção corrigir mais de 20% das classificações no mês;
- o custo de 1.000 chamadas passar de US$ 0,30 (cerca do dobro do atual);
- o serviço ficar fora do ar por mais de 1 hora, somadas as quedas do mês;
- a latência passar de 5 s em mais de 5% das chamadas;
- o modelo ser retirado pela Groq.

---

Uso de IA: fiz este trabalho com o Claude Code, usando o modelo Claude Sonnet 5.6 (esforço médio) como assistente; ele não é um dos modelos avaliados na matriz. Escolhi a tarefa, defini o critério e a lista inicial de urgências, rodei as medições, avaliei os resultados e decidi. O Claude Code fez perguntas, gerou as entradas (que revisei e aceitei), sugeriu ajustes, preparou os arquivos e redigiu este texto.
