## 성과 기록

### 성과 기록 정보 가져오기

**Sub URI**

/records/:id

**HTTP Method**

GET

**Request Parameters**

> Type: JSON

| 이름 | 타입   | 비고   |
| ---- | ------ | ------ |
| id   | String | 아이디 |

**Request Sample**

13.209.166.210:3000/records/asdf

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

  - `Difficulty` 타입

  | Key  | Value Type | 비고                                     |
  | ---- | ---------- | ---------------------------------------- |
  | rank | String     | 랭크, Default: ""<br />ex) S / A / B / C |
  | rate | Double     | 정확도, Default: 0<br />0 <= x <= 100    |
  | note | String     | 비고, Default: ""<br />ex) MC / PP       |

  - `Button` 타입

  | Key                  | Value Type   | 비고                                                   |
  | -------------------- | ------------ | ------------------------------------------------------ |
  | normal               | *Difficulty* | 노멀 난이도 성과 기록                                  |
  | hard                 | *Difficulty* | 하드 난이도 성과 기록                                  |
  | maximum              | *Difficulty* | 맥시멈 난이도 성과 기록                                |
  | skillPoint           | Double       | 해당 버튼에서의 스킬 포인트                            |
  | skillPointDifficulty | String       | 해당 버튼에서의 스킬 포인트가 계산된 난이도            |
  | skillPointNote       | String       | 해당 버튼에서의 스킬 포인트를 계산하는데 사용한 비고   |
  | skillPointRate       | Double       | 해당 버튼에서의 스킬 포인트를 계산하는데 사용한 정확도 |

  - `Record` 타입

  | Key     | Value Type | 비고                 |
  | :------ | ---------- | -------------------- |
  | series  | String     | 시리즈               |
  | title   | *Language* | 곡명                 |
  | button4 | *Button*   | 4버튼 성과 기록 정보 |
  | button5 | *Button*   | 5버튼 성과 기록 정보 |
  | button6 | *Button*   | 6버튼 성과 기록 정보 |
  | button8 | *Button*   | 8버튼 성과 기록 정보 |

| Key     | Value Type | 비고             |
| ------- | ---------- | ---------------- |
| id      | String     | 아이디           |
| records | [*Record*] | JSON 객체의 배열 |

**Response Sample**

```json
{
    "id": "asdf",
    "records": [
        {
            "series": "ce",
            "title": {
                "english": "Here in the Moment ~Extended Mix~"
            },
            "button4": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button6": {
                "skillPoint": 176.04,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.92,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.92,
                    "note": "MC"
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button8": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button5": {
                "skillPoint": 166.41,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.86,
                "normal": {
                    "rank": "S",
                    "rate": 99.78,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.86,
                    "note": "MC"
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.79,
                    "note": "MC"
                }
            }
        },
        {
            "series": "bs",
            "title": {
                "english": "Airwave ~Extended Mix~"
            },
            "button4": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button6": {
                "skillPoint": 189.07,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.62,
                "normal": {
                    "rank": "S",
                    "rate": 99.99,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.62,
                    "note": "MC"
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.95,
                    "note": "MC"
                }
            },
            "button8": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button5": {
                "skillPoint": 165.43,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "",
                "skillPointRate": 99.2,
                "normal": {
                    "rank": "S",
                    "rate": 99.89,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.2,
                    "note": ""
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.91,
                    "note": "MC"
                }
            }
        }
    ]
}
```

---

### 성과 기록 업로드하기

**Sub URI**

/records

**HTTP Method**

POST

**Request Parameters**

> Type: JSON

- `Language` 타입

  | Key     | Value Type | 비고                                |
  | ------- | ---------- | ----------------------------------- |
  | english | String     | 영문                                |
  | korean  | String?    | english를 한국어로 지역화, Optional |

- `Difficulty` 타입

  | Key  | Value Type | 비고                                     |
  | ---- | ---------- | ---------------------------------------- |
  | rank | String     | 랭크, Default: ""<br />ex) S / A / B / C |
  | rate | Double     | 정확도, Default: 0<br />0 <= x <= 100    |
  | note | String     | 비고, Default: ""<br />ex) MC / PP       |

- `Button` 타입

  | Key                  | Value Type   | 비고                                                   |
  | -------------------- | ------------ | ------------------------------------------------------ |
  | normal               | *Difficulty* | 노멀 난이도 성과 기록                                  |
  | hard                 | *Difficulty* | 하드 난이도 성과 기록                                  |
  | maximum              | *Difficulty* | 맥시멈 난이도 성과 기록                                |
  | skillPoint           | Double       | 해당 버튼에서의 스킬 포인트                            |
  | skillPointDifficulty | String       | 해당 버튼에서의 스킬 포인트가 계산된 난이도            |
  | skillPointNote       | String       | 해당 버튼에서의 스킬 포인트를 계산하는데 사용한 비고   |
  | skillPointRate       | Double       | 해당 버튼에서의 스킬 포인트를 계산하는데 사용한 정확도 |

- `Record` 타입

  | Key     | Value Type | 비고                 |
  | :------ | ---------- | -------------------- |
  | series  | String     | 시리즈               |
  | title   | *Language* | 곡명                 |
  | button4 | *Button*   | 4버튼 성과 기록 정보 |
  | button5 | *Button*   | 5버튼 성과 기록 정보 |
  | button6 | *Button*   | 6버튼 성과 기록 정보 |
  | button8 | *Button*   | 8버튼 성과 기록 정보 |

| 이름    | 타입       | 비고             |
| ------- | ---------- | ---------------- |
| id      | String     | 아이디           |
| records | [*Record*] | JSON 객체의 배열 |

**Request Sample**

13.209.166.210:3000/records

> HTTP Body

```json
{
    "id": "asdf",
    "records": [
        {
            "series": "ce",
            "title": {
                "english": "Here in the Moment ~Extended Mix~"
            },
            "button4": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button6": {
                "skillPoint": 176.04,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.92,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.92,
                    "note": "MC"
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button8": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button5": {
                "skillPoint": 166.41,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.86,
                "normal": {
                    "rank": "S",
                    "rate": 99.78,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.86,
                    "note": "MC"
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.79,
                    "note": "MC"
                }
            }
        },
        {
            "series": "bs",
            "title": {
                "english": "Airwave ~Extended Mix~"
            },
            "button4": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button6": {
                "skillPoint": 189.07,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "MC",
                "skillPointRate": 99.62,
                "normal": {
                    "rank": "S",
                    "rate": 99.99,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.62,
                    "note": "MC"
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.95,
                    "note": "MC"
                }
            },
            "button8": {
                "skillPoint": 0,
                "skillPointDifficulty": "normal",
                "skillPointNote": "",
                "skillPointRate": 0,
                "normal": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "maximum": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                },
                "hard": {
                    "rank": "",
                    "rate": 0,
                    "note": ""
                }
            },
            "button5": {
                "skillPoint": 165.43,
                "skillPointDifficulty": "maximum",
                "skillPointNote": "",
                "skillPointRate": 99.2,
                "normal": {
                    "rank": "S",
                    "rate": 99.89,
                    "note": "MC"
                },
                "maximum": {
                    "rank": "S",
                    "rate": 99.2,
                    "note": ""
                },
                "hard": {
                    "rank": "S",
                    "rate": 99.91,
                    "note": "MC"
                }
            }
        }
    ]
}
```

**Response**

> Type: JSON
>
> Success Status Code: 201
