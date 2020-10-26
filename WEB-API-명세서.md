
# API 명세서

1. [Authcation](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#1-authcation)
2. [Milestone](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#2-milestone)
3. [Label](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#3-label)
4. [Issue](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#4-issue)
5. [Event](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#5-event)
6. [Comment](https://github.com/boostcamp-2020/IssueTracker-3/wiki/WEB-API-%EB%AA%85%EC%84%B8%EC%84%9C#6-comment)

## 1. Authcation


### 1-1. Login

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  POST  | /login | Request 를 보내면 그에 맞게 |

**Request**
```json=
{
    user_id:"[입력한 유저 아이디]",
    password:"[입력한 유저 비밀번호]"
    
}
```
로그인 페이지에 입력된 아이디와 비밀번호를 보내 줍니다.

**Response**
```json=
{
    state:"sucess",
    jwt:"token123429123"
}
```

Json Web Token 으로 보내줍니다. 

| Code |  Description  |
|:----:|:-------------:|
| 201  | 로그인 성공 |
| 400  | 로그인 실패 |




---




### 1-2. Logout

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  GET  | /logout | 토큰을 만료 시킵니다. |



**Response**
```json=
{
    state:"sucess",
    jwt:"token123429123"
}
```

Json Web Token 으로 보내줍니다. 

| Code | Description |
|:----:|:-----------:|
| 201  | 로그아웃 성공 |
| 400  | 로그아웃 실패 |




---

## 2. MileStone

### 2-1. Get

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  GET  | /milestone | 마일스톤 전체 목록을 가지고 옵니다. |


마일스톤 전체 목록을 가지고 옵니다.

**Response**
```json=
{
    milestones:[
        {
            id:"[id]",
            name:"[milestone name]",
            description:"[description]",
            due_on:"[date]",
            created_at:"[date]"
        }
        ...
    ]
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 목록 가져오기 성공 |
| 400  | 목록 가져오기 실패 |
| 401  |     권한 없음      |




---
### 2-2. Post

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  POST  | /milestone | Request 를 보내면 그에 맞게 마일스톤 DB에 추가합니다.|

**Request**
```json=
{
    name:"[milestone name]",
    description:"[milestone description]",
    due_on:"[date]"
}
```
마일스톤을 새로 추가합니다.

**Response**
```json=
{
    id:"[id]",
    state:"[state]"
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 목록 가져오기 성공 |
| 400  | 목록 가져오기 실패 |
| 401  |     권한 없음      |


---
### 2-3. Patch

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  Patch  | /milestone | Request 를 보내면 그에 맞게 마일스톤 DB에 정보를 변경합니다.|

**Request**
```json=
{
    name:"[milestone name]",
    description:"[milestone description]",
    due_on:"[date]",
}
```
마일스톤을 변경합니다.

**Response**
```json=
{
    state:"[state]"
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 마일스톤 변경 성공 |
| 400  | 마일스톤 변경 실패 |
| 401  |     권한 없음      |


---
### 2-4. Delete

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  Delete  | /milestone | Request 를 보내면 그에 맞게 마일스톤 DB에서 정보를 삭제합니다.|

**Request**
```json=
{
    id:"[id]"
}
```
마일스톤을 삭제합니다.

**Response**
```json=
{
    state:"[state]"
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 마일스톤 삭제 성공 |
| 400  | 마일스톤 삭제 실패 |
| 401  |     권한 없음      |


---

## 3. Label

### 3-1. Get

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  GET  | /labels | label list를 불러옵니다. |

**Response**
```json=
{
    labels: [
        {
            id : "[id]",
            name : "[label name]",
            description : "[label description]",
            color : "[label color #000000]",
            createdAt : "[date]"
        },
        ...
    ]
}
```

labellist를 json 으로 보내줍니다. 

| Code |             Description             |
|:----:|:-----------------------------------:|
| 200  | db에서 라벨목록을 성공적으로 SELECT |
| 400  |      잘못된 클라이언트의 요청       |
| 500  |        서버의 알수없는 오류         |

### 3-2. POST

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  POST  | /labels | label을 추가합니다 |

**Request**
```json=
{
    id : "[id]",
    name : "[label name]",
    description : "[label description]",
    color : "[label color #000000]",
    created_at : "[date]",
}
```
**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```

HTTP status code를 보내줍니다.

| Code | Description |
|:----:|:-----------:|
| 200  | db에 성공적으로 라벨 INSERT |
| 500  | 서버의 알수없는 오류 |

### 3-3. PATCH

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  PATCH  | /labels | label 을 수정합니다. |

**Request**
```json=
{
    labels: [
        {
            id : "[id]",
            name : "[label name]",
            description : "[label description]",
            color : "[label color #000000]",
            createdAt : "[date]"
        },
        ...
    ]
}
```
**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```
HTTP status code를 보내줍니다.

| Code | Description |
|:----:|:-----------:|
| 200  | db에서 라벨을 성공적으로 UPDATE |
| 500  | 알수없는 오류 |

### 3-4. DELETE

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  DELETE  | /labels/:labelid | label을 삭제합니다. |

**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```

HTTP status code를 보내줍니다.

| Code | Description |
|:----:|:-----------:|
| 200  | db에서 라벨을 성공적으로 DELETE |
| 500  | 서버의 알수없는 오류 |


---



## 4. Issue


### 4-1. GET
| Method | URL        |           descripe            |
|:------:| ---------- |:-----------------------------:|
|  GET   | /Issue     |    Issue 전부 불러옵니다.     |
|  GET   | /Issue/:id | 해당 id의 Issue를 불러옵니다. |


**Response**
```json=
{
    issue: [
        {
            id : "[id]",
            mailestoneID : "[mailestoneID]",
            title:"[issue title]",
            body:"[issue body]",
            author:"[issue author]",
            state:"[open/close]",
            createdAt:"[date]",
            closedAt:"[date]",
            labels: {[
                {
                    id : "[id]",
                    name : "[label name]",
                    description : "[label description]",
                    color : "[label color #000000]",
                    createdAt : "[date]"
                },
                ...
            ]},
            assignee: {
                user : [{
                    id : "[id]",
                    image:"[URL]"
                },
                ...
                
                ],
                ...
            
            },
            
        },
        ...
    ]
}
```

id를 파라매터로 가졌을 때는 한개의 issue 만, 아닌 경우 모든 issue 를 보여줍니다.

| Code |             Description             |
|:----:|:-----------------------------------:|
| 200  | db에서 issue목록을 성공적으로 읽어옴 |
| 400  |      잘못된 클라이언트의 요청       |
| 500  |        서버의 알수없는 오류         |

---
### 4-2.POST

| Method | URL    |        descripe        |
|:------:| ------ |:----------------------:|
|  POST   | /Issue | Issue 를 추가합니다. |


**Request**
```json=
{
    issue: [
        {
            id : "[id]",
            mailestoneID : "[mailestoneID]",
            title:"[issue title]",
            body:"[issue body]",
            author:"[issue author]",
            labels: {[
                {
                    id : "[id]",
                    name : "[label name]",
                    description : "[label description]",
                    color : "[label color #000000]",
                    createdAt : "[date]"
                },
                ...
            ]},
            assignee: {
                user : [{
                    id : "[id]",
                    image:"[URL]"
                },
                ...
                
                ],
                ...
            
            },
            
        },
        ...
    ]
}
```
**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```


| Code |             Description             |
|:----:|:-----------------------------------:|
| 200  | db에서 라벨목록을 성공적으로 추가함 |
| 400  |      잘못된 클라이언트의 요청       |
| 500  |        서버의 알수없는 오류         |

---

### 4-3.PATCH
| Method | URL    |        descripe        |
|:------:| ------ |:----------------------:|
|  PATCH   | /Issue | Issue 를 수정합니다. |


**Request**
```json=
{
    issue: [
        {
            id : "[id]",
            mailestoneID : "[mailestoneID]",
            title:"[issue title]",
            body:"[issue body]",
            author:"[issue author]",
            labels: {[
                {
                    id : "[id]",
                    name : "[label name]",
                    description : "[label description]",
                    color : "[label color #000000]",
                    createdAt : "[date]"
                },
                ...
            ]},
            assignee: {
                user : [{
                    id : "[id]",
                    image:"[URL]"
                },
                ...
                
                ],
                ...
            
            },
            
        },
        ...
    ]
}
```
**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```


| Code |             Description             |
|:----:|:-----------------------------------:|
| 200  | db에서 라벨목록을 성공적으로 수정함 |
| 400  |      잘못된 클라이언트의 요청       |
| 500  |        서버의 알수없는 오류         |

---

### 4-4. StateChange
| Method | URL    |        descripe        |
|:------:| ------ |:----------------------:|
|  GET   | /Issue/open | Issue 를 오픈합니다. |
|  GET   | /Issue/close | Issue 를 닫습니다. |

**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```


| Code |                            Description                            |
|:----:|:-----------------------------------------------------------------:|
| 200  | Issue 에 상태를 Open 에서 close, close 에서 Open 으로 변경합니다. |
| 400  |                     잘못된 클라이언트의 요청                      |
| 500  |                       서버의 알수없는 오류                        |

---

## 5. Event

### 5-1. Get

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  GET  | /event | event 목록을 불러옵니다. |

**Response**
```json=
{
    events: [
        {
            id : "[id]",
            actor : "[user name]",
            log : "[log string]",
            created_at : "[date]"
        },
        ...
    ]
}
```

eventlist를 json 으로 보내줍니다. 

| Code |             Description             |
|:----:|:-----------------------------------:|
| 200  | db에서 이벤트 목록을 성공적으로 읽어옴 |
| 400  |      잘못된 클라이언트의 요청       |
| 500  |        서버의 알수없는 오류         |





---

## 6. Comment

### 6-1. Get

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  GET  | /comments/issue/:issueid | 해당 issue의 전체 comment를 가져옵니다. |

**Response**
```json=
{
    comments:[
        {
            id:"[comment_id]",
            issueID : "[issue_id]",
            userID : "[user_id]",
            userName : "[user_name]",
            body : "[comment_content]",
            created_at: "[date]"
        }
        ...
    ]
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 코멘트 가져오기 성공 |
| 400  | 코멘트 가져오기 실패 |
| 401  |     권한 없음      |

### 6-2. POST

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  POST  | /comments/issue/:issueid | comment를 추가합니다. |


**Request**
```json=
{
    issueID : "[issueID]",
    userID : "[userID]",
    userName : "[userName]",
    body : "[commentContent]",
    created_at : "[date]"
}
```
**Response**
```json=
{
    state : "[HTTP STATUS CODE]"
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | Comment INSERT 성공 |
| 400  | Comment INSERT 실패 |
| 401  |     권한 없음      |

### 6-3. PATCH

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  PATCH  | /comments/:commentid | comment 를 수정합니다. |

**Request**
```json=
{
    issueID : "[issueID]",
    userID : "[userID]",
    userName : "[userName]",
    body : "[commentContent]",
    created_at : "[date]"
}
```
**Response**
```json=
{
    milestones:[
        {
            id:"0",
            name:"milestone1",
            description:"description",
            due_on:2020-12-18,
            created_at:2020-10-26
        }
        ...
    ]
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 목록 가져오기 성공 |
| 400  | 목록 가져오기 실패 |
| 401  |     권한 없음      |

### 6-4. DELETE

| Method | URL    | descripe                    |
|:------:| ------ |:--------------------------- |
|  DELETE  | /milestone | 마일스톤 전체 목록을 가지고 옵니다. |


마일스톤 전체 목록을 가지고 옵니다.

**Response**
```json=
{
    milestones:[
        {
            id:"0",
            name:"milestone1",
            description:"description",
            due_on:2020-12-18,
            created_at:2020-10-26
        }
        ...
    ]
}
```

| Code |    Description     |
|:----:|:------------------:|
| 200  | 목록 가져오기 성공 |
| 400  | 목록 가져오기 실패 |
| 401  |     권한 없음      |

---