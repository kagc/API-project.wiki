```js
store = {
    session: {
        user: {
            userData
        }
    },
    spots: {
        allSpots: {
            [spotId]: {
                spotData
                }
        },
        singleSpot: {
            spotData,
            SpotImage: [imagesData],
            Owner: {
                ownerData
            }
        },
        userSpots: {
            [spotId]: {
                spotData
            }
        }
    },
    reviews: {
        allReviews: {
            [reviewId]: {
                reviewData,
                User: {
                    userData
                },
                ReviewImages: [{
                    imagesData
                }]
            }
        },
        userReviews: {
            [reviewId]: {
                reviewData,
                User: {
                    userData
                },
                Spot: {
                    spotData
                },
                ReviewImages: [{
                    imagesData
                }]
            }
        }
    }
}
```
