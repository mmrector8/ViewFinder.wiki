## Users
* `GET api/users/query=` - to search a specific user
* `GET api/users/:id` - for a user's profile page 
* `POST api/users` - to create an account/ new user 

## Spots
* `GET api/spots/query=` - to search a specific spot 
* `GET api/spots/:id` - for a spot's show page 

## Locations 
* `GET api/locations` - index of all locations 
* `GET api/locations/query=` - to search a specific location 
* `GET api/locations/:id` - for a location's show page 

## Photos 
* `GET api/photos` - index of all photos 
* `POST api/photos` - to create/post a new photo 
* `DELETE api/photos/:id` - to delete a photo 

## Likes 
* `POST api/photos/:photoId/likes` - to create a like for a specific photo 
* `DELETE api/photos/:photoId/likes` - to delete a like from a specific photo 

## Comments 
* `POST api/spots/:spotId/comments` - to create a comment to that a specific spot 
* `PATCH api/spots/:spotId/commments/:id` - to update an existing comment for a specific spot
* `DELETE api/spots/:spotId/comments/:id` - to delete an existing comment from a specific spot 
