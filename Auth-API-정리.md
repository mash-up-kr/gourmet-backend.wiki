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
###  404 : NOT_FOUND
- username 이나 password 가 매치되지 않을 경우 
### 500 : INTERNAL SERVER ERROR


# Refresh Token

## Request
- endpoint : POST /auth/refresh
- body

| Key | Type | Essential | Info |
|-----|-----|-----|-----|
| refreshToken | string | true | refreshToken |

ex)
```json
{
    "refreshToken":"aasdfasdfsadf",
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
    "message": "Not Authorized"
}
```

## Fail 이 될 수 있는 경우
###  400 : BAD_REQUEST
- Essential 한 parameter 가 없을 경우
### 401 : Not Authorized
- refreshToken 이 적절하지 않을 때
### 500 : INTERNAL SERVER ERROR
