## HTML
***
* `GET /` `StaticPagesController#root`

## API Endpoints
***
### `users`
* `GET /api/users`  Current user photos
* `POST /api/users` Sign Up
***
### `session`
* `POST /api/session` Sign In
* `DELETE /api/session` Log Out
***
### `photos`
* `GET /api/photos`       Get all photos
* `GET /api/photos/:id`   Get some photo
* `POST /api/photos`      Create photo
* `PATCH /api/photos/:id` Edit some photo (Caption)
* `DELETE /api/photos/:id` Delete some photo
* `GET /api/users/:user_id/photos` Get all photos for some user
***

### `tags`
* Not sure about this .. how does tagging work?
***

### `comments`
* `POST /api/photos/:photo_id/comments` Nested collection route, create new comment for some photo
* `PATCH /api/comments/:id` Non-nested member route, edit user's comment
* `DELETE /api/comments/:id` Non-nested member route, delete user's comment
***

