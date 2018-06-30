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
    "registeredTime": "2018-06-30T23:16:23"
}
```

## ReviewModel
```json
{
    "id": 123,
    "stamp: "LIKE", // LIKE, DISLIKE
    "author": {
        "id": 1,
        "username": "daekyu",
        "introduce": "나는 행복합니다.",
        "profileImage": "profileImageLink",
        "stampCount": 1800,
        "followingCount": 1000, // 이 유저가 following 하고 있는 수
        "followerCount": 123, // 이 유저를 following 하고 있는 수
        "isFollowing":true, // 내가 이 유저를 following 하고 있는지
    },
    "restaurant": {
        "id": 123,
        "name": "새마을식당",
        "latitude": 127.234234234,
        "longitude": 31.234234234,
        "registeredTime": "2018-06-30T23:16:23"
    },
    "menus": [
        {
            "id": 3,
            "name": "목살구이",
            "price": 19000,
            "registeredTime": "2018-06-30T23:16:23"
            "taste": ["SPICY", "BITTER", "SWEETY", "SALTY"]
        }, ...
    ]

}
```
