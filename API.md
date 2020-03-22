## 로그인
- 로그인
  - Oauth 사용

## 할일
- 특정날짜의 할일들 보기
  - url : `/todos?date=`
  - method : GET
  - request : 
  - response : {
      todoId: Number,
    }
- 할일 보기
  - url : `/todos/{todoid}`
  - method : GET
  - request : 
  - response : {
      todoTitle : String,
      todoContent : String,
      todoDate : Date,
      repeatableYN : Number,
      repeatUnit : Number,
      startDate : Date,
      endDate : Date,
      weekDay : String,
      monthDay : Number,
      finish : Number,
    }
- 할일 생성
  - url : `/todos/write`
  - method : POST
  - request : {
      todoTitle : String,
      todoContent : String,
      todoDate : Date,
      repeatableYN : Number,
      repeatUnit : Number,
      startDate : Date,
      endDate : Date,
      weekDay : String,
      monthDay : Number,
      finish : Number,
    }
  - response : 
- 할일 수정
  - url : `/todos/{todoid}`
  - method : PUT
  - request : {
      todoTitle : String,
      todoContent : String,
      todoDate : Date,
      repeatableYN : Number,
      repeatUnit : Number,
      startDate : Date,
      endDate : Date,
      weekDay : String,
      monthDay : Number,
      finish : Number,
    }
  - response : 
- 할일 삭제
  - url : `/todos/{todoid}`
  - method : DELETE
  - request : 
  - response : 

## 회고
- 회고 보기
  - url : `/review?date=`
  - method : GET
  - request : 
  - response : {
      reviewContent : String,
      emoticon : Number,
    }
- 회고 작성
  - url : `/review?date=`
  - method : POST
  - request : {
      reviewContent : String,
      emoticon : Number,
    }
  - response : 
- 회고 수정
  - url : `/review?date=`
  - method : PUT
  - request : {
      reviewContent : String,
      emoticon : Number,
    }
  - response : 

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
  - request : 
  - response : {
      stasYN : Number,
      achiveYN : Number,
      failYN : Number,
    }
- 사용자 설정값 수정
  - url : `/setting`
  - method : PUT
  - request : {
      stasYN : Number,
      achiveYN : Number,
      failYN : Number,
    }
  - response : 