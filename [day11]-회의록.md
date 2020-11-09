### 회의시간 : 18:50 ~ 19:00

## 전체 회고


## WEB

- API
  - 이슈 필터링 어떻게 할까요
    - BE 에서 해서 날리는게 좋을 것 같아요
      - url 분리
  - API 에서 없는 값을 null로 날려주는데, iOS와 연동이 안된다
    - ""로 보내기
- Github Login
    - web용으로 새로 생성
- Label list
    - 깝치지말고 색깔 보고와서 만들기


## iOS
- API 변경 요청
    - Authentication UserID
    - Tag 구조 설계 이해
    - IssueList Comment 추가
    - IssueList author -> userID로 통일
    - Filter 추가

- IssueList 구조 변경 (전체 구조 개선)
    - ViewController가 massive해져서 구조를 변경
    - Interactor, Pesenter 추가
    - Clean Swift(VIP Architecture) 준수
    - Test 좋은 구조로 생성
    - 객체간 protocol로 의존성 저하
    - 의존성 역전

- Network 구조 개선 & EndPoint 연결
    - 서버 연결 성공~!

## 특이 사항

- 없음
