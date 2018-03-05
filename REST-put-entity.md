[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

### URI

`PUT /entities/{id}`

### Params
* `id` - identifier of the entity to retrieve

### Body
* String title
* String description

### Example

Request: `curl -i -H "Accept: application/json" -X PUT http://localhost:8080/entities/5a9d46601ed7970001851266 -d '{
	"title": "My title updated",
	"description": "My description updated"
}'`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8    
    {
    "id": "5a9d46601ed7970001851266",
    "title": "My title updated",
    "description": "My description updated",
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
    "updated": {
        "year": 2018,
        "month": "MARCH",
        "dayOfMonth": 5,
        "dayOfWeek": "MONDAY",
        "dayOfYear": 64,
        "monthValue": 3,
        "nano": 199000000,
        "hour": 14,
        "minute": 5,
        "second": 8,
        "chronology": {
            "calendarType": "iso8601",
            "id": "ISO"
        }
    }
}