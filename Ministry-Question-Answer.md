### Model #

``` javascript
{
	question: { type: Types.Relationship, ref: 'MinistryQuestion', required: true, initial: true},
	communityGroup: { type: Types.Relationship, ref: 'CommunityGroup', required: true, initial: true},
	answer: { type: String, required: true, initial: true }
}
```

### Endpoints #

None