# DataBase 명세서



## ERD 다이어 그램

![image](https://user-images.githubusercontent.com/5876149/97155658-0aa66e00-17b9-11eb-9653-785155b74849.png)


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
    - issue_id(FK) (number)
    - user_id(FK) (number)
    
COMMENT
    - id(PK) (number)
    - issue_id(FK) (number)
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

## Schema SQL

```mySQL=
CRATE TABLE

```