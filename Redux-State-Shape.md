# Redux State Shape (Pseudocode)

```js
{
  session: {
    user: {
      id: 1,
      username: "Demo-lition",
      email: "demo@user.io",
      firstName: "Demo",
      lastName: "User"
    }
  },
  spots: {
    byId: {
      1: {
        id: 1,
        ownerId: 1,
        address: "123 Ocean Ave",
        city: "Los Angeles",
        state: "CA",
        country: "USA",
        lat: 34.0522,
        lng: -118.2437,
        name: "Beach House",
        description: "A beautiful beach house.",
        price: 250,
        avgRating: 4.5,
        previewImage: "https://..."
      },
      // more spots...
    },
    allIds: [1, 2, 3]
  },
  reviews: {
    byId: {
      101: {
        id: 101,
        userId: 5,
        spotId: 1,
        review: "Great place!",
        stars: 5,
        createdAt: "2025-05-10T00:00:00Z"
      },
      // more reviews...
    },
    allIds: [101, 102]
  }
}
