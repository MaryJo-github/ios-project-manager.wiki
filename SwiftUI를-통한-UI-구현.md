# List에서 스와이프를 통한 삭제 구현
SwiftUI의 List에서 제공해주는 `swipeActions`를 통해 스와이프를 통한 삭제를 간단하게 구현할 수 있었습니다.

```swift
private struct MemoListContentView: View {
    @ObservedObject private var memoListViewModel: MemoListViewModel
    @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel
    
    ...
    
    fileprivate var body: some View {
        List {
            ForEach(memoListViewModel.memos) { memo in
                MemoCellView(...)
                .swipeActions(edge: .trailing, allowsFullSwipe: true) {
                    Button(role: .destructive) {
                        memoBoardViewModel.delete(memo)
                    } label: {
                        Text("Delete")
                    }
                }
            }
        }
        ...
    }
}
```

<br>

# Date Picker를 통한 날짜 입력
## ViewModel과 DatePicker 연결하기
DatePicker를 통해 선택된 날짜 date를 @Binding으로 ViewModel의 memo와 **양방향 연결**하여 날짜를 입력 받습니다.
- ObservableObject는 $ 접두사를 통해 포함된 모든 프로퍼티에 대한 바인딩을 자동으로 제공합니다.([참고](https://forums.developer.apple.com/forums/thread/126796))

<details>
    <summary> View 코드 </summary>

```swift
// DeadlinePicker.swift
struct DeadlinePicker: View {
    @Binding var date: Date

    var body: some View {
        DatePicker("deadline", selection: $date, displayedComponents: .date)
            .labelsHidden()
            .datePickerStyle(.wheel)
            .environment(\.locale, Locale(identifier: NSLocale.preferredLanguages.first ?? "ko_KR"))
    }
}

// SheetView.swift
struct SheetView: View {
    @Environment(\.dismiss) private var dismiss
    @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel
    @StateObject var sheetViewModel: SheetViewModel

    var body: some View {
        NavigationView {
            VStack {
                TitleTextField(content: $sheetViewModel.memo.title)
                DeadlinePicker(date: $sheetViewModel.memo.deadline)
                BodyTextField(content: $sheetViewModel.memo.body)
            }
            .sheetBackground()
            .disabled(!sheetViewModel.isEditMode)
            .navigationTitle(sheetViewModel.memo.category.description)
            .navigationBarTitleDisplayMode(.inline)
            .navigationBarItems(
                leading: leftButton,
                trailing: rightButton
            )
        }
        .navigationViewStyle(.stack)
    }
```
</details>

<details>
    <summary> ViewModel 코드 </summary>

```swift
final class SheetViewModel: ObservableObject {
    @Published var isEditMode: Bool
    @Published var memo: Memo

    init(
        isEditMode: Bool = true,
        memo: Memo = .init(
            title: "",
            body: "",
            deadline: .now,
            category: .toDo
        )
    ) {
        self.isEditMode = isEditMode
        self.memo = memo
    }

    func navigationLeftBtnTapped() {
        isEditMode.toggle()
    }
}
```
</details>

<br>

## DatePicker label에 대한 고찰
|1.  label 값만 줬을 때|
|:--:|
|<img src="https://github.com/yagom-academy/ios-project-manager/assets/106504779/2f929e77-4196-431c-a55a-6e3ab9723b96" width ="300">|
|**2. label에 빈 문자열을 줬을 때**|
|<img src="https://github.com/yagom-academy/ios-project-manager/assets/106504779/b8ad5958-ce8c-4012-8926-e70da0bf0d63" width ="300">|
|**3. labelsHidden()를 적용했을 때**|
|<img src="https://github.com/yagom-academy/ios-project-manager/assets/106504779/a1a223cb-cf29-48cf-9363-4293cd201e85" width ="300">|

1. DatePicker에 label(title)이 들어가면, title과 DatePicker가 각각 leading, trailing으로 정렬되는 것을 확인할 수 있었습니다.
2. label에 빈 문자열이 들어가더라도 label에 값이 있다고 판단하여 이 역시 DatePicker가 trailing으로 정렬되었습니다.

따라서 저희가 원하는 `center` 정렬을 위해서 `.labelsHidden()를` 통해 label를 숨기되,
[SwiftUI에서는 accessibility 등 다른 용도로 레이블을 사용하므로 레이블을 숨기는 경우에도 항상 컨트롤에 대한 레이블을 제공해야 하므로](https://developer.apple.com/documentation/swiftui/view/labelshidden()) 레이블에 값을 넣어줌으로써 `accessibility` 등 다른 용도로도 사용될 수 있도록 하였습니다.

<br>

# 날짜 Localization 
- 앱 특성상 날짜가 자주 쓰이기 때문에 `날짜`에 대한 localization을 제공하기로 하였습니다.
    - memo에 저장되는 Date값과 DatePicker의 Date에 locale 적용
- 사용자 입장에서 익숙한 경험을 유지할 수 있도록 하기 위하여 사용자가 있는 지역(region)보다 사용자가 설정해둔 **선호하는 언어**의 날짜 포맷으로 localization을 해주었습니다.
    - 선호하는 언어 목록을 가져오기 위하여 NSLocale의 `preferredLanguages` 프로퍼티를 사용

```swift
extension Date {
    var formattedDate: String {
        let myFormat = Date.FormatStyle()
            .year()
            .day()
            .month()
            .locale(Locale(identifier: NSLocale.preferredLanguages.first ?? "ko_KR"))
        
        return self.formatted(myFormat)
    }
}
```

```swift
struct DeadlinePicker: View {
    @Binding var date: Date
    
    var body: some View {
        DatePicker("deadline", selection: $date, displayedComponents: .date)
            .labelsHidden()
            .datePickerStyle(.wheel)
            .environment(\.locale, Locale(identifier: NSLocale.preferredLanguages.first ?? "ko_KR"))
    }
}
```

<br>

# Custom View Modifier 적용
코드의 재사용성을 높이기 위해 Custom View Modifier를 적용해보았습니다.
1. ViewModifier 정의 및 body 구현
```swift
struct SheetBackground: ViewModifier {
    func body(content: Content) -> some View {
        ZStack {
            ColorSet.navigationBarBackground.edgesIgnoringSafeArea(.all)
            Color.white
            content
        }
    }
}
```
2. View extension에 추가
```swift
extension View {
    func sheetBackground() -> some View {
        modifier(SheetBackground())
    }
}
``` 
3. ViewModifier 적용
```swift
struct SheetView: View {
    ...

    var body: some View {
        NavigationView {
            VStack {
                ...
            }
            .sheetBackground()
            ...
        }
        .navigationViewStyle(.stack)
    }
}
```

<br>

# ZStack과 Overlay
ZStack과 Overlay의 차이점을 알고 필요한 곳에 적절히 적용하였습니다.

## ZStack
> A view that overlays its subviews, aligning them in both axes. (하위 뷰를 오버레이하여, 양쪽 축에 정렬합니다.)
- ZStack은 연속되는 각 하위 뷰에 이전 뷰보다 더 높은 **z축** 값을 할당하므로, 이후 하위 뷰가 이전 뷰의 위에 표시됩니다.(zIndex로 우선순위를 바꿀 수 있음)
- ZStack의 자식뷰들은 서로에 대해 독립적입니다.
- ZStack에 frame을 따로 주지 않은 이상 크기가 가장 큰 자식뷰를 기준으로 ZStack의 fit이 결정됩니다.

## Overlay
> Layers the views that you specify in front of this view. (이 뷰 앞에 지정한 뷰를 계층화합니다.)
- overlay는 하나 이상의 뷰를 다른 뷰 **앞에** 배치할 수 있습니다. 
- 즉, z축과 관계 없이 위로만 오버레이되어 기본 뷰 위에 다른 요소를 추가하는 역할을 합니다.
- 콘텐츠 클로저에 둘 이상의 뷰를 지정하는 경우 Modifier는 클로저의 모든 뷰를 암시적 ZStack으로 수집하여 뒤쪽에서 앞쪽 순서로 가져옵니다.
- overlay되는 view는 부모뷰에 종속됩니다. 오버레이된 뷰는 항상 부모뷰의 위에 위치하고 부모뷰를 기준으로 fit이 결정됩니다.

<br>

# Popover와 ContextMenu
List의 한 셀을 **long Press(hold gesture)** 했을 때, 해당 셀을 다른 category로 이동하는 메뉴를 보여주기 위한 방법으로 `Popover`와 `ContextMenu` 중에 고민하였습니다.

|Popover|<img src="https://hackmd.io/_uploads/Hkv_U5IeR.png" width="500">|
|:--:|:--:|
|**ContextMenu**|<img src="https://hackmd.io/_uploads/HyKw8qUx0.png" width="500">|

## Popover
`Popover`는 사람들이 컨트롤이나 대화형 영역을 클릭하거나 탭할 때 **다른 콘텐츠 위에** 표시되는 일반적인 뷰입니다. [H.I.G](https://developer.apple.com/design/human-interface-guidelines/popovers)에 따르면 
- 소량의 정보나 기능을 노출할 때, 혹은 콘텐츠를 위한 공간이 일시적으로 필요한 경우 사용됩니다. 
- 또한 compact views에서는 popovers를 사용을 피하고 wide views에서 사용하라고 권장합니다. 

<details>
    <summary> Popover으로 구현한 카테고리 이동 버튼 </summary>
    
```swift
private struct MemoCellView: View {
    @ObservedObject private var memoListViewModel: MemoListViewModel
    @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel
    var memo: Memo
    @State var isDisplayPopover: Bool = false

    ...

    fileprivate var body: some View {
        VStack(alignment: .leading, spacing: 2) {...}
        .onLongPressGesture {
            isDisplayPopover.toggle()
        }
        .popover(isPresented: $isDisplayPopover,
                 attachmentAnchor: .point(.center)
        ) {
            VStack {
                Button {
                    memoBoardViewModel.move(memo, destination: memoBoardViewModel.getFirstDestination(from: memo.category))
                } label: {
                    Text("\(memoBoardViewModel.getFirstDestination(from: memo.category).description)으로 이동")
                    ...
                }

                Button {
                    memoBoardViewModel.move(memo, destination: memoBoardViewModel.getSecondDestination(from: memo.category))
                } label: {
                    Text("\(memoBoardViewModel.getSecondDestination(from: memo.category).description)으로 이동")
                    ...
                }
            }
            ...
        }
    }
}
```

</details>

## ContextMenu
`ContextMenu`는 인터페이스를 복잡하게 하지 않고도 **항목과 직접 관련된 기능에 접근**할 수 있게합니다. [H.I.G](https://developer.apple.com/design/human-interface-guidelines/context-menus)에 따르면 
- 현재 상황에서 가장 필요할 가능성이 높은 명령에 빠르게 접근할 수 있도록 도움을 줄 때 사용됩니다.
- ContextMenu는 자주 사용하는 항목에 편리하게 접근할 수 있지만 기본적으로 숨겨져 있어 사람들이 메뉴가 있다는 사실을 모를 수 있어, 기본 인터페이스에서도 ContextMene 항목을 사용할 수 있어야한다고 권장합니다.
- iOS, iPadOS에서는 항목의 preview를 제공할 수 있습니다.

<details>
    <summary> ContextMenu로 구현한 카테고리 이동 버튼 </summary>

```swift
private struct MemoCellView: View {
    @ObservedObject private var memoListViewModel: MemoListViewModel
    @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel
    var memo: Memo

    ...

    fileprivate var body: some View {
        VStack(alignment: .leading, spacing: 2) {...}
        .contextMenu {
           Button {
               memoBoardViewModel.move(memo, destination: memoBoardViewModel.getFirstDestination(from: memo.category))
           } label: {
               Text("\(memoBoardViewModel.getFirstDestination(from: memo.category).description)으로 이동")
           }

           Button {
               memoBoardViewModel.move(memo, destination: memoBoardViewModel.getSecondDestination(from: memo.category))
           } label: {
               Text("\(memoBoardViewModel.getSecondDestination(from: memo.category).description)으로 이동")
           }
       }
    }
}
```

</details>

## 최종 선택 - ContextMenu
아래와 같은 이유로 Popover 대신 ContextMemo를 선택하였습니다.
1. 카테고리를 이동하기 위한 메뉴를 보여주는 것은 ContextMenu의 목적인 **항목과 직접 관련된 기능에 접근**하는 것에 부합
2. 셀을 선택했을 때 **어떤 셀을 선택하였는지 명확하게 보여주는 점**이 사용자에게 더 좋은 경험을 제공
3. ContextMenu가 preview 기능을 제공하고 있어 추후 내용 미리보기 등 **기능을 확장하기에 용이**