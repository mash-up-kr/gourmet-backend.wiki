# Register

## Request
- endpoint : POST /auth/register
- body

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
### Success

| Key | Type | Info |
|-----|-----|-----|
| accessToken | string | 인증 토큰 |
| refreshToken | string | 인증 토큰 재발급 용  |
| expiresIn | long | 인증 토큰 유효기간 |

ex) 
```json
{
    "accessToken": "sdfsdfsdf",
    "refreshToken": "sdfsdsdf",
    "expiresIn":123123123123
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
- username 이 중복될 경우
### 500 : INTERNAL SERVER ERROR


# Login

## Request
- endpoint : POST /auth/login
- body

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
### Success

| Key | Type | Info |
|-----|-----|-----|
| accessToken | string | 인증 토큰 |
| refreshToken | string | 인증 토큰 재발급 용  |
| expiresIn | long | 인증 토큰 유효기간 |

ex) 
```json
{
    "accessToken": "sdfsdfsdf",
    "refreshToken": "sdfsdsdf",
    "expiresIn":123123123123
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
- username 이 중복될 경우
### 500 : INTERNAL SERVER ERROR


