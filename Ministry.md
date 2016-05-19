### Model #

``` javascript
{
    slug: String autokey from name,
	name: { type: String, required: true, initial: true },
	description: { type: Types.Textarea, initial: true },
	image: { type: Types.CloudinaryImage },
	teams: { type: Types.Relationship, ref: 'MinistryTeam', many: true },
	campus: { type: Types.Relationship, ref: 'Campus', initial: true}
}
```

### Endpoints #

#### Common endpoints #

[[Common Endpoints|Common-Endpoints]]

---

#### Gets the questions for a ministry #

`GET /api/ministries/:id/questions`

**id :** the ministry id

_**returns :**_ an array of [[Ministry Questions|Ministry-Question]]

---

#### Gets the teams for a ministry #

`GET /api/ministries/:id/teams`

**id :** the ministry id

_**returns :**_ an array of [[Ministry Teams|Ministry-Team]]

---

#### Gets the campus for a ministry #

`GET /api/ministries/:id/campus`

**id :** the ministry id

_**returns :**_ the [[Campus|Campus]]

---

#### Gets the community groups for a ministry #
###### NOTE: Only send in required questions #

`POST /api/ministries/:id/communitygroups`

**id :** the ministry id  

**body: **  
``` javascript
{ // NOTE: Only send in required questions
    answers: [{
        question: String // the question's id that you're answering
        value: String // the answer to the question
    }]
}
```

_**returns :**_ an array of the valid [[Community Groups|Community-Group]]
