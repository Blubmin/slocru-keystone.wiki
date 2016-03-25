This is written as an guide to the Slo Cru server API endpoints.

### How to Use #

The standard url format for the api endpoints will be `http://slokeystoneurl/api/:models`

`models` - the database model you are trying to access, but pluralized

***

### How to Read #

Reading this wiki is pretty simple. Here is an example:

>#### Adds a passenger to a ride #
>`POST /api/rides/:id/passengers`
>
>**id :** the id of the ride to add the passenger to
>
>**body :**
>```javascript
>{
>    passenger_id: ObjectId
>}
>```

The :id part of the url path is described below the url.

Body represents the request data that must be sent with the url. This can be in json format, x-www-form-urlencoded, or just regular form data,