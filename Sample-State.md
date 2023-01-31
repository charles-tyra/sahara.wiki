```js

{
   entities: {
      user: {
         1: {
            id: 1,
            email: 'chihuahuadiver@comcast.net'
         },
         6: {
            id: 6,
            email: 'birdking9@comcast.net'
         },
         7: {
            id: 7,
            email: 'charles132465798@neopets.com'
         }
      },
      cart: {
         want to get down items and carts to a more understandable schema before
         creating a sample state - not 100% happy with my schema.
      },
      items: {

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