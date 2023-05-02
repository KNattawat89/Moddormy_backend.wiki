## For Post Dorm / Show Dorm

***

### Post Dorm
post Dorm information

#### **URL**
`POST /dorm`

#### Request body

Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId
ownerId | uint64 | ownerId 
dorm_name | String | Dorm name
cover_image | String | Cover image
house_number | String | House number
street | String | Street
soi | String | soi
sub_district | String | Sub District
district | String | District
city | String | City
zipcode | String | zip code
desc | String | Description
advance_payment | String | Advance payment
electric_price | float | Electric price
water_price | float | Water price
other | String | Others
distant | float | distant form KMUTT
pet | bool | Is pet allow?
smoke_free | bool | Is there smoke free?
parking | bool | Is there Parking lot?
lift | bool | Is there lift?
pool | bool | Is there pool?
fitness | bool | Is there fitness?
wifi | bool | Is there wifi?
key_card | bool | Is there keycard?
cctv | bool |  Is there CCTV?
security_guard | bool | Is there security guard?

**Example**

```
{
	dormId: 48
	ownerId: 3
	dorm_name: "Loft 17 Residence"
	cover_image: "/images/177918.jpeg" 
	house_number:  "8"
	street: "Pracha Uthit Rd"
	soi: "Pracha Uthit 17 Intersection 6"
	sub_district: "Bangpakok"
	district: "Rat Burana"
	city: "Bamgkok"
	zipcode: "10140"
	desc: "Newly completed apartment modern loft style ready to move in...  "
	advance_payment: "1" 
	electric_price: 7.0
	water_price: 17.0
	other: "-" 
	distant: 1.9
	pet: false
	smoke_free: true
	parking: true
	lift: true
	pool: false
	fitness: true
	wifi: true 
	key_card: true 
	cctv: true 
	security_guard: true
}
```

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId
ownerId | uint64 | ownerId 
dorm_name | String | Dorm name
cover_image | String | Cover image
house_number | String | House number
street | String | Street
soi | String | soi
sub_district | String | Sub District
district | String | District
city | String | City
zipcode | String | zip code
desc | String | Description
advance_payment | String | Advance payment
electric_price | float | Electric price
water_price | float | Water price
other | String | Others
distant | float | distant form KMUTT
pet | bool | Is pet allow?
smoke_free | bool | Is there smoke free?
parking | bool | Is there Parking lot?
lift | bool | Is there lift?
pool | bool | Is there pool?
fitness | bool | Is there fitness?
wifi | bool | Is there wifi?
key_card | bool | Is there keycard?
cctv | bool |  Is there CCTV?
security_guard | bool | Is there security guard?

**Example**

```
{
	dormId: 48
	ownerId: 3
	dorm_name: "Loft 17 Residence"
	cover_image: "/images/177918.jpeg" 
	house_number:  "8"
	street: "Pracha Uthit Rd"
	soi: "Pracha Uthit 17 Intersection 6"
	sub_district: "Bangpakok"
	district: "Rat Burana"
	city: "Bamgkok"
	zipcode: "10140"
	desc: "Newly completed apartment modern loft style ready to move in...  "
	advance_payment: "1" 
	electric_price: 7.0
	water_price: 17.0
	other: "-" 
	distant: 1.9
	pet: false
	smoke_free: true
	parking: true
	lift: true
	pool: false
	fitness: true
	wifi: true 
	key_card: true 
	cctv: true 
	security_guard: true
}
```

#### **Fail**

`400` Something went wrong

***

### Edai Dorm
Edit Dorm information

#### **URL**
`PUT /editDorm`

#### Request body

Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId
ownerId | uint64 | ownerId 
dorm_name | String | Dorm name
cover_image | String | Cover image
house_number | String | House number
street | String | Street
soi | String | soi
sub_district | String | Sub District
district | String | District
city | String | City
zipcode | String | zip code
desc | String | Description
advance_payment | String | Advance payment
electric_price | float | Electric price
water_price | float | Water price
other | String | Others
distant | float | distant form KMUTT
pet | bool | Is pet allow?
smoke_free | bool | Is there smoke free?
parking | bool | Is there Parking lot?
lift | bool | Is there lift?
pool | bool | Is there pool?
fitness | bool | Is there fitness?
wifi | bool | Is there wifi?
key_card | bool | Is there keycard?
cctv | bool |  Is there CCTV?
security_guard | bool | Is there security guard?

**Example**

