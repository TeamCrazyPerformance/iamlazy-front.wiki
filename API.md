## 로그인
- 로그인
  - method : POST
  - request : 로그인 정보 전달 
  - response : 사용자 id

## 주간 할일 목록
- 한주간의 회고 보기
  - method : GET
  - request : 사용자 id, 날짜
  - response : 한주간의 회고 데이터
- 한주간의 할일 목록 보기
  - method : GET
  - request : 사용자 id, 날짜
  - response : 한주간의 할일 데이터

## 월간 할일 목록
- 한달간의 회고 보기
  - method : GET
  - request : 사용자 id, 날짜
  - response : 한달간의 회고 데이터
- 한달간의 할일 목록 요청
  - method : GET
  - request : 사용자 id, 날짜
  - response : 한달간의 할일 데이터

## 할일
- 할일 생성
  - method : POST
  - request : 사용자 id, 제목, 날짜, 반복유무, 반복기간, 완료유무, 내용
  - response : 
- 할일 수정
  - method : PUT
  - request : 할일 id, 제목, 날짜, 반복유무, 반복기간, 완료유무, 내용
  - response : 
- 할일 삭제
  - method : DELETE
  - request : 할일 id
  - response : 

## 회고
- 회고 작성
  - method : POST
  - request : 사용자 id, 날짜, 회고 내용, 이모티콘
  - response : 
- 회고 수정
  - method : PUT
  - request : 회고 id, 날짜, 회고 내용, 이모티콘
  - response : 

## 통계
- 단위기간 통계 보기
  - method : GET
  - request : 사용자 id, 단위기간
  - response : 통계 데이터
- 특정 날짜기간 통계 보기
  - method : GET
  - request : 사용자 id, 날짜기간
  - response : 통계 데이터

## 설정
- 사용자 설정값 보기
  - method : GET
  - request : 사용자 id
  - response : 사용자 설정값
- 사용자 설정값 수정
  - method : PUT
  - request : 사용자 id, 수정한 설정값
  - response : 