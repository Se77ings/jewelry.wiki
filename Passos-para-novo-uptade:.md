Hoje percebi que faltava algumas funcionalidades básicas, e tabelas no banco de dados:
## Funcionalidades:
* Passar um pedido com mais de um produto

## Tabelas no banco:
* Faltou criar então a tabela que armazena os pedidos.
* Faltou criar uma tabela de forma de pagamento e vinculá-la ao pedido.

Então para acrescentar a funcionalidade, criei as duas tabelas no banco de dados.  
Para colocar em produção corretamente, preciso:
## **Tabela produto_pedido**
**OPÇÃO 1:**
  - Preciso criar ela vazia.
  - Olhar na antiga 'pedidos', e passar manualmente os dados do produto para ela.
  - Excluir a coluna 'id_produto' na tabela pedidos

**OPÇÃO 2:**
  - Deletar as informações anteriores, e já cadastrar com o código novo.

## **Tabela forma_pagamento**
 - Importar a criação da tabela
 - Importar os valores existentes
 - Acrescentar uma coluna na tabela 'pedidos' para fazer referencia à forma de pagamento