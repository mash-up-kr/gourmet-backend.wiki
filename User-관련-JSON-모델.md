# Request
## UserInfoCommand
```json
{
    "introduce": "나는 행복합니다.",
    "profile": "base64 encoded data"
}
```

## UserPublicCommand
```json
{
    "isPublic": true
}
```

# Response
## UserModel
```json
{
    "id": 1,
    "username": "daekyu",
    "introduce": "나는 행복합니다.",
    "profileImage": "profileImageLink",
    "stampCount": 1800,
    "wishCount": 200,
    "followingCount": 1000, // 이 유저가 following 하고 있는 수
    "followerCount": 123, // 이 유저를 following 하고 있는 수
    "isFollowing":true, // 내가 이 유저를 following 하고 있는지
    "isPublic": true // 공개여부
}
```