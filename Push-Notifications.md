#### Data sent to GCM #

Push notifications are sent with a specific structure. 

``` javascript
{
    to: to,
    content_available: true, // Allows iOS to use the data
    data: {
        title: String, // Title of notification
        body: String, // Message to be sent
        sound: 'default',
        payload: Custom Object
    }
}
```

#### Payload Structure #
The payload object within the data segment of the notification has specific values depending on the kind of data sent to the server.

The basic structure will be:
``` javascript
{
    type: string,
    other stuff: ...
}
```

Where type will indicate an "enum" value that determines the rest of the structure of "other stuff".

If type is not set (i.e. null or non-existent), then there is no extra payload data.

#### Type is `ministryteam_join` or `communitygroup_join` #
``` javascript
{
    type: 'ministryteam_join' or  'communitygroup_join',
    name: {
        first: String,
        last: String
    },
    phone: String
}
```