# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of users in intersecting projects with the signed-in user
+ `GET /api/users/:id` - returns the signed-in user's information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns projects relevant to signed-in user
+ `GET /api/projects/:id` - returns project info for detailed view/show page
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project
+ `DELETE /api/projects/:id` - remove a project

### `favorites`
+ `POST /api/projects/:project_id/favorites` - favorite a project
+ `DELETE /api/project/:project_id/favorites` - unfavorite a project

### `sections`
+ `POST /api/projects/:project_id/sections` - create a new project section
+ `DELETE /api/projects/:project_id/sections/:section_id` - delete a project section
+ `PATCH /api/projects/:project_id/sections/:section_id` - edit a project section

### `tasks`
