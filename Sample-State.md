  ```javascript
  entities: {
        spots: {
            1: {
                id: 1,
                title: "A Room with a View,
                type: "Studio Apartment",
                description: "Best view you will ever find in New York City!",
                price: 90,
                num_guest: 2,
                num_rooms: 4,
                num_bedrooms: 2,
                num_beds: 2,
                host_id: 1,
                location_id: 1,
                address: 'central park'
                reviewsId: [2, 4],
                BookingsId: [2, 3],
                rating: 4
            },
            2: {
                id: 2,
                title: "Apartment a block from Time Square",
                type: "Apartment",
                description: "Again super close to Time Square.",
                price: 80,
                num_guest: 2,
                num_rooms: 4,
                num_bedrooms: 2,
                num_beds: 2,
                host_id: 3,
                location_id: 4,
                address: 'central park',
                reviewsId: [1, 3],
                bookingsId: [1, 4],
                rating: 5
            }
        },
        bookings: {
            8: {
              id: 8,
              guest_id: 2,
              spot_id: 1,
              is_avaialbe: true,
              start_date: 03/02/2019,
              end_date: 03/08/2019
            },
            9: {
              id: 9,
              guest_id: 1,
              spot_id: 3,
              is_avaialbe: false,
              start_date: 06/25/2019,
              end_date: 08/08/2019
            }
        },
        reviews: {
            2: {
              id: 2,
              body: "great place",
              rating: 4,
              spot_id: 1,
              author_id: 2
            },
            3: {
              id: 3,
              body: "nice neigborhood",
              rating: 4,
              spotId: 2,
              author_id: 3
            }
        },
        locations: {
            1: {
              id: 1,
              spotId: 2,
              longitude: 45.00.54,
              latitude: 78.34.01,
              city: New York,
              neigborhood: Chelse
            },
            2: {
              id: 2,
              spotId: 3,
              longitude: 45.00.23.54,
              latitude: 78.34.99.01,
              city: San Francisco,
              neigborhood: Mission
            }
        },
        features: {      
            1: {
                id: 1,
                name: 'WiFi',
                spot_id: 2
            },
            2: {
                id: 2,
                name: 'a/c',
                spot_id: 3
            }
        },
        users: {
            1: {
                id: 1,
                username: "sweldu",
                email: "sw@gmail.com",
                spotsIds: [1],
                authoredReviewId: [4],
                bookingsId: [2]
            },
            2: {
                id: 2,
                username: "beatle",
                email: "bt@gmail.com",
                spotsIds: [3],
                authoredReviewId: [2],
                bookingsId: [1]
            }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        bookings: ["Dates selected are not available"],
        spots: ["Fill in all required information"]
    },
    session: {
        currentUserId: 2
    }
}
    