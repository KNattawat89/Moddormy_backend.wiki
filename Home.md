# For Homepage

### get all dorm 
Show all dorms for the homepage

#### URL
`GET /alldorms`


#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| dorm_id     | int       | dorm id     |
| file_name     | string       | file name of the dorm image     |
| dorm_name     | string       | name of the dorm     |
| allprice     | array of obj of float       |  price of each room in this dorm     |
| overall_rate     | float       |  overall rating of this dorm     |
| fav_status     | boolean       |  fav status of this dorm from this userid     |

EXAMPLE 
```
{
  "dorm_id": 11,
  "file_name": "/images/34245.jpg",
  "dorm_name": "ari45",
  "allprice": [
    {
      "price": 3000.00
    },
    {
      "price": 4500.00
    },
  ],
  "overall_rate": 4.00,
  "fav_status": true,

}

```
#### fail
`000` (unknow) 

***

### get filtered dorm
get dorm based on filters

#### URL
`GET /filteredDorm`


#### Request Body
Request Body
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| price_filter    | array of float       | Array of float format: [minPrice, maxPrice] (len must be 2)     |
| distance_filter    | int      | the distance that user choose(>= x km)    |
| rate_filter    | int      | the rate that user choose(>= x star)    |
| parking_filter    | boolean      | Does the dorm have parking or not    |
| wifi_filter    | boolean      | Does the dorm have wifi or not    |
| smoke_free_filter    | boolean      | Does the dorm have smoke_free or not    |
| guard_filter    | boolean      | Does the dorm have a security guard or not    |
| pet_filter    | boolean      | Does the dorm pet friendly or not    |
| air_filter    | boolean      | Does the dorm have air or not    |
| fan_filter    | boolean      | Does the dorm have fan or not    |

EXAMPLE 
``` 
{
   "distance_filter" : "[0.5, 3]",
   "rate_filter" : 4,
   "parking_filter" : true,
   "wifi_filter" : true,
   "smoke_free_filter" : true,
   "guard_filter" : false,
   "pet_filter" : false,
   "air_filter" : true,
   "fan_filter" : false,
}

```

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| dorms | obj[] | obj of dorm id which is filtered|

EXAMPLE 
``` 
{
  "dorms": [
    {
      "dormId": "1434"
    },
    {
      "dormId": "32413"
    },
    {
      "dormId": "12341"
    },
    {
      "dormId": "12141"
    },
    {
      "dormId": "12941"
    },
    {
      "dormId": "13341"
    },
    {
      "dormId": "12351"
    }
  ]
}
```
#### fail
`000` (unknow) 
`015` (filter is not valid)

***
