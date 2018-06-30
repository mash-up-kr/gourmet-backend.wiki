# Get Me

## Request
- endpoint : GET /me
- Header

|  Key | Value |
|------|------|
| Authorization | Bearer {accessToken} |

## Response
### Success

| Key | Type | Info |
|-----|-----|-----|
| id | int | userId |
| username | string | 유저의 닉네임  |
| introduce | string | 자기소개 |
| profileImage | string | 프로필 이미지 링크 |
| stampCount | int | 스탬프 수 |
| wishCount | int | 위시리스트 수 |
| followingCount | int | 내가 팔로잉 하는 수 |
| followerCount | int | 나를 팔로잉 하는 수 |
| isPublic | boolean | 공개 범위 |

ex) 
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

### Fail
| Key | Type | Info |
|-----|-----|-----|
| code | int | 상태 코드 |
| message | string | 에러 메시지 |

ex)
```json
{
    "code": 401,
    "message": "Unauthorized"
}
```

## Fail 이 될 수 있는 경우
###  401 : Unauthorized
- accessToken 이 없거나 맞지 않을 때
### 500 : INTERNAL SERVER ERROR