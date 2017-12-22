# Frontend Routes
* `/login`
* `/signup`
* `/spots` - spots index with spot search, homepage
* `/spots/new` - create a new spot
* `/spots/:spotId` - spot show
* `/spots/:spotId/review/new` - add a review to a spot
* `/spots/:spotId/edit` - update a spot
* `/users/:userId` - user profile
* `/users/:userId/edit` - user profile edit
* `/users/:userId/new` - create user profile

# Api Endpoints Routes
## Users
* `GET /api/user` - gets information about the user to display
* `POST /api/users` - user Sign Up.
* `PATCH /api/users/:id` - updates User information.

## Spots
* `GET /api/spots` - returns relevant spots (filtered by data/params)
* `GET /api/spots/:id` - returns single spot
* `POST /api/spots` - creates a spot
* `PATCH /api/spots/:id` - edit a spot
* `DELETE /api/spots/:id` - remove a spot

## Bookings
* `GET api/:user_id/bookings` - returns information
* `DELETE api/:user_id/bookings` - removes booking information
* `PATCH /api/:user_id/bookings/:id` - updates booking information
* `POST /api/:user_id/bookings` - creates booking

## Reviews
* `GET api/:spot_id/reviews` - gets all review information for given spot.
* `DELETE api/:spot_id/reviews/:id` - deletes a review
* `PATCH api/:spot_id/reviews/:id` - updates a current user's review
* `POST api/:spot_id/reviews` - creates a new review