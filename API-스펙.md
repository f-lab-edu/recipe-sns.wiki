<details>
  <summary>
    <h2>
        이미지 API
    </h2>
  </summary>
  <img src="https://velog.velcdn.com/images/kimbro97/post/5eedfe10-6ae5-4294-a559-64c12ed1c848/image.png" />
</details>

## 회원 API



## 게시물 API

### 게시물 리스트 조회 API
GET /posts
#### Response Body
#### HTTP 200
| 속성 | 타입 | 설명 |
|-------|-------|-------|
| posts   | Array(Obejct)   | 게시물 리스트 배열 |

posts: array(object)
| 속성 | 타입 | 설명 |
|-------|-------|-------|
|id   | long   | 게시물 id 값 |
| food Name   |String   | 음식 이름 |
| foodSize   | Integer   | 1회 제공량 |
| carbohydrate   | double   | 탄수화물량 |
| protein   | double   | 단백질량 |
| fat   | double   | 지방량 |
| calorie   | double   | 칼로리 |

## 음식 API

### 음식 리스트 조회 API
GET /foods
#### Query Parameters
| 속성 | 타입 | 설명 |
|-------|-------|-------|
| name   | String   | 음식 이름  |
#### Response Body
#### HTTP 200
| 속성 | 타입 | 설명 |
|-------|-------|-------|
| foods   | Array(Obejct)   | 음식 리스트 배열 |

foods: array(object)
| 속성 | 타입 | 설명 |
|-------|-------|-------|
|id   | long   | 음식 id 값 |
| foodName   |String   | 음식 이름 |
| foodSize   | Integer   | 1회 제공량 |
| carbohydrate   | double   | 탄수화물량 |
| protein   | double   | 단백질량 |
| fat   | double   | 지방량 |
| calorie   | double   | 칼로리 |