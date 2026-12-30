# Revisão independente · documento de arquitetura do trio 1 (Ouvidoria de Vila Serena)

> **Esta é uma revisão feita por IA, não por outro trio.** Modelo: Haiku 5.5 (`claude-haiku-5-5`). Data: 29/12/2026.
> O trio que escreveu o documento é simulado (uma pessoa). Isso não é tratado aqui como falha.

**Lido para esta revisão:** `entregas/trio-1/documento-arquitetura.md`; `casos/caso-1-ouvidoria/` (README, prompt, campos, entradas); `modelos/checklist-revisao.md`; `avaliacao/atividade-2.md`; `exercicios/aula-1` a `aula-6` (README); `entregas/trio-1/aula-3/resultados/` e `aula-4/resultados/`; `ferramenta/precos.json`; `ferramenta/medir.py` (só para a regra que gera a versão do prompt).
**Não lidos, por instrução:** `entregas/trio-1/revisao.md` e as pastas `aula-N/registro-*.md`.

---

## 1. Checklist (8 itens)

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

---

## 2. Contas de custo e latência (refeitas)

Fontes: CSVs de `aula-3/resultados/` (20b `20261223-202911`; 120b `20261223-203051`) e `aula-4/resultados/` (120b `low`, `20261229-170017`). Preços de `ferramenta/precos.json`. Recálculo linha a linha dos CSVs: nenhuma divergência entre o custo gravado e o custo recalculado.

| Conta do documento | Valor no documento | Refeita | Origem | Veredito |
|---|---|---|---|---|
| Custo por manifestação, 120b, default (437 / 179 tokens) | US$ 0,000173 | 0,00017295 | Médias do CSV: 436,6 / 178,9 | Fecha. Mas é esforço padrão, não o adotado. |
| Custo mensal, 120b default (× 9.000) | US$ 1,56 | 1,5566 | idem | Fecha. |
| Custo por 1.000 chamadas, 20b / 120b | 0,0930 / 0,1729 | 0,0930 / 0,1729 | CSVs | Fecha. |
| Custo por 1.000 chamadas, 120b low | 0,1219 | 0,1219 | CSV aula 4 (médias 504,9 / 76,9) | Fecha. |
| Otimização 1, cache (300 de 437 tokens a metade do preço) | US$ 1,35 | 1,354 | Premissa de 300 tokens não medida | Aritmética fecha; premissa é suposição. |
| Otimização 2, low (505 / 77) | US$ 1,10 | 1,0976 | CSV aula 4 | Fecha. |
| Economia de low sobre o atual | US$ 0,46 (30%) | 0,46 (29,5%) | idem | Fecha. |
| Cache aplicado sobre low (não citado no documento) | — | 0,90 | Cálculo desta revisão | Não aparece no documento. |
| 20b (351 / 222) | US$ 0,84 | 0,8363 | CSV aula 3 | Fecha. |
| Latência, 120b default: 0,62 s + 1 s | "cerca de 1,6 s" | 1,62 s | Mediana 0,617 s (CSV) | Fecha. O 1 s é suposição, marcada como tal. |
| Latência, low: 0,46 s + 1 s | "cerca de 1,5 s" | 1,46 s | Mediana 0,462 s (CSV) | Fecha. |
| Medianas e máximas (20b, 120b, low) | 0,59 / 0,80; 0,62 / 0,74; 0,46 / 0,58 | 0,591 / 0,804; 0,617 / 0,741; 0,462 / 0,582 | CSVs | Fecha. |
| Acertos e formato | 10/15, 2/6, 14/15; 15/15, 6/6, 15/15; 30/30, 12/12 | idem | CSVs | Fecha. |
| Cascata "poderia superar" o custo do 120b | sem conta | 0,84 + (1/3) × 1,56 = 1,36 < 1,56 | Cálculo desta revisão, com um detector ideal que pegasse os 5 erros do 20b | **A justificativa de custo não se sustenta pelos números.** O motivo real é a qualidade do detector e a latência. |
| Pico de 600 manifestações num dia, em série | não calculado | 600 × 1,46 a 1,62 s ≈ 15 a 16 min | Cálculo desta revisão | Não há conta. O prazo de 15 min de um urgente fica em risco se o pico chegar de uma vez (ver seção 7). |
| Pior caso com 3 tentativas (low) | não citado | 3 × 1,10 = US$ 3,29/mês | Cálculo desta revisão | Continua abaixo do limite de US$ 5 da seção 3, mas o documento não diz isso. |
| Sensibilidade ao preço lido na página da Groq (ver seção 5) | não citado | 120b default 2,44; 120b low 1,99; 20b 1,26 | Cálculo desta revisão com preços lidos pelo agente de busca | A conferir. Se confirmados, o custo sobe, mas continua abaixo de US$ 5. |

