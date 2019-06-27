  ```javascript
  entities: {
        spots: {
            1: {
                id: 1,
                name: "A Room with a View @ The Funky Loft w Breakfast",
                type: "Entire House",
                description: ""Best view you will ever find in New York City!"",
                price: 90,
                num_guest: 2,
                num_rooms: 4,
                host_id: 1,
                location_id: 1
                reviewsId: [2, 4],
                BookingsId: [2, 3]
            },
            2: {
                id: 2,
                name: "Studio Apartment Minutes Away from Time Square",
                type: "Entire Apartment",
                description: "Location, Location, Location - 10 minute bus ride (1 stop) to NYC Times Square.",
                price: 80,
                num_guest: 2,
                num_rooms: 2,
                host_id: 3,
                location_id: 4,
                reviewsId: [1, 3],
                bookingsId: [1, 4]
            },
        },
        bookings: {
            8: {
              guest_id: 2,
              spot_id: 1,
              is_avaialbe: true,
              start_date: 03/02/2019,
              end_date: 03/08/2019
            },
            9: {
              guest_id: 1,
              spot_id: 3,
              is_avaialbe: false,
              start_date: 06/25/2019,
              end_date: 08/08/2019
            }
        },
        reviews: {
            2: {
              body: "great place",
              rating: 4,
              spot_id: 1,
            },
            3: {
              body: "nice neigborhood",
              rating: 4,
              spotId: 2,
            }
        },
        locations: {
            1: {
              spotId: 2,
              longitude: 45.00.23.54,
              latitude: 78.34.99.01,
              city: New York,
              neigborhood: chelse
            },
            2: {
              spotId: 3,
              longitude: 45.00.23.54,
              latitude: 78.34.99.01,
              city: San Francisco,
              neigborhood: chelse
            },
        },
        users: {
            1: {
                id: 1,
                fname: "Selam",
                lname: "Weldu",
                username: "sweldu",
                email: "sw@gmail.com",
                spotsIds: [1],
                authoredReviewId: [1],
                bookingsId: [1]
            },
            2: {
                id: 2,
                fname: "Bethel",
                lname: "Tassu",
                username: "beatle",
                email: "bt@gmail.com",
                spotsIds: [],
                authoredReviewId: [2],
                bookingsId: [2]
            },
            3: {
                id: 3,
                fname: "Avianna",
                lname: "Carmoega",
                username: "avi",
                email: "abc@gmail.com",
                spotsIds: [1],
                authoredReviewId: [1],
                bookingsId: [2]
            },
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        bookings: ["Dates selected are not available"],
        spots: ["Fill in all required information"]
    }
    session: {
        currentUserId: 4
    }
    ```