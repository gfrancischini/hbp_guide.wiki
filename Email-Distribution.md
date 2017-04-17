A distribuição de email será utilizada para configurar o envio de email automaticos para determinados tipos de objetos do mSeries.


# Portal 

A seguinte tela será utilizada no portal para possibilitar a configuração das regras de envio de email

<TELA>

# Modelo de Dados
O seguinte modelo de dados descreve o sistema de distribuição de email

[http://dbdesigner.net/designer/schema/83470](http://dbdesigner.net/designer/schema/83470)

O objetivo com esse modelo de dados é que a distribuição de email poderá ser configurada para adicionar novos tipos de objetos suportados pelo distribuidor apenas utilizando configurações (dml) e procedures. Não será necessário modificar o job c# diminuindo o tempo necessário que o configurador necessita.



## Como cadastrar um novo tipo de email
Um novo tipo de email poderá ser cadastrado utilizando a csEmailDistrubitionType. Vamos utilizar como exemplo o cadastro de um novo tipo de email para Pedido.

Primeiro devemos cadastrar na csEmailDistributionType os seguintes valores:
```sql
cdEmailDistributionType = [CODIGO_DO_TIPO_DA_DISTRIBUICAO]
,nmEmailDistributionType = [NOME_DO_TIPO_DA_DISTRIBUICAO]
	,idObjectType = "SLORD" // Tipo do objeto que é tratado por essa distribuição
	,dsQueryObjectSubType = [PROCEDURE_NAME] // nome da procedure que é utilizada para recuperar o object sub type
	,dsQueryPendingObjects = [PROCEDURE_NAME] // nomde da procedure que é executada para recuperar os id dos objetos que precisam ter seus emails gerados
	,idTemplateDef = [ID_DO_TEMPLATE]`
```

### Como funciona a dsQueryObjectSubType
A procedure/função sempre é chamada com os seguintes parametros de entrada:
**Entrada:** idEmailDistributionType, idObjectType

**Processamento:** A procedure deverá realizar os selects neessários para retornar o object subtype. No exemplo iremos realizar um select na slOrderType pois é ela que contém nosso object sub type. 
Se estivessemos falando de Surveys iriamos selecionar a qsQuestDef

**Saída:** idObjectSubType, cdObjectSubType, nmObjectSubType

```sql
select 
idOrderType as idObjectSubType,
cdOrderType as cdObjectSubType, 
nmOrderType as nmObjectSubType 
from slordertype
where flServerDeleted = 0
```

### Como funciona a dsQueryPendingObjects
A procedure/função sempre é chamada com os seguintes parametros de entrada:

**Entrada:** idEmailDistributionType, idObjectType e idObjectSubType
idObjectSubType pode ser null, isso significa que nenhum subtype existe ou foi escolhido. No caso de pedidos se o subtype for null significa que devemos retornar todos os id de pedidos pendentes indepentende do slOrderType

**Saída:** Deverá retornar o idObjectType, idObject1 e idObject2 dos objetos que devem ser gerados o email


### Como funciona a dsQueryRecipientObjectId
**Entrada:** idEmailDistributionType, idObjectType e idObjectSubType,  idRecipientObjectType
A coluna idRecipiendObjectType guarda qual o idObjectType que sera usado como id da entidade que possui o endereço de email.
Ex. Se vamos enviar um pedido para o Customer o idRecipiendObjectType será igual a "ACCT". Neste caso a procedure deverá retornar o idAccount da slOrder (select idAccount  as idRecipientObject1 from slOrder)
Ex2. Se vamos enviar um pedido para o usuario que fez o Pedido o idRecipiendObjectType será igual a "USR". Neste caso a procedure deverá retornar o idUser da slOrder (select idUser as idRecipientObject1 from slOrder)

**Saida:** idRecipientObject1, idRecipientObject2. Esse dados serão utilizados como parametros de entrada da procedure que retorna o(s) endereços de email

## Como cadastrar um novo tipo de email recipient

Para cadastrar um novo tipo de email recipient devemos inserir uma nova linha na csEmailDistributionRecipientType

### Como funciona a dsQueryEmail
A dsQuery email deverá retornar o email da entidade cadastrada como idObjectType

**Entrada:** idEmailDistributionRecipientType, idRecipientObject1, idRecipientObject2

**Saida:** endereço de email da entidade
Ex: USR -> select dsEmail as vlEmail where idUser = @idRecipientObject1