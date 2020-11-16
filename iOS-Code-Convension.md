## Swift Code Style
- [raywendlich Style Guide](https://github.com/raywenderlich/swift-style-guide#function-declarations)
- SwiftLint 사용 (Swift Package Manager)

## 세부 사항

### Property Naming

### Function Naming
- Action Function
   - Button : `(Button이름)ButtonTouched`
- Closure
   - `() -> Void`
- setting
   - `configure` (~~set~~)
- 함수의 인자가 긴 경우
```swift
func collectionView(_ collectionView: UICollectionView, 
                    layout collectionViewLayout: UICollectionViewLayout,
                    sizeForItemAt indexPath: IndexPath) -> CGSize {
    }
```

### Class & Struct
- Protocol 채택 시에는 extension 후 채택

### Protocol
- Delegate

### 주석
- `MARK: -` VS `MARK: `
- `TODO:`
- `FIXME:`

### File
- Extension 파일 분리
    - 파일명은 extension된 '객체+' ( ex.`DateFormatter+`)
    - Common으로 따로 관리
    - `///` 주석으로 간단한 설명

- Struct / Class / Enum 모두 파일 분리
    - 하나의 파일에 여러개의 객체 줄이기 (nested 제외)
    - 코드를 읽는 사람이 잘 찾고, 파일의 의미 전달이 명확하기 위하여

### Folder
- UseCase 별로 관련 View, ViewController, Model 등 그룹화