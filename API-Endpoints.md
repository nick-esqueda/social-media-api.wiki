# API Endpoints 

## Auth

### Register

`POST /api/auth/register`

Creates a user account tied to the provided credentials.

### Login

`POST /api/auth/login`

Authenticates a user, authorizing subsequent API calls.

Returns a JWT Bearer token to be sent in the Authorization header of subsequent client requests.

## Users

### Get User

`GET /api/users/{userId}`

Returns the profile info for a user. 

No auth required.

### Update User

`PUT /api/users/{userId}`

Updates the user's profile info. 

Auth required: Authenticated user must match the user in the request.

## Posts

### Create Post

`POST /api/users/{userId}/posts`

Creates a new post associated with the specified user.

Auth required: Authenticated user must match the user in the request.

### Get Post

`GET /api/posts/{postId}`

Returns the post details.

No auth required.

### Get User's Posts

`GET /api/users/{userId}/posts`

Returns all of a user's posts.

No auth required.

### Update Post

`PUT /api/posts/{postId}`

Updates the post's content.

Auth required: Authenticated user must match the user that created the post.

### Delete Post

`DELETE /api/posts/{postId}`

Deletes the post from the database.

Auth required: Authenticated user must match the user that created the post.

### Delete User's Posts

`DELETE /api/users/{userId}/posts`

Deletes all of a user's posts.

Auth required: Authenticated user must match the user in the request.

## Comments

### Create Comment

`POST /api/posts/{postId}/comments`

Creates a new comment associated with a post.

Auth required: The comment will be associated with the authenticated user. 

### Get Comment

`GET /api/comments/{commentId}`

Returns a comment.

No auth required.

### Get Post's Comments

`GET /api/posts/{postId}/comments`

Returns all of a post's comments.

No auth required.

### Get User's Comments

`GET /api/users/{userId}/comments`

Returns all of a user's comments.

No auth required.

### Update Comment

`PUT /api/comments/{commentId}`

Updates the comment's contents.

Auth required: Authenticated user must match the user that created the comment.

### Delete Comment

`DELETE /api/comments/{commentId}`

Deletes a comment from the database.

Auth required: Authenticated user must match the user that created the comment.

### Delete Post's Comments

`DELETE /api/posts/{postId}/comments`

Deletes all of a post's comments.

Auth required: Authenticated user must match the user that created the post.

### Delete User's Comments

`DELETE /api/users/{userId}/comments`

Deletes all of a user's comments.

Auth required: Authenticated user must match the user in the request.
