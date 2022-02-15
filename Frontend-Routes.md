## `/`
### Home Page
If the user has not signed in, this page will display the splash page unique for unauthenticated users. If the user has signed in, they will be rerouted to their feed. 
* `GET /`

## `/posts`
### Posts
This page displays all posts and a button for creating a new post. It also displays the navigation bar with links to navigate through the site.
* `GET /posts`
* `POST /posts`

## `/posts/:postId`
### Post Details
This page displays the specific post. It also displays the navigation bar with links to navigate through the site. There are options for users to add new comments, and edit or delete any posts they have created.
* `GET /posts/:postId`
* `POST /posts/:postId`
* `PUT /posts/:postId`
* `DELETE /posts/:postId`

## `/posts/:postId/:commentId`
### Comment Details
This page displays a specific post's comments. It also displays the navigation bar with links to navigate through the site.
* `GET /posts/:postId/:commentId`
* `PUT /posts/:postId/:commentId`
* `DELETE /posts/:postId/:commentId`

