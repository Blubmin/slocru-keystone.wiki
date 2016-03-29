For (almost) each model in the database there is a corresponding api endpoint for each of the following:

#### Retrieves an unfiltered list of all data for that model in the database #

`GET /api/:models/`

_**returns :**_ array of all documents for the specified model

***

#### Retrieves a specific document based on its _id field. #

`GET /api/:models/:id`

**id :** id of the document to retrieve

_**returns :**_ a single document for the specified model

***

#### Adds a new document to the database #

`POST /api/:models`

**body :** see the specific model's structure, minus the _id field

_**returns :**_ the created document including the generated _id field.

***

#### Updates a specific document based on its _id field #

`PATCH /api/:models/:id`

**id :** id of the document to update

**body :** see the specific model's structure, minus the _id field. All fields are optional.

_**returns :**_ the updated document

***

#### Finds documents from url parameter specifications #

###### Note: I don't recommend using this, use search instead #

`POST /api/:models/find?limit&order&select`

**limit :** the number of documents to retrieve

**order :** the field and order to sort the results by (e.g. order={name:-1})

**select:** the fields that the result will *NOT* contain

**body :** query data, based on the model 

_**returns :**_ an array of the filtered documents

***

#### Filters results from a basic find all query #

`POST /api/:models/search`

**body :** fields are based on mongoose query [parameters](http://mongoosejs.com/docs/api.html#model_Model.find).
``` javascript
{
    conditions: Object, // field conditions to sort by
    projections: String, // space delimited list of field to get
    options: Object // options to augment your results (such as order, limit, etc)
}
```

_**returns :**_ an array of the filtered documents

***

#### Gets the options for a database enum #

`GET /api/:models/enumValues/:key`

**key :** the field name to get the enum values for

_**returns :**_ an array of the enum values which can have the following format:
``` javascript
{ 
// If the value is a number (ie ordinal for the enum) 
// then a label will exist with the string value
    value: String OR Number,
    [label: String]
}
```