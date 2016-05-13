#### Environment Settings #

In order to set up the server, certain environment settings need to be set to run. This is achieved through a .env file. You can find more information on it here: [npm dotenv](https://www.npmjs.com/package/dotenv). This format can also be found in the `dotenv.template` file.

#### Format #
``` 
# Database location
MONGO_URI=

COOKIE_SECRET=

# Don't think we even use this anymore
CLOUDINARY_URL=

# Google keys for maps (at the moment, these appear to be optional)
GOOGLE_BROWSER_KEY=
GOOGLE_SERVER_KEY=

# S3 Images
S3_BUCKET=
S3_KEY=
S3_SECRET=
IMAGE_ROOT_PATH=

# Leader resources
LEADER_API_KEY=

# GCM Key
GCM_API_KEY=
```