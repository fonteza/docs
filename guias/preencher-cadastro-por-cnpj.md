# Preencher cadastro de clientes pelo CNPJ

Preencher cadastro de clientes pelo CNPJ via API REST ou MCP da Fonteza.

Você é o agente que implementa o auto-preenchimento no fluxo de signup/onboarding. Siga os passos na ordem.

- Base REST: `https://api.fonteza.com.br`
- Auth REST: header `X-Api-Key: $FONTEZA_KEY` (chave em https://fonteza.com.br/app/chaves)
- `GET /v1/empresas/{cnpj}`: cadastro completo
- `GET /v1/cnpj/{cnpj}`: formato compatível com ReceitaWS
- MCP: `consultar_cnpj` em `https://fonteza.com.br/mcp` (OAuth 2.1 ou `Authorization: Bearer $FONTEZA_KEY`); equivale a `GET /v1/empresas/{cnpj}`

## Passos

1. Sanitize o CNPJ para 14 caracteres: remova pontuação, preserve zeros à esquerda, letras em maiúsculas. Não envie `/` no caminho.
2. Chame o endpoint no servidor. Nunca exponha `X-Api-Key` no browser/cliente.
   - Cadastro nativo: `curl -H "X-Api-Key: $FONTEZA_KEY" https://api.fonteza.com.br/v1/empresas/{cnpj}`
   - Endereço com rua, número e bairro: `curl -H "X-Api-Key: $FONTEZA_KEY" https://api.fonteza.com.br/v1/cnpj/{cnpj}`
   - Agente MCP: `consultar_cnpj`
3. Mapeie os campos retornados para o formulário:
   - razão social: `data.razao_social` | `nome`
   - fantasia: `data.nome_fantasia` | `fantasia`
   - endereço: `/v1/cnpj/{cnpj}` → `logradouro`, `numero`, `complemento`, `bairro`, `cep`, `municipio`, `uf`; `/v1/empresas/{cnpj}` → `data.cep`, `data.municipio`, `data.uf`
   - CNAE: `data.cnae_principal` e `data.cnae_principal_desc` | `atividade_principal[0].code` e `atividade_principal[0].text`
   - situação cadastral: `data.situacao_cadastral` (`01` nula, `02` ativa, `03` suspensa, `04` inapta, `08` baixada) | `situacao` (ex.: `ATIVA`)
4. Trate erros pelo campo `codigo` (nunca pelo texto da mensagem). Em `429`, pare: repetir conta na cota.
5. Ao gravar ou auditar, cite `competencia` e `snapshot_id` (`meta.competencia` e `meta.snapshot_id` em `/v1/empresas/{cnpj}`).

Contrato: https://fonteza.com.br/openapi.yaml · Índice: https://fonteza.com.br/llms.txt
