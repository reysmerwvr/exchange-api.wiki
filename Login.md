```json
Method: Post
Headers:
Accept: application/json
Content-Type: application/json

Url Example: http://127.0.0.1:3333/api/v1/login

Payload Example:
{
  "email": "bo@suavdeg.gw",
  "password": "12345678"
}

Success Response Example:

{
 "data": {
   "id": 2,
   "username": "aveci",
   "email": "bo@suavdeg.gw",
   "created_at": "2019-07-08 09:49:51",
   "updated_at": "2019-07-08 09:49:51",
   "token": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOjIsImlhdCI6MTU2MjU5OTA3NH0.lR7HMKIfYp0sudtrf6DUolCsxf2Tf7WmLobVPWTi7MA"
 },
 "message": "OK",
 "status": "success",
 "title": ""
}

Error Response Example:

{
  "data": {},
  "message": "email validation failed on email",
  "status": "error",
  "title": "ValidationFailed"
}
```