# Backend API Calls

* [Register User](Register User)

## Register User
This call can be used to register a new user

```http
POST /api/auth/register HTTP/1.1
Content-Type: application/json

{
	"username": "username",
	"email": "email@mail.com",
	"password": "password",
	"password_conf": "password",
	"captcha": "?"
}
```