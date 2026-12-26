# Como verificar se um fornecedor está irregular, inapto ou baixado?

Antes de pagar ou cadastrar um fornecedor, consulte o CNPJ na publicação mais recente da Receita Federal e leia a situação cadastral. Na Fonteza, um agente de IA faz isso com a ferramenta MCP `consultar_cnpj` (equivalente REST: `GET /v1/empresas/{cnpj}`). Só siga com o pagamento se o código for `02` (ATIVA) e os demais dados do cadastro baterem com o contrato. Qualquer outro código — `01` nula, `03` suspensa, `04` inapta ou `08` baixada — indica CNPJ irregular para uma compra B2B: pause o pagamento, peça regularização ou troque de fornecedor. A consulta humana também está em [fonteza.com.br/cnpj](https://fonteza.com.br/cnpj).

A Fonteza devolve a publicação oficial mais recente da Receita, identificada por `competencia` e `snapshot_id`. Cite esses dois campos no dossiê da compra. A situação cadastral não se confunde com atividade ou inatividade tributária: um CNPJ ATIVA ainda precisa das outras checagens deste guia.

## Situações cadastrais do CNPJ

A Receita enquadra cada inscrição em uma destas cinco situações (IN RFB nº 2.119/2022, art. 9º). Na API e no MCP da Fonteza o campo é `situacao_cadastral`, com o código oficial. No formato ReceitaWS (`GET /v1/cnpj/{cnpj}`) o campo é `situacao`, em texto.

| Situação | Código RFB | O que significa | Risco e ação para quem compra |
| --- | --- | --- | --- |
| ATIVA | `02` | A inscrição está regular no cadastro da Receita. | Pode seguir, depois de conferir data de abertura, CNAE, endereço e sócios. ATIVA sozinha não prova capacidade de entrega nem idoneidade. |
| SUSPENSA | `03` | A inscrição foi suspensa: interrupção temporária, inconsistência cadastral, empresa não localizada, ordem judicial ou procedimento de inaptidão em curso, entre outras hipóteses. | Alto. A empresa suspensa fica impedida de emitir documento fiscal eletrônico e de transacionar com bancos. Não pague até o CNPJ voltar a ATIVA. |
| INAPTA | `04` | A Receita declarou a inscrição inapta, em regra por omissão de declarações, inexistência de fato ou outras irregularidades graves. | Muito alto. Documento emitido por empresa inapta é inidôneo para o tomador. Não cadastre e não pague. |
| BAIXADA | `08` | A inscrição foi encerrada, a pedido ou de ofício. | Muito alto. A empresa baixada não pode emitir documento fiscal eletrônico. Trate como fornecedor encerrado e não pague. |
| NULA | `01` | O ato de inscrição foi anulado, por duplicidade, vício cadastral ou inscrição indevida. Os efeitos voltam à data do ato nulo. | Muito alto. Não há inscrição válida para contratar. Recuse o fornecedor. |

`consultar_empresas` e `GET /v1/buscar` listam somente estabelecimentos com `situacao_cadastral` `02`. Para ver suspensa, inapta, baixada ou nula, consulte o CNPJ completo com `consultar_cnpj` ou `GET /v1/empresas/{cnpj}`.

## Como consultar na Fonteza

1. Conecte o agente ao MCP `https://fonteza.com.br/mcp` ([instalar.md](https://fonteza.com.br/instalar.md) ou [guia do MCP](https://fonteza.com.br/docs/agentes)).
2. Peça `consultar_cnpj` com o CNPJ de 14 caracteres, com ou sem pontuação.
3. Leia `situacao_cadastral`. `02` libera a próxima etapa; qualquer outro código interrompe o pagamento.
4. Guarde `competencia` e `snapshot_id` da resposta.
5. Se a ferramenta devolver `cnpj_nao_encontrado`, o CNPJ não está na publicação mais recente. Marque o fornecedor como não verificado e segure o pagamento.

Cada `consultar_cnpj` bem-sucedido gasta 1 crédito. Sem agente, a mesma consulta REST é:

```bash
curl -H "X-Api-Key: $FONTEZA_KEY" \
  https://api.fonteza.com.br/v1/empresas/12345678000190
```

Campos úteis nessa resposta: `data.situacao_cadastral`, `data.razao_social`, `data.data_inicio_atividade` (`AAAAMMDD`), `data.cnae_principal`, `data.cnae_principal_desc`, `data.municipio`, `data.uf`, `data.cep`, `data.socios` (quadro de sócios da raiz do CNPJ) e `meta.competencia` / `meta.snapshot_id`.

O endereço com rua (`logradouro`, `numero`, `bairro`) vem em `GET /v1/cnpj/{cnpj}`, no formato ReceitaWS, junto com `situacao` em texto (o exemplo da documentação é `ATIVA`) e o quadro em `qsa`.

## Prompt para o agente (um CNPJ ou um lote)

Use este texto no Claude, ChatGPT, Grok, Cursor ou outro cliente com o MCP da Fonteza já conectado:

```text
Antes de eu pagar ou cadastrar fornecedores, verifique cada CNPJ com a Fonteza.

Para cada CNPJ da lista:
1. Chame consultar_cnpj. Não use consultar_empresas para esta checagem: a busca só devolve empresas ativas.
2. Leia situacao_cadastral: 01 nula, 02 ativa, 03 suspensa, 04 inapta, 08 baixada.
3. Se o código não for 02, marque BLOQUEAR e não recomende pagamento.
4. Se for 02, confira também:
   - data_inicio_atividade (empresa aberta há pouco tempo pede atenção extra);
   - cnae_principal e cnae_principal_desc contra o serviço contratado (se precisar do código a partir de palavras, use consultar_atividades);
   - municipio, uf e, se vier, cep, contra o endereço do contrato ou da nota;
   - razao_social e nome_fantasia contra o nome no contrato;
   - natureza_juridica, porte e capital_social.
5. Para o quadro de sócios, chame GET /v1/empresas/{cnpj} na API Fonteza (campos socios, qtde_socios) ou GET /v1/cnpj/{cnpj} (campo qsa). Compare os nomes com quem assina o contrato.
6. Cite competencia e snapshot_id. Não invente telefone, e-mail, sócio ou endereço que a consulta não devolver.
7. Se vier cnpj_invalido, peça o CNPJ de novo. Se vier cnpj_nao_encontrado, marque NÃO VERIFICADO.

No final, devolva uma tabela: CNPJ, razão social, situação, CNAE, município/UF, início da atividade, decisão (LIBERAR / REVISAR / BLOQUEAR) e o motivo em uma frase.

CNPJs:
- 12345678000190
```

Troque o CNPJ de exemplo pelos números reais. Um lote gasta 1 crédito por CNPJ consultado com sucesso.

## O que conferir além da situação

ATIVA (`02`) é o mínimo. Antes de pagar, cruze o cadastro com o contrato:

| Checagem | Campo na Fonteza | O que fazer |
| --- | --- | --- |
| Data de abertura | `data_inicio_atividade` (`AAAAMMDD`) em `consultar_cnpj` e em `GET /v1/empresas/{cnpj}`; `abertura` (`DD/MM/AAAA`) em `GET /v1/cnpj/{cnpj}` | Empresa muito nova, ou aberta depois do primeiro contato comercial, pede revisão humana. |
| CNAE compatível | `cnae_principal` e `cnae_principal_desc` | A atividade principal precisa fazer sentido para o que você está comprando. `consultar_atividades` traduz a atividade em códigos CNAE e não gasta créditos. |
| Endereço | `municipio`, `uf` e `cep` no cadastro REST; `logradouro`, `numero`, `complemento`, `bairro`, `cep`, `municipio` e `uf` no formato ReceitaWS | O município e a UF do CNPJ devem bater com o contrato, a nota e o local de entrega. Divergência pede confirmação antes do pagamento. |
| Sócios (QSA) | `socios[].nome`, `socios[].qualificacao`, `socios[].desde`, `qtde_socios` em `GET /v1/empresas/{cnpj}`; `qsa` em `GET /v1/cnpj/{cnpj}` | Quem assina o contrato deve aparecer no quadro, ou ter procuração. Filial consulta a mesma raiz (`cnpj_basico`); no formato ReceitaWS a filial vem com `qsa` vazio. |
| Identidade | `razao_social`, `nome_fantasia`, `cnpj`, `matriz_filial` (`1` matriz, `2` filial) | Nome fantasia diferente da razão social é comum; CNPJ diferente do contrato não é. Confirme se você está pagando a matriz ou a filial certa. |
| Porte e capital | `porte` (`00`, `01`, `03`, `05`) e `capital_social` | Capital social é o valor declarado no contrato social, não o faturamento. Use só como sinal, junto com as outras linhas. |

## Checklist rápido antes de pagar

- [ ] Consultei o CNPJ completo com `consultar_cnpj` ou `GET /v1/empresas/{cnpj}`.
- [ ] `situacao_cadastral` é `02` (ATIVA).
- [ ] Anotei `competencia` e `snapshot_id`.
- [ ] Razão social e CNPJ batem com o contrato e com os dados bancários.
- [ ] CNAE principal combina com o serviço ou produto.
- [ ] Município, UF e endereço batem com o combinado.
- [ ] Data de início da atividade é coerente com o tempo de mercado que o fornecedor alega.
- [ ] Sócios do QSA conferem com quem assina.
- [ ] Se a situação não for ATIVA, ou o CNPJ não aparecer na publicação, o pagamento ficou parado.

## Quando o CNPJ não está ATIVA

Peça ao fornecedor o [Comprovante de Inscrição e de Situação Cadastral](https://solucoes.receita.fazenda.gov.br/Servicos/cnpjreva/Cnpjreva_Conip) da Receita e uma nova consulta depois da regularização. Enquanto o código continuar `01`, `03`, `04` ou `08`, mantenha o pagamento e o cadastro bloqueados.

A Fonteza mostra o cadastro público da Receita na competência publicada. Ela não substitui certidões, contrato, nota fiscal nem a análise do seu time financeiro.

## Referência

- Consulta humana: [fonteza.com.br/cnpj](https://fonteza.com.br/cnpj)
- MCP: [fonteza.com.br/docs/agentes](https://fonteza.com.br/docs/agentes) · ferramenta `consultar_cnpj`
- REST: [`GET /v1/empresas/{cnpj}`](https://fonteza.com.br/docs/referencia/empresas-cnpj) · [`GET /v1/cnpj/{cnpj}`](https://fonteza.com.br/docs/referencia/cnpj-cnpj)
- Contrato: [openapi.yaml](https://fonteza.com.br/openapi.yaml) · [llms.txt](https://fonteza.com.br/llms.txt)