---

## 3. Contradições

| # | Onde | Contradição |
|---|---|---|
| C1 | Seção 4 (tabela) × seção 5 e decisão da seção 4 | A linha "Arquitetura atual (gpt-oss-120b)" usa esforço padrão (US$ 1,56, 0,62 s). A seção 5 fixa "esforço de raciocínio baixo". O cache também é calculado sobre o esforço padrão. Nenhuma linha usa a configuração adotada com cache. |
| C2 | Diagrama (seção 1) × tabela da seção 1 | A tabela diz que a Interface entrega a "resposta do cidadão a 'seu caso é urgente?'" e que a Validação compara isso com o modelo. O diagrama não tem essa entrada. O diagrama também não mostra o caminho de palavra de risco (texto com risco e modelo "não urgente" vai para a lista manual); só mostra "divergência de urgência". |
| C3 | Seção 1 (Registro) × seção 6 | A seção 1 lista os campos do registro sem custo e sem parâmetros; a seção 6 inclui os dois. |
| C4 | Seção 6, tabela × seção 6, parágrafo "Onde a chamada roda" | A tabela diz que nome, CPF, endereço e identidade do denunciante são "cortados na montagem de contexto, antes do envio". O parágrafo diz que "nome e endereço escritos em texto livre podem escapar, e isso precisa ser testado". Não há teste. |
| C5 | Cabeçalho "Data: 23/12/2026" × conteúdo | O documento usa a medição da aula 4 (29/12/2026) e a consulta à Groq (29/12/2026), mas a data do cabeçalho continua 23/12/2026. |
| C6 | Seção 3 | "aproximadamente US$ 2 por mês (estimativa de US$ 1,56)". É arredondamento para cima; em todas as outras partes usa-se 1,56. Menor. |
| C7 | Seção 4 × seção 5 | A seção 4 diz que a latência "cabe nos prazos do caso" (15 min para urgentes). A seção 5 admite que o tempo de fila humana "não está nessa conta". A frase da seção 4 é válida só para o caminho do modelo. |
| C8 | Seção 5, fila de limite (429) × prazo de urgente | A seção 5 diz que as manifestações com palavra de risco saem primeiro da fila. Mas a checagem de palavra de risco não pega 3 dos 6 urgentes de teste (seção 7), e o pico de 600 não tem conta. |

---

## 4. Medido × suposição

**Medido (com arquivo):** acertos e formato dos dois modelos e do low; medianas e máximas de latência; tokens médios; custo médio por chamada, dado o preço de `precos.json`.

**Suposição declarada no documento (ok):** 1 s para montar contexto, validar e gravar; 300 tokens em cache; cache não medido; registro com 1 ano de retenção ("proposta").

**Suposição apresentada como fato (problema):**
- "Cortado na montagem de contexto, antes do envio" para nome, CPF, endereço e identidade do denunciante (seção 6). Não foi testado, e o próprio documento admite o risco para texto livre.
- "Texto anonimizado" no registro e "anonimizar antes do envio" (seções 3 e 6). Não há método descrito. Pela lei, "anonimizado" é dado que não possa ser identificado por meios técnicos razoáveis (ver seção 5). Cortar nome e CPF não garante isso: a entrada OV01 mistura bairro e doença ("posto de saúde do Alto do Cruzeiro ... Minha mãe é diabética"), o que pode identificar a pessoa sem nome.
- "O trabalho manual para corrigir erros tende a custar mais que essa diferença" (seção 3). A diferença é de cerca de US$ 0,72 por mês. O documento não coloca número na correção manual, então a justificativa da escolha do 120b é só uma suposição.
- "Não cobre essa queda sem sobrecarregar a equipe" (seção 5). Não há medida de capacidade da equipe.

---

## 5. LGPD e retenção da Groq (conferência com fonte)

