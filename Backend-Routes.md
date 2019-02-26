## HTML
***
* `GET /` `StaticPagesController#root`

## API Endpoints
***
### `users`
* `GET /api/users` 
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
* `PATCH /api/photos/:id` Edit some photo
* `DELETE /api/photos/:id` Delete some photo
* `GET /api/users/:user_id/photos` Get all photos for some user
