[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

Retrieve message body

### URI

`GET /entities/{id}`

### Params
* `id` - identifier of the entity to retrieve

### Output


### Example

Request: `curl -i -H "Accept: application/json" -X POST http://localhost:8080/entities -d '{
	"title": "My title",
	"description": "My description"
}'`

Response: (JSON reformatted for readability)

    HTTP/1.1 201 CREATED
    Content-Type: application/json; charset=utf-8    
    {
    "id": "5a9d46601ed7970001851266",
    "title": "My title",
    "description": "My description",
    "created": {
        "year": 2018,
        "month": "MARCH",
        "dayOfMonth": 5,
        "dayOfWeek": "MONDAY",
        "dayOfYear": 64,
        "monthValue": 3,
        "nano": 74000000,
        "hour": 13,
        "minute": 30,
        "second": 8,
        "chronology": {
            "calendarType": "iso8601",
            "id": "ISO"
        }
    },
    "updated": null
}