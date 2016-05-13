### Model #

``` javascript
{
    slug: String autokey from title,
	url: { type: Types.Url, required: true, initial: true },
	type: { type: Types.Select, emptyOption: false, initial: true, required: true, numeric: false, options: ['article', 'audio', 'video'] },
	date: { type: Types.Date, yearRange: [2000, 2030] },
	title: { type: Types.Text, initial: true, required: true},
	tags: { type: Types.Relationship, initial: true, required: false, ref: 'ResourceTag', many: true }
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

###### NOTE: In order to retrieve leader resources, the LeaderAPIKey retrieved from the [[Auth Endpoints|Auth-Endpoints]] must be sent in the url #
e.g. `GET /api/resources?LeaderAPIKey=samplekey`