# Documento de arquitetura · Ouvidoria de Vila Serena · trio 1

Integrantes: Alecsander D. Cruz (trio simulado) · Versão: aula 6 · Data: 29/12/2026

## 1. Componentes (aula 1)

```mermaid
flowchart LR
  I[Site e WhatsApp, com aviso de emergência] --> A[Aplicação]
  A --> E{Sem conteúdo?}
  E -->|sim, sem marcar urgente: invalida| S[(Protocolo)]
  E -->|sim, marcou urgente| H[Fila manual]
  E -->|só imagem| H
  E -->|não| C[Montagem de contexto]
  C --> M[Modelo]
  M --> V{Validação}
  I -.->|é urgente?| V
  V -->|aprovada| S
  V -->|recusada, até 3 vezes| M
  V -->|3 falhas ou divergência de urgência| H
  M -->|fora do ar, limite ou retirado| H
  H --> S
  H -.->|fora do expediente: direto, como urgente| D[Secretaria]
  S --> D
  A -.-> R[(Registro)]
```

**Legenda:** linha cheia é o caminho da manifestação. Linhas pontilhadas:

- **Site e WhatsApp → Validação (é urgente?):** dado; a resposta do cidadão é levada para comparar com a do modelo.
- **Aplicação → Registro:** anotação lateral da chamada, que não interrompe o fluxo.
- **Fila manual → Secretaria:** exceção; fora do expediente, o caso em dúvida vai direto, como urgente.

| Componente | Recebe | Entrega | Lógica | Quem valida |
|---|---|---|---|---|
| Interface | Manifestação e resposta a "seu caso é urgente?"; mostra o aviso de emergência | Texto e marcação de urgência | Regra | Aplicação |
| Aplicação | Texto e marcação | Controle do fluxo e das tentativas | Regra | Validação |
| Montagem de contexto | Texto | Prompt com tipos, secretarias e regra de urgência | Regra | Aplicação |
| Chamada ao modelo | Prompt | Tipo, secretaria e urgência | **Modelo** | Validação |
| Validação | Resposta, texto e marcação | Aprovada, recusada ou enviada a uma pessoa | Regra | Aplicação |
| Protocolo (acesso restrito) | Classificação validada, mensagem original, ID do cidadão | Protocolo com número, data, canal e origem da classificação | Regra | Ouvidoria |
| Registro (log) | Dados de cada chamada | Linha com os campos da seção 6 | Regra | Aplicação |

**Divergência de urgência:** o modelo diz não urgente e o cidadão marcou urgente, ou o texto tem um termo de risco (início de palavra, sem acento: insulina, remédio, choque, fio, fiação, caiu, cair, desab, rachad, agred). Sem resposta do cidadão, valem os termos. Nas 15 entradas de teste eles pegam os 6 urgentes e nenhum dos outros 9, mas foram escolhidos olhando essas entradas; falta testar com manifestações novas.

**Quem consome a saída:** o sistema de protocolo; depois, a ouvidoria e a secretaria de destino.

**O que o modelo impõe:** saída a validar. Valores válidos podem estar errados, e um urgente marcado como não urgente (o erro mais grave) pode perder o prazo de 15 minutos.

## 2. Degrau escolhido (aula 2)

| Pergunta | Resposta |
|---|---|
| Degrau escolhido | 1: uma chamada ao modelo, com as regras fixas no prompt |
| Por que o degrau abaixo não resolve | A manifestação é texto livre. Em "o posto está sem insulina há duas semanas", uma regra teria de prever cada forma de escrever. |
| O que o degrau acima acrescentaria | Buscar cadastro e histórico: mais custo e demora, falha de consulta ou dado desatualizado, mais dado pessoal enviado. |
| Critério decisivo | Variabilidade da entrada |

Saem com regra, sem modelo: a validação, os termos de risco e a abertura do protocolo. Mensagens vazias, só com emojis ou só com saudação também não chamam o modelo: sem marcação de urgência, são `invalida`; com marcação, vão para a fila manual.

**Imagens:** mensagem só com imagem vai sempre para a fila manual, as urgentes no topo, e nunca é descartada como `invalida`. Com texto e imagem, o texto segue o fluxo normal e a imagem fica anexada ao protocolo. A imagem não vai para a Groq, porque pode mostrar rostos, placas ou endereços. A quantidade de mensagens só com imagem não foi estimada e aumenta a fila manual.

## 3. Modelo e provedor (aula 3)

**Critério de aceite** (escrito em 23/12/2026 às 20:23, antes da medição): os três campos certos em pelo menos 12 de 15; nenhum urgente classificado como não urgente; latência máxima de 10 s.

