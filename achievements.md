## 도전과제

### 전체 도전과제 목록 가져오기

**Sub URI**

/achievements

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/achievements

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

  - `Achievement` 타입

  | Key     | Value Type | 비고                                                         |
  | ------- | ---------- | ------------------------------------------------------------ |
  | section | *Language* | 도전과제 섹션                                                |
  | item    | *Language* | 도전과제 달성 보상 아이템                                    |
  | type    | String     | 도전과제 달성 보상 아이템의 타입<br />ex) music / gear / note / gallery / comment / plate |
  | level   | Int        | 도전과제 섹션 내에서의 단계                                  |

| Key          | Value Type      | 비고             |
| ------------ | --------------- | ---------------- |
| achievements | [*Achievement*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "achievements": [
        {
            "type": "music",
            "section": {
                "english": "Play Count",
                "korean": "플레이 카운트"
            },
            "level": 1,
            "item": {
                "english": "Syriana"
            }
        },
        {
            "type": "music",
            "section": {
                "english": "Play Count",
                "korean": "플레이 카운트"
            },
            "level": 2,
            "item": {
                "english": "OPEN FIRE"
            }
        },
        {
            "type": "music",
            "section": {
                "english": "Play Count",
                "korean": "플레이 카운트"
            },
            "level": 3,
            "item": {
                "english": "Don't Die"
            }
        }
    ]
}
```
---
### 보상 종류별 도전과제 목록 가져오기

**Sub URI**

/achievements/:type

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/achievements/plate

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

  - `Achievement` 타입

  | Key     | Value Type | 비고                                                         |
  | ------- | ---------- | ------------------------------------------------------------ |
  | section | *Language* | 도전과제 섹션                                                |
  | item    | *Language* | 도전과제 달성 보상 아이템                                    |
  | type    | String     | 도전과제 달성 보상 아이템의 타입<br />ex) music / gear / note / gallery / comment / plate |
  | level   | Int        | 도전과제 섹션 내에서의 단계                                  |

| Key          | Value Type      | 비고             |
| ------------ | --------------- | ---------------- |
| achievements | [*Achievement*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "achievements": [
        {
            "type": "plate",
            "section": {
                "english": "Play Count",
                "korean": "플레이 카운트"
            },
            "level": 7,
            "item": {
                "english": "NB RED"
            }
        },
        {
            "type": "plate",
            "section": {
                "english": "Play Count",
                "korean": "플레이 카운트"
            },
            "level": 10,
            "item": {
                "english": "Out Law"
            }
        },
        {
            "type": "plate",
            "section": {
                "english": "Player Level",
                "korean": "플레이어 레벨"
            },
            "level": 7,
            "item": {
                "english": "SIN"
            }
        }
    ]
}
```
