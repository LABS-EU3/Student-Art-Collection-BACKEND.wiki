For resetting the password send the POST request at ```http://localhost:9000/resetpassword```

Tested in Postman

Example of request:
```
{
  "email": "pdamda@gmail.com",
	"password": "password111"

}
```
Response:
```
"Email sent to pdamda@gmail.com"
```