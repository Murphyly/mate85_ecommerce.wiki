### Schema 

 ```mermaid
---
title: SCHEMA - E-commerce G3 - MATE85
---
classDiagram

  class orders {
   +int id
   +int users_id
   +int total
   +int order_number
   +string status
   +string delivery_deadline
   +string delivery_time
  }

  class order_items {
      +int orders_id
      +int products_id
      +float price
  }

  class users {
   +int id
   +string name
   +string email   }

  class products {
   +int id
   +string name
   +String description
   +float price
   +int product_categories_id
   +string sku
  }

  class product_categories{
      +int id
      +string name
  }

  class session {
   +int id
   +int users_id
   +json cart_contents
   -string session_token
  }

  class address {
   +int users_id
   +int orders_id
   +string type
   +string street
   +string number
   +string complement
   +string complement
   +string neighborhood
   +string city
   +string state
   +string country
   +string zip_code
  }

  products --> product_categories
  order_items --|> orders
  order_items --> products
  address --|> users
  address --|> orders
  session --|> users

```