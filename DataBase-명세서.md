# DataBase 명세서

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
## ERD 다이어 그램

![](https://files.slack.com/files-pri/T019JFET9H7-F01DAKU9342/image.png)


## Schema SQL

```mySQL=
CRATE TABLE

```