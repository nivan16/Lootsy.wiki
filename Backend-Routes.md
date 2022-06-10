# Backend Routes:
## HTML
* GET `/` StaticPagesController#root


****
## Users
* POST `/api/users` - creates a new user
* PATCH `/api/users/:id/update` - update profile

## Session
* POST `/api/session` - logs in a user
* DELETE `/api/session` - log out

## Items
* GET `/api/items` - returns all items
* GET `/api/items/:id` - returns a specific item

## Reviews
* GET `/api/reviews` - returns all reviews for a specific item (should it be */api/items/:id/reviews* or should i let that logic be handled elsewhere?)
* POST `/api/reviews` - creates a new review
* PATCH `/api/reviews/:id` - edits a specific review
* DELETE `/api/reviews/:id` - deletes a review

## Carts
* GET `/api/carts/:id` - returns a specific cart