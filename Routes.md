# Frontend Routes
* /login - login form
* /signup - signup form
* /home - homepage
* /locations/city - locations by city
* /locations/city/:locationId - profile of specific property
* /locations/city/:locationId/reviews - reviews on specific property
* /locations/city/:locationId/reviews/new - create new review
* /user/:userId - signed in user profile

# Backend Routes

## Users
* POST /api/users - sign up a user

## Locations
* GET /api/locations/:locationid - specific property
* GET /api/locations - all properties that match filters
* POST api/locations - creating a new location
* PATCH api/locations/:locationid - update a new location
* DELETE api/locations/:locationid - delete a location

## Session
* DELETE /api/session - logout user
* POST /api/session - login user

## Reviews
* GET /api/locations/:locationid/review - all reviews for location
* POST /api/locations/:locationid/review - create review for location
* PATCH /api/locations/:locationid/review - update a review for location