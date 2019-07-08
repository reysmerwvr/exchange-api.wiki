```json
Method: Post
Headers:
Accept: application/json
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOjIsImlhdCI6MTU2MjU5OTA3NH0.lR7HMKIfYp0sudtrf6DUolCsxf2Tf7WmLobVPWTi7MA

Url Example: http://127.0.0.1:3333/api/v1/rates

Payload Example:
{
  "base": "EUR",
  "desire": "USD",
  "ammount": 10.00
}

Success Response Example:

{
 "data": {
   "base": "EUR",
   "desire": "USD",
   "ammount": 10.00,
   "rate": 1.121692,
   "total": 11.216919999999998
 },
 "message": "OK",
 "status": "success",
 "title": ""
}

Error Response Example:

{
  "data": {},
  "message": "base should be different than desire",
  "status": "error",
  "title": "ValidationFailed"
}
```
