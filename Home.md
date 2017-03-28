Welcome to the hbp_guide wiki!


Testes:

## Tela : Pedido
Criar novo pedido do tipo VanSales e verificar:

### Tab : Inventory
1. que o primeiro filtro de classificação está preenchido com a classificação ITEM CLALSS e demais filtros vazios
2. que ao trocar de aba o checkbox Previosly Ordered é persistido (continua com o mesmo valor)
3. que a tabela My Order possuí as seguintes colunas: **Inventory, OnHand, Order, BuildTo**
4. O nome do produto está concatenado na forma: [Codigo do produto] - [Nome do Produto] [(Quantidade por case)]
5. As colunas  OnHand, Order, BuildTo possuem o valor formatado em CS/EA
6. As colunas OnHand e Build To possuem um switch de troca rapida de unidade de CS/EA
7. Possuí as seguintes actions: Search, View Promotions, Finalize Order, Cancel Order, Price Order


### Tab : My Order
1. que a tabela My Order possuí as seguintes colunas: **Products, Truck, Suggest, Free, Sell**
2. As colunas Truck, Suggest, Sell possuem o valor formatado em CS/EA
3. A coluna sell possuí um switch de troca rapida de unidade de CS/EA
4. O nome do produto está concatenado na forma: [Codigo do produto] - [Nome do Produto] [(Quantidade por case)] [(%Preço por each)]
5. Verificar que o primeiro filtro de classificação está preenchido com a classificação ITEM CLALSS e demais filtros vazios
6. Coluna Free possuí um checkbox true/false
7. Verificar que quando o cliente não possuí pedidos anteriores o checkbox Previosly Ordered deve ser falso
8. Possuí as seguintes actions: Search, View Promotions, Finalize Order, Cancel Order, Accept Suggestions, Print Pick List, Price Order
9. Items marcados como free order devem ter o preço calculado = 0
10. Ao finalizar o pedido com items taxaveis o usuario deverá visualizar a tela de edição de impostos\preço
11. Ao finalizar o pedido com items com price override o usuario deverá visualizar a tela de edição de impostos\preço
12. Após clicar em Print Pick list todas as acções de edição de pedido devem ficar bloqueadar. Ao tenta realizar qualquer ação deverá ser mostrado um dialog para Cancelar a invoice. Ao clicar em Yes deverá ser mostrado as reasons para cancelar a invoice. (adicionar ou remover itens, suggest order, free order, calculadora)




