# API Documentation

## API-Routes

This web app uses the following API routes to dynamically update the page.

### Splash
* This is the landing page where users who are not logged in will be able to sign up or log in.
    * `GET /`

### Authentication
* Users can login, signup or log in as a demo user.
    * `GET /signup`
    * `POST /signup`
    * `GET /login`
    * `POST /login`

### Posts
* An authenticated user may create, edit and delete their posts and view all other users' posts.
    * `GET /api/posts`
    * `GET /api/posts/:postId`
    * `POST /api/posts`
    * `PUT /api/posts/:postId`
    * `DELETE /api/posts/:postId`

### Comments
* An authenticated user may create, edit and delete their comments and view all other users' comments.
    * `GET /api/comments`
    * `GET /api/comments/:commentId`
    * `POST /api/comments`
    * `PUT /api/comments/:commentId`
    * `DELETE /api/comments/:commentId`