| Medida | openai/gpt-oss-20b | openai/gpt-oss-120b |
|---|---|---|
| Acerto / nas difíceis | 10/15 / 2/6 | 15/15 / 6/6 |
| Formato válido | 14/15 | 15/15 |
| Latência mediana / máxima (s) | 0,59 / 0,80 | 0,62 / 0,74 |
| Custo de 1.000 chamadas (USD) | 0,0930 | 0,1729 |
| Privacidade | Groq (externo) | Groq (externo) |
| Dependência | Groq | Groq |
| Passa no critério? | Não: acerto baixo e um urgente perdido (OV15) | Sim |

**Decisão:** openai/gpt-oss-120b, pelo acerto e por um custo viável: US$ 1,56 por mês (menos de US$ 2), contra US$ 0,84 do 20b; corrigir erros à mão tende a custar mais que a diferença. Amostra de 15 entradas, uma repetição, com o prompt inicial do caso, sem melhorias (versão d0636948). Arquivos: `evidencias/`, medições `…20b__20261223-202911` e `…120b__20261223-203051`.

**Dependência:** se o serviço cair, a classificação é manual. Modelo novo só depois de medido com o mesmo critério. O 20b não serve de substituto. Alternativa local exige GPU, que a prefeitura não tem.

**Reabrem a decisão:** mais de 20% de classificações corrigidas no mês ou um urgente perdido; custo mensal acima de US$ 5; mais de 1 hora fora do ar no mês; retirada do modelo.

## 4. Custo e latência (aula 4)

9.000 manifestações por mês; 1 chamada ao modelo por manifestação, em série (conta conservadora: mensagens sem conteúdo ou só com imagem não geram chamada).

| Cenário | Por manifestação | Por mês | Ponta a ponta | Efeito na qualidade |
|---|---|---|---|---|
| Base (esforço padrão) | US$ 0,000173 | US$ 1,56 | 1,6 s | Referência |
| Cache de prefixo | US$ 0,000150 | US$ 1,35 | 1,6 s | Não medido; o texto enviado é o mesmo. Falta comparar com e sem cache |
| Esforço baixo (adotado) | US$ 0,000122 | US$ 1,10 | 1,5 s | Medido: 30/30 nas mesmas 15 entradas, 2 repetições |

**Conta da base:** (437 × 0,15 + 179 × 0,60) ÷ 1.000.000 × 9.000 = US$ 1,56. **Esforço baixo:** US$ 0,000122 medido × 9.000 = US$ 1,10. **Latência:** 0,62 s (0,46 s no esforço baixo) de modelo, medidos, mais até 1 s de código comum, suposto. Detalhe em `evidencias/estimativa-custo.md`.

**Limites da conta:** não inclui novas tentativas (com 3 em todas, a base iria a US$ 4,67). A entrada da mesma mensagem varia de cerca de 350 a 610 tokens, sem causa conhecida. Preços de `precos.json` (26/11/2026), a confirmar: as páginas da Groq mostram valores divergentes.

O esforço baixo não está entre as otimizações dos slides. A cascata foi descartada: o 20b não passou, e detectar erros com valor válido exigiria mais uma camada.

## 5. Falhas (aula 5)

| Falha | Como detecta | O que faz | O que o usuário vê |
|---|---|---|---|
| Não responde | 10 s sem resposta ou erro da API | 3 tentativas; depois, fila manual (urgente no topo). Na volta, o modelo classifica o que ninguém avaliou | Confirmação do registro |
| Fora do formato | Validação de campos e valores | Chama de novo, até 3 vezes; depois, fila manual | Código do protocolo |
| Plausível e errada (ex.: telhado rachado como não urgente) | Pergunta ao cidadão, termos de risco, correção pela equipe | Fila manual. Erro confirmado: corrigir, ajustar prompt ou termos sem copiar o texto do caso e medir de novo | Protocolo |
| Limite de chamadas (429) | Erro da API | Fila, começando pelos termos de risco; fila manual se ameaçar os 15 minutos. A conta supõe o plano pago; se o limite for atingido, pedir um limite maior | Confirmação do registro |
| Modelo retirado | Aviso ou erro da API | Avisa a manutenção; manual até outro modelo passar no critério | Confirmação do registro |

