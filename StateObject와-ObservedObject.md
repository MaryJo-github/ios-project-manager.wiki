# 사건의 발단
- MemoListView는 Category 별 ListView를 그리는 뷰입니다. 따라서 MemoBoardView에서 MemoListView를 그릴 때 전체 메모에서 `Category 별로 분류한 데이터`를 MemoListViewModel에 넘겨주고 있습니다.
    ```swift
    struct MemoBoardView: View {
        @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel

        var body: some View {
            HStack(spacing: 4) {
                ForEach(memoBoardViewModel.categories, id: \.description) { category in
                    MemoListView(
                        memoListViewModel: MemoListViewModel(
                            memos: memoBoardViewModel.filter(by: category),
                            category: category
                        )
                    )
                }
            }
        }
    }
    ```    
- 하지만 MemoListView 또는 그 하위 뷰에서 메모의 삭제나 category 이동이 일어났을 때, MemoBoardViewModel의 memos에 반영이 되었지만 변경된 카테고리가 보이는 화면에 반영되지 않는 문제점이 발생하였습니다.

<br>

# 해결책 찾기
- MemoBoardViewModel의 memos가 변경되었음에도 MemoListView가 자동으로 업데이트 되지 않은 원인을 MemoListViewModel에 있는 memos가 바뀌지 않아서라고 판단하였습니다.
- 따라서 onChange 메서드를 통해 memoBoardViewModel의 memos의 변경사항을 감지하여, memoListViewModel의 memos를 category에 따라 다시 분류한 memos로 업데이트하였더니 뷰가 다시 그려졌습니다.
```swift
.onChange(of: memoBoardViewModel.memos) { memos in
    memoListViewModel.memos = memos.filter { $0.category == memoListViewModel.category }
}
```

<br>

# 풀리지 않은 의문
문제는 해결하였지만, 여전히 이해가 되지 않은 부분이 있었습니다. 간략한 구조를 보여주고 있는 그림에서 볼 수 있듯이 MemoBoardView에서도, MemoListView 하위 뷰들에서도 MemoBoardViewModel를 EnvironmentObject 프로퍼티로 가지고 있는데 왜 자동으로 View가 업데이트 되지 않는 것인지 의문이 풀리지 않았습니다. 이에 몇 가지 가설을 세우고 실험(?)을 진행하였습니다.

<img width="800" src="https://github.com/MaryJo-github/ios-project-manager/assets/106504779/202624e2-c218-4e40-b9c0-2955665c2f6b">

<br>

### 🧩 MemoBoardViewModel의 memos가 바뀌었을 때, MemoBoardView에서 카테고리 별로 분류를 해주지 않는가?
- 실험
    - MemoBoardView에서 ForEach로 memo를 분류하는 부분에 break point 찍고 실행 후, 스와이프로 memo 셀을 삭제해보았습니다.
- 결과
    - break point가 있는 곳에서 멈추었습니다.
    - MemoBoardView에서 MemoListView를 다시 그리는게 맞았습니다.

<br>

### 🧩 MemoBoardViewModel를 EnvironmentObject 프로퍼티로 가지고 있는 뷰가 모두 업데이트 되는게 아니었나?
- 실험
    - 각 View init에 print메서드로 View 이름을 찍어보았습니다.
- 결과 
    - MemoBoardViewModel를 EnvironmentObject 프로퍼티로 가지고 있는 뷰들 중 현재 보여지는 뷰들은 모두 다시 그려졌습니다.

<details>
    <summary> View가 호출되는 순서 </summary>

```
// 어플 처음 실행시켰을 때(상위->하위)
메모 보드 뷰
메모 리스트 뷰
메모 리스트 뷰
메모 리스트 뷰
메모 리스트 뷰
타이틀 뷰
리스트 컨텐츠 뷰
메모 리스트 뷰
타이틀 뷰
리스트 컨텐츠 뷰
메모 리스트 뷰
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
```

