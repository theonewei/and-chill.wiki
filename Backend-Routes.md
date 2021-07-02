#HTML
***
* `GET /` `StaticPagesController#root`


#API Endpoints
***
`users`
* `POST /api/user` - sign up
* `PATCH /api/user` - edit user password, email

`session`
* `POST /api/session` - login
* `DELETE /api/session` -logout

`profiles`
* `GET /api/user/:user_id/profiles` - get profiles filtered by user
* `POST /api/user/:user_id/profiles` - create a new profile
* `PATCH /api/user/:user_id/profiles/:id` - edit profile name
* `DELETE /api/user/:user_id/profiles/:id` - delete profile
 
`media`
* `GET /api/medias` - get a bench of media
* `GET /api/media` - get a single media file

`lists`
* `GET /api/lists` - grabbing a list-media connection
* `POST /api/lists` - adding a list-media connection
* `DELETE /api/lists` - removing a list-media connection

`playback_locations`
* `PATCH /api/playback_locations` - update playback location

`



