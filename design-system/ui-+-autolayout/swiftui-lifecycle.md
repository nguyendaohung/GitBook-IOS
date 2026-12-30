# SwiftUI: View Lifecycle, Identity và Task

View SwiftUI là value mô tả, có thể được khởi tạo hoặc tính body nhiều lần. State tồn tại theo identity, còn .task và onAppear liên quan tới visibility và lifecycle do framework quản lý. Không đối chiếu từng callback UIKit một cách máy móc.

## View lifecycle và identity

Khác với UIViewController là một class instance có lifecycle callbacks, SwiftUI View thường là struct mô tả UI. Cần phân biệt ba vòng đời: **View value** (init/body có thể chạy nhiều lần), **View identity/state** (tồn tại khi identity được framework giữ) và **appearance/task** (gắn với việc view xuất hiện hoặc biến mất). Không có một chuỗi callback cố định tương đương hoàn toàn UIKit.

### 1. Sơ đồ vòng đời SwiftUI

```text
Parent / Navigation / Conditional UI
                |
                v
         View.init(...)
                |
                v
   SwiftUI nhận diện View identity
   Tạo hoặc tái sử dụng state storage
                |
                v
          body evaluated
                |
                v
      Reconcile UI + layout
                |
                v
       onAppear / .task (*)
                |
                v
           View visible
                |
      State / Binding / Environment
      / Observable dependency đổi
                |
                v
       body có thể chạy lại
                |
                +----> Reconcile / layout
                |
                v
        View không còn xuất hiện
        onDisappear / task cancellation
                |
       +--------+---------+
       |                  |
  Identity giữ lại    Identity bị loại bỏ
  State có thể còn     State storage kết thúc
       |                  |
  Xuất hiện lại       Model deinit khi hết
  onAppear / task     strong references
```

(*) Sơ đồ là mô hình khái niệm, không phải cam kết thứ tự giữa layout, onAppear, task và frame đầu tiên. Framework có thể evaluate body hoặc tạo View value trước khi view thực sự xuất hiện; callbacks của parent/child và transitions không có thứ tự tổng quát cố định.

### 2. Ý nghĩa và cách sử dụng từng giai đoạn

#### init(...)

* Được gọi khi một View value được tạo. Có thể gọi nhiều lần khi parent body chạy lại, kể cả khi màn hình đang hiển thị.
* Dùng để nhận input, dependency và thiết lập giá trị ban đầu; không gọi API, tracking hoặc khởi tạo resource nặng tại đây.
* Không tương đương viewDidLoad. @State/@StateObject đã được gắn vào identity sẽ không tự reset chỉ vì init chạy lại.

#### body

* Mô tả UI dựa trên state/dependency hiện tại; SwiftUI có thể đọc body nhiều lần, gộp các thay đổi hoặc bỏ qua subtree không cần cập nhật.
* Body chạy lại không đồng nghĩa toàn bộ màn hình được render lại hoặc onAppear chạy lại.
* Giữ body nhẹ, không mutate state, gọi API, đăng ký observer hoặc thực hiện side effect tại đây.

#### onAppear

```swift
Text("Profile")
    .onAppear {
        print("Profile appeared")
    }
```

* Được gọi khi view xuất hiện theo semantics của container/modifier; Apple mô tả action hoàn thành trước frame đầu tiên của view xuất hiện, thời điểm chính xác phụ thuộc loại view.
* Có thể lặp khi pop về màn trước, đổi tab, show/hide conditional view hoặc lazy row xuất hiện lại.
* Dùng cho thao tác đồng bộ nhẹ, refresh trigger, tracking có kiểm soát duplicate. Không bảo đảm đúng một lần hay animation đã kết thúc.
* Gần với nhóm viewWillAppear/viewDidAppear về mục đích, không có mapping 1:1.

#### .task và .task(id:) (iOS 15+)

```swift
Text("Product")
    .task(id: productID) {
        await model.load(productID)
    }
```

