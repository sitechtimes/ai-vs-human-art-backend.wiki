# authController
This file contains all of the functions necessary for user data and data management. This includes:
### `register`, which creates a user with a unique email and valid username/role, with bcrypt hashing.
### `login`, which verifies through email and bcrypt comparison to sign access tokens
### `logout`, which clears refresh tokens through user stored data
### `refresh`, which allows valid refresh tokens to recreate limited-time access tokens
### `validateToken`, which takes an access token, usually from `refresh`, and returns a user. This, combined with refresh, allows refresh tokens to allow user data to be saved and prevent logout
### `cookiePing`, which just returns a boolean if the refresh token exists. Usually, this is what initiates `refresh`.
### `self`, which returns your own user
### `user`, which returns user data using ID
### `highScoreUpdate`, which takes a high score and permanently saves it to a userID