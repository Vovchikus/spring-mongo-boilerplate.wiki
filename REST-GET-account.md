[Back to REST API](https://github.com/Vovchikus/home24/wiki/API-documentation)

### URI

`GET /account`

### Example

Request: `curl -i -H "Accept: application/json" -H 'x-auth-token: PViz/S3F4J4HT1g1XeXfJ0H09M+i7Bmhfqlgdomjsb0=' http://localhost:8080/account`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8   
    {
    "token": "PViz/S3F4J4HT1g1XeXfJ0H09M+i7Bmhfqlgdomjsb0=",
    "email": "test@mail.com"
    } 