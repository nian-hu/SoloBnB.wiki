```
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: 'Nian',
        lname: 'Hu',
        bookingIds: [1]
      }, 
      2: {
        id: 2,
        fname: 'Rebecca',
        lname: 'Weng'
        bookingIds: [3]
      },
      3: {
        id: 3,
        fname: 'Grant',
        lname: 'Tyler',
        bookingIds: [2, 4]
      },
      4: {
        id: 4,
        fname: 'Claire',
        lname: 'Dee',
        bookingIds: []
      },
      5: {
        id: 5,
        username: 'Isabella',
        lname: 'Falla',
        bookingIds: []
      },
      6: {
        id: 6,
        fname: 'Ashlyn',
        lname: 'Drake',
        bookingIds: []
      }
    },
    bookings: {
      1: {
        id: 1,
        listingId: 3,
        guestId: 1,
        start: 2019-08-10,
        end: 2019-08-16
      },
      2: {
        id: 2,
        listingId: 4,
        guestId: 3,
        checkIn: 2019-09-04,
        checkOut: 2019-09-12
      },
      3: {
        id: 3,
        listingId: 2,
        guestId: 2,
        checkIn: 2019-10-23,
        checkOut: 2019-10-31
      },
      4: {
        id: 4,
        listingId: 3,
        guestId: 3,
        checkIn: 2019-08-17,
        checkOut: 2019-08-28
      }
    },
    listings: {
      1: {
        id: 1,
        hostId: 5,
        title: "Whimsical cottage in Iceland",
        description: "For the intrepid traveler who craves solitude and space for contemplation, this remote cottage located seemingly in the middle of nowhere of Iceland may be your calling. Based on the grounds of a family-run horse farm, this whimsical little hidey-hole is perfect for someone who needs to escape civilization for one, two, maybe seven days. Dive deep into the bleakness of the black sand beaches, feel the wild winds whip around your face as you stand atop a mountain, and gaze awe-struck at the sheer power of unbridled nature. If vast, wind-blown expanses and fog-filled landscapes strike excitement rather than fear in your heart, then look no further — this house is for you.",
        address: "Hofdabrekku 871",
        city: "Vík, Iceland",
        lat: 63.514858,
        long: 18.734949,
        price: 50,
        amenityIds: [3, 4, 5],
        bookingIds: [],
        reviewIds: []
      },
      2: {
        id: 2,
        hostId: 6,
        title: "Airy loft in Williamsburg",
        description: "For the urban explorer seeking escape into the hidden corners of the city, look no further than this light-filled loft located in the heart of Williamsburg. Just a few steps away from countless artisanal markets, vintage shopping, and farm-to-table restaurants, this place is ideal for the solo traveler who disdains the swarming crowds and bright lights of Times Square and craves a grittier, more authentic representation of the world’s most famous city. Get lost, strike up a conversation with the barista down the street, or make new friends at the nearby dive bar — this city is yours to explore.",
        address: "84 Withers St",
        city: "New York, USA",
        lat: 40.716880,
        long: -73.948810,
        price: 60,
        amenityIds: [1, 2, 3, 4, 5],
        bookingIds: [3],
        reviewIds: []
      },
      3: {
        id: 3,
        title: "Luxurious villa in Bali",
        hostId: 4,
        description: "For the overworked, perpetually sleep-deprived jetsetter who craves nothing more than a deep-tissue massage by the jungle and an early-morning dip in a private pool, this luxurious villa located in the heart of Bali is exactly what the doctor ordered. Surely you did not think that luxury villas were solely the domain of honeymooning couples or raucous groups of friends? Whoever said that you can’t take a five-hour-long flower bath by yourself was certainly misguided. At this luxury villa, you can receive the pampering that you need to make your body less sore as well as the glamorous Instagram photos that you need to make your friends back home more jealous.",
        address: "Jl. Raya Nyuh Kuning Pengosekan",
        city: "Ubud, Indonesia",
        lat: -8.533019,
        long: 115.266617, 
        price: 40,
        amenityIds: [1, 2, 4],
        bookingIds: [1, 4],
        reviewIds: [1]
      },
      4: {
        id: 4,
        title: "Lakeside cabin in the Dolomites",
        hostId: 4,
        description: "For the creative soul who needs to reawaken their senses after a long stretch of monotony and mundane concerns, consider embarking on a solo trip to northern Italy. After all, nothing invigorates the spirit more than waking up to a misty morning in the mountains and taking an early morning paddle around the still lake before retiring indoors to sip on some warm tea and get started on your creative endeavor. Whether it be painting or writing, photography or film, let the Dolomites be your muse. Who knows? Perhaps this cabin, located mere yards away from the famous Lago di Braies, will spawn the birth of the next great novel or cinematic masterpiece.",
        address: "St.Veit 27",
        city: "Braies, Italy",
        lat: 46.698959,
        long: 12.084640,
        price: 45,
        amenityIds: [1, 2, 3, 5],
        bookingIds: [2],
        reviewIds: [2]
      },
      5: {
        id: 5,
        title: "Rainforest bungalow in the Amazon",
        hostId: 5,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [],
        bookingIds: [],
        reviewIds: []
      },
      6: {
        id: 6,
        title: "Minimalist studio in Copenhagen",
        hostId: 6,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [1, 2, 3, 4, 5],
        bookingIds: [],
        reviewIds: []
      },
      7: {
        id: 7,
        title: "Motorhome in Australian outback",
        hostId: 5,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [],
        bookingIds: [],
        reviewIds: []
      },
      8: {
        id: 8,
        title: "Elephant sanctuary in Thailand",
        hostId: 4,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [4, 5],
        bookingIds: [],
        reviewIds: []
      },
      9: {
        id: 9,
        title: "Beachside resort in Tulum",
        hostId: 6,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [1, 2, 4],
        bookingIds: [],
        reviewIds: []
      },
      10: {
        id: 10,
        title: "Ski chalet in Chamonix",
        hostId: 4,
        description: "",
        address: "",
        city: "",
        lat: 4,
        long: 1,
        price: 4,
        amenityIds: [1, 3, 4, 5],
        bookingIds: [],
        reviewIds: []
      },
    }, 
    amenities: {
      1: {
        id: 1,
        name: 'Wifi'
      },
      2: {
        id: 2,
        name: 'Air conditioning'
      },
      3: {
        id: 3,
        name: 'Heat'
      },
      4: {
        id: 4,
        name: 'Laundry'
      },
      5: {
        id: 5,
        name: 'Kitchen'
      }
    },
    reviews: {
      1: {
        id: 1,
        listing_id: 3,
        author_id: 1,
        body: 'What a fantastic experience! After all my friends flaked on me, I decided to go ahead and book a trip to Bali anyway. Best decision ever! You absolutely have to come here and try out the massages and the flower bath. And the view of the rice paddies from the villa is absolutely insane. My friends back home are SO jealous.'
        accuracy: 5,
        communication: 5,
        cleanliness: 5,
        location: 5,
        check_in: 5,
        value: 5
      },
      2: {
        id: 2,
        listing_id: 4,
        author_id: 3,
        body: 'I took a gap year between high school and college because I wanted to work on my photography. I found it really hard to feel inspired at home in the suburbs of Minnesota, so I decided to book this solo trip to the Dolomites. And it definitely paid off! I got tons of sick shots and gained like 2,000 followers on Instagram. Shoot me a follow: @gap_year_adventures',
        accuracy: 5,
        communication: 4,
        cleanliness: 4,
        location: 5,
        check_in: 4,
        value: 4 
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    auth: ["Incorrect username/password combination"],
    booking: ["Please select a check-in date and a check-out date"],
    reviews: ["Reviews need text and a rating"]
  },
  session: {
    currentUserId: 25
  }
}
```