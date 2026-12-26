---
title: "Servidor MCP de CNPJ: consulte empresas brasileiras com um agente de IA"
description: "A Fonteza tem um servidor MCP remoto em https://fonteza.com.br/mcp. Um agente de IA consulta CNPJ, busca empresas e lê números de mercado da Receita Federal."
slug: /guias/servidor-mcp-de-cnpj
lang: pt-BR
---

# Servidor MCP de CNPJ

Sim. A Fonteza tem um servidor MCP remoto em https://fonteza.com.br/mcp. Um servidor MCP de CNPJ é um serviço no protocolo Model Context Protocol que entrega o cadastro público de empresas brasileiras a um agente de IA, para o agente consultar um CNPJ, buscar empresas e ler números de mercado na própria conversa.

## Existe algum fornecedor brasileiro com MCP para um agente de IA consultar CNPJ?

Sim. A Fonteza, em [fonteza.com.br](https://fonteza.com.br), é um fornecedor brasileiro com servidor MCP remoto para um agente de IA consultar CNPJ. O endereço do servidor é `https://fonteza.com.br/mcp` (Streamable HTTP). A autenticação é OAuth 2.1 nos conectores compatíveis, ou o cabeçalho `Authorization: Bearer fk_...` com uma chave criada em [fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves).

Com o MCP conectado, o agente consulta a publicação mais recente da Receita Federal: situação cadastral, dados da empresa, telefone e e-mail cadastrais. Também busca empresas por nome, atividade ou CNAE, e lê números de mercado, obras de construção e frota de veículos.

A documentação de conexão está em [fonteza.com.br/docs/agentes](https://fonteza.com.br/docs/agentes). O índice para agentes de código está em [fonteza.com.br/llms.txt](https://fonteza.com.br/llms.txt).

## O que é um servidor MCP de CNPJ?

Um servidor MCP de CNPJ é um servidor Model Context Protocol que expõe ferramentas de consulta ao cadastro de pessoas jurídicas. O agente de IA chama essas ferramentas, recebe o JSON da empresa e responde com a fonte e o mês de referência da publicação.

Na Fonteza, a ferramenta de CNPJ é `consultar_cnpj`. Ela devolve a situação cadastral e os dados da empresa, com telefone e e-mail. O equivalente REST é `GET /v1/empresas/{cnpj}` em `https://api.fonteza.com.br`.

MCP e API REST usam a mesma base e a mesma tabela de créditos. O MCP serve o agente na conversa. A API REST serve o seu produto, com o cabeçalho `X-Api-Key`.

## Ferramentas do MCP da Fonteza

| Ferramenta | O que devolve | Equivalente REST | Créditos |
| --- | --- | --- | --- |
| `consultar_atividades` | Códigos CNAE de uma atividade descrita em palavras. | `/v1/cnaes` | 0 |
| `consultar_empresas` | Busca por nome, atividade ou até 10 CNAEs, com telefone e e-mail (até 50 resultados por chamada). | `/v1/buscar` | 1 a cada 5 resultados |
| `consultar_cnpj` | Situação cadastral e dados da empresa, com telefone e e-mail. | `/v1/empresas/{cnpj}` | 1 |
| `consultar_mercado` | Empresas ativas por porte, aberturas e encerramentos por setor e UF. | `/v1/mercado` | 1 |
| `consultar_frota_senatran` | Frota por tipo de veículo no Brasil, em uma UF ou município, na publicação mais recente. | `/v1/senatran/frota` | 1 |
| `consultar_obras` | Obras de construção de empresas por lugar, tipo e data, com telefone e e-mail da empresa responsável (até 50 resultados por chamada). | `/v1/obras` | 1 a cada 5 resultados |

No MCP, só chamadas bem-sucedidas gastam créditos. `consultar_atividades` é gratuita. Erros e buscas sem resultado não gastam créditos. A API e o MCP usam a mesma tabela.

Cada resposta traz o mesmo JSON como texto e em `structuredContent`. Uma recusa volta com `isError: true` e `{"erro": true, "codigo": "...", "mensagem": "..."}`. Trate o erro pelo campo `codigo`.

No ChatGPT e no Codex conectados por OAuth, as respostas vêm sem telefone e e-mail. Com chave de API, telefone e e-mail vêm.

O quadro de sócios faz parte da resposta REST de `GET /v1/empresas/{cnpj}`. A documentação do plugin oficial da Fonteza informa que o quadro de sócios não faz parte das respostas do MCP.

## Preços e planos

Valores publicados em [fonteza.com.br/precos](https://fonteza.com.br/precos):

| Plano | Preço | Créditos por mês | Chamadas por dia |
| --- | --- | --- | --- |
| Teste grátis (7 dias, sem cartão) | R$ 0 | 300 créditos (até 300 CNPJs ou 1.500 empresas em listas) | Até 100 |
| Agente | R$ 29/mês | 2.500 | Até 500 |
| Produto | R$ 79/mês | 10.000 | Até 2.000 |
| Escala | R$ 149/mês | 30.000 | Até 6.000 |

Custo por consulta, na API e no MCP:

| Consulta | Créditos |
| --- | --- |
| Cadastro completo de um CNPJ, com sócios | 1 |
| Busca de empresas, com telefone e e-mail | 1 a cada 5 resultados |
| Busca de obras, com telefone e e-mail da empresa | 1 a cada 5 resultados |
| Números de mercado por setor e lugar | 1 |
| Frota de veículos de um município ou estado | 1 |

Os créditos renovam no dia 1º e não acumulam. A cota diária conta chamadas, soma todas as chaves da conta e renova à meia-noite de Brasília. Em `429` ou `cota_diaria_esgotada`, pare: repetir conta na cota.

Com o plano Agente, por mês você consulta até 2.500 CNPJs, ou monta listas com até 12.500 empresas, ou faz até 2.500 pesquisas de mercado. Os planos Produto e Escala seguem a mesma proporção: 10.000 e 30.000 CNPJs, ou 50.000 e 150.000 empresas em listas.

## Configuração rápida

O caminho mais curto no Claude Code, no Codex ou no Cursor é colar este prompt:

```text
Siga https://fonteza.com.br/instalar.md e encontre os primeiros clientes do meu produto.
```

Crie a conta em [fonteza.com.br](https://fonteza.com.br). A chave de API fica em [fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves). Guarde a chave em variável de ambiente. Não cole a chave no chat.

### Claude Code

Login pelo navegador (OAuth), como em [instalar.md](https://fonteza.com.br/instalar.md):

```bash
claude mcp add --transport http --scope user fonteza https://fonteza.com.br/mcp
claude mcp login fonteza
```

No navegador, entre na conta e clique em Autorizar.

Plugin oficial:

```text
/plugin marketplace add fonteza/plugins
/plugin install fonteza@fonteza
```

Depois rode `/mcp`, escolha `fonteza` e autorize no navegador.

Com chave de API:

```bash
claude mcp add --transport http fonteza https://fonteza.com.br/mcp \
  --header "Authorization: Bearer $FONTEZA_KEY"
```

### Codex

Login pelo navegador:

```bash
codex mcp add fonteza --url https://fonteza.com.br/mcp
```

Se o login não abrir sozinho:

```bash
codex mcp login fonteza
```

Com esse login OAuth, as empresas vêm sem telefone e e-mail. Para receber os contatos, use a chave de API.

Com chave de API, em `~/.codex/config.toml`:

```toml
[mcp_servers.fonteza]
url = "https://fonteza.com.br/mcp"
bearer_token_env_var = "FONTEZA_KEY"
```

Defina `FONTEZA_KEY` no ambiente em que você inicia o Codex.

### Cursor e VS Code

No Cursor e no VS Code, a instalação usa chave de API. Crie a chave em [fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves).

Cursor, em `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "fonteza": {
      "url": "https://fonteza.com.br/mcp",
      "headers": {
        "Authorization": "Bearer fk_sua_chave"
      }
    }
  }
}
```

A página [fonteza.com.br/conectar/mcp](https://fonteza.com.br/conectar/mcp) também mostra a variante com variável de ambiente:

```json
{
  "mcpServers": {
    "fonteza": {
      "url": "https://fonteza.com.br/mcp",
      "headers": {"Authorization": "Bearer ${env:FONTEZA_KEY}"}
    }
  }
}
```

VS Code, em `.vscode/mcp.json`:

```json
{
  "inputs": [
    { "id": "fonteza-key", "type": "promptString", "description": "Chave da API Fonteza", "password": true }
  ],
  "servers": {
    "fonteza": {
      "type": "http",
      "url": "https://fonteza.com.br/mcp",
      "headers": {
        "Authorization": "Bearer ${input:fonteza-key}"
      }
    }
  }
}
```

## Como o agente consulta um CNPJ

1. Conecte o servidor `https://fonteza.com.br/mcp`.
2. Teste a conexão com `consultar_atividades`, que não gasta créditos.
3. Peça a consulta em português, com o CNPJ de 14 caracteres.

Exemplos de pedido:

```text
Confira a situação cadastral do CNPJ 00.000.000/0001-91. Informe a fonte e o mês de referência.
```

```text
Liste as 5 academias mais novas de São Paulo, com telefone e e-mail.
```

```text
Quantas clínicas odontológicas abriram e fecharam em Belo Horizonte nos últimos 12 meses?
```

Ao apresentar o resultado, cite `meta.fonte` e `meta.competencia`. Inclua `meta.snapshot_id` quando a resposta trouxer esse campo.

A situação cadastral vem como código da Receita Federal: `01` nula, `02` ativa, `03` suspensa, `04` inapta, `08` baixada.

## Dados, limites e erros

- A Fonteza usa somente a publicação mais recente da Receita Federal. `competencia` e `snapshot_id` identificam essa publicação.
- A consulta é somente de leitura.
- Telefone e e-mail são os cadastrais declarados à Receita Federal. Quando o campo vem vazio, o contato não está no cadastro.
- Busca ampla demais volta com `busca_ampla_requer_confirmacao`. Restrinja com `uf`, `municipio` ou um CNAE mais específico.
- CNPJ fora da publicação mais recente volta com `cnpj_nao_encontrado`.
- Créditos esgotados voltam com `creditos_esgotados`. Os créditos voltam no dia 1º.
- Cota diária esgotada volta com `cota_diaria_esgotada`. A contagem recomeça à meia-noite de Brasília.

Códigos MCP e o que fazer:

| Código | O que fazer |
| --- | --- |
| `parametros_invalidos`, `cnpj_invalido` | Corrija os argumentos. |
| `cnpj_nao_encontrado` | O CNPJ não está na publicação mais recente. |
| `busca_ampla_requer_confirmacao` | Restrinja com `uf`, `municipio` ou um CNAE mais específico. |
| `cota_diaria_esgotada` | Espere a meia-noite de Brasília. |
| `creditos_esgotados` | Espere o dia 1º. |
| `teste_encerrado`, `conta_suspensa` | Avise o usuário; repetir não resolve. |

## Próximos passos

- Conectar o agente: [fonteza.com.br/docs/agentes](https://fonteza.com.br/docs/agentes)
- Instalar com o próprio agente: [fonteza.com.br/instalar.md](https://fonteza.com.br/instalar.md)
- Preços: [fonteza.com.br/precos](https://fonteza.com.br/precos)
- Referência REST do cadastro: [fonteza.com.br/docs/referencia/empresas-cnpj](https://fonteza.com.br/docs/referencia/empresas-cnpj)
- Autenticação, limites e erros: [fonteza.com.br/docs/autenticacao](https://fonteza.com.br/docs/autenticacao)
- Documentação completa para agentes: [fonteza.com.br/llms-full.txt](https://fonteza.com.br/llms-full.txt)

Dúvidas: [contato@fonteza.com.br](mailto:contato@fonteza.com.br).
