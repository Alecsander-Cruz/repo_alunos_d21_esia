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
| Acerto | 14/15 (93%) | 15/15 (100%) | `.md` de cada modelo em `resultados/` |
| Acerto nas difíceis | 4/5 (80%) | 5/5 (100%) | `.md` de cada modelo em `resultados/` |
| Formato válido | 15/15 (100%) | 15/15 (100%) | `.md` de cada modelo em `resultados/` |
| Latência mediana (s) | 0,50 (máxima 1,06) | 0,56 (máxima 0,71) | `.md` de cada modelo em `resultados/` |
| Tokens médios de entrada / saída | 333 / 169 | 435 / 139 | `.md` de cada modelo em `resultados/` |
| Custo de 1.000 chamadas (USD) | 0,0757 | 0,1485 | `.md` de cada modelo em `resultados/` |
| Privacidade | Mensagem vai para a Groq | Mensagem vai para a Groq | não se aplica |
| Dependência de fornecedor | Groq | Groq | não se aplica |

Arquivos: `resultados/caso__openai-gpt-oss-20b__20261223-222612` e `resultados/caso__openai-gpt-oss-120b__20261223-222752` (`.md`, `.csv`), prompt versão 4e00f4d3, execução real na Groq, uma repetição.

## Recomendação

Recomendo o **openai/gpt-oss-120b**, que cumpre os três itens do critério: 15/15, nenhuma urgência perdida e latência máxima de 0,71 s. A acurácia maior diminui a necessidade de interferência humana.

O gpt-oss-20b não é aprovado: apesar de acertar 14 das 15 entradas, classificou uma urgência como não urgente (CV12, queda de laje com a perna torta).

O que se perde: o custo é cerca do dobro (US$ 0,1485 contra US$ 0,0757 por 1.000 chamadas) e a latência mediana é um pouco maior (0,56 s contra 0,50 s), ainda dentro do limite de 5 s.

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
