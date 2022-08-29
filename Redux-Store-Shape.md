```json
store = {
    session: {
        user: {
          id,
          username,
          firstName,
          lastName,
          email,
        },
    },
    products: {
        productId: {
            avgScore,
            create_at,
            description,
            image,
            name,
            owner_id,
            price,
            reviews: [{
                id,
                product_id,
                review_body,
                stars,
                user_id
            }],
            update_at
            }
        },
        productsList: [{
            products
        }],
        },
    cart: {
        cartId: {
            id,
            create_at,
            product_detail: { product },
            product_id,
            quantity,
            update_at,
            user_id    
        },
        cartItemsList: [{
            cart
        }]
    },
    reviews: {
        reviewId: {
            id,
            product_id,
            review_body,
            stars,
            user_id
        },
        reviewsList: [{ reviews }]
    },
    search: {
        productId: {
            avgScore,
            create_at,
            description,
            id,
            image,
            name,
            owner_id,
            price,
            reviews: [{ reviews }],
            update_at
        },
        products: [{ products }],
        page,
        order,
        size,
        keyword
    }
}
```