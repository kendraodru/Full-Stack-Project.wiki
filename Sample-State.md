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
                price: 36.00, 
                size: 4
            },
            4:{
                id:4,
                name: "Kombucha + 11% AHA Exfoliation Power Toner",
                price: 38.00,
                size: 4
            }
        },
        description:{
            5:{
                id: 5,
                productId: 3,
                title: "Green Time",
                body: "antioxidant rich cleanser"
            },
            6:{
                id: 4,
                productId: 4,
                title: "healthy bacteria Time",
                body: "probiotic rich toner"
            }
        },
        instructions:{
            7:{
                id: 7,
                productId: 3,
                steps: ["Use twice daily in the morning and evening to prevent buildup in pores",
                "Wet face first.Put 1 - 2 pumps on wet hands, rub together into a light lather and massage into face and neck for 30 seconds to activate the cold - pressed antioxidants.Rinse thoroughly.",
                "Follow with a moisturizer - seal in the skin - boosting effects of our cold - pressed antioxidants with a dose of Air - Whip Moisture Cream or Adaptogen Deep Moisture Cream."]
           },
            8:{
                id: 8,
                productId: 4,
                steps: ["At night after cleansing, saturate a (reusable) cotton pad and sweep over clean, dry face and neck. Do not rinse off. Use 3-5x per week, gradually working up to nightly use."]
           }
        },
        categories:{
            9:{
                id:9,
                name: "Best Seller"
            },
            10:{
                id:10,
                name: "All Products"
            }
        },
        productCategories:{
            11:{
                id:11,
                productId: 3,
                categoryId:9
            },
            12:{
                id:12,
                productId: 4,
                categoryId:10
            }
        },
        ingredients:{
            13: {
                id: 13,
                body: "Lactic Acid + Glycolic Acid"
            },
            14:{
                id: 14,
                body: "Lactic Acid + Glycolic Acid"
            }
        }
        productIngredients:{
            15:{
                id:15,
                productId: 3,
                ingredientId: 13
            },
            16:{
                id:16,
                productId: 4,
                ingredientId: 14
            },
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
        payments:{
            21:{
                id:21,
                userId:1,
                type: "debit",
                cardNumber:"752932845785478",
                expirationDate: "02-19-2021"
            },
            22:{
                id:22,
                userId:2,
                type: "credit",
                cardNumber:"689837473",
                expirationDate: "05-19-2021"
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
        },
        orders: {
            25:{
                id:25,
                cartId:17,
                userId:1,
                paymentId: 21,
                total: 30.59,
                trackingNumber: "546547340",
                status: "pending"
            }
            26:{
                id:26,
                cartId:18,
                userId: 2,
                paymentId: 22,
                total: 50.39,
                trackingNumber: "58nfd5309",
                status: "complete"
            }
        }

    }
        errors: {
            login: ["Incorrect username/password combination"],
            cart: ["This item is no longer in stock"],
        },
        session: { currentUserId: 25 }
}
```