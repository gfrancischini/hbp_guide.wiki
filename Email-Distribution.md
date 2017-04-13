O seguinde modelo de dados descreve o sistema de distribuição de email

A distribuição de email poderá ser configurada para adicionar novos tipos de objetos suportados pelo distribuidor apenas utilizando configurações e procedures.


# Como cadastrar um novo tipo de email
Um novo tipo de email poderá ser cadastrado utilizando a csEmailDistrubitionType. Vamos utilizar como exemplo o cadastro de um novo tipo de email para Pedido.

.1 Cadastrar na csEmailDistributionType os seguintes valores:
cdEmailDistributionType = [CODIGO_DO_TIPO_DA_DISTRIBUICAO]
,nmEmailDistributionType = [NOME_DO_TIPO_DA_DISTRIBUICAO]
	,idObjectType = "SLORD" // Tipo do objeto que é tratado por essa distribuição
	,dsQueryObjectSubType = [PROCEDURE_NAME] // nome da procedure que é utilizada para recuperar o object sub type
	,dsQueryPendingObjects = [PROCEDURE_NAME] // nomde da procedure que é executada para recuperar os id dos objetos que precisam ter seus emails gerados
	,idTemplateDef = [ID_DO_TEMPLATE]

Como funciona a dsQueryObjectSubType
A procedure/função sempre é chamada com os seguintes parametros de entrada:
Entrada: idEmailDistributionType, idObjectType

Processamento: A procedure deverá realizar os selects neessários para retornar o object subtype. No exemplo iremos realizar um select na slOrderType pois é ela que contém nosso object sub type. 
Se estivessemos falando de Surveys iriamos selecionar a qsQuestDef

Saída: idObjectSubType, cdObjectSubType, nmObjectSubType

select 
idOrderType as idObjectSubType,
cdOrderType as cdObjectSubType, 
nmOrderType as nmObjectSubType 
from slordertype
where flServerDeleted = 0

Como funciona a dsQueryPendingObjects
A procedure/função sempre é chamada com os seguintes parametros de entrada:
Entrada: idEmailDistributionType, idObjectType e idObjectSubType
idObjectSubType pode ser null, isso significa que nenhum subtype existe ou foi escolhido. No caso de pedidos se o subtype for null significa que devemos retornar todos os id de pedidos pendentes indepentende do slOrderType

Saída: Deverá retornar o idObjectType, idObject1 e idObject2 dos objetos que devem ser gerados o email



