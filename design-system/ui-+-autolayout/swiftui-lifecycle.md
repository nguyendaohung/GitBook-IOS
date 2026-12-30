# SwiftUI: View Lifecycle, Identity và Task

Vòng đời View trong SwiftUI (framework mô tả giao diện theo state) khác UIViewController của UIKit (framework giao diện truyền thống của iOS) vì View thường là một Struct mô tả giao diện. SwiftUI có thể tạo lại giá trị View nhiều lần mà vẫn giữ trạng thái phù hợp. Chúng ta sẽ lần lượt tìm hiểu init, body, onAppear, onDisappear và task, đồng thời xem chúng phù hợp với từng công việc nào.

## View lifecycle và identity

Khác với UIViewController là một class instance có lifecycle (vòng đời) callbacks, SwiftUI View thường là struct mô tả UI. Cần phân biệt ba vòng đời: **View value** (init/body có thể chạy nhiều lần), **View identity/state** (tồn tại khi identity được framework giữ) và **appearance/task** (gắn với việc view xuất hiện hoặc biến mất). Không có một chuỗi callback (hàm được gọi lại khi có sự kiện hoặc kết quả) cố định tương đương hoàn toàn UIKit.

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
* Dùng để nhận input, dependency và thiết lập giá trị ban đầu; không gọi API (giao diện giao tiếp giữa các thành phần/hệ thống), tracking hoặc khởi tạo resource nặng tại đây.
* Không tương đương viewDidLoad. @State/@StateObject (wrapper sở hữu ObservableObject theo identity) đã được gắn vào identity sẽ không tự reset chỉ vì init chạy lại.

#### body

* Mô tả UI dựa trên state/dependency hiện tại; SwiftUI có thể đọc body nhiều lần, gộp các thay đổi hoặc bỏ qua subtree không cần cập nhật.
* Body chạy lại không đồng nghĩa toàn bộ màn hình được render lại hoặc onAppear chạy lại.
* Giữ body nhẹ, không mutate state, gọi API, đăng ký observer (bên nhận sự kiện) hoặc thực hiện side effect tại đây.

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
* Cancellation (yêu cầu hủy tác vụ) là cooperative: kiểm tra Task.checkCancellation() sau await, không ghi phản hồi cũ không còn phù hợp; service phải hỗ trợ cancellation nếu muốn dừng work.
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
* iOS 17 có overload (nạp chồng hàm theo signature) initial: true để chạy cả lần đầu; iOS 14+ có overload closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) nhận newValue (deprecated từ iOS 17).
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

* Được gọi khi view biến mất theo semantics của container; thời điểm phụ thuộc loại view. Không bảo đảm object đã giải phóng, transition đã kết thúc hoặc app đã vào background (đang ở hậu cảnh).
* Dùng dừng timer/animation hoặc visibility-scoped subscription, flush tracking nếu phù hợp.
* Không tự disconnect WebSocket (kết nối hai chiều duy trì) dùng chung toàn app chỉ vì một screen biến mất; chọn owner theo phạm vi connection.

#### Kết thúc identity và deinit

View struct copyable thông thường không có deinit (hàm chạy khi đối tượng được giải phóng). Khi identity bị loại bỏ, framework kết thúc state storage tương ứng; class ViewModel (thành phần xử lý state và intent cho View) chỉ deinit khi không còn strong owner (có thể muộn hơn do Task, cache, coordinator hoặc subscription). onDisappear khác deinit.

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

NavigationStack thường giữ state của destination còn trong stack. Container/OS có thể tạo view trước, giữ lại view/model hoặc sắp xếp callbacks khác nhau; log model deinit có thể đến muộn. Không dùng số lần init/body/onAppear hoặc thứ tự log trên làm quy ước nghiệp vụ.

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

Structural identity phụ thuộc vị trí và kiểu view trong hierarchy; explicit identity có thể dùng .id hoặc stable ID (định danh ổn định) của ForEach.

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

Nếu parameter truyền vào StateObject thay đổi nhưng identity không đổi, model cũ vẫn được giữ; dùng method update, .task(id:) hoặc ownership (quyền sở hữu và quản lý vòng đời) khác, chỉ đổi .id khi thực sự muốn reset toàn subtree.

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

App lifecycle không phải View lifecycle. iOS 14+ dùng App/WindowGroup và scenePhase; có thể dùng UIApplicationDelegateAdaptor khi cần tích hợp delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) SDK (bộ công cụ và thư viện phát triển).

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
* inactive: scene không active tạm thời (interruption/transition); không mặc định người dùng đã logout.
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

## Ba vòng đời cần tách biệt

View value được SwiftUI khởi tạo và đánh giá body theo nhu cầu; identity xác định state storage tồn tại qua những lần tạo lại; task/appearance liên quan sự hiện diện của view. App scenePhase là phạm vi thứ tư ở cấp scene. Ví dụ push Detail làm Gallery không xuất hiện nhưng state query có thể vẫn được giữ. Nếu đổi .id vô điều kiện, SwiftUI coi view là identity mới và có thể tạo state/task mới.

