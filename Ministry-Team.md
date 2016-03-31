### Model #

``` javascript
{
    slug: String autokey from name,
	name: { type: String, required: true, initial: true },
	description: { type: Types.Textarea, initial: true },
	image: { type: Types.CloudinaryImage },
    teamImage: {type: Types.CloudinaryImage },
	parentMinistry: { type: Types.Relationship, ref: 'Ministry', required: true, initial: true },
    leaders: { type: Types.Relationship, ref: 'User', many: true }
}
```

### Endpoints #

#### Common Endpoints #

[[Common Endpoints|Common-Endpoints]]

---

#### Joins the user to a ministry team, sending the appropriate notifications #

`POST /api/minsitryteams/:id/join`

**id :** the minsitry team id

**body :**
``` javascript
    name: String, // Personal info to send to leaders
    phone: String // so that they can contact you
```

_**returns:**_ array of leaders as [[Users|User]]