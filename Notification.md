### Model #

``` javascript
{  
   message: {type: String, required: true, initial: true},
   time: {type: Types.Datetime, required: true, initial: true, default: Date.now, format: 'MM/DD/YYYY hh:mm A'},
   sent: {type: Types.Boolean, initial: true, default: false},
   ministries: {type: Types.Relationship, initial: true, many: true, ref: 'Ministry', label: 'Ministries to send to (none = everyone)'}
}
```

### Endpoints #

#### Common Endpoints #

[[Common Endpoints|Common-Endpoints]]