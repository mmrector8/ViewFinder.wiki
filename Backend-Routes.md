## Users
* `GET api/users/:id` - for a user's profile page 
* `POST api/users` - to create an account/new user 

## Spots
* `GET api/spots/:id` - for a spot's show page 

## Locations 
* `GET api/locations` - index of all locations 
* `GET api/locations/:id` - for a location's show page 

## Photos 
* `GET api/photos` - index of all photos 
* `POST api/photos` - to create/post a new photo 
* `DELETE api/photos/:id` - to delete a photo 

## Likes 
* `POST api/likes/photos/:photoId` - to create a like for a specific photo 
* `DELETE api/likes/:id` - to delete a like from a specific photo 

## Comments 
* `POST api/comments/spots/:spotId` - to create a comment to that a specific spot 
* `PATCH api/commments/:id` - to update an existing comment for a specific spot
* `DELETE api/comments/:id` - to delete an existing comment from a specific spot

## Search
* `GET api/search/type=:type&query=:query_string` - to search for locations, spots or users
