# API Documentation

## Technologies Used
- LAMP Stack
  - Linux (Ubuntu 14.04)
  - Apache
  - MySQL
  - PHP

## Endpoints

#### Introduction
##### Notes
- The access tokens and refresh tokens are expected to be 20 characters in length

---

#### Authorizing Users

##### Endpoint Location (with URL parameters)
http://< host >/api/authorization.php?auth_type=initial&username=someuser&password=somepassword


##### Request Method Used
*GET*

##### Values Passed in the URL
- The authentication type
  - Key
    - 'auth_type'
  - Value Type
    - string
  - Explanation
    - This will either be 'initial' if the user is requesting a fresh access token or 'refresh' if the user is refreshing a token
- Username
  - Key
    - 'username'
  - Value Type
    - string
  - Explanation
    - This is pretty self explanatory...
- Password
  - Key
    - 'password'
  - Value Type
    - string
  - Explanation
    - Again, this is pretty self explanatory...

##### Return Value
On successful authentication return the status code *200* as well as the body containing the authorization_token and the authorization_token_expiration_time in the following format...

```javascript
{
	"auth_token"	:	"sxQlBh8HejtXXzBwMZi5",
	"expires_in"	:	20,
	"refresh_token"	:	"X401wggCpbBCCXS14aWB"
}
```
**Return Values Specification (Success)**

|Key                  |Value Type            |Example                |Notes                         |
|:-------------------:|:--------------------:|:---------------------:|:----------------------------:|
|auth_token           |string                |sxQlBh8HejtXXzBwMZi5   |Should be 40 chars long       |
|expires_in           |integer               |20                     |When Token expires in minutes |
|refresh_token        |string                |X401wggCpbBCCXS14aWB   |Should be 40 chars long       |


If for some reason the authentication failed then return the status code *500* as well as the body containing an error_code as well as an error_string in the following format...

```javascript
{
	"error_code"	:	"8473",
	"error_string"	:	"Unable to authenticate user"
}
```

**Return Values Specification (Failure)**

|Key                  |Value Type            |Example               	|Notes                          |
|:-------------------:|:--------------------:|:--------------------:	|							   :|
|error_code           |string                |87123						|								|
|error_string         |string                |"Authentication Failed"	|								|


---

#### Refreshing tokens
This is the endpoint for granting auth_tokens from existing refresh tokens

##### Endpoint Location (with URL parameters)
http://< host name >/api/authorization.php?auth_type=refresh&refresh_token=8dj1b0afojf09123j

##### Request Method Used
*GET*

##### Values Passed in the URL
- Authorization Type
  - Key
    - 'auth_type'
  - Value Type
    - string
  - Explanation
    - This is the type of authorization being performed (Either 'initial' if this is the first time the token is being granted or 'refresh' if a refresh token is being used)
- Refresh Token
  - Key
    - 'refresh_token'
  - Value Type
    - string (40 characters long alphanumeric)
  - Explanation
    - This is the refresh token that was issued to the client when they initially asked for a token

##### Return Value
On successful authentication return the status code of *200* as well as the body containing the authorization_token, expires_in, and refresh_token in the following format...

```javascript
{
	"auth_token"	:	"sxQlBh8HejtXXzBwMZi5",
	"expires_in"	:	20,
	"refresh_token"	:	"X401wggCpbBCCXS14aWB"
}
```