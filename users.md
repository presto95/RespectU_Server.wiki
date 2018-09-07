## 사용자

### 로그인 요청

**Sub URI**

/users/signin

**HTTP Method**

POST

**Request Parameters**

> Type: JSON

| 이름     | 타입   | 비고     |
| -------- | ------ | -------- |
| id       | String | 아이디   |
| password | String | 패스워드 |

**Request Sample**

13.209.166.210:3000/users/signin

> HTTP Body

```json
{
    "id": "asdf",
    "password": "fdas"
}
```

**Response**

> Type: JSON
>
> Success Status Code: 200
---
### 회원가입 요청

**Sub URI**

/users/signup

**HTTP Method**

POST

**Request Parameters**

> Type: JSON

| 이름     | 타입   | 비고     |
| -------- | ------ | -------- |
| id       | String | 아이디   |
| password | String | 비밀번호 |
| nickname | String | 닉네임   |

**Request Sample**

13.209.166.210:3000/users/signup

> HTTP Body

```json
{
    "id": "asdf",
    "password": "fdas",
    "nickname": "presto"
}
```

**Response**

> Type: JSON
>
> Success Status Code: 201
---
### 닉네임 가져오기

**Sub URI**

/users/nickname/:id

**HTTP Method**

GET

**Request Parameters**

| 이름 | 타입   | 비고   |
| ---- | ------ | ------ |
| id   | String | 아이디 |

**Request Sample**

13.209.166.210:3000/users/nickname/asdf

**Response**

> Type: JSON
>
> Success Status Code: 200

- JSON 객체

| Key      | Value Type | 비고   |
| -------- | ---------- | ------ |
| nickname | String     | 닉네임 |

**Response Sample**

```json
{
    "nickname": "presto"
}
```
---
### 닉네임 설정하기

**Sub URI**

/users/nickname

**HTTP Method**

POST

**Request Parameters**

> Type: JSON

| 이름     | 타입   | 비고   |
| -------- | ------ | ------ |
| id       | String | 아이디 |
| nickname | String | 닉네임 |

**Request Sample**

13.209.166.210:3000/users/nickname

> HTTP Body

```json
{
    "id": "asdf",
    "nickname": "presto"
}
```

**Response**

> Type: JSON
>
> Success Status Code: 201

- JSON 객체

| Key      | Value Type | 비고   |
| -------- | ---------- | ------ |
| nickname | String     | 닉네임 |

**Response Sample**

```json
{
    "nickname": "presto"
}
```
