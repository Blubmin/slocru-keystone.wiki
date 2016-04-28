### Model #

``` javascript
{
    event: { type: Types.Relationship, ref: 'Event', initial: true, required: true},
    driverName: {type: String, required: true, initial: true},
    driverNumber: { type: String, required: true, initial: true},
    gcm_id: { type: String, required: true, initial: true},
    passengers: { type: Types.Relationship, ref: 'Passenger', many: true},
    location: { type: Types.Location, defaults: { country: 'USA' } },
    time: { type: Types.Datetime, format: 'MMM Do YYYY hh:mm a', default: Date.now()},
    radius: { type: Types.Number }, 
    seats: { type: Types.Number },
    direction: { type: Types.Select, options: 'to, from, both' },
    gender: { type: Types.Select, numeric: true, emptyOption: false, options: [{ value: 0, label: 'Unknown' }, { value: 1, label: 'Male' }, { value: 2, label: 'Female' }, { value: 9, label: 'Not Applicable' }] },

}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

#### Drops an entire ride and its passengers #

`DELETE /api/rides/:id`

**id:** the id of the ride you wish to delete

---

#### Adds a passenger to a ride #

`POST /api/rides/:id/passengers`

**id:** the ide of the ride to add the passenger to

**body:**
``` javascript
{
    passenger_id: ObjectId // The id of the passenger you wish to add
}
```

---

#### Drops a passenger from a ride #

`DELETE /api/rides/:id/passengers/:passenger_id`

**id:** the id of the ride

**passenger_id:** the id of the passenger to drop
