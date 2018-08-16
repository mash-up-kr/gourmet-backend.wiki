# Register

## Request
### POST /api/auth/register
### Header

| Key | Value |
|-----|-----|
| Content-Type | application/json |

### Body

| Key | Type | Essential | Info |
|-----|-----|-----|-----|
| username | string | true | username. 겹치지 않는 값 |
| password | string | true | password |

ex)
```json
{
    "username":"daekyu",
    "password":"1234"
}
```

## Response
### Success: 201 (Created)



### Fail
| Key | Type | Info |
|-----|-----|-----|
| code | int | 상태 코드 |
| message | string | 에러 메시지 |

ex)
```json
{
    "code": 400,
    "message": "Please input the username"
}
```

## Fail 이 될 수 있는 경우
###  400 : BAD_REQUEST
- Essential 한 parameter 가 없을 경우
- username 이 중복될 경우
### 500 : INTERNAL SERVER ERROR


# Login

## Request
### POST /api/oauth/token
### Header
| Key | Value |
|-----|-----|
| Authorization | Basic Z291cm1ldC1jbGllbnQ6c2VjcmV0 |

### Body (Form Parameter)

| Key | Value |
|-----|-----|
| grant_type | password |
| username | {username} |
| password | {password} |


## Response
### Success

| Key | Type | Info |
|-----|-----|-----|
| access_token | string | 인증 토큰 |
| refresh_token | string | 인증 토큰 재발급 용  |
| expires | long | 인증 토큰 유효기간. {expires} 초 뒤에 만료됨 |

ex) 
```json
{
    "access_token": "sdfsdfsdf",
    "refresh_token": "sdfsdsdf",
    "expires": 5000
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
    "code": 400,
    "message": "Please input the username"
}
```

## Fail 이 될 수 있는 경우
###  400 : BAD_REQUEST
- Essential 한 parameter 가 없을 경우
###  404 : NOT_FOUND
- username 이나 password 가 매치되지 않을 경우 
### 500 : INTERNAL SERVER ERROR