**Limites do plano pago (não confirmados):** para o gpt-oss-120b, duas páginas da Groq, consultadas em 30/12/2026, divergem no plano Developer: a [lista de modelos](https://console.groq.com/docs/models) indica 1.000 chamadas e 250 mil tokens por minuto; a [página de limites](https://console.groq.com/docs/rate-limits), 10 chamadas por minuto e 100 por dia. Com os primeiros, um pico de 600 chegando de uma vez (cerca de 582 tokens cada) seria processado em menos de 2 minutos; com os segundos, nem um dia normal (cerca de 300) caberia. Antes de produção, confirmar o limite na conta da prefeitura. Supõe-se a modalidade On Demand (pagamento por uso), com preço e limites a confirmar antes da produção.

**Caminho de reserva:** modelo (até 3 tentativas) → pessoa → protocolo. Pior caso: 3 × 10 s = cerca de 30 s até a fila, dentro dos 15 minutos; o tempo de atendimento não está nessa conta.

**Fila humana** (10% de divergência, suposição): cerca de 30 por dia e 60 num pico de 600; a 2 minutos cada (suposição), 1 h e 2 h de trabalho para 3 servidores. Urgentes no topo, com alerta imediato. Fora do expediente, o caso em dúvida vai direto à secretaria como urgente; sem plantão lá, os 15 minutos não são garantidos. Se o modelo cair no pico, são 20 h de trabalho: urgentes primeiro, e as demais podem passar de 1 hora.

**Emergência:** a ouvidoria não é um serviço de emergência. O site e o WhatsApp mostram a todos, por texto fixo, sem regra nem modelo: "Se há alguém em perigo agora, ligue 190, 192 ou 193. A Ouvidoria não é um serviço de emergência." O campo `urgente` e os termos de risco tratam apenas da prioridade na fila.

**Modelo fixado:** `openai/gpt-oss-120b`, esforço `low`, na Groq. A retirada dele obriga a trocar.

**Reserva de provedor:** ainda não há, e a queda da Groq não é coberta. Decisão: pagar por um de outro provedor. Candidato não medido: `gemini-3.5-flash-lite` (estimados US$ 0,58 por 1.000 chamadas), sujeito ao mesmo critério e a parecer.

## 6. Privacidade e rastreabilidade (aula 6)

Dados de saúde são sensíveis (LGPD, art. 5º, II). A **base legal** para tratá-los (art. 11) e a transferência para o exterior estão **pendentes**, a definir pelo encarregado de dados.

| Dado | Sai da organização? | Para onde | Quem retém e por quanto tempo | Onde minimiza |
|---|---|---|---|---|
| Nome | Não | Prefeitura | Protocolo: N/D (1) | Corte no contexto (2) |
| CPF | Não | Prefeitura | Protocolo: N/D (1) | Corte por formato (2) |
| Endereço | Não | Prefeitura; secretaria, pelo protocolo | Protocolo: N/D (1) | Corte no contexto (2) |
| Identidade do denunciante | Não | Prefeitura, acesso restrito | Protocolo: N/D (1) | Corte no contexto (2) |
| Dados de saúde | **Sim** | Groq (EUA); protocolo e registro na prefeitura | Groq: não retém por padrão; até 30 dias em caso de erro ou abuso (3). Protocolo: N/D (1). Registro: 1 ano (proposta) | Não podem ser cortados; vão sem nome, CPF e endereço |

(1) A informar pelo encarregado de dados e pelo setor de arquivo. (2) Previsto, não testado: o CPF é mais simples de cortar por regra; nome e endereço em texto livre podem escapar. (3) [Documentação](https://console.groq.com/docs/your-data) e [FAQ](https://trust.groq.com/faq), consultados em 29/12/2026; o FAQ é mais amplo, a confirmar.

Retirar nome, CPF e endereço **não garante anonimização**: bairro e doença juntos podem identificar.

**Cada chamada registra:** identificador, data e hora, modelo e versão, versão do prompt, parâmetros (temperatura 0, esforço baixo, timeout de 10 s), tokens, custo, latência, resposta, resultado da validação e o texto sem nome, CPF e endereço. O texto original não vai para o registro. Prazo: 1 ano (proposta).

**Decisões:** chamada por API, porque a prefeitura não tem GPU e a API passou no critério com custo baixo. Ativar a retenção zero na Groq, abrindo mão do armazenamento para investigar erros e do processamento em lote. Dados reais só depois do parecer; até lá, manifestações fictícias.

---

**Uso de IA:** fiz este trabalho com o Claude Code, usando o modelo Claude Sonnet 5.6 (esforço médio) como assistente. Respondi às perguntas, tomei as decisões e rodei as medições. O Claude Code fez as perguntas, sugeriu ajustes e complementos, preparou os arquivos e redigiu este texto. A revisão do documento também foi feita por IA (Claude Haiku 5.5). O Claude Sonnet 5.6 não é um dos modelos avaliados.
