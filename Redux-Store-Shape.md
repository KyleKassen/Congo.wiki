```js
store = {
    session: {},
    products: {
      allProducts: {
        [productId]: {
          productData,
          productImages: [imagesData]
        },
        order: [],
      },
      singleProduct: {
        productData,
        productImages: [imagesData],
        Owner: {
          ownerData,
        },
      },
    },
    reviews: {
      productReviews: {
        [reviewId]: {
          reviewData,
          User: {
            userData,
          },
          reviewImages: [imagesData],
          Owner: {
            ownerData,
          },
        }
      }
    },
    addresses: {
        addresses: {
            [addressId]: {
                addressData
            }
        },
        defaultAddress: {
            addressData
        }
    },
    payment: {
        payments: {
            [paymentId]: {
                paymentData
            }
        },
        defaultPayment: {
            paymentData
        }
    },
    cart: {
        cartItems: {
            [cartItemId]: {
                cartItemData,
                quantity
            }
        },
        totalQuantity: numberCartItems
    }
}
```