**Retenção da Groq: confirmada, com ressalva.** Fonte: `console.groq.com/docs/your-data` e `trust.groq.com/faq`, lidas pelo agente de busca em 29/12/2026.
- Confirmado: "By default, Groq does not retain customer data for inference requests" (o documento diz "por padrão não retém as chamadas": ok).
- Confirmado: registros de erro ou abuso podem ser guardados "up to 30 days, unless legally required to retain longer" (documento: "até 30 dias para investigar erros ou abuso, salvo exigência legal": ok).
- Confirmado: "Zero Data Retention" existe, ativado em Data Controls (documento: "há opção de retenção zero": ok). **Mas o documento não decide se vai ativá-la.** É a medida que mais reduz a exposição e fica como opção sem decisão.
- Parcial: "dados retidos nos Estados Unidos" vem da página your-data ("retained in GCP buckets located in the United States"). O FAQ lista data centers também na Austrália, Canadá, Finlândia e Arábia Saudita, e fala em endpoints regionais para clientes enterprise. O documento não menciona isso.

**LGPD: quase não é tratada no documento.** O documento não cita nenhum artigo. Lidos nesta revisão a partir do texto da Lei 13.709/2018 (`planalto.gov.br`), com o trecho lido pelo agente:
- Art. 5º, II: dado referente à saúde é dado pessoal sensível. **O documento não classifica os dados de saúde como sensíveis**, embora a seção 6 os trate com cuidado.
- Art. 5º, III: dado anonimizado é o que "não possa ser identificado, considerando a utilização de meios técnicos razoáveis". O documento usa "anonimizado" sem método (ver seção 4).
- Art. 11, caput: tratamento de dado sensível só nas hipóteses listadas. **O documento não diz qual hipótese se aplica** ao envio de dados de saúde à Groq. Cita só o parecer do encarregado.
- Art. 16: dados são eliminados ao fim do tratamento, salvo exceções. O documento tem "prazo N/D" para a prefeitura, sem vincular a esse artigo.
- Art. 33 (transferência internacional) e art. 37 (registro das operações): **não confirmados no texto integral nesta revisão.** O agente leu só um resumo automático do trecho que não chegou a abrir. Não afirmo o conteúdo deles.

**Parecer do encarregado:** a seção 3 diz que o uso com dados reais "exige antes" o parecer, e o caso diz que o contrato com provedor externo também exige. Mas a seção 3 já adota o modelo ("Decisão: openai/gpt-oss-120b") e não diz o status do parecer.

**Preço da Groq:** o `precos.json` foi consultado em 26/11/2026. A página `console.groq.com/docs/models`, lida pelo agente de busca nesta revisão, mostra 0,33 / 0,71 USD (120b) e 0,17 / 0,36 USD (20b) por milhão de tokens, sem preço de entrada em cache, e sem data. Os valores do documento são 0,15 / 0,60 e 0,075 / 0,30. **Não confirmei a página por conta própria: o número vem do agente e precisa ser checado antes de se usar.** Se o preço novo for real, a premissa de cache de 50% não tem base na página atual.

---

## 6. Limite de 6 páginas (Atividade 2)

**Não verificado por renderização.** Não há conversor de Markdown para PDF ou Word disponível nesta máquina.

Contagem do arquivo:
- Texto corrido (fora de tabelas e do bloco Mermaid): cerca de 1.290 palavras.
- Tabelas: cerca de 1.370 palavras, em colunas estreitas, que ocupam mais espaço por palavra.
- Diagrama Mermaid: cerca de um terço de página.

Estimativa: em A4, fonte 11 pt, com seis tabelas densas, o documento fica provavelmente entre 7 e 8 páginas. **Provavelmente excede as 6 páginas**, mas esta é uma estimativa, não uma medida. O trio deve renderizar o documento no formato de entrega e conferir.

---

## 7. Os três problemas mais graves, em ordem

