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