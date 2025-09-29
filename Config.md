In express, a `config` folder usually contains extremely basic necessities for the rest of the project to function. This includes starting up external servers and making sure that data passes securely.
# Allowed Origins
includes all of the possible local hosts as well as the onrender and netlify urls, so that the backend trusts them to exchange data with
# CORS
makes sure that allowed origins includes the origin given, and uses CORS to deny entry if it isn't in origins
# Database
basic config for mongoose connection, called in a separate file
# Storage
basic config for cloudinary uploading, using multer memory storage and cloudinary v2