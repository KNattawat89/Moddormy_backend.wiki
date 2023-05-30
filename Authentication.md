this path goes under `/auth/***`
# For Sign-in / login page
### login to the application
Login to the application by using registered account

#### URL
`GET /login`

#### Request Body
Request Body
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Email | string | Email of the account that want to use to login |
| Password | string | Password of that account |

EXAMPLE 
``` 
{
  "email" : "naaa.neee123@gmail.com"
  "password" : "123123123"
}

```

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean | Show result login to the application successfully |
| Message | string | tell some description that user know login successfully |

EXAMPLE 
``` 
{
  "success" : true
  "Message" : "Login the application by &username account successfully"
}
```

#### fail
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean |  Show result login to the application unsuccessfully |
| Message | string | tell some description that user know login unsuccessfully |


EXAMPLE 
``` 
{
  "success" : false
  "Message" : "Login the application unsuccessfully"
}

```

# For register page
### register an account
Register an account for customer and dorm owner

#### URL
`POST /register`

#### Request Body
Request Body
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Username | string | Username of the user |
| Firstname | string | Firstname of the user |
| Lastname | string | Lastname of the user |
| Email | string | Email of the user that will use to register |
| Password | string | Email of the user that will use to register |
| Type | Enum | Customer / DormOwner |

EXAMPLE 
``` 
{
  "username" : "naaa.neee123"
  "firstname" : "Nuttiwut"
  "lastname" : "Siri"
  "email" : "naa.nee@gmail.com"
  "password" : "123123123"
  "Type" : DormOwner
}

```

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean | Register account successfully |
| Message | string | tell some description that user know register successfully |

EXAMPLE 
``` 
{
  "success" : true
  "Message" : "Register the account of &username successfully"
}
```

#### fail
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean |  Register account unsuccessfully |
| Message | string | tell some description that user know register unsuccessfully |


EXAMPLE 
``` 
{
  "success" : false
  "Message" : "Register the account unsuccessfully"
}

```


# For reset password page
### reset password
Set the new password of the user in forgot password page

#### URL
`POST /resetpass`

#### Request Body
Request Body
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Email | string | Same email that user registered |
| Password | string | New password |

EXAMPLE 
``` 
{
  "email" : "naaa.neee@gmail.com"
  "password" : "123456789"
}

```

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean | Reset password success |
| Message | string | tell some description that user reset password success |

EXAMPLE 
``` 
{
  "success" : true
  "Message" : "Set new password successfully"
}

```

#### fail
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| Success | boolean | Reset password unsuccessfully |
| Message | string | tell some description what happen |

EXAMPLE 
``` 
{
  "success" : false
  "Message" : "Set new password unsuccessfully"
}

```
