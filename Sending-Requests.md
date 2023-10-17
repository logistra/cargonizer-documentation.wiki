Cargonizer has an HTTP REST API.

### Base URL

`https://api.cargonizer.no`

### Path / Endpoint

The path section determines which endpoint and resource type you're working with. For example, the URL

`https://api.cargonizer.no/customers`

is used to work with the [Customers](../Customers) endpoint. Referring to a specific resource is done by adding that resource's ID to the URL:

`https://api.cargonizer.no/customers/12345`

## HTTP Methods

The HTTP method determines the action you are performing on the endpoint/resource:

|HTTP Method|Action|
|---|---|
|GET|Retrieve a resource|
|POST|Create a resource|
|PATCH| Update a resource|
|DELETE|Delete a resource|


## Formats

You will encounter two main data formats using our API: XML and JSON. XML will eventually be phased out, and all new endpoints will use JSON.

### Specifying format

#### Response

The format of the response data is specified either by using an extension on the endpoint or by using the `Accept` header.

```
GET /customers.xml
```

```
GET /customers
Accept: application/xml
```

#### Request

When sending data in a `POST` or `PATCH` request, the format of that data is specified using the `Content-Type` header.

```
POST /customers
Content-Type: application/xml

<customer>
  ...
</customer>
```

#### Request + Response

Combining the two, you specify the format of the data you're sending and the format of the data you will receive.

```
POST /customers.xml
Content-Type: application/xml

<xml/>
```

```
POST /customers
Accept: application/xml
Content-Type: application/xml

<xml/>
```

### Extensions and Media Types

|Format|Extension|Media Type|
|---|---|---|
|JSON|.json|application/json|
|XML|.xml|application/xml|


## Query String Parameters

The query string part of the URL can be used to supply parameters that alter the meaning of the request in some way.

`GET /customers?country=SE&postcode=55600`

Map and list parameters can be supplied using a custom syntax.

### Maps

Map values are encoded using `[` and `]`

In the query string

`GET /babyOfTheYear?baby[name]=Bart+Harley+Jarvis&baby[stats][weight]=90&baby[stats][height]=10&baby[disqualified]=true`

The parameters correspond to this JSON document:

```json
{
  "baby": {
    "name": "Bart Harley Jarvis",
    "stats": {
      "weight": "90",
      "height": "10"
    },
    "disqualified": "true"
  }
}
```

### Lists

Any parameter, including those in maps, can be specified to be part of a list by adding `[]` at the end of the name.

`GET /babyOfTheYear?baby[notes][]=Massive+underbite&baby[notes][]=Flat+back+of+head`

```json
{
  "baby": {
    "notes": [
      "Massive underbite",
      "Flat back of head"
    ]
  }
}
```