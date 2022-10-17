### Welcome to AererBnB Wiki!

Here is a link to the [live site](https://aererbnb.herokuapp.com/).

## Design Docs

[API Documentation](https://github.com/ErinDar/aererbnb/blob/main/backend/API-Docs.md)

[Database Schema](https://github.com/ErinDar/aererbnb/blob/main/assets/airbnb_dbdiagram.png)

## Features

* Spots
* Bookings
* Reviews

## Redux State Shape

```
store = {
   session: {
      user: {}
    },
   allSpots: {
      spotId: {spotInfo}
    },
   individualSpot: {
      spotInfo,
      SpotImages: {
          url: "",
          preview: ""
        },
      Owner: {user(owner)}
      },
   userReviews: {
      reviewId: {
         reviewInfo,
         User: {},
         Spot: {},
         Images: ""
        }
      },
   spotReview: {
      reviewId: {
         reviewInfo,
         User: {},
         Images: ""
        }
      },
    spotBookings: {
       bookingId: {
         bookingInfo
        },
       User: {}
      },
    userBookings: {
       bookingId: {
         bookingInfo,
         Spot: {}
       }
    }
```