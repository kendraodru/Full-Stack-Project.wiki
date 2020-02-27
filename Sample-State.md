```javascript
{
    entities:{
        users:{
            1:{
                id:1,
                first_name: "Kim",
                last_name: "Chang",
                email: "kim_c@gmail.com",
                address: "405 street, random city, cool state, zip"
            },
            2:{
                id:2,
                first_name: "Steven",
                last_name: "Leong",
                email: "sleong@gmail.com",
                address: "345 street, interesting city, random state, zip"
            }
        },
        products:{
            3:{
                id:3,
                name: "Superfood Cleanser",
                description: "",
                instructions: "",
                price: 36.00, 
                size: 4
            },
            4:{
                id:4,
                name: "Kombucha + 11% AHA Exfoliation Power Toner",
                description: "",
                instructions: "",
                price: 38.00,
                size: 4
            }
        },
        carts:{
            17:{
                id:17,
                userId: 1
            },
            18:{
                id: 18,
                userId: 2
            }
        },
        cartItems:{
            19:{
                id:19,
                cartId: 17,
                productId: 3,
                quantity: 1
            }
            20:{
                id:19,
                cartId: 18,
                productId: 4,
                quantity: 2
            }
        },
        reviews:{
            23:{
                id:23,
                userId:1,
                productId:3,
                title:"Great cleanser",
                body:"this product doesn't dry out my skin",
                rating: 5
            },
            24:{
                id:24,
                userId:2,
                productId:4,
                title:"Great toner",
                body:"this product doesn't irritate my skin",
                rating:4
            }
        }

    }
        errors: {
            login: ["Incorrect username or password"],
            cart: ["This item is currently out of stock"],
        },
        session: { currentUserId: 2 }
}
```