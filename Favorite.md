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
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:----------------------------------------------------:|
| User_id | int | Id of the user who wants to add a dorm to the favorite |

EXAMPLE
```
{
User_id: "123465"
}
```
#### Success
RESPONSE
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| Dorm_id | int | Id of the dorm that is added to the user's favorite |
| image_id | int | Id of the dorm image |
| dorm_name | string | name of the dorm |
| price | float | price of each type of room in the dorm |


EXAMPLE
```
[
{
Dorm_id: "789",
image_id: "4986563550",
dorm_name: "Sira Mansion",
price: "5000"
},
{
Dorm_id: "79",
image_id: "49665459950",
dorm_name: "best place",
price: "2000", "3000"
}
]
```
#### Fail
`400` (Favorite not found)
***

### Remove favorite
Removing favorites from a dorm
#### URL
`DELETE /favorites/{id}` 
#### REQUEST BODY
REQUEST BODY
##ยังไม่เสดแต่ง่วงล้าววว..

