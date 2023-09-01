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