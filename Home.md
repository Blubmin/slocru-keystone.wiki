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
>
>_**returns :**_ the ride object with the updated passengers list

The url format will specify the type of HTTP request (e.g. POST) and the url that would follow the base url. So if you are running on your local machine, the url might look something like `http://localhost:8000/api/rides/htyur7uth837/passengers`

Any path parameters (e.g. :id) will be described below the url call.
The :id part of the url path is described below the url.

Body represents the request data that must be sent with the url. This can be in json format, x-www-form-urlencoded, or just regular form data.