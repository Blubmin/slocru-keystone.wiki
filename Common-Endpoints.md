For (almost) each model in the database there is a corresponding api endpoint for each of the following:

#### Retrieves an unfiltered list of all data for that model in the database #

`GET /api/:models/`

_**returns :**_ array of all documents for the specified model

***

#### Retrieves a specific document based on its _id field. #

`GET /api/:models/:id`

**id :** id of the document to retrieve

***

#### Adds a new document to the database #

`POST /api/:models`

**body :** see the specific model's structure, minus the _id field

***

#### Updates a specific document based on its _id field #

`PATCH /api/:models/:id`

**id :** id of the document to update

**body :** see the specific model's structure, minus the _id field. All fields are optional.

***

#### Finds documents from url parameter specifications #

###### Note: I don't recommend using this, use search instead #

`POST /api/:models/find?limit&order&select`

**limit :** the number of documents to retrieve

**order :** the field and order to sort the results by (e.g. order={name:-1})

**select:** the fields that the result will *NOT* contain

**body :** query data, based on the model 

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

***

#### Gets the options for a database enum #

`GET /api/:models/enumValues/:key`

**key :** the field name to get the enum values for