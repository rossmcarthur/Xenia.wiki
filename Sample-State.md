```{ 
     entities: {
         spots: {
              1: {
               id: 1,
               title: "Perfect Spot",
               body: "Perfect spot in midtown Manhattan...",
               location: "22 West 38th St, New York City, 10018, United States",
               price: 500,
               guests: 3,
               image_url: www.whatever.com,
               review_ids: [1, 4, 6, 9],
               bookings_ids: [5, 2, 10],
               host_id: 3,
               amenities: {
                            wifi: true,
                            a/c: true,
                            kitchen: false,
                            heat: true, 
                            etc
                           }
               // Maybe add more minor details here such as: check-in_time, type of accommodation (ie whole apartment, shared with owner, etc), bathroom_info, rules
                  }
                },
       bookings: {
               3: {
                 id: 3,
                 start_date: 2017-12-21
                 end_date: 2017-12-30
                 spot_id: 1,
                 booker_id: 4,
                  }
                 },
       reviews: {
              11: {
                   id: 11,
                   title: "Truly the Perfect Spot",
                   body: "What a fantastic spot with a great location..."
                   rating: 4, //on a scale of 1-5 stars
                   author_id: 28,
                   spot_id: 1,
                  }
                },
         users: {
               3: {
                    id: 3,
                    username: "Frank123",
                    image_url: "www.frank.com",
                    email: "franksmith@gmail.com",
                  }
                }  
            }
       session: {
         current_user: {
                         8: {
                            id: 8,
                            username: "Joe",
                            image_url: "www.joe.com",
                            spots_id: [1, 5, 7], // spots owned. I feel like I might be doing to much with these 
                                                 // last three.
                            bookings_id: [2, 8], // bookings currently booked
                            reviews_id: [5, 2, 1] // reviews made
                            }
                        }
                 }
}```