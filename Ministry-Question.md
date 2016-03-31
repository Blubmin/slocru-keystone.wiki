### Model #

``` javascript
{
    ministry : { type: Types.Relationship, ref: 'Ministry', initial: true},
	question: { type: String, required: true, initial: true },
    type: { type: Types.Select, options: "text, select, datetime", initial: true },
	selectOptions: [{ 
        value: { type: String }
    }]
}
```

### Endpoints #

#### Common Endpionts #

`GET /api/ministryquestions/`

`GET /api/ministryquestions/:id`

from [[Common Endpoints|Common-Endpoints]]

---

#### Adds an option to a select question #

`PATCH /api/ministryquestions/:id/options`

**id :** the ministry question id

**body :**
``` javascript
{
    value: String // The value of the option to add to the question (not the id)
}
```

_**returns :**_ the updated question

---

#### Removes an option from a select question #

`DELETE /api/minsitryquestions/:id/options/:value`

**id :** the ministry question id

**value :** the value of the option to delete (not the id)

_**returns :**_ the updated question