---
title: "É legal prospectar empresas usando dados públicos de CNPJ? E a LGPD?"
description: "Guia informativo sobre prospecção B2B com dados públicos de CNPJ, a distinção entre dados de pessoa jurídica e dados pessoais, o recorte de MEI e sócio, e um checklist prático de conformidade com a LGPD."
slug: /guias/lgpd-prospeccao-b2b-dados-cnpj
lang: pt-BR
---

# É legal prospectar empresas usando dados públicos de CNPJ? E a LGPD?

Sim: consultar o cadastro público de CNPJ para encontrar empresas e oferecer um produto ou serviço B2B é uma prática comum e, em regra, lícita quando o tratamento se limita a dados da pessoa jurídica. A LGPD (Lei nº 13.709/2018) protege dados pessoais de **pessoa natural** identificada ou identificável (art. 5º, I). Razão social de uma sociedade, CNAE, porte, situação cadastral e município do estabelecimento descrevem a empresa. Nome de sócio pessoa física, CPF (mesmo mascarado), e-mail ou telefone que identifiquem uma pessoa, e o cadastro de MEI ou de empresário individual, entram no campo da LGPD mesmo quando a Receita Federal os publica.

Este texto é informativo e não constitui aconselhamento jurídico formal. Ele organiza o que a lei, a Receita Federal, a ANPD e o aviso de privacidade da Fonteza dizem sobre o tema. O caso concreto pede análise própria, sobretudo quando o uso for volumoso ou envolver dado pessoal.

## Resposta direta

Prospectar empresas com dados públicos de CNPJ é possível. O ponto decisivo é **quem** o dado identifica.

- Dados que descrevem a **pessoa jurídica** (CNPJ, razão social de sociedade, nome fantasia, CNAE, situação cadastral, porte, capital social, município e UF) em geral ficam fora da definição de dado pessoal da LGPD, porque a lei trata de pessoa natural.
- Dados que identificam uma **pessoa natural** continuam sendo dados pessoais mesmo quando públicos: nome de sócio, CPF mascarado, faixa etária do sócio, e-mail ou telefone pessoal, e o conjunto cadastral de MEI ou empresário individual, cuja razão social traz o nome civil ou social do titular.
- A publicação oficial do cadastro mantém a necessidade de base legal e os limites de uso. O art. 7º, § 3º, da LGPD exige considerar a finalidade, a boa-fé e o interesse público que justificaram a disponibilização. O § 4º dispensa consentimento só para dados tornados **manifestamente públicos pelo titular**, resguardados os direitos e os princípios da lei. O § 6º mantém as demais obrigações mesmo quando o consentimento é dispensado. O § 7º admite tratamento posterior para nova finalidade, desde que o propósito seja legítimo e específico e os direitos do titular sejam preservados.

