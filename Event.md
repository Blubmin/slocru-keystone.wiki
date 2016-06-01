### Model #

``` javascript
{
    slug: String autokey from name,
	name: { type: String, required: true, initial: true },
	description: { type: Types.Textarea, initial: true },
	image: { type: Types.CloudinaryImage },
    url: { type: Types.Url, initial: true, note: 'A link to the sign up page'},
    location: { type: Types.Location, initial: true, required: true, defaults: { country: 'USA' } },
	startDate: { type: Types.Datetime, format: 'MMM Do YYYY hh:mm a', default: Date.now(), required: true, initial: true },
    endDate: { type: Types.Datetime, format: 'MMM Do YYYY hh:mm a', default: Date.now(), required: true, initial: true },
    rideSharing: { type: Types.Boolean, default: false, label: 'Does this event have ride sharing?' },
    ministries: { type: Types.Relationship, ref: 'Ministry', label: 'Which ministries is this event for?', many: true },
    notifications: { type: Types.Relationship, ref: 'Notification', label: 'These are the notifications being sent for this event', many: true }
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

---

#### Gets the ministries for en event #

`GET /api/events/:id/ministries`

**id :** the event id

_**returns :**_ an array of [[Ministries|Ministry]]

---

#### Gets the notifications for an event #

`GET /api/events/:id/notifications`

**id :** the event id

_**returns :**_ an array of [[Notifications|Notification]]

---

#### Determines if a gcm_id is already tied to a ride for a particular event #

`GET /api/events/:id/:gcm_id`

**id :** the event id

**gcm_id:** the user's gcmId that you want to check for

_**returns :**_ 
``` javascript
{ 
    value: Number // 1 for driver, 2 for passenger, 0 if not currently ridesharing
}
```