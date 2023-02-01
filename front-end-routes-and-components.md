# Backend Routes

### HTML 
- `GET / - StaticPagesController#root`

### API ENDPOINTS 
- `users`
     - `GET - /api/users` - gets all users
     - `GET - /api/users/:id` - shows a user
     - `GET - /api/users/new` - gets sign up form
     - `POST - /api/users` - creates a user 
     - `GET - /api/users/:id/edit` - gets edit form for user's profile
     - `PATCH - /api/users/:id` - updates a user's profile information 

- `session`
     - `GET -  /api/session/new` - get sign up or login form
     - `POST - /api/session` - log in 
     - `DELETE - /api/session` - log out 
- `yapps`
     - `GET - /api/yapps/new` - gets new yapp form 
     - `POST - /api/yapps` - creates a yapp
     - `GET - /api/yapps/:id/edit` - gets edit form 
     - `PATCH - /api/yapps/:id` - edits a yapp
     - `DELETE - /api/yapps/:id` - deletes a yapp
- `businesses`
     - `GET - /api/businesses` - businesses index 
     - `GET - /api/businesses/:id` - view a business' profile page
     - `GET - /api/businesses/:id/edit` - edit form for business page 
     - ` PATCH - /api/businesses/:id` - update business page


# Frontend Routes

- `/`
    - `Splash Page`

- `/login`
    -  `SessionForm`

- `/signup`
    - `NewUserForm`

- `/users`
    - Still debating if I need this; I think I will need when user profile feed is created (bonus stage)
- `users/{id}`
    - `UserProfilePage`
- `users/{id}/edit`
    - `EditUserProfile`

- `/yapp/new`
    - `NewYappForm`
- `/yapp/edit`
    - `EditYappForm`

- `/businesses`
    - `BusinessesIndex`
- `/businesses/{id}`
    - `BusinessPage`
- `/businesses/{id}/edit`
    - `SuggestiveEditsForm` 

