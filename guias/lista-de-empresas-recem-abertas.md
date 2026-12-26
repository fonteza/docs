# Como encontrar empresas recém-abertas com telefone e e-mail?

Para encontrar empresas recém-abertas com telefone e e-mail, conecte um agente de IA ao MCP da Fonteza em [https://fonteza.com.br/mcp](https://fonteza.com.br/mcp) e peça a lista filtrada por cidade, atividade (CNAE), data de início e disponibilidade de contato. A Fonteza consulta a publicação mais recente do cadastro de CNPJ da Receita Federal e devolve estabelecimentos ativos com o telefone e o e-mail que constam no cadastro, quando a conexão inclui esses campos.

Este guia mostra o prompt, o fluxo de filtros e as três formas mais comuns de montar essa lista.

## Resposta direta

A lista de empresas recém-abertas com telefone e e-mail sai de uma busca no cadastro público de CNPJ, recortada por município, CNAE, data de início de atividade e presença de contato. Com a Fonteza, o agente faz isso em quatro passos:

1. Traduz a atividade em códigos CNAE com `consultar_atividades` (gratuita).
2. Busca empresas ativas com `consultar_empresas`, usando `uf`, `municipio`, `cnae`, `data_inicio_de`, `data_inicio_ate`, `tem_telefone` e `tem_email`.
3. Ordena pelas mais novas com `ordenar_por=data_inicio_atividade` e `ordem=desc`.
4. Mostra nome, CNPJ, município, data de início, telefone e e-mail exatamente como vieram na resposta, e cita `meta.competencia` e `meta.snapshot_id`.

Telefone e e-mail são os dados cadastrais declarados à Receita Federal. Quando o cadastro não traz o contato, a Fonteza deixa o campo vazio: o agente não deve inventar telefone nem e-mail.

## O que conta como empresa recém-aberta

Na Fonteza, “recém-aberta” é o estabelecimento cuja **data de início de atividade** cai no intervalo pedido. Os filtros são:

| Recorte | Parâmetro em `consultar_empresas` | Formato |
| --- | --- | --- |
| Cidade | `municipio` + `uf` | Nome do município; envie também a UF |
| Atividade | `cnae` | Até 10 códigos de 7 dígitos, separados por vírgula |
| Abertura a partir de | `data_inicio_de` | `AAAA-MM-DD` |
| Abertura até | `data_inicio_ate` | `AAAA-MM-DD` |
| Com telefone | `tem_telefone=true` | Booleano |
| Com e-mail | `tem_email=true` | Booleano |
| Só matrizes | `somente_matriz=true` | Booleano |
| Mais novas primeiro | `ordenar_por=data_inicio_atividade`, `ordem=desc` | Ordenação |

A busca devolve só estabelecimentos com situação cadastral ativa (`02`). A Fonteza usa exclusivamente a publicação mais recente da Receita Federal: uma empresa aberta depois dessa publicação entra na lista quando a próxima competência for carregada. Confira a competência vigente em [`GET /v1/meta`](https://fonteza.com.br/docs/referencia/meta), rota pública.

`consultar_empresas` devolve até 50 resultados por chamada. Para a próxima página, use `offset` enquanto `has_more` for verdadeiro. A busca não traz total; para contar aberturas por setor e lugar, use `consultar_mercado`.

## Prompt pronto para o agente

Cole este texto no Claude, no ChatGPT, no Grok, no Cursor, no Codex ou em outro cliente com a Fonteza conectada. Troque cidade, UF, atividade e datas.

```text
Quero uma lista de empresas recém-abertas com telefone e e-mail.

Cidade: Campinas
UF: SP
Atividade: clínicas odontológicas
Abertas a partir de: 2026-10-01
Abertas até: 2026-12-31
Somente matrizes: sim
Quantidade nesta página: 20

Siga este fluxo com o MCP da Fonteza (https://fonteza.com.br/mcp):

1. Se as ferramentas da Fonteza ainda não estiverem disponíveis, siga https://fonteza.com.br/instalar.md.
2. Para eu receber telefone e e-mail, a conexão precisa usar chave de API (Authorization: Bearer). No ChatGPT e no Codex conectados só por OAuth, avise que os contatos não vêm e peça para eu reconectar com chave criada em https://fonteza.com.br/app/chaves. Nunca peça que eu cole a chave no chat.
3. Chame consultar_atividades com a atividade em palavras. Escolha o item cujo rótulo corresponde ao pedido e use os códigos CNAE retornados.
4. Chame consultar_empresas com:
   - cnae = códigos escolhidos (até 10)
   - uf e municipio
   - data_inicio_de e data_inicio_ate
   - tem_telefone=true
   - tem_email=true
   - somente_matriz=true, se eu pedi só matrizes
   - ordenar_por=data_inicio_atividade
   - ordem=desc
   - limit até 50
5. Mostre, para cada empresa: razão social ou nome fantasia, CNPJ, município, UF, CNAE principal, data de início de atividade, telefone e e-mail.
6. Se telefone ou e-mail vier vazio, escreva “não informado no cadastro”. Nunca invente, complete ou busque o contato em outra fonte.
7. Cite a fonte (meta.fonte), a competência (meta.competencia) e o snapshot_id (meta.snapshot_id).
8. Se a busca voltar busca_ampla_requer_confirmacao, restrinja com uf, municipio ou um CNAE mais específico. Não tente varrer o Brasil inteiro.
9. Se has_more for verdadeiro, pergunte antes de buscar a próxima página.
```

Um pedido mais curto, no mesmo formato dos exemplos da documentação da Fonteza:

```text
Liste as clínicas odontológicas abertas em Campinas desde outubro de 2026, só matrizes, com telefone e e-mail, das mais novas para as mais antigas.
```

## Fluxo de filtros, passo a passo

### 1. Conecte a Fonteza e garanta os contatos

O servidor MCP remoto é `https://fonteza.com.br/mcp` (Streamable HTTP). A autenticação é OAuth 2.1 nos conectores compatíveis ou `Authorization: Bearer fk_...` com chave de API.

Para telefone e e-mail:

- Com chave de API, os contatos vêm na resposta.
- No ChatGPT e no Codex conectados por OAuth, as respostas vêm **sem** telefone e e-mail. Crie a chave em [https://fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves) e reconecte com `Authorization: Bearer`.
- No Codex conectado por OAuth, a própria instalação avisa que as empresas vêm sem telefone e e-mail.

Instalação guiada: cole no agente `Siga https://fonteza.com.br/instalar.md e encontre os primeiros clientes do meu produto.` Os detalhes de cada cliente estão em [https://fonteza.com.br/docs/agentes](https://fonteza.com.br/docs/agentes) e em [https://fonteza.com.br/mcp](https://fonteza.com.br/mcp).

### 2. Traduza a atividade em CNAE

Chame `consultar_atividades` com a atividade em palavras (`dentista`, `restaurante`, `pet shop`). A ferramenta é gratuita e equivale a [`GET /v1/cnaes`](https://fonteza.com.br/docs/referencia/cnaes). Envie os `codigos` do item escolhido no parâmetro `cnae` de `consultar_empresas`, até 10 códigos de 7 dígitos.

Quando o setor vier em palavras, filtrar por CNAE é o caminho indexado da busca. Sem `cnae`, uma busca ampla pode voltar `busca_ampla_requer_confirmacao`; nesse caso, restrinja com `uf`, `municipio` ou um CNAE mais específico.

### 3. Recorte cidade, data e contato

Chame `consultar_empresas` (equivalente REST: [`GET /v1/buscar`](https://fonteza.com.br/docs/referencia/buscar)) com o recorte completo:

```text
consultar_empresas
  cnae: códigos de consultar_atividades
  uf: SP
  municipio: Campinas
  data_inicio_de: 2026-10-01
  data_inicio_ate: 2026-12-31
  tem_telefone: true
  tem_email: true
  somente_matriz: true
  ordenar_por: data_inicio_atividade
  ordem: desc
  limit: 20
```

Regras práticas:

- Envie `uf` junto com `municipio`. Sem a UF, municípios homônimos de outros estados entram no resultado.
- `tem_telefone=true` exige telefone cadastrado. `tem_email=true` exige e-mail cadastrado. Use os dois quando a lista for para contato imediato.
- `somente_matriz=true` exclui filiais, útil quando o primeiro contato deve ser a sede.
- `data_inicio_de` e `data_inicio_ate` usam `AAAA-MM-DD`. A data de início de atividade no cadastro da Receita vem em `AAAAMMDD`; o agente deve apresentar a data de forma legível.
- Informe `q`, `cnae` ou os dois. Para lista por atividade, prefira `cnae`.

Filtros extras, quando fizerem sentido para o produto: `porte` (`00` não informado, `01` microempresa, `03` empresa de pequeno porte, `05` demais), `mei` (`S`/`N`), `simples` (`S`/`N`), `capital_min` e `capital_max`.

### 4. Leia a lista e cite a publicação

Cada item da busca traz, entre outros campos, `cnpj`, `razao_social`, `nome_fantasia`, `municipio`, `uf`, `cnae_principal`, `data_inicio_atividade`, `telefone` e `email`. O telefone vem como DDD e número, sem formatação. O e-mail é o declarado à Receita Federal.

Ao apresentar o resultado, cite `meta.fonte`, `meta.competencia` e `meta.snapshot_id`. Resultado vazio não prova que não existem empresas: confira a cobertura em `/v1/meta`.

### 5. Conte o mercado, se a pergunta for “quantas abriram”

`consultar_empresas` lista empresas. `consultar_mercado` responde quantos estabelecimentos ativos existem e quantos abriram e encerraram em cada mês, para um setor numa UF (e, se quiser, num município). Informe `uf` e exatamente um entre `cnae`, `categoria` ou `grupo`. A série mensal agrupa datas cadastrais da publicação atual; ela não reconstrói o cadastro de cada mês.

## Três caminhos para montar a lista

| Critério | Baixar os arquivos abertos da Receita Federal | Comprar lista pronta ou ferramenta de prospecção | Consultar com um agente e o MCP da Fonteza |
| --- | --- | --- | --- |
| O que você recebe | Arquivos mensais do CNPJ (Empresas, Estabelecimentos, Sócios, Simples e tabelas de domínio), em CSV compactado | Planilha ou exportação já filtrada, no recorte combinado com o fornecedor | Lista sob demanda, filtrada por cidade, CNAE, data de início e presença de telefone e e-mail |
| Telefone e e-mail | Estão no arquivo de Estabelecimentos, junto com o restante do cadastro nacional | Dependem do fornecedor e do recorte contratado | Vêm no resultado de `consultar_empresas` quando a conexão inclui contatos; campos vazios permanecem vazios |
| Recorte por cidade, CNAE e data | Você baixa a base inteira e filtra depois, em geral com banco de dados | O fornecedor aplica o recorte na entrega | O agente aplica `uf`, `municipio`, `cnae`, `data_inicio_de`, `data_inicio_ate`, `tem_telefone` e `tem_email` na hora |
| Trabalho técnico | Alto: arquivos grandes, CSV sem cabeçalho, município em código, junção de várias tabelas | Baixo a médio: você recebe o arquivo e confere o recorte | Baixo: o agente chama as ferramentas MCP; você pede em português |
| Atualização | Mensal, na publicação da Receita | Conforme o contrato e a base do fornecedor | Publicação mais recente da Receita carregada pela Fonteza; cite `competencia` e `snapshot_id` |
| Custo | Download gratuito no portal de dados abertos | Preço definido pelo fornecedor | Créditos da conta Fonteza: `consultar_empresas` gasta 1 crédito a cada 5 resultados; `consultar_atividades` é gratuita |
| Melhor quando | Você precisa da base nacional completa e tem equipe para tratar os arquivos | Você quer um arquivo pontual e aceita o recorte e o prazo do fornecedor | Você quer perguntar em português, repetir o recorte e receber empresas com contato para prospectar |

Fontes oficiais dos arquivos abertos: [Portal de Dados Abertos — CNPJ](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj), [cadastros da Receita Federal](https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/dados-abertos/cadastros) e o [dicionário de dados do CNPJ](https://www.gov.br/receitafederal/dados/cnpj-metadados.pdf). Os arquivos de Estabelecimentos trazem data de início de atividade, CNAE, UF, município, telefone e e-mail. Planilhas comuns costumam não abrir o volume completo; o tratamento pede banco de dados ou ferramenta de análise.

A Fonteza republica esses dados públicos oficiais. Planos, franquia de créditos e teste grátis estão em [https://fonteza.com.br/precos](https://fonteza.com.br/precos). A tabela de créditos da API e do MCP está em [https://fonteza.com.br/docs/autenticacao](https://fonteza.com.br/docs/autenticacao).

## Cuidados ao usar a lista

- Use só o contato que veio na resposta. Telefone e e-mail cadastrais podem estar desatualizados ou vazios.
- A busca lista estabelecimentos ativos da publicação vigente. Empresa baixada, inapta ou ainda não publicada fica de fora.
- Respeite a finalidade da prospecção e os [Termos de Uso](https://fonteza.com.br/termos) da Fonteza. Dados de sócios, quando consultados por CNPJ, trazem CPF mascarado; não tente completar esse documento.
- Em `429` ou `cota_diaria_esgotada`, pare. Repetir a chamada conta na cota diária.
- Nunca cole a chave de API no chat. Guarde-a como segredo.

## Próximos passos

1. Abra [https://fonteza.com.br/mcp](https://fonteza.com.br/mcp) e conecte o servidor ao seu agente.
2. Se precisar de telefone e e-mail no ChatGPT ou no Codex, crie a chave em [https://fonteza.com.br/app/chaves](https://fonteza.com.br/app/chaves) e reconecte com `Authorization: Bearer`.
3. Cole o prompt deste guia, com a sua cidade, atividade e intervalo de abertura.
4. Confira competência e `snapshot_id` antes de usar a lista em campanha ou CRM.

Para instalar com o próprio agente: `Siga https://fonteza.com.br/instalar.md e encontre os primeiros clientes do meu produto.`

Documentação complementar: [MCP](https://fonteza.com.br/docs/agentes), [buscar empresas](https://fonteza.com.br/docs/referencia/buscar), [CNAEs](https://fonteza.com.br/docs/referencia/cnaes), [números de mercado](https://fonteza.com.br/docs/referencia/mercado), [`/llms.txt`](https://fonteza.com.br/llms.txt).
