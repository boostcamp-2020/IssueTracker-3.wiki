# iOS Week2 Sprint 회의
### 참석자 🙈
* S018_박재현
* S026_송민관

### 회의 시간 ⏰
> 2020.11.2(월) 10:30 ~ 12:30 

---

## 전체 틀
### 1. Unit Test + TDD 최소한만
    - 재사용성이 높은 객체 우선 테스트
    - Issue 목록 Dummy Data
    - 테스트 코드 가볍게 작성하고, 이번주는 요구사항 구현 진도에 더 신경쓰자!
    - 동작을 확인할 정도로만 최소한
### 2. 아름다운+간결한 코드 / 리팩토링 / 구조 덜 신경쓰고 => 기능 구현!
    - 기능 동작하게끔 우선적으로 구현
    - 리팩토링 / 구조 개선 / 코드 개선은 3주차에 진행
    - 우선 대부분 동작하는 것이 이번주 목표

## 세부 목표

### 1. 이슈 목록
- **View**
```swift
- Pair Programming
- CollectionView
    - Cell
    - ViewController
- 탭 바
    - NavigationController => 4개 ViewController 생성
```
- **IssueController => class**
```swift
- Pair Programming
- Unit Test 작성
- IssuesModel
- 이슈 생성, 삭제, 닫기, 검색 => func
```
- **Swipe Cell Delete**
https://github.com/SwipeCellKit/SwipeCellKit => SPM
```swift
- 이슈 삭제
- close 선택사항
```
- **label**
```swift
- 제일 위에는 Milestone
- StackView로 구현
- label은 최대 2개
```
- **Edit**
```swift
- Select All => 선택 이슈 닫기
- Deselect All
```
- **새 이슈 생성 버튼**
- **필터**
https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/implementing_modern_collection_views
```swift
- 검색은 Diffable Datasource
- Flow Layout 적용 어려우면 -> Compositional Layout
- DataSourcePrefetching / DiffableDataSourceSnapshot 시도
```

### 2. 새 이슈 생성 (글 작성 화면)
- 마크다운 변환 라이브러리
    - https://github.com/keitaoouchi/MarkdownView
    - ~~https://github.com/JohnSundell/Ink~~
        - https://www.swiftdevjournal.com/create-a-mac-markdown-editor-with-live-preview/
    - MarkdownView를 택한 이유
        - Ink라이브러리는 단순히 parsing만 해주고 우리가 WebView를 만들어서 Text를 뿌려줘야 하지만 MarkdownView는 parsing된 Text를 WebView에 뿌려주기 때문에 선택하게 되었습니다.
```swift
- 재사용성 높게 (새 이슈 + 글 수정)
- insert Photo
    - 서버 업로드
    - 마크다운 형식으로 이미지 주소 추가
- cut, copy, Insert Photo
    - UIMenuController
    - [참고](https://zeddios.tistory.com/607)
- cancel
    - 변화 없이 화면 빠져 나간다 (업로드 된 사진 및 글들 삭제)
- 완료 
    - 저장!
```
#### 글 수정 화면
```swift
- 수정하는 글의 이슈 번호 및 글 표시
```
### 3. 상세 화면
```swift
- CollectionView
    - Header : 글 제목 및 라벨들
    - Cell : comments
- ScrollView + 메뉴 모달?
    - 스크롤 뷰
    - 버튼으로도
- issue 닫기
- 댓글
    - 추가
- edit
    - 이슈 수정
```
### 4. 필터 선택
```swift
- TableView, CollectionVeiw
- 2가지 Section이 있는데 역할 분담
- 세부조건 클릭 시 다른 View
- 필터 -> IssueList
```

### 일별 분류
#### 11.2 (월)
- 이번주 전체 UI 만들기
    - 이슈 목록 화면 | 글 작성/수정 화면 | 상세 화면 | 필터 화면
- Issue 관련 Test Code 작성
    - Issue Dummy Data
#### 11.3 (화)
- 월요일 못한거 보완
- IssueModel 부분 구현
- 이슈 생성 / 삭제 / 닫기 나눠서 구현
- 검색 : pair programming
- 필터 화면
#### 11.4 (수)
- 글 상세화면 끝내기
#### 11.5 (목)
- 글 작성/수정 화면 완성

---
### View 상세 논의
> 2020.11.3(화) 오전

- Issue List : Diffable & CollectionView (Flow || Compositional)
- Issue Filter : table view + compositional(?)
- Issue Detail : Collection View
    - Bottom Sheet : CollectionView Compositional
- Create/Edit Issue : 재사용 가능한 View


- Lable : CollectionView
    - Pop up : 재사용 가능한 View
- MileStone : CollectionView
    - Pop up : 재사용 가능한 View