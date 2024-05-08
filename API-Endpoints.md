# API Endpoints 

## Auth

### Register

`POST /api/v1/auth/register`

Creates a user account tied to the provided credentials.

### Login

`POST /api/v1/auth/login`

Authenticates a user, authorizing subsequent API calls.

Returns a JWT Bearer token to be sent in the Authorization header of subsequent client requests.

## Users

### Get User

`GET /api/v1/users/{userId}`

Returns the profile info for a user. 

No auth required.

### Update User

`PUT /api/v1/users/{userId}`

Updates the user's profile info. 

Auth required: Authenticated user must match the user in the request.

## Posts

### Create Post

`POST /api/v1/users/{userId}/posts`

Creates a new post associated with the specified user.

Auth required: Authenticated user must match the user in the request.

### Get Post

`GET /api/v1/posts/{postId}`

Returns the post details.

No auth required.

### Get User's Posts

`GET /api/v1/users/{userId}/posts`

Returns all of a user's posts.

No auth required.

### Update Post

`PUT /api/v1/posts/{postId}`

Updates the post's content.

Auth required: Authenticated user must match the user that created the post.

### Delete Post

`DELETE /api/v1/posts/{postId}`

Deletes the post from the database.

Auth required: Authenticated user must match the user that created the post.

### Delete User's Posts

`DELETE /api/v1/users/{userId}/posts`

Deletes all of a user's posts.

Auth required: Authenticated user must match the user in the request.

## Comments

### Create Comment

`POST /api/v1/posts/{postId}/comments`

Creates a new comment associated with a post.

Auth required: The comment will be associated with the authenticated user. 

### Get Comment

`GET /api/v1/comments/{commentId}`

Returns a comment.

No auth required.

### Get Post's Comments

`GET /api/v1/posts/{postId}/comments`

Returns all of a post's comments.

No auth required.

### Get User's Comments

`GET /api/v1/users/{userId}/comments`

Returns all of a user's comments.

No auth required.

### Update Comment

`PUT /api/v1/comments/{commentId}`

Updates the comment's contents.

Auth required: Authenticated user must match the user that created the comment.

### Delete Comment

`DELETE /api/v1/comments/{commentId}`

Deletes a comment from the database.

Auth required: Authenticated user must match the user that created the comment.

### Delete Post's Comments

`DELETE /api/v1/posts/{postId}/comments`

Deletes all of a post's comments.

Auth required: Authenticated user must match the user that created the post.

### Delete User's Comments

`DELETE /api/v1/users/{userId}/comments`

Deletes all of a user's comments.

Auth required: Authenticated user must match the user in the request.
