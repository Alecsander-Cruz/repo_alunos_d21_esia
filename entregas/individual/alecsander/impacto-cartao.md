# Tabela de impacto do cartão · Alecsander D. Cruz

Caso: Ouvidoria de Vila Serena · Último algarismo da matrícula: 1 · Cartão: Volume · Data: 30/12/2026

Cartão: de 9.000 para **27.000** manifestações por mês e de 600 para **1.800** num dia de pico. Os prazos continuam: protocolo em 1 hora e urgente na secretaria em 15 minutos.

## Linha 1 · Seção 1, componentes

Pergunta fixa: que caixa das sete entra, sai ou muda com o cartão, e quem valida o que sai dela? Que dívida nova aparece em volta do modelo: prompt, configuração ou cola entre peças?

| Campo | Resposta |
|---|---|
| Muda ou não muda | Muda |
| O que muda, com o nome novo | A caixa Aplicação passa a ser uma **aplicação com fila de prioridade e chamadas em paralelo**. Nenhuma das sete caixas entra ou sai |
| Motivo | 1.800 chamadas em série, a 0,46 s só de modelo, levam cerca de 14 minutos, quase todo o prazo do urgente. Com 1,5 s de ponta a ponta, em série, seriam 45 minutos |
| Resposta à pergunta fixa | A Validação continua conferindo a saída do modelo; a fila é conferida por teste de carga e por alerta de tempo de espera. Dívida nova: cola entre peças (fila, controle de taxa e repetição) e configuração (número de chamadas em paralelo e limite da conta) |

## Linha 2 · Seção 2, degrau

Pergunta fixa: qual é o degrau mínimo agora? Uma parte passa para regra sem modelo, o degrau fica o mesmo, ou o RAG passa a se justificar? Diga o critério da aula 2 que decide e o que o degrau novo acrescenta de custo, latência e falha.

| Campo | Resposta |
|---|---|
| Muda ou não muda | Não muda |
| O que muda, com o degrau novo | Nada: continua o degrau 1, uma chamada ao modelo |
| Motivo | O volume triplica, mas o texto continua livre e variado, e não há base externa a consultar |
| Resposta à pergunta fixa | O degrau mínimo é o mesmo, pelo critério da variabilidade da entrada. O RAG não entra. Como não há degrau novo, não há custo, latência ou falha a acrescentar; as regras que já existem (mensagem vazia, só emojis, saudação) continuam sem chamar o modelo |

## Linha 3 · Seção 3, modelo e provedor

Pergunta fixa: que medição da aula 3 precisa ser refeita, e por que um ranking público não a substitui? Um modelo menor, a cascata, um modelo aberto ou a execução local passam a valer?

| Campo | Resposta |
|---|---|
| Muda ou não muda | Não muda |
| O que muda, com o modelo novo | Continua o `openai/gpt-oss-120b`, esforço baixo, na modalidade **On Demand** (pagamento por uso) da Groq |
| Motivo | O volume não altera o acerto (30/30 em 2 repetições de 15 entradas), e o custo novo (US$ 3,29) fica abaixo do limite de revisão de US$ 5 |
| Resposta à pergunta fixa | Refazer a medição de latência, agora sob carga e com chamadas em paralelo, e confirmar o limite da conta. Um ranking público não mede o limite da nossa conta, o nosso prompt nem o erro de urgência da Ouvidoria. O 20b não passou no critério (10/15 e um urgente perdido), então modelo menor e cascata não entram; execução local exige GPU, que a prefeitura não tem |

## Linha 4 · Seção 4, custo e latência

Pergunta fixa: qual é o custo mensal novo? A latência de ponta a ponta ainda cabe no tempo exigido pelo README, contando timeout, chamadas em série e se o streaming ajuda? Se não cabe, qual padrão da aula 4 entra e o que ele custa em qualidade?

| Campo | Resposta |
|---|---|
| Muda ou não muda | Muda |
| Custo mensal antes e depois (obrigatório) | **US$ 1,10 antes, US$ 3,29 depois** |
| Latência: cabe ou não cabe, e por quê | Cabe no caminho do modelo, **se** houver paralelismo e o limite da conta permitir. **Não cabe** para parte da fila humana no pico |
| Resposta à pergunta fixa | Uma chamada leva cerca de 1,5 s, e o pior caso (3 × 10 s) cerca de 30 s. O streaming não ajuda, porque o código lê o JSON inteiro. Entram a fila de prioridade (termos de risco e marcação de urgência primeiro) e o paralelismo: com 4 chamadas simultâneas, o pico levaria cerca de 3,5 minutos de modelo. Efeito na qualidade: não medido (o texto enviado é o mesmo) |

