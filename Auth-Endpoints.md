In order to retrieve the leader resources api key, you need to successfully login using the following endpoints.

#### 'Logs the user in' #
###### Note: this doesn't really log the user in, insomuch as it verifies if a user is valid and returns the leader api key #

`POST /api/signin`

**body :**
``` javascript
{
    username: String,
    password: String,
    [gcmId: String] // Passing this in with the login credentials will update a user's gcmId upon successful authentication
}
```

_**returns :**_
``` javascript
{
    success: boolean, // true if logged in, otherwise false
    [LeaderAPIKey: String], // returns the key if success is true, otherwise null
    [message: String] // Authentication failure message. Only returns if success is false, otherwise null
}
```

#### 'Logs the user out' #
###### Note: this only will timeout the user's session that was created for the login operation #

`POST /api/signout`

_**returns :**_
``` javascript
{
    signedout: boolean // Currently will always return true
}