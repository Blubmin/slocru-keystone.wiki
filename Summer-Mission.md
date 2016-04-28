### Model #

``` javascript
{
    slug: String autokey from name,
	name: { type: String, required: true, initial: true },
	description: { type: Types.Textarea, initial: true },
	image: { type: Types.CloudinaryImage },
  url: { type: Types.Url },
  location: { type: Types.Location, initial: true, required: true, defaults: { country: 'USA' } },
	startDate: { type: Types.Date, format: 'MMM Do YYYY', default: Date.now, required: true, initial: true },
  endDate: { type: Types.Date, format: 'MMM Do YYYY', default: Date.now, required: true, initial: true },
	leaders: { type: Types.Text, note: 'For multiple leaders, separate names with commas' },
	cost: { type: Types.Money, initial: true }
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]
