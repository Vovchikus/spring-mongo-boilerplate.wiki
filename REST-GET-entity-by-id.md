[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

Retrieve message body

### URI

`GET /entities/{id}`

### Params
* `id` - identifier of the entity to retrieve

### Output


### Example

Request: `curl -i -H "Accept: application/json" http://localhost:8080/entities/5a9d46571ed7970001851264`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8    
    {
    "id": "5a9d46571ed7970001851264",
    "title": "My second 555",
    "description": "My second 666",
    "created": {
        "year": 2018,
        "month": "MARCH",
        "dayOfMonth": 5,
        "dayOfWeek": "MONDAY",
        "dayOfYear": 64,
        "monthValue": 3,
        "nano": 603000000,
        "hour": 13,
        "minute": 29,
        "second": 59,
        "chronology": {
            "calendarType": "iso8601",
            "id": "ISO"
        }
    },
    "updated": null
    }