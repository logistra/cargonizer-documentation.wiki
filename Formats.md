You will encounter two main data formats using our API: XML and JSON. XML will eventually be phased out, and all new endpoints will use JSON.

## Specifying format

### Response

The format of the response data is specified either by using an extension on the endpoint or by using the `Accept` header.

```
GET /profile.xml
```

```
GET /profile
Accept: application/xml
```

### Request

When sending data in a `POST` or `PATCH` request, the format of that data is specified using the `Content-Type` header.

```
POST /customers
Content-Type: application/xml

<customer>
  ...
</customer>
```

### Request + Response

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

## Extensions and Media Types

|Format|Extension|Media Type|
|---|---|---|
|JSON|.json|application/json|
|XML|.xml|application/xml|