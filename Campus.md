### Model #

```javascript
{
    slug: String autokey from name 
	name: { type: String, required: true },
	location: { type: Types.Location, initial: true, required: true, defaults: { country: 'USA' } },
	url: { type: Types.Url },
}
```

### Endpoints #

#### Common endpoints

[[Common Endpoints|Common-Endpoints]]

---

#### Gets all ministries linked to a campus #

`GET /api/campuses/:id/ministries`

**id :** the id of the campus

_**returns :**_ an array of [[Ministries|Ministry]]