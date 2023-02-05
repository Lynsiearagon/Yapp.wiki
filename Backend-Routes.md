# Backend Routes

### HTML 
- `GET / - StaticPagesController#root`

### API ENDPOINTS 
- `users`
     - `GET - /api/users/:id` - shows a user
     - `POST - /api/users` - creates a user 
     - `PATCH - /api/users/:id` - updates a user's profile information 
- `session`
     - `GET -  /api/session` - get current user
     - `GET - /api/session` - sign up or login
     - `POST - /api/session` - log in 
     - `DELETE - /api/session` - log out 
- `yapps`
     - `GET - /api/yapps` - gets all yapps
     - `POST - /api/yapps` - creates a yapp
     - `PATCH - /api/yapps/:id` - edits a yapp
     - `DELETE - /api/yapps/:id` - deletes a yapp
- `businesses`
     - `GET - /api/businesses` - businesses index 
     - `GET - /api/businesses/:id` - view a business' profile page
