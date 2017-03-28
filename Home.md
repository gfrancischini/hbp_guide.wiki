# Testes de Pedido

## Como realizar os testes?
O teste não é uma passo a passo mas sim um lembrete de tudo o que deve ser testado e analisado.
Verifique se colunas, actions e botões estão listados conforme descrição dos itens a serem testados. Caso algum botão não seja encontrado ou seja encontrado o teste deverá ser considerado como falho.


## Tela : Pedido
Criar novo pedido do tipo VanSales e verificar:

### Tab : Inventory
1. que o primeiro filtro de classificação está preenchido com a classificação ITEM CLALSS e demais filtros vazios
2. que ao trocar de aba o checkbox Previosly Ordered é persistido (continua com o mesmo valor)
3. que a tabela My Order possuí as seguintes colunas: **Inventory, OnHand, Order, BuildTo**
4. O nome do produto está concatenado na forma: [Codigo do produto] - [Nome do Produto] [(Quantidade por case)]
5. As colunas  OnHand, Order, BuildTo possuem o valor formatado em CS/EA
6. As colunas OnHand e Build To possuem um switch de troca rapida de unidade de CS/EA
7. Possuí as seguintes actions: Search, Finalize Order, Cancel Order, Price Order
8. Existe um checkbox Include Today and Feature e outro Previoulsy Ordered além do botão para limpar o filtro

### Tab : My Order
1. que a tabela My Order possuí as seguintes colunas: **Products, Truck, Suggest, Free, Sell**
2. As colunas Truck, Suggest, Sell possuem o valor formatado em CS/EA
3. A coluna sell possuí um switch de troca rapida de unidade de CS/EA
4. O nome do produto está concatenado na forma: [Codigo do produto] - [Nome do Produto] [(Quantidade por case)] [(%Preço por each)]
5. Verificar que o primeiro filtro de classificação está preenchido com a classificação ITEM CLALSS e demais filtros vazios.
6. Existe um checkbox Qty > 0 e outro Previolsy Ordered alem do botão para limpar o filtro
7. Coluna Free possuí um checkbox true/false
8. Verificar que quando o cliente não possuí pedidos anteriores o checkbox Previosly Ordered deve ser falso
9. Possuí as seguintes actions: Search, Finalize Order, Cancel Order, Accept Suggestions, Print Pick List, Price Order
10. Items marcados como free order devem ter o preço calculado = 0
11. Ao finalizar o pedido com items taxaveis o usuario deverá visualizar a tela de edição de impostos\preço
12. Ao finalizar o pedido com items com price override o usuario deverá visualizar a tela de edição de impostos\preço
13. Após clicar em Print Pick list todas as acções de edição de pedido devem ficar bloqueadar. Ao tenta realizar qualquer ação deverá ser mostrado um dialog para Cancelar a invoice. Ao clicar em Yes deverá ser mostrado as reasons para cancelar a invoice. (adicionar ou remover itens, suggest order, free order, calculadora)


### Tab : Order Detail
1. Possuí as actions: Finalize, Cancel Order, Edit, Price Order
1. Quando está finalizado possuí as actions: Copy Sales Order, Void Order, Print e Share By Email

