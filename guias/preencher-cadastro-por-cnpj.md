---
title: Como preencher o cadastro de clientes automaticamente pelo CNPJ?
description: O cliente digita o CNPJ e o formulário recebe razão social, endereço, CEP, município, UF, CNAE e situação cadastral a partir da publicação mais recente da Receita Federal, via API Fonteza.
slug: /guias/preencher-cadastro-por-cnpj
---

# Como preencher o cadastro de clientes automaticamente pelo CNPJ?

O preenchimento automático pelo CNPJ elimina o atrito do cadastro: o cliente informa só os 14 caracteres do CNPJ, o servidor consulta o cadastro oficial na Fonteza e o formulário recebe razão social, nome fantasia, endereço, CEP, município, UF, CNAE e situação cadastral já preenchidos. A pessoa confere, completa o que a Receita não publica (como o contato comercial) e conclui o cadastro sem redigitar o que já está no CNPJ.

A Fonteza devolve o cadastro da publicação mais recente da Receita Federal. Use `GET /v1/cnpj/{cnpj}` quando o formulário precisa de rua, número e bairro. Use `GET /v1/empresas/{cnpj}` quando precisa dos códigos da Receita, do quadro de sócios e da competência da publicação. As duas rotas exigem o header `X-Api-Key` e devem ser chamadas só no servidor.

## Passos para implementar

1. **Peça o CNPJ no formulário.** Aceite com ou sem pontuação (`00.123.456/0001-90` ou `00123456000190`). No servidor, remova pontos, barra e hífen, preserve zeros à esquerda e converta letras para maiúsculas. O valor enviado no caminho precisa ter 14 caracteres. A barra não pode ir no caminho da URL: ela resulta em `404`.

2. **Valide o CNPJ antes de consultar.** Confira o tamanho e os dígitos verificadores no seu código. A API da Fonteza não confere os dígitos verificadores. Se o CNPJ for inválido, mostre o erro no campo e não chame a API.

