``` 
{
    entities: {
        users: {
            1: { 
                id: 1,
                email: "fakeuser1@hotmail.com",
                password_digest: "awoief",
                session_token: "asd;flaw;oe",
                created_at: "1/1/2000",
                updated_at: "1/1/2001"
            },
            2: {
                id: 2,
                email: "fakeuser2@yahoo.com",
                password_digest: "joaweif;awef",
                session_token: "aiwefo;owe;f",
                created_at: "1/1/2010",
                updated_at: "1/1/2011"
            },
            3: {
                id: 3,
                email: "fakeuser3@email.com",
                password_digest: "oiawejf;",
                session_token: "9832u8r9s",
                created_at: "1/1/2015",
                updated_at: "1/1/2016"
            }
        },
        products: {
            1: {
                id: 1,
                name: 'diamond ring',
                original_price: "$100",
                transactions: 9001,
                verified: true,
                fast_shipping: false,
                almost_gone: true,
                just_shipping: false, 
                seller_id: 1
            },
            2: {
                id: 2,
                name: 'supreme underwear'
                original_price: "$30",
                transactions: 501,
                verified: true,
                fast_shipping: true,
                almost_gone: false,
                just_shipping: false, 
                seller_id: 2
            }
        },
        discounts: {
            1: {
                id: 1, 
                duration: #12/31/2020#,
                product_id: 1,
                discount_price: "$10"
            },
            2: {
                id: 2,
                duration: #7/1/2021#,
                product_id: 2,
                discount_price: "$3"
            }
        },
        categories: {
            1: {
                id: 1,
                category: "Electronics"
            },
            2: {
                id: 2,
                category: "Accessories"
            },
            3: {
                id: 3,
                category: "Fashion"
            },
            4: {
                id: 4,
                category: "Jewelry"
            }
        },
        product_categories: {
            1: {
                product_id: 1, 
                category_id: 4
            }
            2: {
                product_id: 2,
                category_id: 3
            }
        },
        sellers: {
            1: {
                id: 1,
                name: "ReallyCoolStoreName",
                rating: 81.23,
                review_id: 1
            },
            2: {
                id: 2,
                name: "AnotherCoolStoreName",
                rating: 92.43,
                review_id: 2
            },
        },
        reviews: {
            1: {
                id: 1,
                comment: "Great Product!"
                user_id: 1,
                product_id: 1
            }
            2: {
                id: 2,
                comment: "buyers remorse!!"
                user_id: 2,
                product_id: 2
            }
            3: {
                id: 3,
                comment: "I love it"
                user_id: 3,
                product_id: 2
            }
        },
        shopping_carts: {
            1: {
                id: 1,
                user_id: 1,
                product_id: 1
            },
            2: {
                id: 2,
                user_id: 1,
                product_id: 2
            }
        },
        wish_lists: {
            1: {
                id: 1,
                user_id: 3,
                product_id: 2
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect email/password combination"],
        transaction: ["Check Credit Card # and Security Code"],
    },
    session: {currentUserId: 3}

}
 ```