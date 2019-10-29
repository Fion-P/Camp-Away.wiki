{
  entities: {
    camps: {
      1: {
        id: 1,
        camp_name: "Rustic Sonoma Barn",
        host_id: 15,
        location: Sonoma,
        max_guests: 4,
        availability: false,
        description: "The barn overlooks a beautiful field of flowers and yet just a 3-minute drive to               downtown Sonoma."
        minimum_nights: 1,
        price: 100,
        checkin_time: 10:00am,
        checkout_time: 1:00pm,
        elevation: 94,
        terrain: farm,
        weather:
        activities:
        portable_water:
        picnic_tables:
        bins:
        kitchen:
        showers:
        wifi:
        toilet:
        campfires: 
        pets:
        lodging_type:
    users: {
      15: {
        id: 15,
        username: "blue_macaw",
        authoredChirpIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}