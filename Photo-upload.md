POST request at ```http://localhost:9000/upload/:id```

Tested in Postman

Important notes: In Postman add to headers following fields: Content-Type with the value application/json,
Authorization with the value of the token you receive after login.

Furthermore, click on checkbox form-data in Postman interface. Add the following field: image, choose the file option from the dropdown and the value is the actual photo you want to upload

Example of a successful response:
```
{
    "confirmed": true,
    "_id": "5e133660d1aead3964982fcf",
    "email": "pdamda@gmail.com",
    "password": "$2a$10$rkk8nCfn/cZDNHQuHc7g9uNxL2fPwQ8HH/MUo8kj8EwixVOrpBn1K",
    "type": "buyer",
    "createdAt": "2020-01-06T13:30:08.553Z",
    "updatedAt": "2020-01-06T13:56:01.872Z",
    "__v": 0,
    "profile_picture": "http://res.cloudinary.com/petar/image/upload/v1578319391/art-finder/dpiy9x8mishxh6limpng.jpg"
}
```

