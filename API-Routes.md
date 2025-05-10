Users
Method | Route | Description
-- | -- | --
POST | /api/users | Signup a new user
GET | /api/session | Restore session user
POST | /api/session | Login a user
DELETE | /api/session | Logout user

Spots
Method | Route | Description
GET | /api/spots | Get all spots
GET | /api/spots/:id | Get spot details
POST | /api/spots | Create a new spot
PUT | /api/spots/:id | Update a spot
DELETE | /api/spots/:id | Delete a spot

Reviews

Method | Route | Description 
POST | /api/spots/:spotId/reviews | Create a review for a spot
GET | /api/spots/:spotId/reviews | Get all reviews for a spot
DELETE |  /api/reviews/:reviewId | Delete a review








