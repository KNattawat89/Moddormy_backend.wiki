## For Post Room / Show Room

***

### Post Room
post Room information

#### **URL**
`POST /room`

#### Request body

Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId 
dormId | uint64 | dormId
room_name | String | Room name
cover_image | String | Cover image
price | float | Price of the room
desc | String | Description
Size | String | Size of the room
airC | bool | Is there Air conditioner?
furniture | bool | Is there furniture?
water_heater | bool | Is there water heater?
fan | bool | Is there fan?
fridge | bool | Is there fridge?
bathroom | bool | Is there bathroom?
tv | bool | Is there tv?

**Example**

```
{
	roomId: 35
	DormId: 9
	room_name: "Studio"
	cover_image: "/images/177918.jpeg" 
	price: 3000.0 
	desc: studio room that have no air conditioner, large room 
	Size: "35" 
	airC: false
	furniture: true
	water_heater: false
	fan: true
	fridge: false
	bathroom: true
	tv: false
}
```

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId 
dormId | uint64 | dormId
room_name | String | Room name
cover_image | String | Cover image
price | float | Price of the room
desc | String | Description
Size | String | Size of the room
airC | bool | Is there Air conditioner?
furniture | bool | Is there furniture?
water_heater | bool | Is there water heater?
fan | bool | Is there fan?
fridge | bool | Is there fridge?
bathroom | bool | Is there bathroom?
tv | bool | Is there tv?

**Example**

```
{
	roomId: 35
	DormId: 9
	room_name: "Studio"
	cover_image: "/images/177918.jpeg" 
	price: 3000.0 
	desc: studio room that have no air conditioner, large room 
	Size: "35" 
	airC: false
	furniture: true
	water_heater: false
	fan: true
	fridge: false
	bathroom: true
	tv: false
}
```

#### **Fail**

`400` Something went wrong

***


### Edit Room
Edit Room information

#### **URL**
`PUT /editRoom`

#### Request body

Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId 
dormId | uint64 | dormId
room_name | String | Room name
cover_image | String | Cover image
price | float | Price of the room
desc | String | Description
Size | String | Size of the room
airC | bool | Is there Air conditioner?
furniture | bool | Is there furniture?
water_heater | bool | Is there water heater?
fan | bool | Is there fan?
fridge | bool | Is there fridge?
bathroom | bool | Is there bathroom?
tv | bool | Is there tv?

**Example**

```
{
	roomId: 35
	DormId: 9
	room_name: "Studio"
	cover_image: "/images/177918.jpeg" 
	price: 3000.0 
	desc: studio room that have no air conditioner, large room 
	Size: "35" 
	airC: false
	furniture: true
	water_heater: false
	fan: true
	fridge: false
	bathroom: true
	tv: false
}
```

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId 
dormId | uint64 | dormId
room_name | String | Room name
cover_image | String | Cover image
price | float | Price of the room
desc | String | Description
Size | String | Size of the room
airC | bool | Is there Air conditioner?
furniture | bool | Is there furniture?
water_heater | bool | Is there water heater?
fan | bool | Is there fan?
fridge | bool | Is there fridge?
bathroom | bool | Is there bathroom?
tv | bool | Is there tv?

**Example**

```
{
	roomId: 35
	DormId: 9
	room_name: "Studio"
	cover_image: "/images/177918.jpeg" 
	price: 3000.0 
	desc: studio room that have no air conditioner, large room 
	Size: "35" 
	airC: false
	furniture: true
	water_heater: false
	fan: true
	fridge: false
	bathroom: true
	tv: false
}
```

#### **Fail**

`400` Something went wrong

***

### Get roomDetail
get room detail for each room

#### **URL**
`GET /roomDetail/:roomId`

#### **Request body**

Request body

Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId 
dormId | uint64 | dormId
room_name | String | Room name
cover_image | String | Cover image
price | float | Price of the room
desc | String | Description
Size | String | Size of the room
airC | bool | Is there Air conditioner?
furniture | bool | Is there furniture?
water_heater | bool | Is there water heater?
fan | bool | Is there fan?
fridge | bool | Is there fridge?
bathroom | bool | Is there bathroom?
tv | bool | Is there tv?

**Example**

```
{
	roomId: 35
	DormId: 9
	room_name: "Studio"
	cover_image: "/images/177918.jpeg" 
	price: 3000.0 
	desc: studio room that have no air conditioner, large room 
	Size: "35" 
	airC: false
	furniture: true
	water_heater: false
	fan: true
	fridge: false
	bathroom: true
	tv: false
}
```

#### **Fail**

`404` Not Found

***

### Get Room Images
get Images of each Room

#### **URL**
`GET /roomImages/:roomId`

#### **Request body**

Request body

Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
roomId | uint64 | roomId
file_name | []String | Name of image file

**Example**

```
{
	roomId: 38,
	file_name: ["/images/515337.jpeg", "/images/945210.jpeg" ]
}
```

#### **Fail**

`404` Not Found

***

### Remove room
Removing room
#### URL
`DELETE /room/:roomId` 
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| roomId | int | Id of the room |

EXAMPLE
```
{
roomId: "789"
}
```
#### Success
`204` (Successful removal)
#### Fail
`400` (room not found)
***















