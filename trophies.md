## 트로피

### 전체 트로피 목록 가져오기

**Sub URI**

/trophies

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/trophies

**Response**

> Type: JSON
>
> Success Status Code: 200

- JSON 객체

  - `Language` 타입

  | Key     | Value Type | 비고                                |
  | ------- | ---------- | ----------------------------------- |
  | english | String     | 영문                                |
  | korean  | String?    | english를 한국어로 지역화, Optional |

  - `Trophy` 타입

  | Key     | Value Type | 비고                                                         |
  | ------- | ---------- | ------------------------------------------------------------ |
  | rating  | String     | 트로피 등급<br />ex) platinum / gold / silver / bronze       |
  | series  | String     | 시리즈                                                       |
  | image   | String     | 이미지 파일 이름, 클라이언트에서 서버로 이미지를 요청하고 저장하는데 사용되는 값 |
  | title   | *Language* | 트로피 제목                                                  |
  | content | *Language* | 트로피 설명                                                  |

| Key      | Value Type | 비고             |
| -------- | ---------- | ---------------- |
| trophies | [*Trophy*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "trophies": [
        {
            "series": "respect",
            "rating": "platinum",
            "image": "respect1",
            "title": {
                "english": "RESPECT You"
            },
            "content": {
                "english": "Collected all DJMAX RESPECT Trophies.",
                "korean": "모든 트로피를 획득했다."
            }
        },
        {
            "series": "respect",
            "rating": "gold",
            "image": "respect2",
            "title": {
                "english": "DJMAX GRAND MASTER",
                "korean": "디맥 그랜드 마스터"
            },
            "content": {
                "english": "You have reached Level 99.",
                "korean": "레벨 99를 달성했다."
            }
        }
    ]
}
```
---
### 시리즈별 트로피 목록 가져오기

**Sub URI**

/trophies/:series

**HTTP Method**

GET

**Request Parameters**

| 이름   | 타입   | 비고   |
| ------ | ------ | ------ |
| series | String | 시리즈 |

**Request Sample**

13.209.166.210:3000/trophies/trilogy

**Response**

> Type: JSON
>
> Success Status Code: 200

- JSON 객체

  - `Language` 타입

  | Key     | Value Type | 비고                                |
  | ------- | ---------- | ----------------------------------- |
  | english | String     | 영문                                |
  | korean  | String?    | english를 한국어로 지역화, Optional |

  - `Trophy` 타입

  | Key     | Value Type | 비고                                                         |
  | ------- | ---------- | ------------------------------------------------------------ |
  | rating  | String     | 트로피 등급<br />ex) platinum / gold / silver / bronze       |
  | series  | String     | 시리즈                                                       |
  | image   | String     | 이미지 파일 이름, 클라이언트에서 서버로 이미지를 요청하고 저장하는데 사용되는 값 |
  | title   | *Language* | 트로피 제목                                                  |
  | content | *Language* | 트로피 설명                                                  |

| Key      | Value Type | 비고             |
| -------- | ---------- | ---------------- |
| trophies | [*Trophy*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "trophies": [
        {
            "series": "trilogy",
            "rating": "gold",
            "image": "trilogy1",
            "title": {
                "english": "Where Did You Come From...?",
                "korean": "당신은 대체..."
            },
            "content": {
                "english": "Cleared all TRILOGY songs in S Rank.",
                "korean": "TRILOGY 곡을 모두 S랭크로 클리어했다."
            }
        },
        {
            "series": "trilogy",
            "rating": "silver",
            "image": "trilogy2",
            "title": {
                "english": "That's Gotta be My Girlfriend!",
                "korean": "제 여자친구가 확실합니다!"
            },
            "content": {
                "english": "Cleared \"Someday\" in MAX COMBO.",
                "korean": "\"Someday\"를 MAX COMBO로 클리어했다."
            }
        }
    ]
}
```
