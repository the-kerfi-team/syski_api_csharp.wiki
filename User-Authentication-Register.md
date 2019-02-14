# Login

**URL** `/auth/user/register`

**Method:** `POST`
  
**Auth Required:** No

**URL Parameter:** None

**Notes:**

The error response does not explain the requirements for a password to be valid as a default it is set so that it must contain the following:

  *  Passwords must be at least 6 characters
  *  Passwords must have at least one lowercase ('a'-'z')
  *  Passwords must have at least one uppercase ('A'-'Z')
  *  Passwords must have at least one digit ('0'-'9')
  *  Passwords must have at least one non alphanumeric character

**Data Parameter:**

```json
{ 
    "email": "[valid email address]",
    "password": "[password in plain text]"
}
```

**Example:**

```json
{ 
    "email": "example@syski.co.uk",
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

## Error Response(s):

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If 'email' and 'password' invalid.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{}`

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If no data is supplied.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{"": ["A non-empty request body is required."]}`

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If the wrong data is supplied.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{{"Email":["The Email field is required."], "Password":["The Password field is required."]}}`

&nbsp;&nbsp;&nbsp;&nbsp;**Condition** : If the 'password' is shorter than 6 characters or longer than 100.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Code** : `400 BAD REQUEST`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Content:** `{"Password":["The field Password must be a string with a minimum length of 6 and a maximum length of 100."]}`