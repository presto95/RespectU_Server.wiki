## 버전

### 버전 정보 가져오기

**Sub URI**

/version

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/version

**Response**

> Type: JSON
>
> Success Status Code: 200

- JSON 객체

| Key           | Value Type | 비고                   |
| ------------- | ---------- | ---------------------- |
| clientVersion | String     | RespectU (iOS) 버전    |
| serverVersion | String     | RespectU (Server) 버전 |
| gameVersion   | String     | DJMAX RESPECT 버전     |

**Response Sample**

```json
{
    "clientVersion": "1.00",
    "serverVersion": "1.00",
    "gameVersion": "1.17"
}
```