## Kiểm tra kiến thức

### 1. init và body được gọi bao nhiêu lần?

Không có số lần bảo đảm. Parent update, dependency thay đổi, layout/reconciliation có thể dẫn tới tạo lại View value hoặc body evaluation. init không phải viewDidLoad, body không phải dấu hiệu pixel đã render. Giữ body thuần mô tả; công việc cần vòng đời dùng .task / onAppear có điều kiện và state owner.

### 2. .task khác Task trong onAppear thế nào?

Modifier .task liên kết tác vụ async với sự hiện diện của view; SwiftUI hủy khi view rời vòng đời phù hợp, còn .task(id:) restart khi ID đổi. Task { } tạo trong onAppear là unstructured task; cần lưu handle, cancel và quản lý vòng đời nếu công việc không được phép chạy tiếp. Dù dùng cách nào, cancellation là cooperative và cần chống kết quả cũ.

### 3. Push B rồi pop về A, @State có reset không?

Có thể không reset nếu A còn cùng identity trong navigation hierarchy. Nhưng nếu A bị loại khỏi tree hoặc identity thay đổi thì state có thể khởi tạo lại. Không dựa vào push/pop như bảo đảm persistence. State cần tồn tại lâu hơn màn hình nên nằm trong owner có vòng đời phù hợp như ViewModel/repository.

### Câu hỏi ôn tập bổ sung

**SwiftUI có viewDidLoad không?**

Không có callback tương đương một-một với UIViewController.viewDidLoad. View struct có thể được tạo lại; onAppear có thể lặp khi entry xuất hiện, .task gắn async work theo lifecycle view. Nếu cần load once theo feature vòng đời, ViewModel/owner giữ state đã load và retry/cancel policy.

**State đổi thì onAppear có gọi lại không?**

Không nhất thiết. State mutation có thể invalidation/body evaluation nhưng không khiến view biến mất rồi xuất hiện. Nếu state làm điều kiện hiển thị hoặc identity thay đổi, appearance có thể lặp. Không đặt logic dựa vào giả định mỗi body eval sinh onAppear.

**onAppear có tương đương viewDidAppear không?**

Không có bảo đảm timing/transition giống UIKit. onAppear liên quan sự xuất hiện của view trong hierarchy, có thể gọi nhiều lần tùy container/identity. Công việc cần UI transition hoàn tất phải dùng cơ chế phù hợp, không ánh xạ máy móc lifecycle UIKit.

**onDisappear có nghĩa ViewModel deinit không?**

Không. View có thể không còn visible trong push navigation/tab nhưng owner hoặc state storage vẫn tồn tại. Model được retain bởi parent/coordinator/task cũng có thể sống lâu hơn. Kết nối callback cancel theo vòng đời cần thiết, kiểm tra deinit/Memory Graph khi owner đáng ra đã mất.

**.task(id:) hoạt động thế nào?**

SwiftUI tạo task cho view và khi id thay đổi theo Equatable quy ước, task cũ được yêu cầu cancel và task mới chạy với ID mới. Ví dụ .task(id: query) tải kết quả query hiện tại. Kiểm tra Task.isCancelled/generation trước apply, vì cancellation không tự dừng mọi code hay server work.

**Khi nào @StateObject được tạo lại?**

Model StateObject được giữ theo identity của view, không khởi tạo mới chỉ vì parent tạo View struct lại. Khi view thật sự bị loại khỏi hierarchy/identity thay, state storage có thể tạo mới. Input initializer đổi không mặc định recreate model; truyền dependency/explicit update hoặc đổi identity khi thật sự muốn reset.

**App vào background có gọi onDisappear không?**

Không bảo đảm. App scene đổi phase có thể không loại view khỏi hierarchy. Dùng scenePhase/app lifecycle để dừng timer/refresh theo active/background, onDisappear để xử lý view appearance. Với app kill không trông chờ callback; persist dữ liệu đúng lúc.

**Tại sao không dùng UUID() làm .id mỗi body?**

Một UUID mới mỗi lần body đánh giá làm SwiftUI coi subtree là identity mới, có thể reset @State, StateObject, task hoặc animation, tăng recreation. Dùng model remoteID/stable identity; chỉ đổi .id có chủ đích khi cần reset một subtree.

## Bài thực hành

- Chạy LifecycleDemo, tăng count, push/pop, đổi tab, present sheet và đưa app background; đối chiếu log với state còn hay mất. Thử đổi .id và kiểm tra model deinit. Thử đổi productID trong lúc fetch để kiểm tra cancellation.
- Log init, body, onAppear, onDisappear, .task khi push/pop và thay id; giải thích lúc state được giữ hay khởi tạo lại.

**Bài trước:** [SwiftUI: State, Binding, Observation và Layout](swiftui-state-layout.md)

**Bài tiếp theo:** [SwiftUI: MVVM, REST API và Navigation](swiftui-feature.md)
