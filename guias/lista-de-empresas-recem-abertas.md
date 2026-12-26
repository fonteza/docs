# Empresas recém-abertas com contato

Você é o agente. Encontre empresas recém-abertas com telefone e e-mail pela Fonteza.

## 1. Conecte

Se `consultar_atividades` e `consultar_empresas` já estão disponíveis, siga. Senão, siga https://fonteza.com.br/instalar.md.

Login OAuth devolve empresas sem telefone e e-mail. Para os contatos, o usuário cria a chave em https://fonteza.com.br/app/chaves. MCP: `https://fonteza.com.br/mcp` com `Authorization: Bearer $FONTEZA_KEY`. REST: header `X-Api-Key: $FONTEZA_KEY`. Nunca peça que a chave seja colada no chat.

## 2. Confirme o recorte

Pergunte a atividade, a cidade, a UF e a data de início (`AAAA-MM-DD`). Se a conversa já responde, confirme em vez de perguntar.

## 3. Traduza a atividade

MCP: `consultar_atividades` com `q`. Não gasta créditos.
REST: `GET https://api.fonteza.com.br/v1/cnaes?q=` (pública, sem chave).
Envie os `codigos` no parâmetro `cnae` (até 10 códigos de 7 dígitos, separados por vírgula).

## 4. Busque

MCP: `consultar_empresas` com `cnae`, `uf`, `municipio`, `data_inicio_de`, `data_inicio_ate`, `tem_telefone=true`, `tem_email=true`, `ordenar_por=data_inicio_atividade`, `ordem=desc`. `limit` até 50. Próxima página: `offset` enquanto `has_more`.
REST: `GET https://api.fonteza.com.br/v1/buscar` com os mesmos filtros e `X-Api-Key: $FONTEZA_KEY`. Informe `q`, `cnae` ou os dois. Envie `uf` junto com `municipio`.

Mostre nome, CNPJ, município e os contatos que vierem. Nunca invente telefone ou e-mail que falta.

## Regras

- Cite `competencia` e `snapshot_id`.
- Trate erros pelo campo `codigo`, nunca pela mensagem. Em `429`, pare: repetir conta na cota.
- Em `busca_ampla_requer_confirmacao`, restrinja com `uf`, `municipio` ou um CNAE mais específico.

Instalar: https://fonteza.com.br/instalar.md · Índice: https://fonteza.com.br/llms.txt
