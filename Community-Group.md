### Model #

``` javascript
{
    slug: String autokey from name,
	name: { type: String, required: true, initial: true },
    description: { type: String, initial: true },
	meetingTime: { type: Types.Datetime, initial: true },
    leaders: { type: Types.Relationship, ref: 'User', many: true },
	parentMinistry: { type: Types.Relationship, ref: 'Ministry', initial: true }
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

---

#### Gets all the answers a community group has for their respective ministry questions #

`GET /api/communitygroups/:id/answers`

**id :** the community group id

_**returns :**_ an array of [[Ministry Question Answers|Ministry-Question-Answer]]

---

#### Gets the leaders for a community group #

`GET /api/communitygroups/:id/leaders`

**id :** the community group id

_**returns :**_ an array of [[Users|User]] who are the leaders

---

#### Gets the parent ministry for a community group #

`GET /api/communitygroups/:id/parentMinistry`

**id :** the community group id

_**returns :**_ the parent [[Ministry|Ministry]]

