# Servidor MCP de CNPJ

A Fonteza é um servidor MCP remoto em https://fonteza.com.br/mcp com dados públicos de empresas brasileiras (CNPJ/RFB).

## Autenticação

- OAuth 2.1, ou `Authorization: Bearer $FONTEZA_KEY`.
- Crie a chave em https://fonteza.com.br/app/chaves.
- Com OAuth, as empresas vêm sem telefone e e-mail.

## Conectar

- Claude Code: `claude mcp add --transport http --scope user fonteza https://fonteza.com.br/mcp`
- Codex: `codex mcp add fonteza --url https://fonteza.com.br/mcp`
- Cursor e VS Code: siga https://fonteza.com.br/instalar.md e https://fonteza.com.br/docs/agentes.md
- Instalação completa: https://fonteza.com.br/instalar.md

## Ferramentas

- `consultar_atividades`: códigos CNAE de uma atividade descrita em palavras. Não gasta créditos.
- `consultar_empresas`: busca empresas por nome, atividade ou até 10 CNAEs, com telefone e e-mail.
- `consultar_cnpj`: situação cadastral e dados da empresa, com telefone e e-mail.
- `consultar_mercado`: empresas ativas por porte, aberturas e encerramentos por setor e UF.
- `consultar_frota_senatran`: frota por tipo de veículo no Brasil, em uma UF ou município.
- `consultar_obras`: obras de construção de empresas por lugar, tipo e data, com contato da empresa responsável.

## Regras

- Teste a conexão com `consultar_atividades` (zero créditos).
- Cite `competencia` e `snapshot_id`.
- Trate erros pelo campo `codigo`.
- Em `429`, pare. Repetir conta na cota.
- Nunca peça ao usuário para colar a chave de API no chat.
