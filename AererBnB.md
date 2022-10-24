### Welcome to AererBnB Wiki!

Here is a link to the [live site](https://aererbnb.herokuapp.com/).

## Design Docs

[API Documentation](https://github.com/ErinDar/aererbnb/blob/main/backend/API-Docs.md)

[Database Schema](https://github.com/ErinDar/aererbnb/blob/main/assets/airbnb_dbdiagram.png)

## Features

### Listings
* Anyone can view all listings on the site landing page
* Anyone can access the individual details of each listing
* In order to create a listing a user must have an account and be logged in
* In order to delete a listing it must belong to the user logged in

### Reviews
* In order to leave a review:
  1. A user must be logged in
  2. The listing must not belong to the logged-in user
  3. The user has not already left a review on the listing
* In order to delete a review it must belong to the user logged in

### User Profile
* When logged in, the current user can access their personal listings via the Manage Listings page
  1. They can edit listing and delete listings
* When logged in, the current user can access their personal reviews on the Account page
  1. They can only delete reviews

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