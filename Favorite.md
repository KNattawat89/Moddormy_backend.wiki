# For favorite page.

### Add dorm to favorite
Adding a dorm to each user's favorite

#### URL
`POST /favorites`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------:|
| Dorm_id | int | Id of the dorm that is added to the user's favorite |

EXAMPLE
```
{
Dorm_id: "789"
}
```
#### Success
RESPONSE
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| User_id | int | Id of the user who wants to add a dorm to the favorite |
| Dorm_id | int | Id of the dorm that is added to the user's favorite |

EXAMPLE
```
{
User_id: "123456",
Dorm_id: "789"
}
```
#### Fail
`400` (Dorm not found)
***

### Show dorms in favorite
Show all dorms that are in the user's favorite
#### URL
`GET /favorites`
#### Success
RESPONSE
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| Dorm_id | int | Id of the dorm that is added to the user's favorite |
| file_name | string | file name of the dorm image |
| dorm_name | string | name of the dorm |
| price | float | price of each type of room in the dorm |

EXAMPLE
```
[
{
Dorm_id: "79",
file_name: "/images/455555.jpeg",
dorm_name: "best place",
prices: [{price: "2000"}, {price: "3000"}]
},
{
Dorm_id: "789",
file_name: "/images/446556.jpeg",
dorm_name: "Sira Mansion",
prices: [{price: "5000"}]
}
]
```
#### Fail
`400` (Favorite not found)
***

### Remove favorite
Removing favorites from a dorm
#### URL
`DELETE /favorites/:dorm_id` 
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| User_id | int | Id of the user who wants to add a dorm to the favorite |
| Dorm_id | int | Id of the dorm that is added to the user's favorite |

EXAMPLE
```
{
User_id: "123456",
Dorm_id: "789"
}
```
#### Success
`204` (Successful removal)
#### Fail
`400` (Dorm not found)
***

