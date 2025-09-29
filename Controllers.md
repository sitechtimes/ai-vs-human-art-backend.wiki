In express, alongside the `models` and `routes`, functions are called to initiate, return, or call data. When someone on the frontend wants data or is giving data, they put in routes which call these `controller` functions.
# authController
This file contains all of the functions necessary for user data and data management. This includes:
* `register`, which creates a user with a unique email and valid username/role, with bcrypt hashing.
* `login`, which verifies through email and bcrypt comparison to sign access tokens
* `logout`, which clears refresh tokens through user stored data
* `refresh`, which allows valid refresh tokens to recreate limited-time access tokens
* `validateToken`, which takes an access token, usually from `refresh`, and returns a user. This, combined with refresh, allows refresh tokens to allow user data to be saved and prevent logout
* `cookiePing`, which just returns a boolean if the refresh token exists. Usually, this is what initiates `refresh`.
* `self`, which returns your own user
* `user`, which returns user data using ID
* `highScoreUpdate`, which takes a high score and permanently saves it to a userID
# gameController
This file contains functions necessary to allow the game function.
* `saveGame` creates games and assigns them an id, which is for data parsing purposes.
# itemController
This file contains functions necessary for pictures to load
* `fetchArtData`, which grabs all of the art data. This function is only used so that all of the other functions can function using it.
* `displayGallery`, which parses all of the art data in JSON
* `uploadProfilePicture`, which updates a user's profile picture by uploading them through Cloudinary  with a certain transformation in a special `profile_picture` folder, and then associates that bucket link with the user's MongoDB data.
* `grabImages`, which takes type and fulldata queries to return images based on their type (ai or human).
* `grabRandomImage`, which works similarly to `grabImages` except it randomly selects a single image.
* `grabImageByTag`, which also works like `grabImages` with a parameter called `tag` (eg: Realistic, Anime), which grabs images through said tag.
* `uploadManyImages`, which allows a large amount of images to be uploadded at once by utitlizing Cloudinary's `upload_stream`.
