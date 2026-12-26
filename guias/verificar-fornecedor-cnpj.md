# Verificar fornecedor pelo CNPJ

Você é o agente. Tarefa: verificar situação cadastral e dados oficiais de um fornecedor pelo CNPJ.

## Passos

1. Normalize o CNPJ para 14 caracteres: remova pontuação; letras em maiúsculas. No caminho REST, a barra resulta em 404.
2. Consulte o cadastro (qualquer situação cadastral):
   - MCP: `consultar_cnpj` com o CNPJ normalizado.
   - REST: `GET https://api.fonteza.com.br/v1/empresas/{cnpj}` com header `X-Api-Key: $FONTEZA_KEY`.
   - `consultar_empresas` e `GET /v1/buscar` devolvem só estabelecimentos com `situacao_cadastral` `02`.
3. Consulte `GET https://api.fonteza.com.br/v1/meta` (pública). Leia `data.competencia`, `data.snapshot_id`, `data.fontes.rfb.estado`, `data.fontes.rfb.cobertura` e `data.aviso`.
4. Para data da situação, endereço com rua ou QSA no formato ReceitaWS: `GET https://api.fonteza.com.br/v1/cnpj/{cnpj}` com `X-Api-Key: $FONTEZA_KEY`.

## Relatório

Inspecione e reporte só os campos que a resposta trouxer:

- Situação: `situacao_cadastral` — `01` Nula, `02` Ativa, `03` Suspensa, `04` Inapta, `08` Baixada. Em `/v1/cnpj/{cnpj}`: `situacao`.
- Data da situação: `data_situacao` em `GET /v1/cnpj/{cnpj}`. Campo ausente: declare ausência.
- CNAE principal: `cnae_principal` e `cnae_principal_desc`.
- Endereço: `municipio`, `uf`, `cep` em `/v1/empresas/{cnpj}`; `logradouro`, `numero`, `bairro` em `/v1/cnpj/{cnpj}`.
- QSA: `socios` e `qtde_socios` em `/v1/empresas/{cnpj}`; `qsa` em `/v1/cnpj/{cnpj}`.
- Publicação: `competencia` e `snapshot_id`.

`02` Ativa: conclua a checagem dos demais campos. Outro código: fornecedor irregular; não recomende pagamento.

## Guardrails

- RFB: somente a publicação mais recente. Cite `competencia` e `snapshot_id`. Isso cobre o cadastro público, sem CND e sem situação judicial.
- Erros: trate pelo campo `codigo`. MCP: `cnpj_invalido`, `cnpj_nao_encontrado`. Em `429`, pare.
- Campo, sócio, endereço, telefone ou e-mail ausente: reporte ausência.
- `cnpj_nao_encontrado` ou 404: fornecedor não verificado na publicação vigente.

Contrato: https://fonteza.com.br/openapi.yaml · Índice: https://fonteza.com.br/llms.txt
