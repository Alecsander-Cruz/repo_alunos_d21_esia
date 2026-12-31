# Seção 6 · privacidade e rastreabilidade · Alecsander D. Cruz

Caso: Ouvidoria de Vila Serena · Data: 30/12/2026

| Dado | Sai da organização? | Para onde | Quem retém e até quando | Onde minimiza |
|---|---|---|---|---|
| Nome | Não (corte previsto, não testado) | Prefeitura | Protocolo: N/D, a informar pelo encarregado de dados e pelo setor de arquivo | Na montagem de contexto, antes da chamada |
| CPF | Não (corte previsto, não testado) | Prefeitura | Protocolo: N/D, mesmos responsáveis | Na montagem de contexto, por regra de formato |
| Endereço | Não (corte previsto, não testado) | Prefeitura e secretaria de destino, pelo protocolo | Protocolo: N/D, mesmos responsáveis | Na montagem de contexto, antes da chamada |
| Identidade do denunciante | Não (corte previsto, não testado) | Prefeitura, com acesso restrito | Protocolo: N/D, mesmos responsáveis | Na montagem de contexto, antes da chamada |
| Dados de saúde (sensíveis, LGPD art. 5º, II) | **Sim** | Groq (EUA); protocolo e registro na prefeitura | Groq: não retém por padrão; até 30 dias em caso de erro ou abuso. Protocolo: N/D. Registro: 1 ano (proposta) | Não podem ser cortados, porque definem tipo, secretaria e urgência; vão sem nome, CPF e endereço |

A retenção da Groq vem da [documentação](https://console.groq.com/docs/your-data) e do [FAQ](https://trust.groq.com/faq), consultados em 29/12/2026. A base legal (art. 11) e a transferência para o exterior estão pendentes, a definir pelo encarregado de dados.

Retirar nome, CPF e endereço não garante anonimização: bairro e doença juntos podem identificar. Nome e endereço escritos em texto livre podem escapar do corte.

## Onde a chamada roda

Por API, na Groq (`openai/gpt-oss-120b`). A prefeitura não tem servidor com GPU, e o modelo passou no critério de aceite com custo baixo. Dados reais só entram depois do parecer do encarregado; até lá, as manifestações são fictícias. A retenção zero na Groq deve ser ativada.

## O que cada chamada registra

- identificador e data e hora;
- modelo e versão, versão do prompt e parâmetros (temperatura 0, esforço baixo, timeout de 10 s);
- tokens de entrada e de saída, custo e latência;
- resposta do modelo e resultado da validação;
- texto sem nome, CPF e endereço.

O texto da entrada fica guardado no registro? **Sim, sem nome, CPF e endereço**, por 1 ano (proposta), para investigar classificações erradas. O texto original não vai para o registro.
