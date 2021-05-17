```javascript
{
  entities: {
    carts: {
      1: {
        id: 1,
        buyer: {...},
        product: {...}
      }
    },
    users: {
      1: {
        id: 1,
        username: "demo_1",
        email: "demo_1@demo.com",
        carts: {
          1: {
            quantity: 2,
            product_id: 2,
            buyer_id: 1
          }
        }       
      }
    },
    products: {
      1: {
        id: 1,
        name: "Custom Keyboard",
        type: "Computer keyboard",
        quantity: 10,
        price: 50.00,
        discount: 0.00,
        seller: {id: 1,...}
      }
    },
    comments: {
      1: {
        title: "Great T-Shirt",
        body: "The design is great and the materials are so comfortable! Fits perfectly."
        rating: "5",
        product_id: 2,
        author_id: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
     
  },
  session: { currentUserId: 1 }
}
```