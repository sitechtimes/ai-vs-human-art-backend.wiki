Middleware are files that run in the 'middle' between access from frontend to backend. They usually verify if the right user is allowed into a certain route, or if no errors occur while the route is being handled.
# admin
This middleware contains the `adminMiddleware` function, which verifies access tokens, grabs a user, and makes sure they have the right permissions before letting them past. This is used for specific URLs.
# auth
This middleware is very basic and simply checks if a user has an ID.
# credentials
This middleware makes sure that any allowed origins are given a special header to prevent constant rechecking.
# error_handler
This middleware is a very basic error handler, that is to be used externally to send a 500 error message.
# jwtAuth
This middleware takes the authorization header, takes the `access_token` of it, and checks if a user exists and allows it to pass with the user data if said user data exists. It also checks if it has virtuals, to absolutely make sure user exists through a Mongoose document.