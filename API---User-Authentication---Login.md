# Login

**URL** `/auth/user/login`

**Method:** `POST`
  
**Auth Required:** No

**URL Parameter:** None

**Data Parameter:**

```json
{ 
    "username": "[valid email address]",
    "password": "[password in plain text]"
}
```

**Example:**

```json
{ 
    "username": "example@syski.co.uk",
    "password": "P@ssw0rd"
}
```

## Success Response

**Code** : `200 OK`

**Content Example:** 

```
{
    "username": "example@syski.co.uk",
    "email": "example@syski.co.uk",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJhOWU3YzcyNi1hYTUwLTQxZTctOTU0Zi00NjkzOTU5NDM0MGIiLCJlbWFpbCI6InRlc3RAZXhhbXBsZS5jb20iLCJuYmYiOjE1NTAwOTk3NDksImV4cCI6MTU1MjY5MTc0OSwiaXNzIjoiYXBpLnN5c2tpLmNvLnVrIiwiYXVkIjoiYXBpLnN5c2tpLmNvLnVrIn0.QrTIujdtCFEuBokbmJnQox0qhaVQd9OFcEBb6uBRyX0"
}
```

**Error Response(s):**

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If 'username' and 'password' combination is wrong.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{}`

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If no data is supplied.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{"": ["A non-empty request body is required."]}`

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If the wrong data is supplied.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{{"Email":["The Email field is required."], "Password":["The Password field is required."]}}`


**Notes:**

The only error responses are to do with a malformed data parameter the API will not leak any information about if it was the username or password that was incorrect