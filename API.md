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

|                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/todos'            |               |     
|METHOD          |GET            |            |
|Query Parameter          |date | required = false, yyyy-MM-dd format, default=today |

  - response : 
```json
[
  {
    "endDate": String, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "finish": boolean,
    "monthDay": number,  //1~31 범위의 정수, 매월 반복이 아니면 null
    "repeatUnit": number,  //반복없음 0, 매일반복 1, 매주반복 7, 매월반복 30
    "startDate": string, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "todoContent": string,
    "todoDate": string, //yyyy-mm-dd 형식의 문자열
    "todoIdx": number,
    "todoTitle": string,
    "weekDay": number, //1~31 범위의 정수, 매월 반복이 아니면 null
  }
]
```
- 특정날짜의 할일 추가
|                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/todos'            |               |      |
|METHOD          |POST            |            |
|Body          | | required = true |
  - request : 
```json
{
    "endDate": String, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "finish": boolean,
    "monthDay": number,  //1~31 범위의 정수, 매월 반복이 아니면 null
    "repeatUnit": number,  //반복없음 0, 매일반복 1, 매주반복 7, 매월반복 30
    "startDate": string, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "todoContent": string,
    "todoDate": string, //yyyy-mm-dd 형식의 문자열
    "todoIdx": number,
    "todoTitle": string,
    "weekDay": number, //1~31 범위의 정수, 매월 반복이 아니면 null
}
```
  - response : 
'''json
{
    todoIdx: number,
}
'''
- 할일 보기
  - url : `/todos/{todoId}`
  - method : GET
  - response : 
```json
{
    "endDate": String, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "finish": boolean,
    "monthDay": number,  //1~31 범위의 정수, 매월 반복이 아니면 null
    "repeatUnit": number,  //반복없음 0, 매일반복 1, 매주반복 7, 매월반복 30
    "startDate": string, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "todoContent": string,
    "todoDate": string, //yyyy-mm-dd 형식의 문자열
    "todoIdx": number,
    "todoTitle": string,
    "weekDay": number, //1~31 범위의 정수, 매월 반복이 아니면 null
}
```
- 할일 수정
  - url : `/todos/{todoid}`
  - method : PUT
  - request : 
```json
{
    "endDate": String, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "finish": boolean,
    "monthDay": number,  //1~31 범위의 정수, 매월 반복이 아니면 null
    "repeatUnit": number,  //반복없음 0, 매일반복 1, 매주반복 7, 매월반복 30
    "startDate": string, //yyyy-mm-dd 형식의 문자열, 매일 반복이 아니면 null
    "todoContent": string,
    "todoDate": string, //yyyy-mm-dd 형식의 문자열
    "todoIdx": number,
    "todoTitle": string,
    "weekDay": number, //1~31 범위의 정수, 매월 반복이 아니면 null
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