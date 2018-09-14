## 랭킹

### 랭킹 정보 가져오기

**Sub URI**

/rankings

**HTTP Method**

GET

**Request Parameters**

없음

**Requeset Sample**

13.209.166.210:3000/rankings

**Response**

> Type: JSON
>
> Success Status Code: 200

- JSON 객체

  - `Ranking` 타입

  | Key      | Value Type | 비고                 |
  | -------- | ---------- | -------------------- |
  | id       | String     | 아이디               |
  | nickname | String     | 닉네임               |
  | button4  | Double     | 4버튼 총 스킬 포인트 |
  | button5  | Double     | 5버튼 총 스킬 포인트 |
  | button6  | Double     | 6버튼 총 스킬 포인트 |
  | button8  | Double     | 8버튼 총 스킬 포인트 |

| Key      | Value Type  | 비고             |
| -------- | ----------- | ---------------- |
| rankings | [*Ranking*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "rankings": [
        {
            "id": "asdf",
            "nickname": "fdsa",
            "button4": 8701.37,
            "button5": 9128.640000000001,
            "button6": 9329.679999999997,
            "button8": 8843.980000000001
        }
    ]
}
```

---

### 랭킹 정보 업로드하기

**Sub URI**

/rankings

**HTTP Method**

POST

**Request Parameters**

> Type: JSON

| Key      | Value Type | 비고                 |
| -------- | ---------- | -------------------- |
| id       | String     | 아이디               |
| nickname | String     | 닉네임               |
| button4  | Double     | 4버튼 총 스킬 포인트 |
| button5  | Double     | 5버튼 총 스킬 포인트 |
| button6  | Double     | 6버튼 총 스킬 포인트 |
| button8  | Double     | 8버튼 총 스킬 포인트 |

**Request Sample**

13.209.166.210:3000/rankings

> HTTP Body

```json
 {
     "id": "asdf",
     "nickname": "fdsa",
     "button4": 8701.37,
     "button5": 9128.640000000001,
     "button6": 9329.679999999997,
     "button8": 8843.980000000001
 }
```

**Response**

> Success Status Code: 201