## 팁

### 전체 팁 목록 가져오기

**Sub URI**

/tips

**HTTP Method**

GET

**Request Parameters**

없음

**Request Sample**

13.209.166.210:3000/tips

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

  - `Tip` 타입

  | Key   | Value Type | 비고    |
  | ----- | ---------- | ------- |
  | title | *Language* | 팁 내용 |

| Key  | Value Type | 비고             |
| ---- | ---------- | ---------------- |
| tips | [*Tip*]    | JSON 객체의 배열 |

**Response Sample**

```json
{
    "tips": [
        {
            "title": {
                "english": "Each music's speed settings are saved separately.",
                "korean": "각 곡마다 설정했던 배속이 따로 저장됩니다."
            }
        },
        {
            "title": {
                "english": "ANALOG NOTE can be played by rotating the stick or holding it to one side.",
                "korean": "아날로그 노트는 스틱을 돌리거나 한쪽 방향으로 입력을 유지하여 연주 가능합니다."
            }
        }
    ]
}
```