```
{
	dormId: 48
	ownerId: 3
	dorm_name: "Loft 17 Residence"
	cover_image: "/images/177918.jpeg" 
	house_number:  "8"
	street: "Pracha Uthit Rd"
	soi: "Pracha Uthit 17 Intersection 6"
	sub_district: "Bangpakok"
	district: "Rat Burana"
	city: "Bamgkok"
	zipcode: "10140"
	desc: "Newly completed apartment modern loft style ready to move in...  "
	advance_payment: "1" 
	electric_price: 7.0
	water_price: 17.0
	other: "-" 
	distant: 1.9
	pet: false
	smoke_free: true
	parking: true
	lift: true
	pool: false
	fitness: true
	wifi: true 
	key_card: true 
	cctv: true 
	security_guard: true
}
```

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId
ownerId | uint64 | ownerId 
dorm_name | String | Dorm name
cover_image | String | Cover image
house_number | String | House number
street | String | Street
soi | String | soi
sub_district | String | Sub District
district | String | District
city | String | City
zipcode | String | zip code
desc | String | Description
advance_payment | String | Advance payment
electric_price | float | Electric price
water_price | float | Water price
other | String | Others
distant | float | distant form KMUTT
pet | bool | Is pet allow?
smoke_free | bool | Is there smoke free?
parking | bool | Is there Parking lot?
lift | bool | Is there lift?
pool | bool | Is there pool?
fitness | bool | Is there fitness?
wifi | bool | Is there wifi?
key_card | bool | Is there keycard?
cctv | bool |  Is there CCTV?
security_guard | bool | Is there security guard?

**Example**

```
{
	dormId: 48
	ownerId: 3
	dorm_name: "Loft 17 Residence"
	cover_image: "/images/177918.jpeg" 
	house_number:  "8"
	street: "Pracha Uthit Rd"
	soi: "Pracha Uthit 17 Intersection 6"
	sub_district: "Bangpakok"
	district: "Rat Burana"
	city: "Bamgkok"
	zipcode: "10140"
	desc: "Newly completed apartment modern loft style ready to move in...  "
	advance_payment: "1" 
	electric_price: 7.0
	water_price: 17.0
	other: "-" 
	distant: 1.9
	pet: false
	smoke_free: true
	parking: true
	lift: true
	pool: false
	fitness: true
	wifi: true 
	key_card: true 
	cctv: true 
	security_guard: true
}
```

#### **Fail**

`400` Something went wrong

***

### Get DormDetail
get Dorm detail for each dorm

#### **URL**
`GET /dormDetail/:dormId`

#### **Request body**

Request body

Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
dormId | uint64 | dormId
ownerId | uint64 | ownerId 
dorm_name | String | Dorm name
cover_image | String | Cover image
house_number | String | House number
street | String | Street
soi | String | soi
sub_district | String | Sub District
district | String | District
city | String | City
zipcode | String | zip code
desc | String | Description
advance_payment | String | Advance payment
electric_price | float | Electric price
water_price | float | Water price
other | String | Others
distant | float | distant form KMUTT
pet | bool | Is pet allow?
smoke_free | bool | Is there smoke free?
parking | bool | Is there Parking lot?
lift | bool | Is there lift?
pool | bool | Is there pool?
fitness | bool | Is there fitness?
wifi | bool | Is there wifi?
key_card | bool | Is there keycard?
cctv | bool |  Is there CCTV?
security_guard | bool | Is there security guard?

**Example**

```
{
	dormId: 48
	ownerId: 3
	dorm_name: "Loft 17 Residence"
	cover_image: "/images/177918.jpeg" 
	house_number:  "8"
	street: "Pracha Uthit Rd"
	soi: "Pracha Uthit 17 Intersection 6"
	sub_district: "Bangpakok"
	district: "Rat Burana"
	city: "Bamgkok"
	zipcode: "10140"
	desc: "Newly completed apartment modern loft style ready to move in...  "
	advance_payment: "1" 
	electric_price: 7.0
	water_price: 17.0
	other: "-" 
	distant: 1.9
	pet: false
	smoke_free: true
	parking: true
	lift: true
	pool: false
	fitness: true
	wifi: true 
	key_card: true 
	cctv: true 
	security_guard: true
}
```

#### **Fail**

`404` Not Found

***

### Get Dorm Images
get Images of each dorm

#### **URL**
`GET /dormImages/:dormId`

#### **Request body**

Request body

Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId

#### **Success**

Response
Parameter | Type | Description
-- | -- | --
DormId | uint64 | DormId
file_name | []String | Name of image file

**Example**

```
{
	dormId: 38,
	file_name: ["/images/022998.jpeg", "/images/070566.jpeg" , "/images/135054.jpeg" ]
}
```

#### **Fail**

`404` Not Found

***

### Remove dorm
Removing dorm
#### URL
`DELETE /dorm/:dormId` 
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|---------|:-----:|:-----------------------------------------------------------:|
| dormId | int | Id of the dorm |

EXAMPLE
```
{
dormId: "37"
}
```
#### Success
`204` (Successful removal)
#### Fail
`400` (dorm not found)
***











