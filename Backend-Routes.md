## Users
* GET api/users/query=<> - for searching a specific user
* GET api/users/:id - for a user's profile page 
* POST api/users - for creating an account/ new user 

## Spots
* GET api/spots/query=<> - for searching a specific spot 
* GET api/spots/:id - for a spot show page 

## Locations 
* GET api/locations - index of all locations 
* GET api/locations/query=<> - for searching a specific location 
* GET api/locations/:id - for a location show page 

## Photos 
* GET api/photos - index of all photos 
* POST api/photos - creating/posting a new photo 
* DELETE api/photos/:id - deleting a photo 

## Likes 
* POST api/photos/:photoId/likes - creating a like for a specific photo 
* DELETE api/photos/:photoId/likes - removing a like from a specific photo 

## Comments 
* POST api/spots/:spotId/comments - creates a comment to that a specific spot 
* PATCH api/spots/:spotId/commments/:id - updates an existing comment for a specific spot
* DELETE api/spots/:spotId/comments/:id - deletes an existing comment from a specific spot 