```
// onChange를 적용하지 않았을 때(하위->상위)
메모 리스트 뷰   //todo
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 리스트 뷰   //doing
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 리스트 뷰   //done
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
메모 보드 뷰    //
```

```
// onChange를 적용했을 때(하위->상위)
메모 리스트 뷰   //todo
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
메모 셀 뷰
메모 리스트 뷰   //doing
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 리스트 뷰   //done
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
메모 보드 뷰    //
타이틀 뷰       // 여기서부터 MemoListViewModel의 memos가 업데이트되어 다시 그려짐
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
타이틀 뷰
리스트 컨텐츠 뷰
메모 셀 뷰
메모 셀 뷰
```
</details>

<br>

### 🧩 뷰가 무효화되고 다시 그려질 때, 하위부터 상위뷰 순서로 그려져서 카테고리 분류한 것이 반영이 안되나?
- 실험
    - MemoBoardView에서 MemoListView를 생성할 때 MemoListViewModel도 생성하면서 주입시켜주는데, 이때 어떤 memoListViewModel을 넘겨주는지 break point를 찍어 추적하였습니다.
- 결과
    - 뷰가 무효화되어 다시 그려질 때마다 `MemoListViewModel`의 주소값을 추적하였더니 처음 생성되었을 때의 주소값과 같았습니다.
    - 즉, MemoBoardView가 다시 그려지더라도 `StateObject`로 선언된 MemoListViewModel 생성자는 처음 생성될 때만 호출되고 그 이후에 호출되는 것은 이미 만들어진 하나의 인스턴스가 불리므로 주소가 같은 것이었습니다.
- 바로 MemoListView에 StateObject로 선언되어있던 MemoListViewModel을 `ObservedObject`으로 변경해서 실행시켜보았습니다.
    - 매번 새로운 MemoListViewModel생성 되어 모두 다른 주소값을 가지고 있는 것을 확인할 수 있었습니다.
    - onChange를 사용하지 않아도 원하는 대로 뷰가 업데이트 되는 것을 확인할 수 있었습니다.

<details>
    <summary> memoListViewModel이 StateObject로 선언되어있을 때 주소값 </summary>

```
// 초기 생성 및 뷰 무효화 이후에도 계속 같은 주소값을 가지고 있었다.
// todo
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000019cc1e0>

// doing
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000019d55a0>

// done
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000019d6ac0>
```

</details>

<details>
    <summary> memoListViewModel이 ObservedObject로 선언되어있을 때 주소값 </summary>

```
// 초기 생성시 주소값
(lldb) po memoListViewModel
<MemoListViewModel: 0x60000186f820>

(lldb) po memoListViewModel
<MemoListViewModel: 0x60000185d4a0>

(lldb) po memoListViewModel
<MemoListViewModel: 0x60000183fb00>

// todo
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000018357a0>

// doing
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000018547a0>

// done
(lldb) po memoListViewModel
<MemoListViewModel: 0x600001808900>


// 뷰 무효화 이후의 주소값
// todo
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000018b4e20>

// doing
(lldb) po memoListViewModel
<MemoListViewModel: 0x6000018368c0>

// done
(lldb) po memoListViewModel
<MemoListViewModel: 0x600001854da0>
```

</details>

<br>

# 결론
- EnvironmentObject 관련 이슈인 줄알고 그 부분에 몰두하고 있었는데, StateObject와 ObservedObject의 차이 때문이었습니다.
    - `StateObject`: 처음 뷰를 그릴 때 인스턴스를 만들어놓고, 저장해놓고 있다가 이후 렌더링 시 재사용(초기화를 하지 않는다.)
    - `ObservedObject`: 뷰를 렌더링 할 때 마다 인스턴스를 새로 생성
- memoListViewModel을 `ObservedObject`로 선언하면 코드가 간결해지는 장점이 있었으나, 뷰가 업데이트될 때마다 memoListViewModel이 초기화되는 것은 비효율적이라고 생각하였습니다. 따라서 memoListViewModel를 `StateObject`으로 선언하고 onChange 메서드로 문제점을 해결해주었습니다.