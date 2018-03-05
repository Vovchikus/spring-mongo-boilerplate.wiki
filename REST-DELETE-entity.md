[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

### URI

`DELETE /entities/{id}`

### Params
* `id` - identifier of the entity to retrieve

### Example

Request: `curl -i -H "Accept: application/json" -X DELETE http://localhost:8080/entities/5a9d46601ed7970001851266

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK