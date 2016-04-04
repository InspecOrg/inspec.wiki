# Introdução

Motivado pelo Hackathon do Ministério da Justiça sobre participação no combate a corrupção, o Inspec vem com o objetivo de facilitar a fiscalização de contratos de convênios de uma região com base em participação popular. Essa ideia surge da premissa de que o cidadão que utiliza o Inspec é muito afetado por irregularidades e superfaturamentos de contratos, tendo em vista que esse dinheiro vem de seus impostos, e que por conta disso, irá ajudar na fiscalização, conjuntamente com os órgãos que já têm essa responsabilidade.

# Finalidade

Esse documento tem a finalidade de expor a visão geral do Inspec. Iremos abordar os diversos aspectos que justificam o inicio e continuação do projeto.

Esse documento tem a finalidade de expor a visão geral do Inspec, descrevendo os envolvidos no projeto, suas necessidades, e o que o Inspec propõe para satisfazer os interesses dos envolvidos. Assim, iremos abordar de forma objetiva os diversos aspectos que justificam o início e continuação do projeto.

# Motivação

Partindo do cenário político atual brasileiro, que se encontra mergulhado em escândalos de corrupção e improbidade administrativa, vem crescendo a indignação da sociedade e o desejo de participar mais ativamente da política, acompanhando e cobrando das autoridades públicas. Percebendo essa situação, o Ministério da Justiça lançou um Hackathon para estimular o desenvolvimento de ferramentas que tentem solucionar esse problema. [Edital do concurso](http://justica.gov.br/Hackathon%20-%20LabPi%20/labpi-editais).

Seguindo essas duas motivações, a primeira sendo a de contribuir para solução de um problema que afeta todos os Brasileiros, inclusive nosso time, e a segunda a de tentar ganhar essa competição do Ministério da justiça, propomos então o Inspec, um aplicativo que ajudará os cidadãos na fiscalização de contratos de convênios por meio de participação popular ativa.

# Oportunidade de Negócio

Atualmente o governo federal dispõe de um portal, o [Portal de Convênios](https://portal.convenios.gov.br/), em que são disponibilizadas informações sobre os convênios, desde a formalização da proposta até a prestação de contas final, bem como legislações, manuais, e documentos relacionados a convênios e contratos de repasse. Embora esse Portal contenha todas as informações necessárias para o acompanhamento dos convênios, essas informações não são de fácil consulta, desmotivando os cidadãos a acompanharem convênios e contratos de repasse.

A InspecOrg acredita que todos os convênios e contratos de repasse devem ser acompanhados e fiscalizados pela população, evitando a corrupção e a improbidade administrativa. E ao incentivar essa atitude conjunta de trabalho entre cidadãos e órgãos fiscalizadores, esperamos contribuir para o melhor aproveitamento e direcionamento dos recursos provenientes de impostos, reduzindo os gastos públicos e melhorando o retorno dos impostos aos cidadãos, gerando uma oportunidade de negócio que vai além do benefício particular de poucos e abrangendo toda a população brasileira.
  
# Descrição do Problema

| O problema        |de falta de transparência e participação do cidadão nos contratos de convênios|
|---------------------------|-----------------------------------------------------------------------------------------------|
| afeta             |os agentes públicos e os cidadãos| 
| cujo impacto é        |a eventual criação de convênios não fiscalizados e superfaturados|
| uma boa solução seria     |ter uma plataforma colaborativa que permita uma interação constante entre agentes públicos e a população a fim de combater a má gestão do dinheiro público|

# Sentença de Posição do Produto

| Para       |cidadãos e agentes públicos fiscalizadores|
|---------------------------|-----------------------------------------------------------------------------------------------|
| que             |queiram intensificar a fiscalização de convênios públicos| 
| o        |Inspec|
| que   |divulga informações de convênios públicos de forma acessível e permite a fiscalização colaborativa e ostensiva dos convênios por parte dos cidadãos|
| diferente do   | Siconv que não permite o acompanhamento ativo e constante dos convênios pelos cidadãos e que dificulta a consulta dos convênios  |
| nosso produto  | informa os convênios próximos à localização do usuário e os permite acompanhar e cobrar dos órgãos fiscalizadores explicações sobre convênios irregulares, super-faturados ou mal administrados. |

# Descrição dos Envolvidos e dos Usuários

## Resumo dos envolvidos

O Inspec tem como incentivador o Ministério da Justiça que, através de um concurso de aplicativos, estimulou financeiramente o fomento da ideia de criação desse projeto, sendo os desenvolvedores o principal envolvido por transformar o anseio do Ministério da Justiça em um produto real, que deverá ser utilizado de forma ativa pelo  cidadão brasileiro, principal beneficiário deste projeto.

|Nome|Descrição|Responsabilidades|
|----|---------|-----------------|
|Cidadãos|Indivíduo com plenos direitos e deveres|Acompanhar a correta destinação e administração dos recursos do Estado|
|Desenvolvedor|Detentor de conhecimentos técnicos de Engenharia de Software|Planejar e implementar a solução proposta e por disponibilizá-la ao publico em geral com todos os requisitos necessários para o bom funcionamento|
|Ministério da Justiça|Órgão autônomo que trata das matérias relacionadas com a ordem jurídica, cidadania e garantias pessoais|Promover a participação social na fiscalização incentivando a execução deste projeto|
|Órgão fiscalizador|Órgão governamental|Fiscalizar e exigir explicações sobre convênios e repasses públicos, bem como tomar as medidas legais decorrentes do processo de fiscalização|
|Político|Deputado distrital ou federal|Acolher as reclamações dos cidadãos e resolver as reclamações através de meios políticos|

## Resumo dos usuários

|Nome|Descrição|Responsabilidades|Envolvido|
|----|---------|-----------------|---------|
|Cidadão|Pessoa que utilizará a aplicação para acompanhamento dos convênios|Acompanhar convênios; Exigir explicações do órgão fiscalizador sobre determinado convênio|Cidadão|
|Representante|Deputado distrital ou federal|Receber solicitação de um grupo de cidadãos para realizar pressão política sobre determinado convênio a fim de satisfazer a demanda dos cidadãos|Político|
|Fiscalizador|Órgão fiscalizador dos convênios e repasses públicos|Responder as solicitações do cidadão|Acompanhar satisfação do cidadão|Órgão fiscalizador|

# Ambiente do Usuário

O Inspec é um sistema multiplataforma disponível como aplicativo para Android, iOS e Windows Phone, além de ser disponibilizado como aplicação web, o que garante seu acesso através de qualquer navegador com suporte a HTML, CSS e JavaScript. Sendo assim o usuário tem a opção de instalar o aplicativo em seu SmartPhone ou acessá-lo diretamente de seu navegador, inclusive através de um computador de mesa rodaando Linux, MacOS ou Windows.

O acesso via aplicação web dependerá do acesso à internet do usuário, enquanto que o aplicativo para SmartPhone não necessitará obrigatoriamente de internet para ser utilizado, precisando dela apenas para a aplicação ser instalada e para atualização dos dados da aplicação.

A utilização do GPS ou dados de geolocalização (no caso da aplicação web) é opcional mas recomendada para a utilização de determinadas funcionalidades da aplicação.

# Alternativas e Concorrência

##Sincov

O Sincov (Sistema de Gestão de Convênios e Contratos de Repasse), mantido pelo Ministério Público, é o único concorrente conhecido. No entanto o incentivo do concurso do Ministério da Justiça terá como consequência o desenvolvimento de vários concorrentes até junho de 2016.

O Sincov tem como principais funcionalidades disponíveis aos cidadãos:
- Consulta detalhada de convênios
- Consulta detalhada de propostas

O Sincov não possui aplicativo para SmartPhones e não possui uma interface adaptada para dispositivos móveis, tendo foco em dispositivos com telas grandes.

Embora o Sincov possua as informações completas sobre os convênios, ele não apresenta nenhuma funcionalidade que incentive sua utilização pelos cidadãos de forma continua e ativa.

# Visão Geral

## Perspectiva do Produto

O Inspec pretende levar a fiscalização de convênios públicos a um novo nível, criando um ambiente de interação e pressão social que visa contribuir para um uso mais consciente e controlado do dinheiro público. Para atingir esse objetivo o Inspet poderá ser acessado pelo usuário tanto de seu SmartPhone (através de aplicativo iOS, Android e Windows Phone) como pelo seu computador de mesa (através do aplicativo web) e notificará os usuários sobre convênios que estejam sendo realizados na proximidade e que possuem indícios de super-faturamento ou demora para a conclusão do projeto de convênio.

Através de um perfil de interesse, o usuário poderá decidir quais convênios deseja acompanhar, e também haverá um mural rotativo com os convênios em andamento, incentivando o cidadão contribuinte à acompanhar o uso do dinheiro público. A partir do acompanhamento dos convênios por vários cidadãos, a aplicação também fornecerá a opção dos convênios serem questionados junto ao órgão fiscalizador e de ser reivindicado o apoio político para que determinado convênio seja revisto na esfera legislativa.

Por meio dessa interação contínua entre população, governo e agentes fiscalizadores, o Inspec estabelece-se como uma importante ferramenta da democracia participativa.

## Interfaces do Produto

O Inspec possui dois componentes.

- **[Servidor](https://github.com/InspecOrg/inspec-api)**: API RESTfull que será responsável pela obtenção dos [dados](https://portal.convenios.gov.br/informacoes-gerenciais/download-de-dados) disponíveis pelo Portal Convênios, tratamento do mesmo e disponibilização para os clientes. O Servidor também processará os dados requisitados pelos clientes e armazenará as informações necessárias em um banco de dados.
- **[Cliente](https://github.com/InspecOrg/inspec)**: O cliente será os aplicativos para SmartPhone e também a aplicação web, sendo responsável interação humano-computador, exibindo os dados de forma estilizada e interativa. No caso dos aplicativos para SmartPhone, o cliente também será responsável pelas notificações periódicas ao usuário e comunicação com a API do Google Maps.