* .task bắt đầu async work gắn với view; SwiftUI có thể hủy task khi view biến mất. Khi xuất hiện lại task có thể chạy lại.
* .task(id:) hủy task trước và bắt đầu task mới khi giá trị id thay đổi.
* Cancellation là cooperative: kiểm tra Task.checkCancellation() sau await, không ghi stale response; service phải hỗ trợ cancellation nếu muốn dừng work.
* Task { } tự tạo trong onAppear không tự được ràng buộc cancellation giống .task; cần giữ handle và cancel nếu phù hợp.
* Dùng .task để gọi API, search, quan sát AsyncSequence; không dùng body/init.

#### onChange(of:)

```swift
// iOS 17+
.onChange(of: selectedTab) { oldValue, newValue in
    print("Tab changed:", oldValue, newValue)
}
```

* Theo dõi thay đổi của giá trị Equatable trong quá trình cập nhật view; không phải callback cho mọi assignment.
* iOS 17 có overload initial: true để chạy cả lần đầu; iOS 14+ có overload closure nhận newValue (deprecated từ iOS 17).
* Dùng side effect nhẹ khi selection/filter thay đổi; dùng .task(id:) nếu cần async cancellation. Tránh cập nhật chính giá trị đang quan sát gây vòng lặp.

#### Layout

SwiftUI dùng size proposal, measurement và placement, có thể lặp nhiều lần mà không có viewWillLayoutSubviews/viewDidLayoutSubviews tương đương trực tiếp. Dùng GeometryReader hoặc custom Layout (iOS 16+) khi cần kích thước thực tế; không thay state vô điều kiện trong quá trình layout.

#### onDisappear

```swift
Text("Live room")
    .onDisappear {
        print("Live room disappeared")
    }
```

* Được gọi khi view biến mất theo semantics của container; thời điểm phụ thuộc loại view. Không bảo đảm object đã giải phóng, transition đã kết thúc hoặc app đã vào background.
* Dùng dừng timer/animation hoặc visibility-scoped subscription, flush tracking nếu phù hợp.
* Không tự disconnect WebSocket dùng chung toàn app chỉ vì một screen biến mất; chọn owner theo phạm vi connection.

#### Kết thúc identity và deinit

View struct copyable thông thường không có deinit. Khi identity bị loại bỏ, framework kết thúc state storage tương ứng; class ViewModel chỉ deinit khi không còn strong owner (có thể muộn hơn do Task, cache, coordinator hoặc subscription). onDisappear khác deinit.

### 3. So sánh với UIViewController lifecycle

| UIKit | SwiftUI | Khác biệt quan trọng |
| --- | --- | --- |
| init | View.init | SwiftUI value có thể được tạo lại nhiều lần |
| loadView | body / view composition | Declarative, không tạo root UIView thủ công |
| viewDidLoad | Không có tương đương trực tiếp | .task + guard/model ownership cho initial load |
| viewWillAppear | onAppear / .task | Không đảm bảo cùng thời điểm transition |
| viewDidAppear | Không có callback chính xác tương đương | onAppear không chứng minh frame/animation đã hoàn tất |
| viewWillLayoutSubviews / viewDidLayoutSubviews | Layout / GeometryReader | Nhiều layout passes, không có callback 1:1 |
| viewWillDisappear / viewDidDisappear | onDisappear | Không phân tách chính xác trước/sau transition |
| deinit | Model class deinit / identity removal | View value không phải object có ARC lifecycle riêng |
| App/Scene lifecycle | @Environment scenePhase | Tách biệt screen appearance |

Xem thêm [UIViewController lifecycle](../fundamentals/uiviewcontroller-lifecycle.md).

### 4. Thực hành log lifecycle: Screen A → Screen B → Pop A

Ví dụ iOS 16+, chạy từng thao tác và xem console Xcode.