**1. A rede de segurança do caso urgente não pega o caso que o próprio documento aponta como o pior erro.**
A seção 1 diz que o erro mais grave é "um caso urgente classificado como não urgente", e a seção 5 usa o caso do "telhado de escola rachado" (OV15) como exemplo de resposta plausível e errada, detectada pela conferência de palavras de risco. A lista de palavras de risco da seção 1 é: insulina, remédio, choque, fio, caiu, desabar, agrediu. Testei essa lista, sem acento e por substring, nos 6 casos urgentes das entradas de teste:
- OV01 (insulina, remédio): pega.
- OV03 ("caiu"): pega.
- OV09 ("fio"): pega.
- **OV05 ("fiação"; "fio" não está contido em "fiação"): não pega.**
- **OV14 ("agredida"; a lista tem "agrediu"): não pega.**
- **OV15 (telhado rachado, "pinga", "medo de cair"; "cair" não é "caiu"): não pega.**

Se o modelo marcar esses casos como não urgentes, nenhuma regra os manda para a lista manual, e eles entram no protocolo como não urgentes. Foi exatamente o que o degrau 20b fez com OV15 na aula 3. A regra do documento não tem radical nem sinônimos, e o documento não diz como a comparação é feita. Junto com isso: o pico de 600 manifestações em série leva cerca de 15 a 16 min para zerar a fila do dia (seção 2 desta revisão), o que consome o prazo de um urgente que chega no fim da fila; e não há regra para quando o cidadão não responde à pergunta de urgência.

**2. Dados de saúde vão à Groq (EUA) sem base legal, sem método de anonimização e com a decisão tomada antes do parecer.**
A seção 6 classifica dados de saúde como "sai da organização: sim" e os envia à Groq. O documento não cita a base do art. 11 da LGPD para esse envio, não trata a transferência internacional, e chama de "anonimizado" um corte de campos que não tem método nem teste (a entrada OV01 mostra que bairro e doença podem identificar sem nome). A decisão de modelo já está tomada na seção 3, com o parecer marcado como pendente. A opção de Zero Data Retention, disponível na Groq, não é decidida.

**3. O custo e a latência descrevem a configuração errada, a fonte de preço pode estar desatualizada, e o resultado não é reproduzível.**
A linha "arquitetura atual" usa esforço padrão, mas a arquitetura adotada é `low`. O cache é calculado sobre o esforço padrão e nunca se mede. A tabela de preços tem 33 dias e a página atual lida nesta revisão tem valores diferentes (a conferir). Os tokens de entrada da mesma manifestação variam entre cerca de 350 e cerca de 610 entre execuções, o que muda o custo medido e a premissa de cache, e não há explicação. A versão do prompt `d0636948` não está arquivada, então ninguém consegue refazer a medição. A cascata é descartada com um argumento de custo que os próprios números não sustentam.

---

## 8. Pergunta que o trio precisa responder primeiro

**Quando o modelo marcar "não urgente" para um texto como o de OV15 (telhado rachado, "tenho medo de cair"), o que o sistema faz hoje?**

Pela seção 5 e pela lista da seção 1, a resposta é: nada, porque nenhuma palavra de risco casa. Se essa resposta estiver certa, a rede de segurança descrita no documento não existe para esse caso, e todo o resto da seção 5 depende de algo que não está lá. Isso precisa ser resolvido antes de qualquer outra mudança, porque o caso é o erro que o próprio documento diz ser o mais grave.

---

## 9. O que não foi verificado

- **Número de páginas:** não renderizei o documento. A estimativa da seção 6 é só isso.
- **Prompt `d0636948`:** a regra de `medir.py` gera a versão como SHA-256 dos primeiros 8 caracteres do `prompt.md`. O `casos/caso-1-ouvidoria/prompt.md` dá `2ec6be7e`, então a versão medida veio de um prompt editado pelo trio, que não está arquivado em `entregas/`. Não consegui verificar se esse prompt contém exemplos das entradas de teste, que a seção de entrada do caso proíbe.
- **Preços da Groq:** os valores da página atual vieram de leitura de um agente de busca, não de conferência direta. Não confirmei.
- **LGPD, arts. 33 e 37:** não confirmados no texto integral. Arts. 5º (I, II, III), 11 (caput) e 16 foram lidos no trecho disponível.
- **Groq, "nos Estados Unidos":** a afirmação tem fonte, mas com a ressalva da seção 5.
- **Não lidos, por instrução:** `entregas/trio-1/revisao.md` e as pastas `aula-N/registro-*.md`. Esta revisão não sabe o que o trio já respondeu ou concluiu por conta própria nesses arquivos.
- **Não avaliado:** a Atividade 1 e o ADR individual, que não estavam no escopo.
