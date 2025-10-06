Routes in express are the exact URLs that the frontend will touch, alongside certain requests. Each Route has its own aptly named [[Controllers]] function and sometimes a [[Middleware]] function, to verify that a proper user is accessing the right endpoint.
# Auth
The Auth Routes include
- `register`, `login`, and `logout`
- `refresh`, to refresh the cookie
- `self`, to get your own user
- `users/:userid`,to get other users
- `admin`, an admin test
- `highscore`, an endpoint that changes the highscore of a certain user
- `cookieping`, that checks if a browser has a refresh token
- `validate`, which validates a given access token and returns user data
# Game
There is only 1 game route, which is
- `savegame`, which stores the just played game into Supabase
# Items
Items handles routes for images, including
- `test`, test route
- `upload`, which uploads images given
- `upload/profile-picture`, which only uploads a single image from a request, changing the user's profile picture
- `gallery`, which shows all images 
- `random`, which grabs a single random image
- `tags/:tag`, which grabs an image by a parameter tag (which means the tag is required)