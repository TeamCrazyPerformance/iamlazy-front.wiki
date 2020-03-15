## 로그인
- 로그인
  - url : `/login`
  - method : POST
  - request : 로그인 정보 전달 
  - response : 

## 할일
- 특정기간의 할일 보기
  - url : `/todo/from=&to=`
  - method : GET
  - request : 
  - response : 회고,할일 데이터
- 할일 생성
  - url : `/todo`
  - method : POST
  - request : 제목, 날짜, 반복유무, 반복기간, 완료유무, 내용
  - response : 
- 할일 수정
  - url : `/todo/{todoid}`
  - method : PUT
  - request : 제목, 날짜, 반복유무, 반복기간, 완료유무, 내용
  - response : 
- 할일 삭제
  - url : `/todo/{todoid}`
  - method : DELETE
  - request : 
  - response : 

## 회고
- 특정기간의 회고 보기
  - url : `/review/from=&to=`
  - method : GET
  - request : 
  - response : 회고,할일 데이터
- 회고 작성
  - url : `/review`
  - method : POST
  - request : 사용자 id, 날짜, 회고 내용, 이모티콘
  - response : 
- 회고 수정
  - url : `/review/{reviewid}`
  - method : PUT
  - request : 회고 id, 날짜, 회고 내용, 이모티콘
  - response : 

## 통계
- 단위기간 통계 보기
  - url : `/statistic?unit=`
  - method : GET
  - request : 단위기간
  - response : 통계 데이터
- 특정 날짜기간 통계 보기
  - url : `/statistic?from=&to=`
  - method : GET
  - request : 특정 날짜기간
  - response : 통계 데이터

## 설정
- 사용자 설정값 보기
  - url : `/setting`
  - method : GET
  - request : 
  - response : 사용자 설정값
- 사용자 설정값 수정
  - url : `/setting`
  - method : PUT
  - request : 수정한 설정값
  - response : 