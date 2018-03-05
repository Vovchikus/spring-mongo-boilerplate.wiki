[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

### URI

`POST /token`

### Body
* String email
* String password

### Example

Request: `curl -X POST \
  http://localhost:8080/token \
  -H 'content-type: application/json' \
  -d '{
	"email": "test@mail.com",
	"password": "test"
}'`

Response: (JSON reformatted for readability)

    HTTP/1.1 201 CREATED
    Content-Type: application/json; charset=utf-8    
    {
    "token": "PViz/S3F4J4HT1g1XeXfJ0H09M+i7Bmhfqlgdomjsb0=",
    "email": "test@mail.com"
    }