Conta do custo mensal novo:

```text
(505 tokens de entrada × 0,15 + 77 de saída × 0,60) ÷ 1.000.000 = US$ 0,000122 por manifestação
antes:  0,000122 ×  9.000 = US$ 1,10
depois: 0,000122 × 27.000 = US$ 3,29
com 3 tentativas em todas: cerca de US$ 9,88 (passaria do limite de US$ 5)
```

Limite de chamadas, com 582 tokens por chamada:

```text
dia normal: cerca de   900 chamadas =   523.800 tokens
dia de pico: cerca de 1.800 chamadas = 1.047.600 tokens
camada gratuita: 1.000 requisições e 200.000 tokens por dia (cerca de 343 manifestações)
```

A camada gratuita não serve nem num dia normal, e o indicado é a modalidade **On Demand** (pagamento por uso). Os limites dela ainda precisam ser confirmados: as páginas da Groq sobre o plano Developer divergem (seção 5 do documento): com 250 mil tokens por minuto, o pico chegando de uma vez levaria cerca de 4,2 minutos; com 100 chamadas por dia, não caberia.

## Linha 5 · Seção 5, falhas

Pergunta fixa: que modo de falha fica mais provável e qual é a reserva? A camada de abstração, ou um serviço no meio da chamada, paga o custo dela agora, olhando a dependência de fornecedor?

| Campo | Resposta |
|---|---|
| Muda ou não muda | Muda |
| O que muda, com a falha ou a reserva nova | O **limite de chamadas (429)** fica mais provável. Detecção: erro da API e tempo de espera na fila. Ação: esperar e repetir, urgentes primeiro; passar à fila manual se ameaçar os 15 minutos. O cidadão vê a confirmação do registro |
| Motivo | Triplicam as chamadas por dia e no pico. A fila humana também triplica: com 10% de divergência (suposição) e 2 minutos cada (suposição), 180 casos no pico são 6 h de trabalho, 2 h para cada um dos 3 servidores, acima do prazo de 1 hora para os últimos |
| Resposta à pergunta fixa | Sim, a camada de abstração no próprio código paga o custo agora; um serviço no meio da chamada, não. Se o modelo cair num dia de pico, são 1.800 casos manuais, 60 h de trabalho (20 h por servidor). A reserva em outro provedor, ainda não medida e sujeita a parecer, fica mais urgente |

## Linha 6 · Seção 6, privacidade e registro

Pergunta fixa: que decisão de LGPD muda: finalidade, necessidade, dado sensível, saída do país ou quem guarda? O que o registro guarda a mais ou a menos, e que versão do modelo o ADR fixa agora?

| Campo | Resposta |
|---|---|
| Muda ou não muda | Muda |
| O que muda, com o destino ou o campo novo | Campo novo no registro: **tempo de espera na fila**. O registro passa de cerca de 108 mil para 324 mil linhas por ano |
| Motivo | Sem esse campo não dá para saber se um urgente esperou demais. O destino dos dados é o mesmo |
| Resposta à pergunta fixa | Nenhuma decisão de LGPD muda: finalidade, necessidade, saída do país e quem guarda são os mesmos, mas o volume de dado sensível enviado triplica, o que o parecer deve saber. O ADR fixa o mesmo modelo: `openai/gpt-oss-120b`, esforço baixo, prompt versão d0636948 |

## Observações

- Documento do trio: o meu, de trio simulado.
- Tokens medidos em 29/12/2026. A contagem de entrada da mesma mensagem varia de cerca de 350 a 610, sem causa conhecida.
- Preços de `precos.json` (26/11/2026), a confirmar.
- Preço e limites da modalidade On Demand a confirmar antes da produção. As contas de paralelismo supõem que o limite permita.
- Uso de IA: fiz esta atividade com o Claude Code (Claude Sonnet 5.6) como assistente, que redigiu o texto e fez as contas.
