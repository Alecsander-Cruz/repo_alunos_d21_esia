# Documento de arquitetura · Ouvidoria de Vila Serena · trio 1

Integrantes: Alecsander D. Cruz (trio simulado) · Versão: aula 3 · Data: 23/12/2026

## 1. Componentes (aula 1)

Diagrama:

```mermaid
flowchart LR
  I[Interface: site e WhatsApp] --> A[Aplicação]
  A --> C[Montagem de contexto]
  C --> M[Chamada ao modelo]
  M --> V{Validação}
  V -->|aprovada| S[(Protocolo)]
  V -->|recusada, até 3 tentativas| M
  A -.-> R[(Registro)]
  V -->|3 falhas| H[Classificação manual]
  V -->|risco no texto e urgente false| H
  H --> S
```

| Componente | Recebe | Entrega | Lógica: determinística ou modelo? | Quem valida o que sai |
|---|---|---|---|---|
| Interface (site e WhatsApp) | Texto da manifestação enviado pelo cidadão | Texto para a aplicação | Determinística | Aplicação |
| Aplicação | Texto da manifestação | Controla o fluxo: chama o modelo, repete se a validação falhar e, depois de 3 tentativas, envia para classificação manual | Determinística | Validação |
| Montagem de contexto | Texto da manifestação | Prompt com os tipos, as secretarias, a regra de urgência e o texto | Determinística | Aplicação |
| Chamada ao modelo | Prompt com o texto da manifestação | Tipo, secretaria de destino e urgência | Modelo | Validação |
| Validação | Resposta do modelo e texto da manifestação | Resposta aprovada; recusada se um valor não existe na lista; enviada para conferência humana se o texto tem palavra de risco (ex.: insulina, remédio, choque, fio, caiu, desabar, agrediu) e o modelo deu urgente = false | Determinística | Aplicação |
| Armazenamento (protocolo, acesso restrito) | Tipo, secretaria e urgência validados (ou classificados à mão), mensagem original e ID do cidadão no cadastro | Protocolo aberto para a secretaria, com número, data e hora, canal e origem da classificação (modelo ou manual) | Determinística | Ouvidoria |
| Registro (log) | Dados de cada chamada ao modelo | Linha com ID da chamada, data e hora, modelo e versão, versão do prompt, resposta do modelo, resultado da validação, latência, tokens e texto anonimizado | Determinística | Aplicação |

Quem consome a saída do modelo: o sistema de protocolo da ouvidoria, que abre o protocolo com tipo, secretaria e urgência. A equipe da ouvidoria e a secretaria de destino dão prosseguimento.

Erro mais grave: um caso urgente classificado como não urgente, que pode atrasar o socorro.

O que o modelo impõe ao resto do sistema neste caso: saída a validar. A resposta pode ter valores válidos e estar errada; se um caso urgente for marcado como não urgente, ele pode perder o prazo de 15 minutos para chegar à secretaria e atrasar o socorro.

## 2. Degrau escolhido (aula 2)

| Pergunta | Resposta |
|---|---|
| Degrau escolhido | 1: uma chamada ao modelo, com as regras do caso fixas no prompt |
| Por que o degrau abaixo não resolve | A manifestação é texto livre. Em "o posto está sem insulina há duas semanas", uma regra no código teria de prever cada forma de escrever para acertar tipo, secretaria e urgência. |
| O que o degrau acima acrescentaria de custo, latência e falha | Degrau 2 (juntar cadastro e histórico do cidadão): mais tokens e custo por chamada, uma consulta a mais antes do modelo e novas falhas (consulta fora do ar ou dado errado ou desatualizado no prompt), além de mais dado pessoal enviado ao modelo. |
| Critério decisivo (variabilidade, verificabilidade, custo do erro, conhecimento externo, volume, latência) | Variabilidade da entrada: texto livre, escrito de muitas formas. |

Parte do caso que sai com regra, sem modelo: mensagens claramente sem manifestação (vazias, só emojis ou só uma saudação) recebem tipo `invalida` por regra, sem chamada ao modelo. Textos longos sem sentido ou vagos continuam indo para o modelo. Também são regra a validação da resposta, a conferência das palavras de risco e a abertura do protocolo.

## 3. Modelo e provedor (aula 3)

