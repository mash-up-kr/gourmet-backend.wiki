## RestaurantModel
```json
{
    "id": 123,
    "name": "새마을식당",
    "latitude": 127.234234234,
    "longitude": 31.234234234,
    "registeredTime": "2018-06-30T23:16:23"
}
```

## MenuModel
```json
{
    "id": 3,
    "name": "목살구이",
    "price": 19000,
    "isWished": false,
    "wishedAt": "2018-06-30T11:22:33",
    "registeredTime": "2018-06-30T23:16:23"
}
```

## ReviewModel
```json
{
    "id": 123,
    "stamp":"LIKE",
    "author": {
        "id": 1,
        "username": "daekyu",
        "introduce": "나는 행복합니다.",
        "profileImage": "profileImageLink",
        "stampCount": 1800,
        "followingCount": 1000, 
        "followerCount": 123, 
        "isFollowing":true, 
    },
    "restaurant": {
        "id": 123,
        "name": "새마을식당",
        "latitude": 127.23423,
        "longitude": 31.234234234,
        "registeredTime": "2018-06-30T23:16:23"
    },
    "menu": {
        "id": 3,
        "name": "목살구이",
        "price": 19000,
        "registeredTime": "2018-06-30T23:16:23",
        "isWished": false,
        "wishedAt": "2018-06-30T11:22:33",
    },
    "menuTaste": ["SPICY", "BITTER", "SWEETY", "SALTY"],
    "menuImages":["https://www.naver.com/picture", "https://www.naver.com/picture"]
}
```
