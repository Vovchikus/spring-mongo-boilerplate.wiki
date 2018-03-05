[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

### URI

`GET /entities`

### Example

Request: `curl -i -H "Accept: application/json" http://localhost:8080/entities/5a9d46571ed7970001851264`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8    
    [
    {
        "id": "5a9d46571ed7970001851264",
        "title": "My test title 1",
        "description": "My test description 1",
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
    },
    {
        "id": "5a9d465b1ed7970001851265",
        "title": "My test title 2",
        "description": "My test description 2",
        "created": {
            "year": 2018,
            "month": "MARCH",
            "dayOfMonth": 5,
            "dayOfWeek": "MONDAY",
            "dayOfYear": 64,
            "monthValue": 3,
            "nano": 342000000,
            "hour": 13,
            "minute": 30,
            "second": 3,
            "chronology": {
                "calendarType": "iso8601",
                "id": "ISO"
            }
        },
        "updated": null
    },
    {
        "id": "5a9d46601ed7970001851266",
        "title": "My test title 3",
        "description": "My test description 3",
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
]