# API Routes

## User/Authentication
### Sign Up
#### Request
* Reauire Authentication: False
* URL: https://word-whys.herokuapp.com/api/users
* Method: POST
* Headers: Content-type: application/json
* Body: 
```json
{
  'email': 'email@address.com',
  'username': 'AnyUniqueString',
  'password': 'unhashed-password',
  'profile_picture': 'image_url.png',
  'theme': 'light' or 'dark',
}
```
#### Response
* Status Code: 201
* Headers: Content-type: application/json
* Body: 
```json
{
  'id': 1,
  'email': 'email@address.com',
  'username': 'AnyUniqueString',
  'password': 'unhashed-password',
  'profile_picture': 'image_url.png',
  'theme': 'light' or 'dark',
  'created_at': '12-25-2022 00:00:00 GMT'
}
```
