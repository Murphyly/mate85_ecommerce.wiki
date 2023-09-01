### Schema 

 ```mermaid
---
title: SCHEMA - E-commerce G3 - MATE85
---
classDiagram
    orders <|-- order_items
    order_items <|-- products
    orders : +int id
    orders : +int customer_id
    orders : +int order_items_id
    orders : +int total
    orders : +int order_number
    orders : +string delivery_deadline
    orders : +string delivery_time
    orders : +int paid
    orders : +int delivered
    class order_items{
        +int orders_id
        +int product_id
    }

    users <|-- managers
    users <|-- customers
    customers <|-- orders
    users : +int id
    users : +String name
    users : +String email
    users : +String address
    users : +String cellphone
    class customers{ 
        +int user_id
    }
    class managers{
        +int user_id
    }

    products <|-- product_categories
    products : +int id
    products : +String name
    products : +String description
    products : +int price
    products : +int product_categories_id
    products : +int sku
    class product_categories{
        +int product_id
    }

    cart_items <|-- products
    cart_items : +int id

    shopping_session <|-- cart_items
    shopping_session : +int id

```