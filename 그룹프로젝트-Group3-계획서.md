# 그룹프로젝트 Group3 계획서
- 이슈 트래커 클론

## Github Issue Tracker

### 요구사항 
 - 로그인
    - OAuth ( Github, Apple )
    - LOCAL 로그인 ( Validation )
    - 회원가입 ( Validation )
 - 이슈 목록
    - 이슈 리스트 ( 게시판 처럼 )
    - 마일스톤 갯수, 레이블 갯수

```json=
# 이슈 리스트 JSON
[{
    user : {
     login : "[로그인 id]",
     avatar_url : "[유저 사진]"
    },
    id:"[게시글 고유 번호]",
    number:"[게시글 번호]",
    body_url:"[게시글 URL]",
    events_url:"[게시글 log를 가져오는 API ]",
    comments_url:"[게시글 comments를 가져오는 API 주소]",
    title:"[게시글 제목]",
    auther:"[게시글 작성자]",
    assignees:"[assignee설정된 user 객체 배열]",
    state:"[open/close]",
    comments:"[댓글 개수만]",
    mailstone:"[마일스톤에서 선택]",
    label:"[설정된 label에서 선택]",
    creat_At:"[생성날짜]",
    updated_at:"[수정날짜]",
    closed_At:"[닫힌날짜]"
}]
```

```json=
# 라벨 리스트
[{
    {
        id:"[라벨 id]",
        name:"[라벨 이름]",
        color_code:"#000000"
    },
    {
        id:"[라벨 id]",
        name:"[라벨 이름]",
        color_code:"#000000"
    }
    ...
}]
```

```json=
# 마일스톤 리스트
[{
    {
        id:"[마일스톤 id]",
        name:"[마일스톤 이름]",
        color_code:"#000000"
    },
    {
        id:"[마일스톤 id]",
        name:"[마일스톤 이름]",
        color_code:"#000000"
    }
    ...
}]
```

- 이슈 필터 
    - 이슈 검색
- 이슈 생성
   - 마크 다운 되야하고
   - PreView 기능
   - assiange 세팅, 라벨 세팅, 마일스톤 세팅 등등
- 이슈 상세 페이지
    - 코멘트 달기
    - 이모티콘 ( 선택 )
- 레이블 목록 화면
    - 레이블 생성하기
- 마일스톤 목록 화면
    - 마일스톤 생성하기

## 필요한 데이터베이스 Tables
```jsonld=
USER
    - user_id(PK) (number)
    - login_id(Unique,Not null) (string)
    - password (string)
    - image (string(url))
    - created_at (date)
    
ISSUE
    - id(PK)(number)
    - title(string)
    - body(text)
    - author (string)
    - state (open / close) (string)
    - milestone_id (마일스톤 id) (number)
    - created_at (date)
    - closed_at (date)
    
ASSIGNEE
    - id(PK) (number)
    - IssueID(FK) (number)
    - userID(FK) (number)
    
COMMENT
    - id(PK) (number)
    - issue id(FK) (number)
    - commenter (string)
    - body (string)
    - emoji (UNICODE 찾아보기) (number)
    - created_at (date)
    
LABEL
    - id(PK)(number)
    - name (string)
    - description (string)
    - color (string)
    - created_at (date)
    
MILESTONE
    - id(PK) (number)
    - name (string)
    - description (string)
    - due_on(만료일) (date)
    - created_at (date)
    
EVENT
    - id(PK) (number)
    - issue_id(FK) (number)
    - actor (이벤트 발생시킨 사람) (string)
    - log (string)
    - created_at (date)
```
### FE & BE 요구사항
[WEB 계획서](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-%EA%B3%84%ED%9A%8D%EC%84%9C)

### iOS 요구사항



## 공통 요구 사항 📋

### 저장소 
 - https://github.com/boostcamp-2020/IssueTracker-3

### 브런치 규칙

![](https://i.imgur.com/bg0j9OX.png)
(출처 : https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)

- Git-Flow 전략
    * master : 최종 버전 브랜치
    * develop : 큰(화면) 단위 브랜치
    * feature : 기능 단위 브랜치
    * release : 금요일 배포할 때 버그 생기면 수정 하는 브랜치
    * hotfix : 전 주 master에서 버그를 수정 하는 브랜치

 - 목요일까지 develop 를 Release 로 merge 하고,
 - 금요일 19:00 master Realease 를 Master 에 Tag 를 달아서 push 하고 merge
 - 웹은 웹끼리, 앱은 앱끼리 확인(리뷰/코멘트)을 한 뒤 Merge 한다. (언어별 분리)
 - 자신의 Pull Request는 스스로 merge 합니다.
 
### 협업 규칙

 - 같은 화면에 나오는 곳은 최대한 짝 
 - 하루 마다, 서로 전날 한 내용을 공유하고 Wiki 로 남길 것 ( Wiki 회의록 )
 - 금요일 오전에 ReadMe 함께 작성합니다.
 - Issue 개발할 기능들을 작성한다. ( 라벨 꼭 달 것 !!) 
 - 주별로 이슈 관리자를 정해서 관리한다.
     - J210 최홍일 ( 1 주차 )
 - wiki 등을 추가하면 다음날 아침에 말씀해주세요.

