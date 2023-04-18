# Database Schema
![Screenshot 2023-04-18 at 9 38 51 AM](https://user-images.githubusercontent.com/110198307/232849467-3ca48b53-a251-433a-b0e4-9a9a7b046929.png)

# Backend Routes

### Users


`GET /api/users/`

* Returns the information for all users

`GET /api/users/:id`

* Returns the information for one user

### Listings

`GET /api/listings/`

* Returns all listings

`GET /api/listings/:id`

* Returns the information for a single listing

`POST /api/listings/:id`

* Create a new listing

`PUT /api/listings/:id`

* Edit a listing

`DELETE /api/listings/:id`

* Delete a listing



### Comments

`GET /api/comments/`

* Returns all comments for a listing

`GET /api/comments/:id`

* Returns the a single comment

`POST /api/comments/:id`

* Create a comment

`PUT /api/comments/:id`

* Edit a comment

`DELETE /api/comments/:id`

* Delete a comment

### Likes


`GET /api/comments/`

* Returns all the likes for every comment


`POST /api/comments/:id/like`

* Create a like

`DELETE /api/comments/:id/like`

* Delete a like

