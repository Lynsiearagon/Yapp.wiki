# Backend Routes

### HTML 
- `GET / - StaticPagesController#root`

### API ENDPOINTS 
- `users`
     - `GET - /api/users` - gets all users data 
     - `POST - /api/` - description
     - `PATCH - /api/user/id/edit` - edits user's profile
- `session`
     - `GET -  api/session` - restore 
     - `POST - api/session` - log in 
     - `DELETE - api/session` - log out 
- `reviews`
     - `GET - /api/` - description
     - `POST - /api/` - description
     - `GET - /api/reviews/reviewId/edit` - edit a review 
     - `PATCH - ` - description
     - `DELETE - ` - description
- `businesses`
     - `GET - /api/` 
     - `POST - /api/`


# Frontend Routes

- `/`
    - `Splash Page`

- `/login`
    -  `SessionForm`

- `/signup`
    - `SessionForm`

- `/businesses`
    - `BusinessIndex`
        - `BusinessIndexItem`

- `/userprofile`
    - `user/edit`