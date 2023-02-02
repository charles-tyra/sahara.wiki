```js

{
   entities: {
      users: {
         1: {
            id: 1,
            email: 'chihuahuadiver@comcast.net',
            first_name: 'Chad',
            last_name: 'Deichert'
         },
         6: {
            id: 6,
            email: 'birdking9@comcast.net',
            first_name: 'Evan',
            last_name: 'Tyrakowski'
         },
         7: {
            id: 7,
            email: 'charles132465798@neopets.com',
            first_name: 'Chevan',
            last_name: 'Van Nuys'
         }
      },
      carts: {
         1: {
            id: 1,
            item_id: 1,
            owner_id: 6,
            quantity: 2
         },
         2: {
            id: 2,
            item_id: 5,
            owner_id: 6,
            quantity: 1
         },
         4: {
            id: 4,
            item_id: 2,
            owner_id: 7,
            quantity: 16
         }
      },
      items: {
         1: {
            id: 1,
            item_name: 'Doormat',
            image_url: 'products/neopets-holiday-wrap-around-unisex-crew-neck-sweatshirt',
            price: '65.95',
            description: 'Truly a priceless piece, must have.'
         }
      },
      reviews: {
         1: {
            id: 1,
            item_id: 3,
            author_id: 7,
            title: 'a mediocre review.',
            body: 'this mediocre product deserves an even more mediocre review.',
            rating: 3
         },
         2: {
            id: 2,
            item_id: 3,
            author_id: 6,
            title: 'love love love!',
            body: "my dog loved this! Don't listen to the other reviews, their dogs are snobs!",
            rating: 3
         }
      }
   },
   ui: {
      modal: true/false,
      loading: true/false
   },
   errors: {
      login: ["Invalid username or password"],
      reviewRating: ["Please select a rating between 1 and 5"]
   },
   session: { currentUserId: 7 }
}

```