3. **Consulte o cadastro no servidor.** Crie a chave em [fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves) e envie `X-Api-Key`. Não exponha a chave no navegador.

   Para preencher o endereço completo do formulário:

   ```bash
   curl -H "X-Api-Key: $FONTEZA_KEY" \
     https://api.fonteza.com.br/v1/cnpj/00123456000190
   ```

   Para obter o cadastro nativo, com códigos da Receita e sócios:

   ```bash
   curl -H "X-Api-Key: $FONTEZA_KEY" \
     https://api.fonteza.com.br/v1/empresas/12345678000190
   ```

   Cada resposta `200` gasta 1 crédito. Erros não gastam crédito. Detalhes de cota e erros: [Autenticação, limites e erros](https://fonteza.com.br/docs/autenticacao).

4. **Trate a situação cadastral antes de preencher o formulário.** Em `GET /v1/empresas/{cnpj}`, leia `data.situacao_cadastral`: `01` nula, `02` ativa, `03` suspensa, `04` inapta, `08` baixada. Em `GET /v1/cnpj/{cnpj}`, leia `situacao` (o exemplo oficial usa `ATIVA`). A rota `/v1/empresas/{cnpj}` devolve o estabelecimento em qualquer situação cadastral. Se a situação for nula, suspensa, inapta ou baixada, mostre o cadastro para conferência e peça confirmação, ou recuse o cadastro conforme a regra do seu produto.

5. **Preencha o formulário com os campos da resposta.** Copie os valores da tabela abaixo. Deixe editáveis os campos que o cliente pode corrigir (nome fantasia, complemento, telefone, e-mail). Se `nome_fantasia` ou `fantasia` vier vazio, use a razão social como sugestão e deixe o campo editável. Telefone e e-mail cadastrais podem vir vazios: peça esses dados ao cliente quando faltarem.

6. **Trate os erros pelo status e pelo campo `codigo`.** Não decida pelo texto da mensagem.
   - `401`: chave ausente, inválida ou revogada. Confira `X-Api-Key`.
   - `403`: acesso grátis encerrado ou conta suspensa. A chave volta a funcionar com um plano em [fonteza.com.br/precos](https://fonteza.com.br/precos).
   - `404`: CNPJ ou rota não encontrados. Confira o identificador de 14 caracteres, sem barra.
   - `422`: parâmetro inválido. Corrija o CNPJ enviado.
   - `429`: cota diária ou créditos do mês esgotados. Pare. Não repita a chamada em loop: cada nova tentativa autenticada conta na cota diária, e a resposta não traz `Retry-After`.
   - `503`: base indisponível ou consulta interrompida. Tente de novo em alguns minutos.

7. **Guarde a origem da consulta.** Em `GET /v1/empresas/{cnpj}`, grave `meta.competencia` e `meta.snapshot_id` junto do cadastro. A Fonteza usa somente a publicação mais recente da Receita Federal. Para conferir a competência carregada, consulte `GET /v1/meta` (rota pública, sem chave).

## Campos da API e do formulário

`GET /v1/cnpj/{cnpj}` devolve o cadastro na raiz do JSON, no formato compatível com a ReceitaWS, inclusive rua, número e bairro. `GET /v1/empresas/{cnpj}` devolve o cadastro em `data`, com os códigos e formatos da Receita Federal. O contrato público de `/v1/empresas/{cnpj}` documenta CEP, município e UF; rua, número, complemento e bairro estão em `/v1/cnpj/{cnpj}`.

| Campo do formulário | `GET /v1/cnpj/{cnpj}` | `GET /v1/empresas/{cnpj}` | Como usar no cadastro |
| --- | --- | --- | --- |
| Razão social | `nome` | `data.razao_social` | Preencha o nome jurídico da empresa. |
| Nome fantasia | `fantasia` | `data.nome_fantasia` | Se vier vazio, sugira a razão social e deixe editável. |
| Endereço | `logradouro`, `numero`, `complemento`, `bairro` | Não documentado nesta rota | Monte o endereço com rua, número, complemento e bairro. |
| CEP | `cep` (exemplo: `13.050-000`) | `data.cep` (oito dígitos, sem hífen, exemplo: `13050000`) | Normalize para o formato do seu formulário. |
| Município | `municipio` | `data.municipio` | Preencha a cidade do estabelecimento. |
| UF | `uf` | `data.uf` | Preencha a sigla do estado. |
| CNAE | `atividade_principal[0].code` e `atividade_principal[0].text` | `data.cnae_principal` (sete dígitos) e `data.cnae_principal_desc` | Guarde o código e mostre a descrição. |
| Situação cadastral | `situacao` (exemplo: `ATIVA`) | `data.situacao_cadastral` (`01`, `02`, `03`, `04`, `08`) | Só siga o fluxo padrão quando a situação for ativa (`ATIVA` ou `02`). |

Campos úteis que o formulário também pode aproveitar:

| Dado | `GET /v1/cnpj/{cnpj}` | `GET /v1/empresas/{cnpj}` |
| --- | --- | --- |
| CNPJ | `cnpj` (com pontuação no exemplo) | `data.cnpj` (14 caracteres) |
| Telefone | `telefone` | `data.telefone` |
| E-mail | `email` | `data.email` |
| Natureza jurídica | `natureza_juridica` | `data.natureza_juridica` |
| Porte | `porte` | `data.porte` (`00`, `01`, `03`, `05`) |
| Matriz ou filial | `tipo` | `data.matriz_filial` (`1` matriz, `2` filial) |

## Exemplo de requisição e resposta

Pedido para preencher o formulário com endereço completo:

```bash
curl -H "X-Api-Key: $FONTEZA_KEY" \
  https://api.fonteza.com.br/v1/cnpj/00123456000190
```

Resposta `200` (exemplo sintético da documentação oficial):

```json
{
  "status": "OK",
  "ultima_atualizacao": "2026-09-12T11:00:00.000Z",
  "cnpj": "00.123.456/0001-90",
  "tipo": "MATRIZ",
  "porte": "DEMAIS",
  "nome": "EMPRESA EXEMPLO LTDA",
  "fantasia": "",
  "abertura": "01/04/2010",
  "atividade_principal": [
    {
      "code": "49.30-2-02",
      "text": "Transporte rodoviário de carga"
    }
  ],
  "atividades_secundarias": [
    {
      "code": "00.00-0-00",
      "text": "Não informada"
    }
  ],
  "natureza_juridica": "206-2 - Sociedade Empresária Limitada",
  "logradouro": "RUA DAS FLORES",
  "numero": "10",
  "complemento": "",
  "cep": "13.050-000",
  "bairro": "CENTRO",
  "municipio": "CAMPINAS",
  "uf": "SP",
  "email": "",
  "telefone": "",
  "efr": "",
  "situacao": "ATIVA",
  "data_situacao": "01/04/2010",
  "motivo_situacao": "",
  "situacao_especial": "",
  "data_situacao_especial": "",
  "capital_social": "10000.00",
  "qsa": [],
  "simples": {
    "optante": false,
    "data_opcao": "01/04/2010",
    "data_exclusao": "31/12/2019",
    "ultima_atualizacao": "2026-09-12T11:00:00.000Z"
  },
  "simei": {
    "optante": false,
    "data_opcao": null,
    "data_exclusao": null,
    "ultima_atualizacao": "2026-09-12T11:00:00.000Z"
  },
  "extra": {},
  "billing": {
    "free": false,
    "database": true
  }
}
```

No formulário, isso vira: razão social `EMPRESA EXEMPLO LTDA`, endereço `RUA DAS FLORES, 10`, bairro `CENTRO`, CEP `13.050-000`, município `CAMPINAS`, UF `SP`, CNAE `49.30-2-02` (`Transporte rodoviário de carga`) e situação `ATIVA`. Como `fantasia`, `email` e `telefone` vieram vazios, o cadastro pede esses dados ao cliente.

O mesmo CNPJ na rota nativa:

```bash
curl -H "X-Api-Key: $FONTEZA_KEY" \
  https://api.fonteza.com.br/v1/empresas/12345678000190
```

```json
{
  "data": {
    "cnpj": "12345678000190",
    "cnpj_basico": "12345678",
    "razao_social": "TRANSPORTADORA EXEMPLO LTDA",
    "nome_fantasia": "EXEMPLO CARGAS",
    "matriz_filial": "1",
    "situacao_cadastral": "02",
    "data_inicio_atividade": "20150312",
    "cnae_principal": "4930202",
    "cnae_principal_desc": "Transporte rodoviário de carga, exceto produtos perigosos e mudanças, intermunicipal, interestadual e internacional",
    "municipio": "CAMPINAS",
    "uf": "SP",
    "cep": "13050000",
    "telefone": "1932345678",
    "email": "contato@transportadoraexemplo.com.br",
    "natureza_juridica": "Sociedade Empresária Limitada",
    "porte": "03",
    "capital_social": "150000,00",
    "opcao_simples": "S",
    "opcao_mei": "N",
    "qtde_socios": 1,
    "socios": [
      {
        "nome": "FULANA DE TAL",
        "cpf_mascarado": "***123456**",
        "qualificacao": "49",
        "desde": "20150312"
      }
    ]
  },
  "meta": {
    "fonte": ["RFB/DadosAbertos"],
    "competencia": "2026-09",
    "snapshot_id": "rfb-2026-09-3f9c2a7d41b8e605"
  }
}
```

`situacao_cadastral` `02` indica empresa ativa. Datas vêm em `AAAAMMDD`. `capital_social` usa vírgula decimal.

## Consulta pelo MCP

Um agente conectado ao servidor MCP da Fonteza consulta o mesmo cadastro com a ferramenta `consultar_cnpj`, equivalente a `GET /v1/empresas/{cnpj}`.

- Endpoint: `https://fonteza.com.br/mcp`
- Autenticação: OAuth 2.1 ou `Authorization: Bearer $FONTEZA_KEY`
- No ChatGPT e no Codex conectados por OAuth, telefone e e-mail não vêm na resposta. Com chave de API, eles vêm.

A consulta MCP serve para um agente conferir o CNPJ. O preenchimento do formulário do seu produto deve chamar a API REST no servidor, com `X-Api-Key`.

## O que o preenchimento automático não substitui

O cadastro da Receita Federal informa quem é a empresa e onde ela está registrada. Ele não confirma que a pessoa no formulário representa a empresa, nem substitui a validação do seu produto. Peça confirmação dos dados preenchidos, complete contato e aceite dos termos, e só então grave o cliente.

## Referência

- [API Fonteza](https://fonteza.com.br/docs/api)
- [GET /v1/empresas/{cnpj}](https://fonteza.com.br/docs/referencia/empresas-cnpj)
- [GET /v1/cnpj/{cnpj}](https://fonteza.com.br/docs/referencia/cnpj-cnpj)
- [Migrar da ReceitaWS](https://fonteza.com.br/docs/receitaws)
- [Autenticação, limites e erros](https://fonteza.com.br/docs/autenticacao)
- [MCP](https://fonteza.com.br/docs/agentes)
- OpenAPI: [fonteza.com.br/openapi.yaml](https://fonteza.com.br/openapi.yaml)
