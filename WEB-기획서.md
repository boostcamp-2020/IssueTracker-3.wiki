
# WEB 기획서

### 로그인
- 로그인 페이지 ( FE )
    - 지금 로그인 되어있는지
    - 유효성 검사
        - ID 6 ~ 16
        - PW 6 ~ 16
- 회원가입 페이지 ( FE )
    - 유효성 검사
        - ID 6 ~ 16
        - PW 6 ~ 16
    - 프로필 사진 업로드
- 회원가입 progress ( BE )
    - 유효성 검사
        - ID 6 ~ 16
        - PW 6 ~ 16
    - DB 검색
    - DB 추가
        - PW 암호화 후 추가
- 로그인 progress ( BE )
    - 유효성 검사
        - ID 6 ~ 16
        - PW 6 ~ 16
    - DB 검색
    - 비밀번호 암호화
    - GitHub OAuth
    - Apple OAuth
- 페이지 이동
    - 이슈 리스트로 이동


### 이슈 목록
- 이슈 목록 페이지 ( FE )
    - 게시판 형식으로 보여줌
    - 필터 버튼 만들기
    - 검색바에 검색하면 필터로 적용하기
        - Author, Label, Milestones, Assignee
    - Action 기능(open, close)
- 이슈 목록 progress ( BE )
    - Issue 들 다 줘야함
    - label 들 다 줘야함
    - mailstone 다 줘야함

### 이슈 생성
- 이슈 생성 ( FE )
    - 게시글 작성 
        - title
        - body
            - img url link
    - 오른쪽 사이드 바 
        - Assignee 
        - Label
        - Milestones
    - 가지고 있어야 하는 정보
        - 지금 사용자 정보
        - 마일스톤리스트 
        - 라벨 리스트
        - 유저 리스트
- 이슈 생성 ( BE )
    - 이슈 DB에 저장
        - 데이터들 DB 에 저장
    - label 목록
    - milestone 목록
    - user 목록
### 이슈 상세 페이지

- 이슈 상세 페이지

- 해당 이슈 한개의 정보를 모두 가져온다.
- 사이드바에 마일스톤 progressbar를 그려준다.
- 해당 이슈와 연관된 Comments 다 가지고 온다.

- comment를 작성할 수 있어야 한다. ( FE )
- comment를 작성한 사람이 Issue 에 Author 면 Owner 로 표시해준다. ( FE )


### 레이블 목록 화면
 
 - 레이블 테이블의 정보를 모두 가지고 있습니다. ( FE )
 - 레이블을 간단하게 추가, 삭제, 수정 할 수 있습니다. ( FE )
    - name , descripe , color 를 BE 보냄
 - FE 에서 넘어온 데이터를 추가, 삭제, 수정한다. ( BE )

### 마일스톤 목록 화면
 - 마일스톤 테이블의 정보를 모두 가지고 있습니다. ( FE )
 - 마일스톤을 페이지를 따로 만듬 추가, 삭제, 수정 할 수 있습니다. ( FE )
    - name , descripe , color 를 BE 보냄
 - 해당 이슈의 갯수를 계산해서 가지고 있는다. ( FE ) 
    - 해당 마일스톤에 포함되어 있는 이슈 전체를 받아오고 state 를 확인해서
    - open 과 close 로 나눈다.
    - 이를 반영하여 progress bar를 그려준다.  
 - FE 에서 넘어온 데이터를 추가, 삭제, 수정한다. ( BE )

## 계획 순서
### BE
1. 환경설정
2. 로그인 Post , 로그아웃 Get
3. 마일스톤 Get Post Patch Delete
4. 레이블 Get Post Patch Delete
5. 이슈 Get Post Patch(내용수정) , 
6. 이슈 close,open 
7. 이벤트 Get Post
8. 코멘트 Get Post Patch Delete
9. 예외처리

### FE

1. 외형 페이지 부터 제작
2. 이벤트 + Routing
3. 필요한 함수들 생각해서 테스트코드
4. 테스트 기반으로 필요한 함수들 생성
5. 이슈 페이지 Get 메소드 해서 가지고 오는걸로 실제로 반염함
6. 필터 기능 개발
7. Create 화면과 기능들 개발
8. Edit 화면과 기능들 개발
9. 전체 확인
## 🚗 개발기간

#### 1주 (4일)
    - 로그인, 회원가입 UI
    - OAuth
        - Apple
        - Github
    - 레이블, 마일스톤 UI
      - Pair Programming으로 진행
    -  

#### 2주 (4일) - (2주차 월요일 구체 계획 작성)

    - Unit Test
    - 리팩토링

#### 3주 (4일) - (3주차 월요일 구체 계획 작성)



## 기타사항

- 버전 통일 : package.json

- FE 코드 : ES_LINT
```
설정코드
```

- BE 코드 : TS_LINT 

``` 
 설정 코드
```


- WebPack , Babel , 