# 뷰 업데이트가 되지 않는 문제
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
    ```swift
    // MemoListView.swit
    struct MemoListView: View {
        @StateObject var memoListViewModel: MemoListViewModel

        var body: some View {
            VStack(spacing: 0) {
                TitleView(memoListViewModel: memoListViewModel)

                MemoListContentView(memoListViewModel: memoListViewModel)
                    .background(ColorSet.background)
                    .listStyle(.plain)
            }
        }
    }
    ``` 
- 하지만 MemoListView 또는 그 하위 뷰에서 메모의 삭제나 category 이동이 일어났을 때, MemoBoardViewModel의 memos에 반영이 되었지만 변경된 카테고리가 보이는 화면에 반영되지 않는 문제점이 발생하였습니다.

  <img src="https://github.com/MaryJo-github/ios-project-manager/assets/42026766/130ce4f3-3b9b-4540-a0b3-d7f58ee1687f" width="500">

<br>

# 해결책 찾기
- MemoBoardViewModel의 memos가 변경되었음에도 MemoListView가 자동으로 업데이트 되지 않은 원인을 <u>MemoListViewModel에 있는 memos가 바뀌지 않아서</u>라고 판단하였습니다.(MemoListView의 하위뷰인 TitleView와 MemoListContentView는 MemoListViewModel의 memos의 값을 가지고 화면을 그립니다.)
    ```swift
    // 수정 전
    private struct MemoListContentView: View {
        @ObservedObject private var memoListViewModel: MemoListViewModel
        @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel

        fileprivate init(memoListViewModel: MemoListViewModel) {
            self.memoListViewModel = memoListViewModel
        }

        fileprivate var body: some View {
            List {
                ForEach(memoListViewModel.memos) { memo in
                    MemoCellView(
                        memoListViewModel: memoListViewModel,
                        memo: memo
                    )
                    ...
                }
            }
        }
    }   
    ```

- 따라서 `onChange`메서드를 통해 memoBoardViewModel의 memos의 변경사항을 감지하여, memoListViewModel의 memos를 category에 따라 다시 분류한 memos로 업데이트하였더니 뷰가 다시 그려졌습니다.
    ```swift
    // 수정 후
    private struct MemoListContentView: View {
        @ObservedObject private var memoListViewModel: MemoListViewModel
        @EnvironmentObject private var memoBoardViewModel: MemoBoardViewModel

        fileprivate init(memoListViewModel: MemoListViewModel) {
            self.memoListViewModel = memoListViewModel
        }

        fileprivate var body: some View {
            List {
                ForEach(memoListViewModel.memos) { memo in
                    MemoCellView(
                        memoListViewModel: memoListViewModel,
                        memo: memo
                    )
                    ...
                }
            }
            .onChange(of: memoBoardViewModel.memos) { memos in
                memoListViewModel.memos = memos.filter { $0.category == memoListViewModel.category }
            }
        }
    }
    ```

<br>

# 풀리지 않은 의문
- 문제는 해결하였지만 여전히 이해가 되지 않은 부분이 있었습니다. View의 간략한 구조를 보여주고 있는 아래의 그림에서 볼 수 있듯이, MemoBoardView와 MemoListView 하위 뷰들에서도 "**MemoBoardViewModel를 `EnvironmentObject`프로퍼티로 가지고 있음에도 왜 자동으로 View 업데이트 되지 않는 것인가**"에 대한 것이었습니다. 이 궁금증을 해소하고자 저희는 몇 가지 실험(?)을 진행하였습니다.

  <img width="800" src="https://github.com/MaryJo-github/ios-project-manager/assets/106504779/202624e2-c218-4e40-b9c0-2955665c2f6b">

<br>

### 🧩 1. MemoBoardViewModel의 memos가 바뀌었을 때, MemoBoardView에서 MemoListView를 다시 그려주는가?
- 실험
    - `MemoBoardView`에서 ForEach 내 MemoListView 생성자를 호출하는 곳에 break point 찍고 실행한 후, 스와이프로 memo 셀을 삭제해보았습니다.
- 결과
    - break point가 있는 곳에서 멈추었습니다.
    - MemoBoardView에서 MemoListView를 다시 그리고 있는 것을 확인할 수 있었습니다.

<br>

### 🧩 2. MemoBoardViewModel의 memos가 바뀌었을 때, MemoBoardViewModel를 EnvironmentObject 프로퍼티로 가지고 있는 뷰가 모두 업데이트 되는가?
- 실험
    - 각 View가 `init`에 print(뷰 이름)을 넣은 후, 스와이프로 memo 셀을 삭제했을 때 어떤 뷰들이 다시 그려지는지 추적하였습니다.
