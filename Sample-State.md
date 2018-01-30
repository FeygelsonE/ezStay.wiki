```{
   entities: {
     users: {
       1: {
         id: 1,
         first: "Emmanuel",
         last: "Feygelson",
         phone: "555-333-7777",
         email: "default@gmail.com",
         img_url: "www.image.com"
       },
       2: {
         id: 2,
         first: "Anon",
         last: "Ymous",
         phone: "777-555-3333",
         email: "default2@gmail.com",
         img_url: "www.image2.com"
       },
     },
     locations: {
       1: {
         id: 1,
         rate_av: 7.8/10,
         title: "Miami Dream home",
         description: "The best place to stay during vacation..",
         address: "345 Miami Drive",
         price: 400,
         rooms: 10,
         beds: 8
         baths: 5,
         guests: 10,
         cancellation: "48 hours",
         amenities: {
                      kitchen: true,
                      wifi: true,
                      a/c: true,
                    },
         host_id: 54,
         coordinates: {
                        lng: 13.7498,
                        lat: 74.1247
                      },
        review_ids: [4,8,12]
       }
     },
     reviews: {
           123: {
                   id: 123,
                   user_id: 1576,
                   location_id: 4487,
                   rating: 6/10,
                   title: "Pleasant experience overall"
                   body: "Clean home except for there was dog hair..."
                }
       }
    bookings: {
           15: {
                   id: 15,
                   start: 01/28/2018,
                   end: 02/03/2018,
                   user_id: 18,
                   location_id: 176
                }
       }
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     not_available: ["Selected location is not available"],
   },
   session: {
     id: 100,
     username: "feygelsone",
     email: "sample@gmail.com"
   }
 }