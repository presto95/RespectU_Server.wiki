## 미션

전체 미션 목록 가져오기

**Sub URI**

/missions

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/missions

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

  - `Stage` 타입

  | Key        | Value Type | 비고                                                         |
  | ---------- | ---------- | ------------------------------------------------------------ |
  | button     | String     | 버튼<br />ex) 4b / 5b / 6b / 8b / xb / tb                    |
  | difficulty | String     | 난이도<br />ex) normal / hard / maximum / special / xb / redesign |
  | title      | *Language* | 곡명                                                         |

  - `Mission` 타입

  | Key      | Value Type | 비고                                       |
  | -------- | ---------- | ------------------------------------------ |
  | series   | String     | 시리즈                                     |
  | section  | String     | 미션 섹션                                  |
  | title    | String     | 미션 제목                                  |
  | score    | Int        | 미션 성공을 위한 점수 조건, Default: 0     |
  | fever    | Int        | 미션 성공을 위한 피버 조건, Default: 0     |
  | combo    | Int        | 미션 성공을 위한 콤보 조건, Default: 0     |
  | rate     | Int        | 미션 성공을 위한 정확도 조건, Default: 0   |
  | break    | Int        | 미션 성공을 위한 BREAK 수 조건, Default: 0 |
  | stage1   | *Stage*?   | 1스테이지, Optional                        |
  | stage2   | *Stage*?   | 2스테이지, Optional                        |
  | stage3   | *Stage*?   | 3스테이지, Optional                        |
  | stage4   | *Stage*?   | 4스테이지, Optional                        |
  | stage5   | *Stage*?   | 5스테이지, Optional                        |
  | stage6   | *Stage*?   | 6스테이지, Optional                        |
  | effector | String     | 이펙터                                     |
  | reward   | String     | 미션 성공 보상                             |

| Key      | Value Type  | 비고             |
| -------- | ----------- | ---------------- |
| missions | [*Mission*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "missions": [
        {
            "score": 400000,
            "fever": 0,
            "combo": 0,
            "rate": 0,
            "break": 0,
            "effector": "Fever-Manual",
            "series": "respect",
            "section": "Departure",
            "title": "Restarting Line",
            "reward": {
                "english": "Music : Only for you"
            },
            "stage1": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "Ask to Wind",
                    "korean": "바람에게 부탁해"
                }
            },
            "stage2": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "Only for you"
                }
            }
        },
        {
            "score": 2000000,
            "fever": 5,
            "combo": 10000,
            "rate": 97,
            "break": 50,
            "effector": "Fever-Manual",
            "series": "respect",
            "section": "Destination",
            "title": "RESPECT FOR PLAYERS",
            "reward": {
                "english": "Plate : BlackCat"
            },
            "stage1": {
                "difficulty": "maximum",
                "button": "4b",
                "title": {
                    "english": "BlythE"
                }
            },
            "stage2": {
                "difficulty": "maximum",
                "button": "5b",
                "title": {
                    "english": "Seeker"
                }
            },
            "stage3": {
                "difficulty": "maximum",
                "button": "6b",
                "title": {
                    "english": "Remains Of Doom"
                }
            },
            "stage4": {
                "difficulty": "maximum",
                "button": "8b",
                "title": {
                    "english": "HAMSIN"
                }
            },
            "stage5": {
                "difficulty": "maximum",
                "button": "8b",
                "title": {
                    "english": "Nightmare"
                }
            },
            "stage6": {
                "difficulty": "special",
                "button": "xb",
                "title": {
                    "english": "We're All Gonna Die"
                }
            }
        }
    ]
}
```
---
### 시리즈별 미션 목록 가져오기

**Sub URI**

/missions/:series

**HTTP Method**

GET

**Request Parameters**

| 이름   | 타입   | 비고                                                     |
| ------ | ------ | -------------------------------------------------------- |
| series | String | 시리즈<br />ex) respect / portable1 / trilogy / ce / ... |

**Request Sample**

13.209.166.210:3000/missions/respect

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

  - `Stage` 타입

  | Key        | Value Type | 비고                                                         |
  | ---------- | ---------- | ------------------------------------------------------------ |
  | button     | String     | 버튼<br />ex) 4b / 5b / 6b / 8b / xb / tb                    |
  | difficulty | String     | 난이도<br />ex) normal / hard / maximum / special / xb / redesign |
  | title      | *Language* | 곡명                                                         |

  - `Mission` 타입

  | Key      | Value Type | 비고                                       |
  | -------- | ---------- | ------------------------------------------ |
  | series   | String     | 시리즈                                     |
  | section  | String     | 미션 섹션                                  |
  | title    | String     | 미션 제목                                  |
  | score    | Int        | 미션 성공을 위한 점수 조건, Default: 0     |
  | fever    | Int        | 미션 성공을 위한 피버 조건, Default: 0     |
  | combo    | Int        | 미션 성공을 위한 콤보 조건, Default: 0     |
  | rate     | Int        | 미션 성공을 위한 정확도 조건, Default: 0   |
  | break    | Int        | 미션 성공을 위한 BREAK 수 조건, Default: 0 |
  | stage1   | *Stage*?   | 1스테이지, Optional                        |
  | stage2   | *Stage*?   | 2스테이지, Optional                        |
  | stage3   | *Stage*?   | 3스테이지, Optional                        |
  | stage4   | *Stage*?   | 4스테이지, Optional                        |
  | stage5   | *Stage*?   | 5스테이지, Optional                        |
  | stage6   | *Stage*?   | 6스테이지, Optional                        |
  | effector | String     | 이펙터                                     |
  | reward   | String     | 미션 성공 보상                             |

| Key      | Value Type  | 비고             |
| -------- | ----------- | ---------------- |
| missions | [*Mission*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "missions": [
        {
            "score": 400000,
            "fever": 0,
            "combo": 0,
            "rate": 0,
            "break": 0,
            "effector": "Fever-Manual",
            "series": "respect",
            "section": "Departure",
            "title": "Restarting Line",
            "reward": {
                "english": "Music : Only for you"
            },
            "stage1": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "Ask to Wind",
                    "korean": "바람에게 부탁해"
                }
            },
            "stage2": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "Only for you"
                }
            }
        },
        {
            "score": 0,
            "fever": 0,
            "combo": 0,
            "rate": 85,
            "break": 0,
            "effector": "Fever Off",
            "series": "respect",
            "section": "Departure",
            "title": "Mighty Fine Morning",
            "reward": {
                "english": "Plate : Every Morning",
                "korean": "Plate : 아침형 인간"
            },
            "stage1": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "Every Morning",
                    "korean": "아침형 인간"
                }
            },
            "stage2": {
                "difficulty": "normal",
                "button": "4b",
                "title": {
                    "english": "HeartBeat",
                    "korean": "설레임"
                }
            }
        }
    ]
}
```
