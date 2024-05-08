# API Endpoints 

## Auth

### Register

`POST /api/auth/register`

Creates a user account tied to the provided credentials.

### Login

`POST /api/auth/login`

Authenticates a user, authorizing subsequent API calls.

## Users

### Get User

`GET /api/users/{userId}`

Returns profile info for a user. 

No auth required.

### Update User

`PUT /api/users/{userId}`

Updates the user's profile info. 

Auth required. Authenticated user must match the user in the request.

## Posts

### Create Post

`POST /api/users/{userId}/posts`

User creates a new post.

### Get Post

`GET /api/posts/{postId}`

Get a specific post.

### Get User's Posts

`GET /api/users/{userId}/posts`

Get all of a user's posts.

### Update Post

`PUT /api/posts/{postId}`

Edit a posts content.

### Delete Post

`DELETE /api/posts/{postId}`

Delete a post from the database.

### Delete User's Posts

`DELETE /api/users/{userId}/posts`

Delete all of a user's posts.

## Comments

### Create Comment

`POST /api/posts/{postId}/comments`

Create a new comment on a post.

### Get Comment

`GET /api/comments/{commentId}`

Get a specific comment.

### Get Post's Comments

Get all the comments on a post.

`GET /api/posts/{postId}/comments`

### Get User's Comments

`GET /api/users/{userId}/comments`

Get all of a user's comments.

### Modify

`PUT /api/comments/{commentId}`

Update the content of a comment, or other attributes.

### Delete Comment

`DELETE /api/comments/[commentId}`

Delete a comment.

### Delete Post's Comments

`DELETE /api/posts/{postId}/comments`

Delete all comments on a post.

Request must come from the author of the post.

### Delete User's Comments

`DELETE /api/users/{userId}/comments`

Delete all of a user's comments.