Na Fonteza, o [aviso de privacidade](https://fonteza.com.br/privacidade) registra a mesma distinção: dados de pessoas jurídicas são distintos de dados pessoais de pessoas naturais; nomes de sócios e contatos que identifiquem uma pessoa natural podem ser dados pessoais mesmo quando públicos; “a origem oficial não equivale a autorização irrestrita de uso nem a consentimento individual dos sócios”. Os [termos de uso](https://fonteza.com.br/termos) atribuem a cada cliente a responsabilidade pelo uso posterior dos resultados. A responsabilidade pelas campanhas permanece com o cliente, inclusive quando a consulta veio da API ou do MCP.

## Por que CNPJ público e LGPD convivem

O Cadastro Nacional da Pessoa Jurídica reúne informações cadastrais de pessoas jurídicas e de outras entidades de interesse da administração tributária. A Receita Federal publica mensalmente os [dados abertos do CNPJ](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj), com layout descrito nos [metadados oficiais](https://www.gov.br/receitafederal/dados/cnpj-metadados.pdf). A Nota Técnica RFB/Cocad nº 47/2024 classifica vários campos cadastrais como públicos e de livre acesso, e ao mesmo tempo recomenda cautela quando esses dados são agregados a outras fontes e passam a expor a vida privada de pessoas físicas.

A LGPD admite o uso de fonte pública e, **sempre que houver dado pessoal**, exige base legal, finalidade, necessidade, qualidade, transparência e respeito aos direitos do titular. A pergunta útil na prospecção B2B é: “este campo identifica uma pessoa natural, e o meu uso respeita a finalidade e os direitos dela?”.

## O recorte de MEI e de sócio

Dois casos concentram a maior parte do risco na prospecção com base de CNPJ.

### MEI e empresário individual

O MEI é uma modalidade simplificada do empresário individual, segundo o [DREI](https://www.gov.br/empresas-e-negocios/pt-br/drei/arquivos/faq/perguntas-frequentes). O empresário individual é a pessoa física que exerce atividade empresarial em nome próprio; o DREI registra que ele permanece pessoa física, sem personalidade jurídica própria. O MEI tem CNPJ, e o cadastro continua ligado à pessoa natural titular.

O [Portal do Empreendedor](https://www.gov.br/empresas-e-negocios/pt-br/empreendedor/servicos-para-mei/nova-regra-para-o-nome-empresarial-do-mei) informa que o nome empresarial do MEI passou a usar os 8 dígitos do CNPJ seguidos do nome civil ou social do titular constante da base CPF, no formato `NN.NNN.NNN “Nome do Empresário na base CPF”`. A própria página oficial apresenta essa mudança como adequação à LGPD. Na prática:

- a razão social do MEI identifica a pessoa natural;
- o endereço do estabelecimento frequentemente coincide com a residência;
- o e-mail e o telefone cadastrais costumam ser os da própria pessoa.

Tratar um MEI como se fosse apenas “mais um CNPJ de empresa” ignora esse recorte. Na Fonteza, a busca e o cadastro informam a opção pelo MEI (`mei` / `opcao_mei`), o que permite separar esse público antes de montar a lista de contato.

### Sócios e administradores

O quadro de sócios e administradores (QSA) publicado nos dados abertos inclui, para sócio pessoa física, o nome, o CPF descaracterizado, a qualificação, a data de entrada e a faixa etária. A Receita Federal oculta os três primeiros dígitos e os dois dígitos verificadores do CPF. A Fonteza preserva esse mascaramento (`socios[].cpf_mascarado`) e afirma no aviso de privacidade que a máscara não torna o conjunto anônimo e que não há tentativa de reidentificar titulares.

Nome de sócio pessoa física é dado pessoal. Usá-lo para abordar a pessoa, cruzar com outras bases ou montar perfil individual exige base legal e as demais obrigações da LGPD. Na maior parte da prospecção B2B, o contato institucional da empresa (quando de fato corporativo) e os dados cadastrais da pessoa jurídica bastam; o quadro societário serve à diligência cadastral.

Na Fonteza, o quadro de sócios entra na consulta REST de CNPJ (`GET /v1/empresas/{cnpj}`). As ferramentas do MCP entregam dados cadastrais da empresa, localização por município e UF, telefone e e-mail cadastrais, obras e números de mercado; o quadro de sócios fica fora dessas respostas. No ChatGPT e no Codex conectados por OAuth, telefone e e-mail também ficam de fora.

## Tabela: campos comuns do CNPJ e a LGPD

A tabela abaixo classifica campos frequentes na base aberta da Receita Federal e nas respostas da Fonteza. A coluna da LGPD descreve o enquadramento usual; o caso concreto pode mudar quando o campo, sozinho ou combinado, identifica uma pessoa natural.

| Campo | O que descreve | A LGPD se aplica? | Uso típico em prospecção B2B |
| --- | --- | --- | --- |
| CNPJ | Identificador do estabelecimento ou da entidade no cadastro | Em regra, não, quando identifica a pessoa jurídica ou o registro empresarial | Chave de consulta, deduplicação e conferência cadastral |
| Razão social / nome empresarial de sociedade (Ltda., S.A. e similares) | Nome da pessoa jurídica | Em regra, não | Identificar a empresa na abordagem institucional |
| Razão social de MEI ou de empresário individual | Nome empresarial que inclui o nome civil ou social do titular | Sim: identifica pessoa natural | Tratar como dado pessoal; evitar lista fria baseada só nesse nome |
| Nome fantasia | Nome comercial do estabelecimento, quando existir | Em regra, não; no MEI o nome fantasia foi descontinuado na base do CNPJ a partir de 15/11/2023 | Reconhecer a marca pela qual a empresa é conhecida |
| CNAE principal e secundários | Atividade econômica | Não | Segmentar o mercado (setor, nicho, oferta) |
| Situação cadastral, porte, capital social, natureza jurídica, Simples, MEI | Atributos cadastrais da inscrição | Em regra, não; a flag de MEI sinaliza o recorte de pessoa natural | Qualificar a lista e separar MEI de sociedades |
| Município e UF | Localização agregada do estabelecimento | Em regra, não | Recorte geográfico da campanha |
| Endereço comercial completo (logradouro, número, complemento, bairro, CEP) | Local do estabelecimento | Em regra, não, quando o endereço é da sede empresarial; sim, quando revela a residência de MEI, empresário individual ou sócio | Preferir município e UF na prospecção ampla; usar endereço completo só quando necessário |
| E-mail ou telefone corporativo | Canal institucional da empresa (`contato@`, `comercial@`, PABX, recepção) | Em regra, não, se o canal identifica a empresa e não uma pessoa; a análise muda se o endereço ou o número apontar para alguém específico | Canal preferencial de abordagem B2B |
| E-mail ou telefone pessoal de sócio ou de MEI | Contato que identifica pessoa natural (`nome@`, celular pessoal, e-mail de provedor pessoal) | Sim | Só com base legal, necessidade, transparência e meio de oposição; evitar disparo em massa |
| Nome de sócio pessoa física | Identificação do sócio ou administrador no QSA | Sim | Diligência cadastral; fora da lista padrão de prospecção |
| CPF mascarado do sócio | Documento descaracterizado publicado pela RFB | Sim: a máscara reduz exposição e preserva a identificabilidade | Evitar reidentificação e enriquecimento de perfil pessoal |
| Faixa etária do sócio | Código derivado da data de nascimento, no layout aberto da RFB | Sim | Campo desnecessário para oferta B2B; deixar fora da lista |

A Receita Federal descreve o e-mail do estabelecimento como “e-mail do contribuinte” e os telefones como DDD e número cadastrais. A base publica o contato sem marcar se ele é corporativo ou pessoal. Essa classificação cabe a quem vai usar o dado. Domínio próprio da empresa e caixa genérica (`contato@`, `financeiro@`, `comercial@`) são indícios de canal institucional. Nome da pessoa no local-part, provedor pessoal (`gmail.com`, `hotmail.com` e similares) e celular de MEI pedem o tratamento de dado pessoal.

## Checklist prático de conformidade na prospecção B2B

Use este roteiro antes de montar ou disparar uma lista. Ele cobre os quatro pontos pedidos com mais frequência: interesse legítimo, opt-out claro, limitação de finalidade e dados corretos.

### 1. Separe pessoa jurídica e pessoa natural

1. Monte a lista com CNPJ, razão social de sociedade, CNAE, município, UF, situação cadastral e porte.
2. Filtre MEI e empresário individual para um fluxo próprio, com análise de dado pessoal.
3. Deixe nome de sócio, CPF mascarado e faixa etária fora da lista de disparo, salvo necessidade concreta e base legal documentada.
4. Classifique cada e-mail e telefone como institucional ou pessoal antes do primeiro contato.

### 2. Defina a finalidade e a base legal

1. Escreva a finalidade em uma frase específica: por exemplo, “oferecer software de emissão de notas a transportadoras ativas em Campinas”.
2. Quando houver dado pessoal, escolha a hipótese do art. 7º da LGPD. Na prospecção B2B sem relação prévia, a hipótese mais discutida é o **legítimo interesse** (art. 7º, IX), disciplinado pelo art. 10.
3. O art. 10 só admite essa hipótese para finalidades legítimas consideradas a partir de situações concretas, inclusive o apoio e a promoção de atividades do controlador. O tratamento fica limitado aos dados estritamente necessários, e o controlador deve garantir transparência.
4. A ANPD, no [Guia Orientativo sobre Legítimo Interesse](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_hipoteses_legais_tratamento_de_dados_pessoais_legitimo_interesse), pede um teste de balanceamento em três fases: finalidade, necessidade e balanceamento com salvaguardas. O interesse precisa ser compatível com o ordenamento, ter lastro em situação concreta e estar ligado a finalidade legítima, específica e explícita.
5. Dados públicos entram nessa conta. O art. 7º, § 3º, manda considerar a finalidade, a boa-fé e o interesse público da disponibilização original. Cadastro da Receita Federal existe para identificação e regularidade de entidades perante a administração tributária e a sociedade; reutilizar o recorte para oferta comercial pede propósito próprio, específico e proporcional.
6. Consentimento (art. 7º, I) continua disponível quando fizer sentido, sobretudo depois do primeiro contato. Outras hipóteses do art. 7º também podem caber. A consulta pública, sozinha, pede análise da base legal aplicável.

### 3. Limite a finalidade e o volume

1. Colete só os campos necessários para aquela campanha (princípios da finalidade e da necessidade, art. 6º, I e III).
2. Evite enriquecer a lista com redes sociais, bases compradas de terceiros ou cruzamentos que montem perfil da pessoa natural.
3. Reavalie a base legal antes de reutilizar a mesma lista para outra finalidade. O art. 7º, § 7º, admite nova finalidade para dados de acesso público, desde que o propósito seja legítimo e específico e os direitos do titular sejam preservados.
4. Defina prazo de retenção: lista de campanha encerrada, contato que pediu descadastro e registro de oposição ficam só pelo tempo necessário à finalidade e à prova do atendimento.
5. Restrinja acesso interno e de fornecedores (agência, ferramenta de e-mail, agente de IA) ao necessário para a campanha.

### 4. Ofereça opt-out claro e atenda direitos

1. Em toda mensagem, identifique quem fala, por que aquele contato foi escolhido e como pedir para não receber novos contatos.
2. O descadastro precisa ser fácil, gratuito e efetivo no mesmo canal da abordagem. A ANPD cita o mecanismo de descadastramento como salvaguarda em comunicações baseadas em legítimo interesse.
3. Registre a oposição e pare o tratamento daquele contato para aquela finalidade.
4. O art. 18 da LGPD garante ao titular, entre outros direitos, confirmação, acesso e correção. O § 2º permite opor-se a tratamento fundado em hipótese de dispensa de consentimento quando houver descumprimento da lei.
5. Publique um canal de privacidade e responda pedidos. Transparência é dever do art. 6º, VI, e do art. 10, § 2º, quando a base for o legítimo interesse.

### 5. Mantenha os dados corretos e atuais

1. A Fonteza consulta somente a publicação mais recente da Receita Federal. Cada resposta traz `competencia` e `snapshot_id`; um cadastro pode mudar depois da carga.
2. Confira situação cadastral antes de abordar: empresa ativa, baixada, inapta ou nula pedem tratamentos diferentes.
3. O princípio da qualidade (art. 6º, V) pede exatidão, clareza, relevância e atualização de acordo com a finalidade. Corrija ou descarte contato inválido, e-mail que retornou e telefone inexistente.
4. Os [termos de uso da Fonteza](https://fonteza.com.br/termos) pedem para conferir fonte, data de referência e cobertura antes de usar um resultado, e, quando houver dado pessoal, usar só o necessário e preservar o mascaramento dos identificadores.
5. Resultado vazio numa busca indica ausência na publicação carregada, dentro da cobertura daquela fonte. Consulte `GET /v1/meta` quando a interpretação do vazio importar.

### 6. Documente a decisão

1. Guarde a finalidade, a base legal, a origem dos dados, o recorte (com ou sem MEI, com ou sem QSA) e o teste de balanceamento quando houver dado pessoal.
2. Guarde também o texto do opt-out, o prazo de retenção e o fluxo de atendimento a pedidos.
3. Revise o registro quando a campanha, o público ou a ferramenta mudarem.

## Como a Fonteza trata esses dados

A Fonteza organiza dados oficiais brasileiros de empresas para consulta pelo painel, pela API e por agentes conectados via MCP. A base cadastral vem dos arquivos de CNPJ publicados pela Receita Federal; o produto usa a publicação mais recente, sem consulta em tempo real e sem comparação de snapshots.

Pontos do aviso de privacidade (versão 1.14, atualizado em 25 de dezembro de 2026) que importam para quem prospecta:

- A finalidade da Fonteza é facilitar o acesso estruturado ao cadastro oficial.
- Nomes de sócios e contatos que identifiquem pessoa natural podem ser dados pessoais mesmo quando públicos.
- Os CPFs permanecem com a máscara da RFB.
- Cada cliente define objetivos e usos posteriores, como análise cadastral ou prospecção, e deve avaliar finalidade, base legal, necessidade, conservação, compartilhamentos e direitos.
- Pedidos sobre dados pessoais no registro público da RFB podem ser enviados a `contato@fonteza.com.br`, mesmo sem conta.

Para montar uma lista de empresas com contato cadastral, a busca `GET /v1/buscar` e a ferramenta MCP `consultar_empresas` devolvem telefone e e-mail declarados à Receita Federal. Use `mei=N` quando a campanha for dirigida a sociedades, e trate o recorte `mei=S` com as cautelas de dado pessoal descritas acima.

## Perguntas frequentes

### Dado público de CNPJ pode ser usado sem consentimento?

Dados que identificam só a pessoa jurídica em geral ficam fora da LGPD. Quando o campo identifica pessoa natural, a publicidade oficial pede base legal própria. O art. 7º, § 4º, dispensa consentimento apenas para dados tornados manifestamente públicos **pelo titular**, e mesmo assim preserva direitos e princípios. Cadastro publicado pela Receita Federal segue o regime do art. 7º, § 3º: finalidade, boa-fé e interesse público da disponibilização.

### Posso enviar e-mail frio para o contato que aparece no CNPJ?

Pode haver caminho lícito quando o canal é institucional da empresa e a oferta é pertinente à atividade dela. Se o e-mail ou o telefone identifica sócio, MEI ou outra pessoa natural, o envio é tratamento de dado pessoal: precisa de base legal, necessidade, transparência e meio simples de descadastro. A classificação do contato cabe a quem dispara a mensagem, porque a base da Receita Federal publica o canal sem separar uso corporativo de uso pessoal.

### Preciso de consentimento para prospectar MEI?

O MEI tem CNPJ, e o nome empresarial inclui o nome civil ou social do titular. Endereço, e-mail e telefone desse cadastro frequentemente identificam a pessoa natural. Nesse recorte, a LGPD se aplica. Consentimento é uma hipótese possível; legítimo interesse também pode ser avaliado, com teste de balanceamento, expectativa razoável do titular e opt-out. A resposta depende do caso concreto e pede análise jurídica quando o volume ou o risco forem relevantes.

### Consultar sócio na Fonteza autoriza usar o sócio na campanha?

A consulta cadastral e o uso posterior são tratamentos distintos. A API REST pode devolver o quadro de sócios; o MCP omite esse quadro. Mesmo quando o nome está disponível, usá-lo para abordar a pessoa exige avaliação própria. Os termos da Fonteza deixam o uso dos resultados sob responsabilidade de quem consulta.

### A Fonteza autoriza qualquer campanha feita com os dados?

O aviso de privacidade afirma que cada cliente define os usos posteriores, como análise cadastral ou prospecção, e deve avaliar finalidade, base legal, necessidade, conservação, compartilhamentos e direitos. Acesso à API ou ao MCP deixa essa avaliação com o cliente. A Fonteza permanece responsável pelo tratamento que faz ao operar o serviço.

## Aviso

Este guia é material informativo da Fonteza sobre dados públicos de CNPJ e a LGPD. Ele não constitui aconselhamento jurídico formal, parecer nem recomendação legal. Leis, atos da Receita Federal e orientações da ANPD podem mudar; o caso concreto pode exigir análise de advogado ou do encarregado de dados da sua organização.

## Fontes consultadas

- [Lei nº 13.709/2018 (LGPD), texto compilado no Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm), em especial arts. 5º, I; 6º; 7º, I, IX e §§ 3º, 4º, 6º e 7º; 10; e 18.
- [Aviso de privacidade da Fonteza](https://fonteza.com.br/privacidade) (versão 1.14, 25 de dezembro de 2026).
- [Termos de uso da Fonteza](https://fonteza.com.br/termos) (atualizado em 24 de novembro de 2026).
- [llms.txt da Fonteza](https://fonteza.com.br/llms.txt) e [documentação da API](https://fonteza.com.br/docs).
- [Dados abertos do CNPJ](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj) e [metadados do layout](https://www.gov.br/receitafederal/dados/cnpj-metadados.pdf).
- [Nota Técnica RFB/Cocad nº 47/2024](https://www.gov.br/receitafederal/dados/nota_cocad_no_47_2024.pdf).
- [DREI: perguntas frequentes sobre MEI e empresário individual](https://www.gov.br/empresas-e-negocios/pt-br/drei/arquivos/faq/perguntas-frequentes).
- [Portal do Empreendedor: nova regra do nome empresarial do MEI](https://www.gov.br/empresas-e-negocios/pt-br/empreendedor/servicos-para-mei/nova-regra-para-o-nome-empresarial-do-mei).
- [Portal do Empreendedor: perguntas frequentes](https://www.gov.br/empresas-e-negocios/pt-br/empreendedor/servicos-para-mei/perguntas-frequentes), inclusive a descontinuação do nome fantasia do MEI a partir de 15/11/2023.
- [ANPD: Guia Orientativo sobre Legítimo Interesse](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_hipoteses_legais_tratamento_de_dados_pessoais_legitimo_interesse).