```swift
import SwiftUI

final class LifecycleModel: ObservableObject {
    let name: String

    init(name: String) {
        self.name = name
        print(name, "model init")
    }

    deinit {
        print(name, "model deinit")
    }
}

struct LifecycleScreen: View {
    let name: String
    @State private var count = 0
    @StateObject private var model: LifecycleModel

    init(name: String) {
        self.name = name
        _model = StateObject(wrappedValue: LifecycleModel(name: name))
        print(name, "view init")
    }

    var body: some View {
        let _ = print(name, "body", count, model.name)

        VStack(spacing: 20) {
            Text("Screen " + name)
            Button("Count: " + String(count)) {
                count += 1
            }

            if name == "A" {
                NavigationLink("Push B") {
                    LifecycleScreen(name: "B")
                }
            }
        }
        .navigationTitle(name)
        .onAppear { print(name, "onAppear") }
        .onDisappear { print(name, "onDisappear") }
        .task {
            print(name, "task start")
            do {
                // Mô phỏng work theo visibility.
                try await Task.sleep(nanoseconds: 60_000_000_000)
                print(name, "task completed")
            } catch {
                print(name, "task cancelled")
            }
        }
    }
}

struct LifecycleDemo: View {
    var body: some View {
        NavigationStack {
            LifecycleScreen(name: "A")
        }
    }
}
```

Log minh họa có thể quan sát, không phải expected output cố định:

```text
Show A:
A view init
A model init
A body 0 A
A onAppear
A task start

Tap Count:
A body 1 A
// Không mặc định gọi lại onAppear, không reset count.

Push A -> B:
B view init
B model init
B body 0 B
A onDisappear
B onAppear
A task cancelled
B task start

Pop B -> A:
B onDisappear
A onAppear
B task cancelled
A task start
B model deinit (khi hết strong references)
// A count vẫn là 1 nếu identity được giữ.
```

NavigationStack thường giữ state của destination còn trong stack. Container/OS có thể tạo view trước, giữ lại view/model hoặc sắp xếp callbacks khác nhau; log model deinit có thể đến muộn. Không dùng số lần init/body/onAppear hoặc thứ tự log trên làm business contract.

| Tình huống | Điều thường xảy ra | State |
| --- | --- | --- |
| Mở A | init/body, appearance, task | Initial state |
| Count thay đổi | body có thể chạy lại | Count tăng |
| Push B | B xuất hiện, A có thể disappear | A thường được giữ |
| Pop B | A xuất hiện lại, B bị remove | A giữ state; B kết thúc identity nếu bị loại bỏ |
| Present/dismiss sheet | Sheet có lifecycle riêng; A có thể vẫn xuất hiện | Không giả định A onDisappear |
| Đổi tab | Appearance phụ thuộc container | State có thể được giữ |
| Scroll lazy list | Row appear/disappear có thể lặp | Không dùng row appearance làm one-time init |
| Đổi .id | Subtree identity mới | Local state reset |
| App background | scenePhase thay đổi | Không bảo đảm onDisappear |

### 5. Identity và lifetime của state

Structural identity phụ thuộc vị trí và kiểu view trong hierarchy; explicit identity có thể dùng .id hoặc stable ID của ForEach.

```swift
struct IdentityDemo: View {
    @State private var show = true
    @State private var version = 0

    var body: some View {
        VStack {
            Button("Show / Hide") { show.toggle() }
            Button("Reset child") { version += 1 }

            if show {
                LocalCounter()
                    .id(version)
            }
        }
    }
}

struct LocalCounter: View {
    @State private var count = 0

    var body: some View {
        Button("Count: " + String(count)) {
            count += 1
        }
    }
}
```

* Parent body chạy lại nhưng child identity giữ nguyên: count vẫn còn.
* show false loại bỏ child, show true tạo identity mới: count về 0.
* version đổi làm explicit identity đổi: state và StateObject của subtree có thể được khởi tạo lại.
* Không dùng .id(UUID()) mỗi render hoặc ForEach index cho collection reorder/insert/delete nếu state gắn với item; dùng ID nghiệp vụ ổn định.

| Property wrapper | Lifetime |
| --- | --- |
| @State | Storage theo view identity |
| @StateObject | Một owned ObservableObject theo identity; init expression được trì hoãn qua autoclosure |
| @ObservedObject | Observe model do nơi khác sở hữu; không bảo đảm giữ model ổn định khi view value được tạo lại |
| @Binding | Trỏ tới source of truth của owner |
| @State + @Observable (iOS 17+) | Giữ observable reference theo identity; expression tạo default object vẫn có thể được evaluate khi View value init |

