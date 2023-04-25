# For profile page.

### Show user profile
Get the specific authenticated user's profile information

#### URL
`GET /profile/{id}`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:------------------------------------:|
| User_id | int | Id of the specific user to retrieve information |

EXAMPLE
```
{
User_id: "789444"
}
```
#### Success
RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| User_id | int | Id of the specific user to retrieve information |
| file_name | string | name of a file that contain the profile picture |
| user_type | enum | declare type of user |
| user_name | string | name that used to display and identify each user |
| fname | string | real first name of the user |
| lname | string | real last name of the user |
| tel | string | user's telephone number |
| email | string | user's email |


EXAMPLE
```
{
User_id: "1",
file_name: "/images/446566.jpeg",
user_type: "DormOwner",
user_name: "naoNight",
fname: "Nattawat",
lname: "Teaiwtan",
tel: "0631234567",
email: "nattawat.teai@kmutt.ac.th"
}
```
#### Fail
`404` (User not found)
***

### Edit user profile
Update the authenticated user's profile information

#### URL
`PUT /profile`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| file_name | string | name of a file that contain the profile picture |
| user_name | string | name that used to display and identify each user |
| fname | string | real first name of the user |
| lname | string | real last name of the user |
| tel | string | user's telephone number |
| email | string | user's email |

EXAMPLE
```
{
file_name: "/images/446566.jpeg",
user_name: "naoNight",
fname: "Nattawat",
lname: "Teaiwtan",
tel: "0631234567",
email: "nattawat.teai@kmutt.ac.th"
}
```
#### Success
RESPONSE
| Parameter | Type | Description |
|---------|:-------:|:----------------------------------------------------------:|
| User_id | int | Id of the specific user to retrieve information |
| file_name | string | name of a file that contain the profile picture |
| user_name | string | name that used to display and identify each user |
| fname | string | real first name of the user |
| lname | string | real last name of the user |
| tel | string | user's telephone number |
| email | string | user's email |

EXAMPLE
```
{
User_id: "1",
file_name: "/images/446566.jpeg",
user_name: "naoNight",
fname: "Nattawat",
lname: "Teaiwtan",
tel: "0631234567",
email: "nattawat.teai@kmutt.ac.th"
}
```
#### Fail
`400` (Update fail)
***

### Get dorm for dorm owner
retrieve data on dorms that the dorm owner has

#### URL
`GET /profile_dorm`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| User_id | int | Id of the specific user to retrieve information |

EXAMPLE
```
{
User_id: "789444"
}
```
#### Success
RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| Dorm_id | int | id of the dorm that the user owns |
| file_name | string | name of a file that contains the dorm image |
| dorm_name | string | name of the dorm that the user owns |
| last_update | datetime | the date that the dorm information had been added |

EXAMPLE
```
{
Dorm_id: "21",
file_name: "/images/447766.jpeg",
dorm_name: "xxxxxx",
last_update: "2023-04-21 01:02:15"
}
```
#### Fail
`404` (dorm not found)
***