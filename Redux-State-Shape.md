## Redux Store Shape

***


```
store = {

  session: {
    id,
    username,
    email,
    firstName,
    lastName
  },

  spots: {
    allSpots: {
      [spotId]: {
         id,
         ownerId,
         address,
         city,
         state,
         country
         lat,
         lng,
         name,
         description,
         price,
         avgRating,
         previewImage
      },
      optionalOrderedList: []
    },
    singleSpot: {
      id,
      ownerId,
      address,
      city,
      state,
      country,
      lat,
      lng,
      name,
      description,
      price,
      numReviews,
      avgRating,
      SpotImages: [
         {
            id,
            url,
            preview
         }
      ],
      Owner: {
         id,
         firstName,
         lastName
      }
    }
  },

  reviews: {
    spot: {
      [reviewId]: {
           id,
           userId,
           spotId,
           review,
           stars
        User: {
           id,
           firstName,
           lastName
        },
        ReviewImages: [
           {
              id,
              url
           }
        ]
      },
      optionalOrderedList: []
    },
    user: {
      [reviewId]: {
        id,
        userId,
        spotId,
        review,
        stars,
        User: {
           id,
           firstName,
           lastName
        },
        Spot: {
           id,
           ownerId,
           address,
           city,
           state,
           country,
           lat,
           lng,
           name,
           price,
           previewImage
        },
        ReviewImages: [
           {
              id,
              url
           }
        ]
      },
      optionalOrderedList: []
    }
  }
}
```