Nếu parameter truyền vào StateObject thay đổi nhưng identity không đổi, model cũ vẫn được giữ; dùng method update, .task(id:) hoặc ownership khác, chỉ đổi .id khi thực sự muốn reset toàn subtree.

### 6. Gọi API lần đầu, refresh và cancellation

Không có viewDidLoad đúng nghĩa trong SwiftUI. Nếu nghiệp vụ yêu cầu load một lần mỗi model identity, dùng guard trong model, không chỉ đặt API vào onAppear. Ví dụ iOS 15+ (repository thật thay cho closure minh họa):

```swift
import SwiftUI

@MainActor
final class DetailModel: ObservableObject {
    @Published private(set) var title = ""
    @Published private(set) var error: String?
    @Published private(set) var isLoading = false

    private var loadedID: String?
    private var generation = 0

    func load(
        id: String,
        force: Bool = false,
        fetch: (String) async throws -> String
    ) async {
        if !force, loadedID == id { return }

        generation += 1
        let request = generation
        isLoading = true
        error = nil

        defer {
            if request == generation { isLoading = false }
        }

        do {
            let result = try await fetch(id)
            try Task.checkCancellation()
            guard request == generation else { return }
            title = result
            loadedID = id
        } catch {
            guard request == generation, !Task.isCancelled,
                  !(error is CancellationError) else { return }
            self.error = error.localizedDescription
        }
    }
}

struct DetailLifecycleView: View {
    let productID: String
    @StateObject private var model = DetailModel()

    var body: some View {
        VStack {
            Text(model.title)
            if model.isLoading { ProgressView() }
            if let error = model.error { Text(error) }
        }
        .task(id: productID) {
            await model.load(id: productID, fetch: fetch)
        }
    }

    private func fetch(_ id: String) async throws -> String {
        // Thay bằng repository.fetch(id).
        try await Task.sleep(nanoseconds: 500_000_000)
        return "Product " + id
    }
}
```

Guard loadedID giúp tránh load lại sau khi thành công cùng ID; nếu request bị cancel hoặc lỗi thì lần xuất hiện sau có thể retry. generation chặn response cũ ghi đè khi request overlap. Nếu cần refresh mỗi lần xuất hiện, bỏ guard theo nghiệp vụ hoặc dùng force. Với data phải tồn tại sau pop, đặt owner ở parent/store/repository thay vì local screen. Cache toàn app, dedup in-flight requests và screen-level initial load là các phạm vi khác nhau.

### 7. App/Scene lifecycle trong SwiftUI

App lifecycle không phải View lifecycle. iOS 14+ dùng App/WindowGroup và scenePhase; có thể dùng UIApplicationDelegateAdaptor khi cần tích hợp delegate SDK.

```text
App.init -> App.body -> Scene / WindowGroup
                            |
                          active
                            |
                         inactive
                            |
                         background
                            |
               inactive / active khi quay lại
```

Các chuyển đổi có thể bỏ qua trạng thái trung gian hoặc lặp, và hệ điều hành có thể terminate app ở background mà không có callback cuối đáng tin cậy.

```swift
import SwiftUI

struct SceneLifecycleView: View {
    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        Text("Scene lifecycle")
            // iOS 17+; iOS 14-16 dùng onChange nhận newValue.
            .onChange(of: scenePhase) { _, phase in
                switch phase {
                case .active:
                    print("Resume / refresh if needed")
                case .inactive:
                    print("Pause sensitive UI if needed")
                case .background:
                    print("Persist small changes / suspend work")
                @unknown default:
                    break
                }
            }
    }
}
```

* active: scene tương tác được; refresh token/data theo policy nếu cần.
* inactive: scene không active tạm thời (interruption/transition); không mặc định user đã logout.
* background: lưu state cần thiết, dừng tác vụ không cần thiết; iOS giới hạn background execution.
* App quay lại foreground không nhất thiết gọi onAppear vì screen identity và appearance có thể không đổi. Dùng scenePhase cho app/scene resume. Multi-window cần xác định scope từng scene; không giả định một scene background nghĩa toàn app background.

