## 로그인
- 로그인
  - Oauth 사용   

|                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/oauth2/callback/{registrationId}'            | registrationId = kakao (only support)             | 
|METHOD          |GET            |            |
|Query Parameter          |redirect_uri | required = false, only authenticated url is allowed |

  - response
  ```json
302, redirected : location(query parameter of jwtToken)
  ```



## 할일
- 특정날짜의 할일들 보기
  - |                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/todos'            |               | 
|METHOD          |GET            |            |
|Query Parameter          |date | required = false, yyyy-MM-dd format, default=today |

  - response : 
```json
[
  {
    "endDate": "2020-04-20T16:48:08.523Z",
    "finish": true,
    "monthDay": 0,
    "repeatUnit": 0,
    "repeatableYN": true,
    "startDate": "2020-04-20T16:48:08.523Z",
    "todoContent": "string",
    "todoDate": "2020-04-20T16:48:08.523Z",
    "todoIdx": 0,
    "todoTitle": "string",
    "userId": 0,
    "weekDay": "string"
  }
]
```
- 특정날짜의 할일 추가
  - |                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/todos'            |               | 
|METHOD          |POST            |            |
|Body          | | required = true |
```
{
  userId: Number,
  todoIdx: Number,
  todoTitle: String,
  todoContent: String,
  todoDate: Date,
  repeatableYN: Boolean,
  repeatUnit: Number,
  startDate: Date,
  endDate: Date,
  weekDay: String,
  monthDay: Number,
  finish: Boolean,
}
```
- 할일 보기
  - url : `/todos/{todoId}`
  - method : GET
  - response : 
```
{
  userId: Number,
  todoIdx: Number,
  todoTitle: String,
  todoContent: String,
  todoDate: Date,
  repeatableYN: Boolean,
  repeatUnit: Number,
  startDate: Date,
  endDate: Date,
  weekDay: String,
  monthDay: Number,
  finish: Boolean,
}
```
- 할일 수정
  - url : `/todos/{todoid}`
  - method : PUT
  - request : 
```
{
  userId: Number,
  todoIdx: Number,
  todoTitle: String,
  todoContent: String,
  todoDate: Date,
  repeatableYN: Boolean,
  repeatUnit: Number,
  startDate: Date,
  endDate: Date,
  weekDay: String,
  monthDay: Number,
  finish: Boolean,
}
```
- 할일 삭제
  - url : `/todos/{todoid}`
  - method : DELETE

## 회고
- 회고 보기
  - url : `/reviews?date=yyyy-MM-dd`
  - method : GET
  - response : 
```
{
  userId: Number,
  reviewDate: String,
  reviewContent: String,
  emoticon: Number,
}
```
- 회고 작성
  - url : `/reviews?date=yyyy-MM-dd`
  - method : POST
  - request :
```
{
  userId: Number,
  reviewDate: String,
  reviewContent: String,
  emoticon: Number,
}
```
- 회고 수정
  - url : `/reviews?date=yyyy-MM-dd`
  - method : PUT
  - request : 
```
{
  userId: Number,
  reviewDate: String,
  reviewContent: String,
  emoticon: Number,
}
```

## 통계
- 특정 날짜기간 통계 보기
  - url : `/statistic?from=&to=`
  - method : GET
  - request : 
  - response : 통계 데이터

## 설정
- 사용자 설정값 보기
  - url : `/setting`
  - method : GET
  - response : 
```
{
  userId: Number,
  statisticsYN: Boolean,
  achivementYN: Boolean,
  failureYN: Boolean,
}
```
- 사용자 설정값 수정
  - url : `/setting`
  - method : PUT
  - request : 
```
{
  userId: Number,
  statisticsYN: Boolean,
  achivementYN: Boolean,
  failureYN: Boolean,
}
```