## 음악

### 전체 음악 목록 가져오기

**Sub URI**

/songs

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/songs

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

  - `Button` 타입

  | Key     | Value Type | 비고                      |
  | ------- | ---------- | ------------------------- |
  | normal  | Int        | 노멀 난이도, Default: 0   |
  | hard    | Int        | 하드 난이도, Default: 0   |
  | maximum | Int        | 맥시멈 난이도, Default: 0 |

  - `Song` 타입

  | Key       | Value Type | 비고                                                         |
  | --------- | ---------- | ------------------------------------------------------------ |
  | series    | String     | 시리즈<br />ex) respect / trilogy / ce / bs / technika1 / ... |
  | title     | *Language* | 곡명                                                         |
  | composer  | String     | 작곡가                                                       |
  | bpm       | Int        | BPM, 변속곡의 경우 최저 BPM                                  |
  | subBpm    | Int?       | 변속곡의 경우 최고 BPM, Optional                             |
  | button4   | *Button*   | 4버튼 난이도                                                 |
  | button5   | *Button*   | 5버튼 난이도                                                 |
  | button6   | *Button*   | 6버튼 난이도                                                 |
  | button8   | *Button*   | 8버튼 난이도                                                 |
  | lowercase | *Language* | 정렬을 위해 곡명을 소문자로 변환한 값<br />korean의 경우 한글의 오름차순 정렬에 따라 임의의 숫자가 할당됨 |

| Key   | Value Type | 비고             |
| ----- | ---------- | ---------------- |
| songs | [*Song*]   | JSON 객체의 배열 |

**Response Sample**

```json
{
    "songs": [
        {
            "series": "ce",
            "title": {
                "english": "Here in the Moment ~Extended Mix~"
            },
            "composer": "Ruby Tuesday",
            "bpm": 115,
            "button4": {
                "normal": 4,
                "hard": 6,
                "maximum": 9
            },
            "button5": {
                "normal": 5,
                "hard": 8,
                "maximum": 11
            },
            "button6": {
                "normal": 6,
                "hard": 9,
                "maximum": 12
            },
            "button8": {
                "normal": 5,
                "hard": 8,
                "maximum": 11
            },
            "lowercase": {
                "english": "here in the moment ~extended mix~",
                "korean": "here in the moment ~extended mix~"
            }
        },
        {
            "series": "ce",
            "title": {
                "english": "Come to me",
                "korean": "내게로 와"
            },
            "composer": "CLAZZIQUAI",
            "bpm": 125,
            "button4": {
                "normal": 3,
                "hard": 5,
                "maximum": 8
            },
            "button5": {
                "normal": 4,
                "hard": 0,
                "maximum": 8
            },
            "button6": {
                "normal": 2,
                "hard": 7,
                "maximum": 9
            },
            "button8": {
                "normal": 4,
                "hard": 8,
                "maximum": 12
            },
            "lowercase": {
                "english": "come to me",
                "korean": "003"
            }
        }
    ]
}
```
---
### 시리즈별 음악 목록 가져오기

**Sub URI**

/songs/:series

**HTTP Method**

GET

**Request Parameters**

| 이름   | 타입   | 비고   |
| ------ | ------ | ------ |
| series | String | 시리즈 |

**Request Sample**

13.209.166.210:3000/songs/respect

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

  - `Button` 타입

  | Key     | Value Type | 비고                      |
  | ------- | ---------- | ------------------------- |
  | normal  | Int        | 노멀 난이도, Default: 0   |
  | hard    | Int        | 하드 난이도, Default: 0   |
  | maximum | Int        | 맥시멈 난이도, Default: 0 |

  - `Song` 타입

  | Key       | Value Type | 비고                                                         |
  | --------- | ---------- | ------------------------------------------------------------ |
  | series    | String     | 시리즈<br />ex) respect / trilogy / ce / bs / technika1 / ... |
  | title     | *Language* | 곡명                                                         |
  | composer  | String     | 작곡가                                                       |
  | bpm       | Int        | BPM, 변속곡의 경우 최저 BPM                                  |
  | subBpm    | Int?       | 변속곡의 경우 최고 BPM, Optional                             |
  | button4   | *Button*   | 4버튼 난이도                                                 |
  | button5   | *Button*   | 5버튼 난이도                                                 |
  | button6   | *Button*   | 6버튼 난이도                                                 |
  | button8   | *Button*   | 8버튼 난이도                                                 |
  | lowercase | *Language* | 정렬을 위해 곡명을 소문자로 변환한 값<br />korean의 경우 한글의 오름차순 정렬에 따라 임의의 숫자가 할당됨 |

| Key   | Value Type | 비고             |
| ----- | ---------- | ---------------- |
| Songs | [*Song*]   | JSON 객체의 배열 |

**Response Sample**

```json
{
    "songs": [
        {
            "series": "respect",
            "title": {
                "english": "Soar ~Stay With Me~",
                "korean": "비상 ~Stay With Me~"
            },
            "composer": "Mycin.T",
            "bpm": 142,
            "button4": {
                "normal": 4,
                "hard": 7,
                "maximum": 0
            },
            "button5": {
                "normal": 6,
                "hard": 10,
                "maximum": 0
            },
            "button6": {
                "normal": 6,
                "hard": 10,
                "maximum": 11
            },
            "button8": {
                "normal": 7,
                "hard": 11,
                "maximum": 0
            },
            "lowercase": {
                "english": "soar ~stay with me~",
                "korean": "008"
            }
        },
        {
            "series": "respect",
            "title": {
                "english": "2Nite"
            },
            "composer": "ND Lee",
            "bpm": 110,
            "button4": {
                "normal": 4,
                "hard": 6,
                "maximum": 0
            },
            "button5": {
                "normal": 4,
                "hard": 9,
                "maximum": 0
            },
            "button6": {
                "normal": 3,
                "hard": 8,
                "maximum": 0
            },
            "button8": {
                "normal": 4,
                "hard": 8,
                "maximum": 0
            },
            "lowercase": {
                "english": "2nite",
                "korean": "2nite"
            }
        }
    ]
}
```
