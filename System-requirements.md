## Introdução

Este documento de requisitos tem como objetivo definir as especificações e funcionalidades necessárias para o desenvolvimento de um e-commerce especializado na venda de camisas do Instituto de Computação da Universidade Federal da Bahia (UFBA). O Instituto de Computação possui uma comunidade dinâmica e engajada, e este e-commerce visa proporcionar aos membros, estudantes, docentes e entusiastas da área uma plataforma online conveniente e atraente para adquirir camisas que expressem sua afinidade com o instituto.

O e-commerce de camisas do Instituto de Computação da UFBA será um espaço virtual que oferecerá uma variedade de camisas de alta qualidade, com designs exclusivos relacionados à área da computação. Além disso, proporcionará aos usuários uma experiência de compra fluida e intuitiva, ao mesmo tempo em que promoverá a identificação com a instituição.

Este documento descreve as funcionalidades principais do e-commerce, incluindo a exibição de produtos, o processo de compra, a gestão de contas e outras características importantes. Ele servirá como guia fundamental para o desenvolvimento, ajudando a garantir que todas as partes envolvidas tenham uma compreensão clara das metas e requisitos do projeto.

Ao longo deste documento, detalharemos as diferentes áreas de foco, abordando os aspectos essenciais para a criação de um e-commerce robusto, seguro e atraente para a comunidade do Instituto de Computação da UFBA.

## Requisitos do E-Commerce

1. Catálogo de Produtos:
   - Listagem de todas as camisas disponíveis para venda.
   - Descrições detalhadas para cada camisa, incluindo tamanho, cor, material etc.
   - Opção para adicionar imagens de alta qualidade das camisas.
   - Links para vizualizar o produto ao clicar na imagem ou no título

2. Categorias e Filtros:
   - Organização das camisas em categorias relevantes (por exemplo, masculino, feminino, tamanhos específicos).
   - Opção de filtrar camisas por diferentes critérios, como preço, tamanho e cor.
 
3. Carrinho de Compras:
   - Capacidade de adicionar camisas ao carrinho de compras.
   - Exibição clara do subtotal, possíveis valores adicionais e total no carrinho.
   - Possibilidade de ajustar quantidades ou remover produtos do carrinho.
 
4. Checkout:
   - Processo de checkout simples e intuitivo.
   - Opção para o cliente inserir informações de envio e cobrança.
   - Seleção de métodos de pagamento seguros, como cartão de crédito, PayPal, etc.
 
5. Gerenciamento de Contas:
   - Registro de contas de usuário.
   - Área do cliente para visualizar histórico de pedidos e detalhes da conta.
   - Possibilidade de um cliente pode criar a própria conta

6. Sistema de Avaliação:
   - Possibilidade de os clientes avaliarem e deixarem comentários sobre as camisas.
   - Exibição das avaliações e classificações médias na página do produto.
   - Ideia: somente permitir que um cliente avalie um produto no qual ele comprou?
 
7. Promoções e Descontos:
   - Capacidade de aplicar códigos de desconto durante o checkout.
   - Promoções sazonais ou especiais, como liquidações ou vendas de feriados.
 
8. Integração com Redes Sociais:
   - Compartilhamento fácil das camisas nas redes sociais.
   - Links para as páginas de redes sociais do Instituto de Computação.
 
9. Responsividade e Design Atraente:
   - Garantir que o e-commerce seja amigável para dispositivos móveis e computadores.
   - Layout atraente e fácil de navegar.
 
10. Gestão de Estoque:
	- Manutenção precisa do estoque disponível para cada camisa.
	- Notificações quando o estoque de um produto estiver baixo.


### Tipos de acesso

**Usuário:** O usuário terá acesso a lista de produtos para inserir no carrinho de compras e finalizar o pagamento. Após fazer o login, ele poderá filtrar os produtos por categoria, visualizar os detalhes do produto e inserir em seu carrinho de compras.
Administrador: o administrador terá acesso para cadastrar produtos e verificar a lista de pedidos feitos pelos usuários comuns (independente do status financeiro do pedido).

### Entidades


**Usuário:** o usuário terá um nome, cpf, telefone, email, endereço (que será dividido em rua, número, cep, bairro, cidade e estado), cartão de crédito (se o usuário quiser cadastrar) que será dividido em número do cartão, validade do cartão, CVV do cartão, CPF do titular do cartão e nome impresso no cartão. Além disso, terá mais uma informação que será o tipo de acesso (user/adm) para definirmos o nível de acesso do mesmo.

**Produto:** o produto possui nome, categoria (FK), valor, descrição e ID.

**Categoria:** id, nome, lista de produtos.

**Cartão de crédito:** id_user, número do cartão, nome do cartão, cpf do titular, cvv, data de vencimento e um apelido (que por padrão pode ser o nome do banco).

**vendas:** id_venda, id_cliente, status_pagamento, lista de produtos.

### Schema 

 ```mermaid
---
title: SCHEMA - E-commerce G3 - MATE85
---
classDiagram
    orders <|-- order_details
    orders <|-- order_items
    order_items <|-- products
    orders : +int id
    orders : +String name
    class order_details{
        +int orders_id
    }
    class order_items{
        +int orders_id
    }

    users <|-- managers
    users <|-- customers
    customers <|-- orders
    users : +int id
    users : +String name
    class customers{ 
        +int user_id
    }
    class managers{
        +int user_id
    }

    products <|-- product_categories
    products : +int id
    products : +String name
    class product_categories{
        +int product_id
    }

    cart_items <|-- products
    cart_items : +int id
    cart_items : +String name

    shopping_session <|-- cart_items
    shopping_session : +int id

```
### [Fluxograma de processos](https://drive.google.com/file/d/1neutdlGiIPXPIdRG-Z2eRlxq6NugVNj2/view?usp=sharing)

### Casos de uso do cliente

 ```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    markdown["Customer"]
    markdown --> register
    markdown --> login
    markdown --> render_all_items
    markdown --> render_items_by_ratings
    markdown --> render_items_by_categories
    markdown --> render_item_details
    markdown --> add_item_in_cart
    markdown --> render_rate_items
    markdown --> render_cart
    markdown --> checkout_cart
    markdown --> pay_order
    markdown --> rate_items
 ```
### Casos de uso do adm

 ```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    markdown["Manager"]
    markdown --> login
    markdown --> create_items
    markdown --> import_items
    markdown --> render_inventories
    markdown --> render_rate_relatories
    markdown --> render_billing_relatories
    markdown --> render_rate_items
    markdown --> export_relatories
    markdown --> render_customers
    markdown --> render_orders
 ```