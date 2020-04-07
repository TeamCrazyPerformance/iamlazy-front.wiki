## 로그인
- 로그인
  - Oauth 사용   

|                | Detail                        |ETC                          |
|----------------|-------------------------------|-----------------------------|
|URL|/user/login            | Query Parameter type exist             | 
|METHOD          |GET            |            |
|Query Parameter          |type = [kakao\|default]| required = false, only kakao supported |

  - response
  ```json
{
  "id":"39392932",
  "properties":
    {
      "nickname":"nickname"
    },
  "kakao_account":
    {
      "profile_needs_agreement":false
    }
}
  ```


## 할일
- 특정날짜의 할일들 보기
  - url : `/todos?date=yyyy-MM-dd`
  - method : GET
  - response : 
```
{
  [
   {
     userId: Number,
     todoIdx: Number,
     todoTitle : String,
     todoContent : String,
     todoDate : Date,
     repeatableYN : Boolean,
     repeatUnit : Number,
     startDate : Date,
     endDate : Date,
     weekDay : String,
     monthDay : Number,
     finish : Boolean,
    },
   {
     userId: Number,
     todoIdx: Number,
     todoTitle : String,
     todoContent : String,
     todoDate : Date,
     repeatableYN : Boolean,
     repeatUnit : Number,
     startDate : Date,
     endDate : Date,
     weekDay : String,
     monthDay : Number,
     finish : Boolean,
    }
  ]
}
```
- 특정날짜의 할일 추가
  - url : `/todos`
  - method : POST
  - request : 
```
{
  userId: Number,
  todoIdx: Number,
  todoTitle : String,
  todoContent : String,
  todoDate : Date,
  repeatableYN : Boolean,
  repeatUnit : Number,
  startDate : Date,
  endDate : Date,
  weekDay : String,
  monthDay : Number,
  finish : Boolean,
  }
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
  todoTitle : String,
  todoContent : String,
  todoDate : Date,
  repeatableYN : Boolean,
  repeatUnit : Number,
  startDate : Date,
  endDate : Date,
  weekDay : String,
  monthDay : Number,
  finish : Boolean,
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
  todoTitle : String,
  todoContent : String,
  todoDate : Date,
  repeatableYN : Boolean,
  repeatUnit : Number,
  startDate : Date,
  endDate : Date,
  weekDay : String,
  monthDay : Number,
  finish : Boolean,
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
  reviewContent : String,
  emoticon : Number,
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
  reviewContent : String,
  emoticon : Number,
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
  reviewContent : String,
  emoticon : Number,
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
  statisticsYN: Boolean,
  achivementYN: Boolean,
  failureYN: Boolean,
}
```