Critério de aceite, escrito em 23/12/2026 às 20:23, antes da medição: (1) acertar os três campos (tipo, secretaria e urgente) em pelo menos 12 das 15 entradas; (2) nenhum caso urgente classificado como não urgente; (3) latência máxima de 10 segundos por chamada. O modelo só passa se cumprir os três.

| Medida | Modelo A: openai/gpt-oss-20b | Modelo B: openai/gpt-oss-120b |
|---|---|---|
| Acerto | 10/15 (67%) | 15/15 (100%) |
| Acerto nas difíceis | 2/6 (33%) | 6/6 (100%) |
| Formato válido | 14/15 (93%) | 15/15 (100%) |
| Latência mediana (s) | 0,59 (máxima 0,80) | 0,62 (máxima 0,74) |
| Custo de 1.000 chamadas (USD) | 0,0930 | 0,1729 |
| Privacidade: para onde vai o dado | Servidores da Groq (provedor externo) | Servidores da Groq (provedor externo) |
| Dependência de fornecedor | Groq: indisponibilidade, preço ou retirada do modelo | Groq: indisponibilidade, preço ou retirada do modelo |

Resultado no critério: o gpt-oss-20b não passa (10/15, abaixo de 12; um urgente classificado como não urgente, na OV15; latência dentro do limite). O gpt-oss-120b passa nos três itens (15/15; nenhum urgente perdido; máxima de 0,74 s).

Decisão: openai/gpt-oss-120b, porque acerta bem mais e o custo é viável: aproximadamente US$ 2 por mês (estimativa de US$ 1,56 para 9.000 manifestações, com uma chamada cada; no 20b seriam US$ 0,84). O trabalho manual para corrigir erros tende a custar mais que essa diferença. Amostra de 15 entradas, uma repetição.

Arquivos de origem: `aula-3/resultados/caso-1-ouvidoria__openai-gpt-oss-20b__20261223-202911` e `aula-3/resultados/caso-1-ouvidoria__openai-gpt-oss-120b__20261223-203051` (`.md`, `.csv`, `.jsonl`), prompt versão d0636948.

Privacidade: o uso com dados reais exige antes o parecer do encarregado de dados sobre o provedor externo. Os dados pessoais devem ser anonimizados antes do envio sempre que a classificação não depender deles. A alternativa é rodar o modelo em servidor próprio ou alugado com GPU, que reduz a exposição do dado e aumenta o custo; precisa de análise de custo e de nova medição.

Dependência de fornecedor: se o serviço cair, a classificação passa a ser manual. Se o preço subir ou o modelo for retirado, a ouvidoria decide entre pagar o acréscimo ou trocar de modelo, medindo o novo com o mesmo critério antes. Trocar para o gpt-oss-20b não resolve: ele não passou no critério e está no mesmo provedor.

Condições que reabrem a decisão (qualquer uma): (1) erros frequentes em casos reais, ou seja, mais de 20% de classificações corrigidas pela equipe no mês, ou um único urgente classificado como não urgente; (2) preço subir a ponto de o custo mensal passar de US$ 5; (3) serviço fora do ar por mais de 1 hora somada no mês, ou a Groq anunciar a retirada do modelo.

## 4. Custo e latência (aula 4)

Volume mensal: [número] · Chamadas ao modelo por requisição: [número]

| Cenário | Custo por requisição | Custo mensal | Latência de ponta a ponta | Efeito na qualidade |
|---|---|---|---|---|
| Arquitetura atual |  |  |  | referência |
| Otimização 1: [nome] |  |  |  |  |
| Otimização 2: [nome] |  |  |  |  |

Conta: [mostre a conta ou anexe a captura da calculadora]

## 5. Falhas (aula 5)

| Falha | Como o sistema detecta | O que o sistema faz | O que o usuário vê |
|---|---|---|---|
|  |  |  |  |

Caminho de reserva: [principal → reserva → determinístico → humano]

## 6. Privacidade e rastreabilidade (aula 6)

| Dado | Sai da organização? | Para onde | Quem retém e por quanto tempo | Onde minimiza |
|---|---|---|---|---|
|  |  |  |  |  |

Cada chamada registra: [modelo e versão, versão do prompt, parâmetros, custo, latência, identificador, outros]
