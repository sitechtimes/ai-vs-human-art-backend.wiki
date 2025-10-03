Models are basic objects that are defined with types, where most requests will exchange this 'type'.
In Mongoose/MongoDB, any explicitly stated models (named `Schema`s) need to be created and declared with their data types and certain options.
# artModel
The `artModel` contains the schema for `art`, which includes an object made up of its string source (link), a boolean containing whether or not it is ai, and a name attributed to it (that isn't necessary).
At the bottom, Mongoose uses the 'mevn_gallery' database to store all `art` objects.
# gameModel
The `gameModel` contains a schema for `game`, which is an object for data collecting. It stores the amount in the game correct, the total, and the time the data was collected.
# user
The `user` model contains the basic schema for all users. It includes a username, an email (validated through RegEx), a password, a role, a profile picture witha default value, a high score, and an automatically applied refresh_token. It also includes a userID that is a `virtual`, so it is computed entirely in Mongoose.
User IDs are computed entirely in Mongoose so that they are automatically incremented from the first user ID, entirely based in Mongoose.
User schemas are stored in the `mevn_auth` database in MongoDB.