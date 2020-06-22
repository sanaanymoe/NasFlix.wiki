# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### users
  * `GET /api/users` - returns the user information 
  * `POST /api/users` - sign up
### session
  * `POST /api/session` - log in 
  * `DELETE /api/session` - log out 
### profiles
  * `GET /api/profiles` - returns profiles of the logged in user 
  * `POST /api/profiles` - creates a profile 
  * `PATCH /api/profiles\:id` - edit a profile 
  * `DELETE /api/profiles\:id` - remove a profile
### videos
  * `GET /api/videos` - returns all relevant videos
  * `GET /api/videos/:id` - returns a video
### lists
  * `GET /api/users/user_id/profiles/:profile_id/list` - returns all videos in the specific profile's list
  * `POST /api/users/user_id/profiles/:profile_id/list/:video_id` - adds a video to the specific profile's list
  * `DELETE /api/users/user_id/profiles/:profile_id/list/:video_id` - removes a video from the specific profile's list 
### actors
  * `GET /api/videos/:video_id/actors` - returns actors of that specific movie
### castings
  * `GET /api/videos/:video_id/castings` - returns castings of that specific movie
### genres
  * `GET /api/genres/:id` - returns all movies of the specific genre 