```javascript
{
  entities: {
    camps: {
      1: {
        id: 1,
        camp_name: "Rustic Sonoma Barn",
        hostId: 15,
        location: Sonoma,
        maxGuests: 4,
        availability: false,
        description: "The barn overlooks a beautiful field of flowers."
        minimumNights: 1,
        price: 100,
        checkinTime: 10:00am,
        checkoutTime: 1:00pm,
        elevation: 94,
        terrain: farm,
        weather: 56,
        activities: ["biking", "hiking"]
        portableWater: true,
        picnicTables: true,
        bins: true,
        kitchen: false,
        showers: false,
        wifi: false,
        toilet: true,
        campfires: false,
        pets: false,
        lodgingType: cabin
	}
    },
    users: {
      15: {
        id: 15,
        username: "Chris H.",
        email: "chrish@gmail.com",        
      }
    },
    bookings: {
      10: {
        id: 10,
        userId: 11,
        campId: 1,
        availability: false,
        checkIn: 5/10/2020,
        checkOut: 5/15/2020,
      }
    },
    bookings: {
      3: {
        id: 3,
        userId: 8,
        campId: 1,
        title: "Great Place",
        body: "I loved it!",
        recommends: true,
        thumbsUp: true
      },
      17: {
        id: 17,
        userId: 20,
        campId: 1,
        title: "Best Getaway",
        body: "Stayed for a weekend, it was so fun!",
        recommends: true,
        thumbsUp: true
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review title/body can't be blank"],
  },
  session: { currentUserId: 11 }
}
```