처음에는 MV 구조로 구현해보았으나, 비즈니스로직 및 Model 변수들이 View에 있어 **Model과 View의 의존성**이 매우 높았습니다. 이러한 문제를 해결하기 위해 MVVM 패턴을 적용해보고자 하였습니다. 일반적인 MVVM 구조에서 View와 ViewModel의 역할은 다음과 같습니다.
  - **View**
      - 사용자의 interaction 받기
      - 상태값을 화면에 나타내기
  - **ViewModel**
      - 상태값을 변경하는 비즈니스 로직
          ex. 버튼이 눌렸을 때 어떤 상태값을 어떻게 변경할지
      - 상태값을 바인딩하는 역할
          ex. 상태값이 변경되었을 때 뷰 업데이트

그러나 SwiftUI에서 View는 자체적으로 `Data Binding`이 가능한 Property Wrapper를 지원하기 때문에 저희는 **ViewModel에서 비즈니스 로직에만 집중**하기로 하였습니다.
다음과 같이 각 View에 ViewModel을 생성하여 비즈니스로직을 분리하였습니다.

<table>
<tr>
<td> 폴더 구조 </td> <td> ViewModel 예시 코드 </td>
</tr>
<tr>
<td>
<Img src = "https://hackmd.io/_uploads/rJJJZF8gC.png" width="200">
</td>
<td>

```swift
//  MemoHomeViewModel.swift
final class MemoHomeViewModel: ObservableObject {
    @Published var isDisplaySheet: Bool = false
    
    func plusBtnTapped() {
        isDisplaySheet.toggle()
    }
}
```

</td>
</tr>
</table>