- 결과 
    - MemoBoardViewModel를 EnvironmentObject 프로퍼티로 가지고 있는 뷰들 중 <u>현재 보여지는 뷰들은 모두 다시 그려졌습니다.</u>
    - 이것으로 EnvironmentObject 프로퍼티의 문제가 아니라는 것을 알 수 있었습니다.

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

### 🧩 3. 뷰가 무효화되고 다시 그려질 때, 뷰가 그려지는 순서(하위→상위)가 뷰 업데이트에 영향을 미치는가?
- 실험
    - 실험 2에 따르면 뷰가 무효화되고 다시 그려질 때, 상위 뷰인 MemoBoardView가 가장 마지막에 호출되는 것을 알 수 있었습니다.

    - MemoBoardView가 호출되어 각각의 MemoListView를 생성할 때 각각 어떤 `memoListViewModel`를 넘겨주는 지 추적하여 memoListViewModel의 memos값들을 확인해보고자 하였습니다.
       - MemoBoardView에서 MemoListView를 생성할 때 주입되는 MemoListViewModel도 생성하면서 `주입`시켜주고 있습니다.
       - 이때 어떤 memoListViewModel을 넘겨주는지 break point를 찍어 추적하였습니다.
- 결과
    - memoListViewModel의 memos값을 확인해보려다 저희가 놓친 부분을 찾을 수 있었습니다.
    - 뷰가 무효화되어 다시 그려질 때마다 주입되는 `MemoListViewModel`의 주소값을 확인해보았더니 MemoListViewModel이 처음 생성되었을 때의 주소값과 같았습니다!
       - 즉, MemoBoardViewModel의 memos가 변경됨에 따라 memoListViewModel의 인스턴스를 새로 만들어 MemoListView를 그리는 줄 알았으나, `StateObject`로 선언된 memoListViewModel은 초기에 한 번만 생성되고 변경되지 않은 것이었습니다.

        <table>
        <tr>
        <td> 초기 생성시 주소값 </td> <td> 뷰 무효화 이후의 주소값 </td>
        </tr>
        <tr>
        <td>

        ```swift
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

        </td>
        <td>

        ```swift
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

        </td>
        </tr>
        </table>

    - 검증을 위해 MemoListView에 StateObject로 선언되어있던 MemoListViewModel을 `ObservedObject`으로 변경하여 실행시켜보았습니다.
       - 매번 새로운 MemoListViewModel이 생성 되어 모두 다른 주소값을 가지고 있는 것을 확인할 수 있었습니다.(아래 주소값 참고)
       - `onChange` 메서드를 사용하지 않아도, MemoBoardViewModel의 memos가 바뀌었을 때 뷰가 업데이트 되는 것을 확인할 수 있었습니다.

        <table>
        <tr>
        <td> 초기 생성시 주소값 </td> <td> 뷰 무효화 이후의 주소값 </td>
        </tr>
        <tr>
        <td>

        ```swift
        // todo
        (lldb) po memoListViewModel
        <MemoListViewModel: 0x6000018357a0>

        // doing
        (lldb) po memoListViewModel
        <MemoListViewModel: 0x6000018547a0>

        // done
        (lldb) po memoListViewModel
        <MemoListViewModel: 0x600001808900>
        ```

        </td>
        <td>

        ```swift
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

        </td>
        </tr>
        </table>
    
    - => 뷰가 그려지는 순서의 문제가 아니라 StateObject와 ObservedObject의 차이에서 오는 문제였습니다.

<br>

# 결론
- 위 문제점은 `@StateObject`로 정의한 memoListViewModel이 한 번만 초기화되기 때문에 발생하는 문제였습니다.
    - `StateObject`: 처음 뷰를 그릴 때 인스턴스를 생성하고 저장해놓고 있다가, 이후 렌더링 시 재사용(초기화를 하지 않는다.)
    - `ObservedObject`: 뷰를 렌더링 할 때 마다 새로운 인스턴스 생성

- memoListViewModel을 `ObservedObject`로 선언하면 코드가 간결해지는 장점이 있었으나, 뷰가 업데이트될 때마다 memoListViewModel이 초기화되는 것은 비효율적이라고 생각하였습니다. 따라서 memoListViewModel를 `StateObject`으로 선언하고 `onChange`메서드로 문제점을 해결해주었습니다.