### 8. Áp dụng vào dự án Chat / Livestream / MVVM

| Tác vụ | Đặt ở đâu |
| --- | --- |
| Inject repository, nhận route ID | init nhẹ |
| Render loading/error/content | body |
| Fetch detail, pagination theo ID | .task / .task(id:) |
| Refresh khi quay lại | .task hoặc onAppear trigger theo policy |
| Tracking screen impression | onAppear với dedup và điều kiện visibility |
| Search/filter | .task(id:) + debounce/cancellation |
| Timer/animation theo screen | onAppear/onDisappear hoặc cancellable task |
| WebSocket connection dùng chung | Session/service owner, actor nếu shared mutable state |
| Subscribe room-specific events | Task/subscription theo screen hoặc room identity |
| Foreground reconnect / refresh token | scenePhase + session policy |
| Cleanup tài nguyên của model | Explicit cancel/stop, deinit khi phù hợp |

### Tài liệu tham khảo lifecycle

* [Apple WWDC — Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/)
* [Apple — View.onAppear](https://developer.apple.com/documentation/swiftui/view/onappear(perform:))
* [Apple — View.task](https://developer.apple.com/documentation/swiftui/view/task(priority:_:))
* [Apple — StateObject](https://developer.apple.com/documentation/swiftui/stateobject)
* [Apple — ScenePhase](https://developer.apple.com/documentation/swiftui/scenephase)

## Bài tập trong bài

- Chạy LifecycleDemo, tăng count, push/pop, đổi tab, present sheet và đưa app background; đối chiếu log với state còn hay mất. Thử đổi .id và kiểm tra model deinit. Thử đổi productID trong lúc fetch để kiểm tra cancellation.

## Kiểm tra kiến thức

**SwiftUI có viewDidLoad không?**

Không có callback tương đương 1:1. Dùng .task cho async initial load, guard theo model identity nếu chỉ cần một lần.

**init và body được gọi bao nhiêu lần?**

Có thể nhiều lần, framework quyết định; không đặt side effects ở đó.

**State đổi thì onAppear có gọi lại không?**

Không mặc định. State change có thể invalidate body; appearance thay đổi mới liên quan onAppear.

**Push B rồi pop về A, @State có reset không?**

Thường không nếu identity A vẫn giữ trong stack. Nếu identity bị remove/đổi thì state có thể reset.

**onAppear có tương đương viewDidAppear không?**

Không; không bảo đảm animation đã hoàn thành hay frame thực sự đã hiển thị.

**onDisappear có nghĩa ViewModel deinit không?**

Không. Model có thể vẫn được owner khác giữ, hoặc screen chỉ tạm bị che.

**.task khác Task trong onAppear thế nào?**

.task gắn cancellation với view; Task tự tạo cần quản lý handle/lifetime nếu muốn cancel khi screen biến mất.

**.task(id:) hoạt động thế nào?**

Khi ID đổi, task cũ được cancel và task mới bắt đầu; cần cooperative cancellation và chống stale result.

**Khi nào @StateObject được tạo lại?**

Khi ownership/identity mới được tạo; init của View chạy lại không đồng nghĩa tạo lại owned model.

**App vào background có gọi onDisappear không?**

Không bảo đảm. Quan sát scenePhase để xử lý scene lifecycle.

**Tại sao không dùng UUID() làm .id mỗi body?**

Identity đổi liên tục có thể reset state, tạo lại model/task và gây performance overhead.

## Bài thực hành

Log init, body, onAppear, onDisappear, .task khi push/pop và thay id; giải thích lúc state được giữ hay khởi tạo lại.

**Bài trước:** [SwiftUI: State, Binding, Observation và Layout](swiftui-state-layout.md)

**Bài tiếp theo:** [SwiftUI: MVVM, REST API và Navigation](swiftui-feature.md)
