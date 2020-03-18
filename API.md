## 로그인
- 로그인
  - url : `/login`
  - method : POST
  - request : 로그인 정보 전달 
  - response : 

## 할일
- 특정기간의 할일 미리보기
  - url : `/todo?from=&to=`
  - method : GET
  - request : 
  - response : 할일id, 날짜, 할일내용, 완료유무
- 할일 자세히 보기
  - url : `/todo/{todoid}`
  - method : GET
  - request : 
  - response : 할일id, 할일이름, 할일내용, 날짜, 반복유무, 반복단위, 시작날짜, 끝날짜, 주단위 요일, 월단위 일자, 완료유무
- 할일 생성
  - url : `/todo/write`
  - method : POST
  - request : 할일이름, 할일내용, 날짜, 반복유무, 반복단위, 시작날짜, 끝날짜, 주단위 요일, 월단위 일자, 완료유무
  - response : 
- 할일 수정
  - url : `/todo/{todoid}`
  - method : PUT
  - request : 할일이름, 할일내용, 날짜, 반복유무, 반복단위, 시작날짜, 끝날짜, 주단위 요일, 월단위 일자, 완료유무
  - response : 
- 할일 삭제
  - url : `/todo/{todoid}`
  - method : DELETE
  - request : 
  - response : 

## 회고
- 특정기간의 회고 보기
  - url : `/reviews?from=&to=`
  - method : GET
  - request : 
  - response : 회고id, 날짜, 회고내용, 이모티콘
- 회고 작성
  - url : `/review/write`
  - method : POST
  - request : 날짜, 회고 내용, 이모티콘
  - response : 
- 회고 수정
  - url : `/review/{reviewid}`
  - method : PUT
  - request : 날짜, 회고 내용, 이모티콘
  - response : 

## 통계
- 특정 날짜기간 통계 보기
  - url : `/statistic/{userid}?from=&to=`
  - method : GET
  - request : 
  - response : 통계 데이터

## 설정
- 사용자 설정값 보기
  - url : `/setting/{userid}`
  - method : GET
  - request : 
  - response : 사용자 설정값
- 사용자 설정값 수정
  - url : `/setting/{userid}`
  - method : PUT
  - request : 수정한 설정값
  - response : 