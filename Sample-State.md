```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "demo_1",
        email: "demo_1@demo.com"       
      },
      2: {
        id: 2,
        username: "demo_2",
        email: "demo_2@demo.com"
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
        seller_id: 1

      },
      2: {
        id: 2,
        name: "Artsy T-Shirt",
        type: "T-Shirt",
        quantity: 20,
        price: 20.00,
        discount: 0.00,
        seller_id: 2
      }
    },
    cart: {
      1: {
        quantity: 2,
        product_id: 2,
        buyer_id: 1
      }
    },
    comment: {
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