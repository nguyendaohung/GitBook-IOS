# SwiftUI

## 1. Định nghĩa

SwiftUI là framework declarative UI của Apple (iOS 13+). Thay vì trực tiếp thay đổi từng UIView, ta mô tả UI tương ứng với state hiện tại. Khi dependency thay đổi, SwiftUI tính lại body cần thiết, đối chiếu identity và cập nhật UI.

UIKit là imperative UI: tạo UIView/UIViewController, cấu hình constraint, quản lý lifecycle, nhận event rồi gọi code thay đổi view (set text, reloadData...). UIKit vẫn là framework native hiện đại; SwiftUI không thay thế mọi API UIKit.

```text
UIKit:   Event → Controller → mutate model → update từng view
SwiftUI: Event → update state → body(state) → framework update UI
```

| Tiêu chí | UIKit | SwiftUI |
| --- | --- | --- |
| UI | UIView/UIViewController (reference type) | View thường là struct, mô tả UI |
| Update | Gọi update/reload/snapshot, binding tự thiết kế | State thay đổi kích hoạt cập nhật dependency |
| Layout | Auto Layout, frame, UIStackView | HStack/VStack/ZStack, modifier, size proposal |
| Lifecycle | viewDidLoad, viewWillAppear, viewDidDisappear... | Identity, onAppear/onDisappear, task |
| List | UITableView/UICollectionView, reusable cells | List, ForEach, LazyVStack/LazyVGrid |
| Navigation | UINavigationController, present/dismiss | NavigationStack, path, sheet/alert theo state |
| Data binding | Delegate, closure, Combine, RxSwift | @State, @Binding, ObservableObject/Observation |
| Custom UI | UIView subclass, Core Animation, drawing | View composition, Shape, Canvas, representable |
| OS | Hỗ trợ app có deployment target cũ | API mới khác nhau theo iOS version |
| Testing | XCTest/UI test, VC/service test | Test state/model, preview, XCUITest |

### Khi nào sử dụng?

* App UIKit lớn, UI tùy chỉnh phức tạp, SDK phụ thuộc UIKit hoặc hỗ trợ OS cũ: giữ UIKit, migrate từng màn hình.
* Feature mới có UI theo state (settings, paywall, form, gallery): SwiftUI giảm boilerplate, dễ composition.
* Không kết luận framework nào luôn nhanh hơn. Profile launch, scrolling, memory, layout trên device thật. SwiftUI có thể tốn chi phí nếu identity không ổn định hoặc body làm việc nặng; UIKit có thể lag khi main thread xử lý layout/image decode.

## 2. Cùng một màn hình Counter bằng hai framework

### UIKit

```swift
import UIKit

final class CounterViewController: UIViewController {
    private var count = 0
    private let countLabel = UILabel()
    private let incrementButton = UIButton(type: .system)

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        incrementButton.setTitle("Increment", for: .normal)
        incrementButton.addTarget(self, action: #selector(increment),
                                  for: .touchUpInside)

        let stack = UIStackView(arrangedSubviews: [countLabel, incrementButton])
        stack.axis = .vertical
        stack.alignment = .center
        stack.spacing = 16
        stack.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(stack)
        NSLayoutConstraint.activate([
            stack.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            stack.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        ])
        render()
    }

    @objc private func increment() {
        count += 1
        render()
    }

    private func render() {
        countLabel.text = "Count: \(count)"
    }
}
```

Controller sở hữu count và label. Nếu đổi count mà quên gọi render(), UI không tự đổi. UIKit có thể dùng binding/Combine/RxSwift để tự động hóa render; imperative không nghĩa là không có data binding.

### SwiftUI

```swift
import SwiftUI

struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("Count: \(count)")
            Button("Increment") {
                count += 1
            }
        }
    }
}
```

@State là storage do SwiftUI quản lý theo identity của CounterView. Khi count đổi, body được đánh giá lại; không cần giữ UILabel hay gọi render(). View struct có thể được tạo lại nhiều lần mà state vẫn còn nếu identity không đổi.

## 3. State, Binding và data flow

| Wrapper | Ownership | Sử dụng |
| --- | --- | --- |
| @State | View sở hữu storage | Giá trị local, ví dụ showSheet, selectedTab; iOS 17 có thể giữ @Observable reference |
| @Binding | Không sở hữu, đọc/ghi storage của owner | Child chỉnh state của parent |
| @StateObject | View sở hữu ObservableObject | Model tạo một lần theo identity, iOS 14+ |
| @ObservedObject | Không sở hữu lifetime | Model được parent/DI truyền vào |
| @EnvironmentObject | Không sở hữu | ObservableObject được inject vào environment |
| @Environment | Đọc environment value | dismiss, colorScheme, locale, dependency |
| @Observable / @Bindable | Observation iOS 17+ | Theo dõi property được đọc; tạo binding tới model |

```swift
import SwiftUI

struct SettingsView: View {
    @State private var notificationsEnabled = false

    var body: some View {
        VStack {
            NotificationToggle(isEnabled: $notificationsEnabled)
            Text(notificationsEnabled ? "Enabled" : "Disabled")
        }
    }
}

struct NotificationToggle: View {
    @Binding var isEnabled: Bool

    var body: some View {
        Toggle("Notifications", isOn: $isEnabled)
    }
}
```

$notificationsEnabled là projected value kiểu Binding<Bool>. Child không copy giá trị sang @State vì sẽ tạo hai nguồn sự thật khác nhau. Binding không tự lưu vào server/UserDefaults; persistence là trách nhiệm model/service.

### ObservableObject (iOS 14+) và Observation (iOS 17+)

```swift
import SwiftUI

@MainActor
final class LegacyProfileModel: ObservableObject {
    @Published var name = ""
    @Published private(set) var isSaving = false

    func save() async {
        guard !isSaving else { return }
        isSaving = true
        defer { isSaving = false }
        // Gọi repository thực tế tại đây.
    }
}

struct LegacyProfileView: View {
    @StateObject private var model = LegacyProfileModel()

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            Button("Save") {
                Task { await model.save() }
            }
            .disabled(model.isSaving)
        }
    }
}
```

Nếu parent đã sở hữu model, child dùng @ObservedObject var model: LegacyProfileModel. Không tạo @ObservedObject inline rồi kỳ vọng lifetime ổn định.

```swift
import SwiftUI
import Observation

@Observable
@MainActor
final class ProfileModel {
    var name = ""
    var email = ""
}

struct ModernProfileView: View {
    @State private var model = ProfileModel()

    var body: some View {
        ProfileForm(model: model)
    }
}

struct ProfileForm: View {
    @Bindable var model: ProfileModel

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            TextField("Email", text: $model.email)
        }
    }
}
```

Observation theo dõi property được đọc trong body; không cần @Published. @Bindable tạo binding, không tạo ownership. Cả hai mô hình cần main actor cho UI state; Observation không tự đảm bảo thread safety.

## 4. SwiftUI View lifecycle và identity

Khác với UIViewController là một class instance có lifecycle callbacks, SwiftUI View thường là struct mô tả UI. Cần phân biệt ba vòng đời: **View value** (init/body có thể chạy nhiều lần), **View identity/state** (tồn tại khi identity được framework giữ) và **appearance/task** (gắn với việc view xuất hiện hoặc biến mất). Không có một chuỗi callback cố định tương đương hoàn toàn UIKit.

### 4.1. Sơ đồ vòng đời SwiftUI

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

### 4.2. Ý nghĩa và cách sử dụng từng giai đoạn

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

### 4.3. So sánh với UIViewController lifecycle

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

### 4.4. Thực hành log lifecycle: Screen A → Screen B → Pop A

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

### 4.5. Identity và lifetime của state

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

### 4.6. Gọi API lần đầu, refresh và cancellation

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

### 4.7. App/Scene lifecycle trong SwiftUI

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

### 4.8. Áp dụng vào dự án Chat / Livestream / MVVM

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

### 4.9. Câu hỏi phỏng vấn về lifecycle

**Q: SwiftUI có viewDidLoad không?** Không có callback tương đương 1:1. Dùng .task cho async initial load, guard theo model identity nếu chỉ cần một lần.

**Q: init và body được gọi bao nhiêu lần?** Có thể nhiều lần, framework quyết định; không đặt side effects ở đó.

**Q: State đổi thì onAppear có gọi lại không?** Không mặc định. State change có thể invalidate body; appearance thay đổi mới liên quan onAppear.

**Q: Push B rồi pop về A, @State có reset không?** Thường không nếu identity A vẫn giữ trong stack. Nếu identity bị remove/đổi thì state có thể reset.

**Q: onAppear có tương đương viewDidAppear không?** Không; không bảo đảm animation đã hoàn thành hay frame thực sự đã hiển thị.

**Q: onDisappear có nghĩa ViewModel deinit không?** Không. Model có thể vẫn được owner khác giữ, hoặc screen chỉ tạm bị che.

**Q: .task khác Task trong onAppear thế nào?** .task gắn cancellation với view; Task tự tạo cần quản lý handle/lifetime nếu muốn cancel khi screen biến mất.

**Q: .task(id:) hoạt động thế nào?** Khi ID đổi, task cũ được cancel và task mới bắt đầu; cần cooperative cancellation và chống stale result.

**Q: Khi nào @StateObject được tạo lại?** Khi ownership/identity mới được tạo; init của View chạy lại không đồng nghĩa tạo lại owned model.

**Q: App vào background có gọi onDisappear không?** Không bảo đảm. Quan sát scenePhase để xử lý scene lifecycle.

**Q: Tại sao không dùng UUID() làm .id mỗi body?** Identity đổi liên tục có thể reset state, tạo lại model/task và gây performance overhead.

**Bài tập:** Chạy LifecycleDemo, tăng count, push/pop, đổi tab, present sheet và đưa app background; đối chiếu log với state còn hay mất. Thử đổi .id và kiểm tra model deinit. Thử đổi productID trong lúc fetch để kiểm tra cancellation.

### Tài liệu tham khảo lifecycle

* [Apple WWDC — Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/)
* [Apple — View.onAppear](https://developer.apple.com/documentation/swiftui/view/onappear(perform:))
* [Apple — View.task](https://developer.apple.com/documentation/swiftui/view/task(priority:_:))
* [Apple — StateObject](https://developer.apple.com/documentation/swiftui/stateobject)
* [Apple — ScenePhase](https://developer.apple.com/documentation/swiftui/scenephase)

## 5. Layout: Auto Layout vs SwiftUI

UIKit giải hệ constraint theo priority/intrinsic size. SwiftUI dùng size proposal: parent đề xuất kích thước, child chọn size, parent đặt child. Modifier tạo view mới bao quanh view cũ, thứ tự quan trọng.

```swift
Text("Hello")
    .padding(16)
    .background(Color.blue) // background bao cả padding

Text("Hello")
    .background(Color.blue)
    .padding(16) // padding nằm ngoài background
```

* VStack/HStack tương tự stack view nhưng không đồng nhất constraint. Spacer() chiếm không gian linh hoạt; layoutPriority hỗ trợ phân bổ size, không phải Auto Layout priority 1000.
* .frame(maxWidth: .infinity, alignment: .leading) nhận width đề xuất; không đặt width cứng theo UIScreen để hỗ trợ split view.
* GeometryReader nhận proposal và thường chiếm không gian có sẵn; dùng khi thực sự cần geometry, không lồng tùy ý.
* safeAreaInset, safe area, ScrollView, Dynamic Type; fixedSize chỉ khi cần intrinsic size, tránh text overflow.
* LazyVStack/LazyVGrid tạo content khi cần; List có behavior row/selection/swipe, không mặc định giống UITableView cell lifecycle.

## 6. MVVM + REST API thực tế: danh sách sản phẩm

Ví dụ chạy từ iOS 15+, endpoint minh họa; truyền URL backend thật khi tích hợp. Repository độc lập UI, ViewModel chịu trách nhiệm state, View chỉ render.

```swift
import Foundation

struct Product: Decodable, Identifiable, Hashable, Sendable {
    let id: Int
    let title: String
}

protocol ProductRepository: Sendable {
    func fetchProducts() async throws -> [Product]
}

struct RemoteProductRepository: ProductRepository {
    let url: URL

    func fetchProducts() async throws -> [Product] {
        let (data, response) = try await URLSession.shared.data(from: url)
        guard let response = response as? HTTPURLResponse,
              (200..<300).contains(response.statusCode) else {
            throw URLError(.badServerResponse)
        }
        return try JSONDecoder().decode([Product].self, from: data)
    }
}
```

```swift
import SwiftUI

@MainActor
final class ProductsModel: ObservableObject {
    enum State {
        case idle, loading, loaded([Product]), failed(String)
    }

    @Published private(set) var state: State = .idle
    private let repository: any ProductRepository
    private var generation = 0

    init(repository: any ProductRepository) {
        self.repository = repository
    }

    func load() async {
        generation += 1
        let requestID = generation
        state = .loading
        do {
            let products = try await repository.fetchProducts()
            try Task.checkCancellation()
            guard requestID == generation else { return }
            state = .loaded(products)
        } catch is CancellationError {
            guard requestID == generation else { return }
            state = .idle
        } catch {
            guard requestID == generation else { return }
            state = Task.isCancelled ? .idle : .failed("Could not load products")
        }
    }
}

struct ProductsView: View {
    @StateObject private var model: ProductsModel

    init(repository: any ProductRepository) {
        _model = StateObject(wrappedValue: ProductsModel(repository: repository))
    }

    var body: some View {
        Group {
            switch model.state {
            case .idle, .loading:
                ProgressView()
            case .loaded(let products):
                if products.isEmpty {
                    Text("No products")
                } else {
                    List(products) { product in
                        Text(product.title)
                    }
                }
            case .failed(let message):
                VStack {
                    Text(message)
                    Button("Retry") { Task { await model.load() } }
                }
            }
        }
        .task { await model.load() }
        .refreshable { await model.load() }
    }
}
```

Generation chống stale response khi refresh và retry overlap. Cancellation không đảm bảo server dừng xử lý, chỉ không dùng kết quả cũ. Production có thể giữ content khi refresh, thêm pagination và offline cache. Unit test inject fake repository trả success/failure, không cần render UI.

## 7. Navigation

UIKit pushViewController/popViewController, present/dismiss; Coordinator giữ navigation. SwiftUI NavigationStack (iOS 16+) quản lý stack dựa trên value/path.

```swift
import SwiftUI

struct CatalogView: View {
    @State private var path: [Int] = []

    var body: some View {
        NavigationStack(path: $path) {
            List([1, 2, 3], id: \.self) { id in
                NavigationLink("Product \(id)", value: id)
            }
            .navigationTitle("Catalog")
            .navigationDestination(for: Int.self) { id in
                Text("Detail \(id)")
            }
        }
    }
}
```

path.append(id) push bằng code; path.removeAll() pop root. Với app lớn dùng enum Route: Hashable, Coordinator/router quản lý deep link và auth guard. sheet(item:) cho optional identifiable item, tránh hai boolean bất đồng bộ. NavigationView cho OS cũ; kiểm tra availability.

## 8. UIKit ↔ SwiftUI

### Nhúng SwiftUI vào UIKit (UIHostingController)

```swift
import UIKit
import SwiftUI

final class LegacyCatalogController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        let host = UIHostingController(rootView: CounterView())
        addChild(host)
        host.view.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(host.view)
        NSLayoutConstraint.activate([
            host.view.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            host.view.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor),
            host.view.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            host.view.trailingAnchor.constraint(equalTo: view.trailingAnchor)
        ])
        host.didMove(toParent: self)
    }
}
```

Có thể push/present hosting controller thay vì containment. Khi remove child: willMove(toParent:nil), remove view, removeFromParent. Dùng chung ViewModel/service thay vì copy state qua hai UI.

### Nhúng UIKit vào SwiftUI (UIViewRepresentable)

```swift
import SwiftUI
import UIKit

struct LegacyTextField: UIViewRepresentable {
    @Binding var text: String

    func makeCoordinator() -> Coordinator { Coordinator(self) }

    func makeUIView(context: Context) -> UITextField {
        let field = UITextField()
        field.borderStyle = .roundedRect
        field.addTarget(context.coordinator,
                        action: #selector(Coordinator.changed(_:)),
                        for: .editingChanged)
        return field
    }

    func updateUIView(_ uiView: UITextField, context: Context) {
        context.coordinator.parent = self
        if uiView.text != text { uiView.text = text }
    }

    final class Coordinator: NSObject {
        var parent: LegacyTextField

        init(_ parent: LegacyTextField) { self.parent = parent }

        @objc func changed(_ field: UITextField) {
            parent.text = field.text ?? ""
        }
    }
}
```

makeUIView tạo view, updateUIView đồng bộ khi state đổi; Coordinator chuyển delegate/event về Binding. Không set state vô điều kiện trong updateUIView, dễ vòng lặp. UIViewControllerRepresentable cho SDK có UIViewController. dismantleUIView để cleanup observer/resource.

## 9. Performance: UIKit vs SwiftUI

SwiftUI không mặc định nhanh hơn UIKit vì dùng struct. View value chỉ là mô tả UI; cả hai framework vẫn phải quản lý layout, rendering, bộ nhớ và tài nguyên hệ thống. Chọn framework theo workload, khả năng kiểm soát, deployment target và kết quả profiling.

| Tiêu chí | UIKit | SwiftUI |
| --- | --- | --- |
| UI update | Cập nhật UIView trực tiếp hoặc binding | State-driven, dependency tracking và reconciliation |
| Memory | ARC, UIView/CALayer, cell reuse | View value, identity/state storage, dependency graph, reference resources |
| Layout | Auto Layout hoặc manual layout | Size proposal, measurement, placement |
| List | UITableView/UICollectionView, explicit reuse | List, LazyVStack/LazyVGrid |
| Animation | UIView animation, Core Animation | State-driven animation, Transaction |
| Granularity | Developer kiểm soát item/property cập nhật | Framework xác định từ dependency và identity |
| Tối ưu | Kiểm soát sâu reuse, prefetch, invalidation | Thu hẹp dependency, stable identity, giữ body nhẹ |

### 9.1. Cơ chế cập nhật UI

```text
UIKit:
Event -> Model update -> Update specific UIView
                       -> Layout / Display if needed -> Frame

SwiftUI:
Event -> State update -> Dependency invalidation
                      -> Evaluate relevant body
                      -> Reconcile identity / changes
                      -> Layout / Display if needed -> Frame
```

Ví dụ UIKit cập nhật trực tiếp label:

```swift
import UIKit

final class CounterController: UIViewController {
    private var count = 0
    private let countLabel = UILabel()

    func increment() {
        count += 1
        countLabel.text = String(count)
    }
}
```

Ví dụ SwiftUI:

```swift
import SwiftUI

struct PerformanceCounter: View {
    @State private var count = 0

    var body: some View {
        VStack {
            Text(String(count))
            Button("Increment") { count += 1 }
        }
    }
}
```

UIKit có thể thay đúng một property mà không cần tính lại mô tả view; đổi text vẫn có thể trigger layout/display. SwiftUI theo dõi dependency, tính lại body cần thiết và reconcile để cập nhật UI. Phân biệt:

* Body evaluation: tạo mô tả UI mới.
* Reconciliation: xác định thay đổi dựa trên identity/dependencies.
* Layout: xác định size/position.
* Rendering/compositing: tạo và hiển thị frame.

Body chạy lại không đồng nghĩa toàn bộ UI render lại. Framework có thể coalesce nhiều state changes; không giả định mỗi assignment tương ứng một frame. UIKit cũng hỗ trợ reactive binding, nên không phải mọi UIKit app đều update bằng tay.

### 9.2. Memory management: struct không đồng nghĩa không có heap

```text
UIKit:
Controller -> Root UIView -> UILabel / UIButton / CALayer
              (object identity, ARC, persistent hierarchy)

SwiftUI:
View value #1 ---+
                 +-> Identity / State storage
View value #2 ---+          |
                             v
                    Layout / Rendering resources
```

UIKit giữ class instances và có thể cập nhật/tái sử dụng chúng thay vì tạo mới. Chi phí có thể gồm heap allocation, ARC, hierarchy, layer, constraints.

SwiftUI View thường là struct nhẹ; View value có thể tạo lại trong khi state và resource vẫn được giữ theo identity. SwiftUI vẫn sử dụng bộ nhớ cho dependency graph, layout, rendering và reference objects (ViewModel, backing storage, platform views). Không thể suy ra RAM/CPU chỉ từ MemoryLayout<View> hoặc struct vs class.

@StateObject ổn định lifetime của owned model theo identity; @State với @Observable giữ reference theo identity nhưng không nên đặt initialization nặng trong View init. COW collection giúp giảm copy khi chỉ đổi field khác; giữ snapshot lớn và mutate liên tục có thể tăng memory/CPU. Xem [Struct vs Class](../fundamentals/struct-vs-class.md).

### 9.3. Danh sách lớn: UITableView/UICollectionView vs List/LazyVStack

UIKit có explicit cell reuse. Cell rời vùng hiển thị có thể vào reuse pool và được dùng cho item khác. Số lượng cell thực tế phụ thuộc viewport, prefetch, layout và animation.

```swift
// Trong UITableViewDataSource, đã register MessageCell.
func tableView(
    _ tableView: UITableView,
    cellForRowAt indexPath: IndexPath
) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(
        withIdentifier: "MessageCell", for: indexPath
    )
    var config = cell.defaultContentConfiguration()
    config.text = messages[indexPath.row].content
    cell.contentConfiguration = config
    return cell
}
```

```text
Before scroll: Cell A -> item 1 | Cell B -> item 2
After scroll:  Cell B -> item 2 | Cell A -> item 3
                                     (reuse)
```

prepareForReuse dùng reset transient state/cancel image request phù hợp. Khi request ảnh hoàn thành, kiểm tra represented item ID để tránh gắn ảnh sai cell. Prefetch và cancelPrefetch giúp chuẩn bị data/ảnh nhưng không đảm bảo được gọi cho mọi item.

SwiftUI có ba cách phổ biến:

```swift
// Giả sử Message: Identifiable và MessageRow đã định nghĩa.

// Eager container
ScrollView {
    VStack {
        ForEach(messages) { MessageRow(message: $0) }
    }
}

// Lazy content
ScrollView {
    LazyVStack {
        ForEach(messages) { MessageRow(message: $0) }
    }
}

// Container chuyên cho list
List(messages) { MessageRow(message: $0) }
```

| Container | Chi phí khởi tạo | Quản lý nội dung | Khi dùng |
| --- | --- | --- | --- |
| VStack | Non-lazy children | Không có virtualization chuyên biệt | Ít item, form nhỏ |
| LazyVStack/LazyVGrid | Tạo nội dung khi cần | Lazy; không có API reuse như UIKit | Feed/custom scroll |
| List | Framework tối ưu cho danh sách | Framework quản lý row/resources | Danh sách chuẩn, selection/swipe |
| UITableView/UICollectionView | Tạo/reuse cells khi cần | Explicit reuse, prefetch, layout invalidation | Cần kiểm soát chi tiết |

Lazy không đồng nghĩa cell reuse hoặc giải phóng row ngay khi offscreen. Không dựa vào implementation UIKit bên dưới List vì có thể thay đổi theo OS. Với List/ForEach, ID cần ổn định, tính ID phải rẻ; lọc collection trước ForEach thay vì condition làm số row thay đổi bên trong từng element nếu phù hợp. Tránh AnyView không cần thiết khi nó che cấu trúc view; đo thay vì cấm tuyệt đối.

UIKit tránh reloadData mỗi event khi có thể update item cụ thể (batch updates, diffable data source, reconfigureItems iOS 15+). Diffable snapshot cũng có chi phí, không apply toàn bộ snapshot liên tục khi không cần.

### 9.4. Dependency tracking: ObservableObject vs Observation

```swift
import SwiftUI

@MainActor
final class LegacyLiveModel: ObservableObject {
    @Published var username = ""
    @Published var viewerCount = 0
    @Published var messages: [String] = []
}

struct LegacyHeader: View {
    @ObservedObject var model: LegacyLiveModel

    var body: some View {
        Text(model.username)
    }
}
```

objectWillChange phát ở cấp object. Header chỉ đọc username vẫn có thể bị invalidated khi viewerCount thay đổi. Điều này không bảo đảm body chạy đúng một lần cho mỗi event; framework có thể gộp updates.

```swift
import SwiftUI
import Observation

// iOS 17+
@Observable
@MainActor
final class LiveModel {
    var username = ""
    var viewerCount = 0
    var messages: [String] = []
}

struct LiveHeader: View {
    let model: LiveModel

    var body: some View {
        Text(model.username)
    }
}
```

```text
ObservableObject:
viewerCount change -> objectWillChange -> observing views invalidated

Observation:
viewerCount change -> views tracking viewerCount
username-only view -> không bị invalidated chỉ vì thay đổi đó
```

Observation theo dõi property access trong body. Nếu parent đọc cả object/state lớn hoặc input khác đổi, child vẫn có thể được evaluate; không đảm bảo chỉ một view update trong mọi trường hợp. Observation không tự thread safe. Dùng @MainActor cho UI state, actor/service cho shared mutable data ngoài UI.

Nếu hỗ trợ iOS cũ, chia ObservableObject theo feature hoặc truyền input value nhỏ cho child. Không tạo ViewModel/subscription mới mỗi body. Dùng EquatableView khi equality rẻ, đúng semantics và profiling cho thấy có lợi; không bỏ sót closure/action hoặc state cần cập nhật.

### 9.5. Identity và incremental updates

```swift
// Sai: ID thay đổi mỗi lần đọc.
struct BadMessage: Identifiable {
    var id: UUID { UUID() }
    let content: String
}

// Đúng: ID ổn định theo nghiệp vụ.
struct StableMessage: Identifiable, Equatable, Sendable {
    let id: String
    let content: String
}
```

Stable ID cho phép framework đối chiếu item cũ/mới, giữ state và animation đúng item. UUID được tạo một lần lúc khởi tạo cũng có thể phù hợp với local item, nhưng không tạo lại khi render hoặc map dữ liệu mỗi lần. ForEach index không phù hợp khi insert/delete/reorder làm thay đổi identity của item. Tránh .id(UUID()) để ép refresh; reset subtree sẽ mất state và có thể tạo lại tasks/models.

Stable identity không có nghĩa update một row luôn O(1); container có thể cần duyệt IDs, reconcile hoặc layout. UIKit diffable data source cũng cần item identifiers ổn định.

### 9.6. Layout performance

```text
UIKit Auto Layout:
Constraints + intrinsic content size -> Solve -> Frames

SwiftUI:
Parent proposes size -> Child chooses size
                     -> Parent places child
                     -> Có thể lặp nhiều proposal/layout passes
```

UIKit: tránh tạo lại constraints mỗi layout pass; update constraint constants khi phù hợp, không gọi layoutIfNeeded liên tục. Manual layout trong layoutSubviews có thể hữu ích khi profiling chứng minh solver/layout là bottleneck.

SwiftUI: hạn chế nested layout không cần thiết, GeometryReader khi chỉ cần đọc geometry, tránh geometry -> state -> layout feedback loop. Dùng Layout protocol (iOS 16+) cho custom placement, cache measurement khi phù hợp. Không khẳng định size proposal luôn nhanh hơn constraint solving.

Cả hai: thử Dynamic Type, rotation, safe area, iPad, text wrapping và self-sizing/dynamic-height rows; tối ưu không được làm sai giao diện.

### 9.7. Rendering, animation và frame budget

| Refresh rate | Khoảng thời gian giữa frame |
| --- | ---: |
| 60 Hz | ~16.67 ms |
| 120 Hz | ~8.33 ms |

Đây là frame interval lý thuyết, không phải toàn bộ thời gian CPU dành cho app. ProMotion có refresh rate thay đổi. Hitches có thể do main-thread update/layout, render server/GPU hoặc image decoding/compositing; cần phân biệt bằng Instruments.

* UIKit: UIView.animate/CALayer cho phép điều khiển animation trực tiếp; tránh block main thread, excessive layout và implicit animation ngoài ý muốn.
* SwiftUI: withAnimation thay đổi state trong transaction; .animation(_:value:) giới hạn trigger; tránh animate toàn bộ list khi nhận batch lớn.
* Cả hai: downsample ảnh theo kích thước hiển thị, cache có giới hạn, tránh decode ảnh lớn trên main, giảm overdraw/offscreen rendering nếu đã xác định bottleneck.
* Không mặc định dùng drawingGroup/rasterization: có thêm chi phí texture/offscreen rendering, chỉ bật sau khi đo.

### 9.8. Giữ body nhẹ và chuyển work đúng executor

```swift
// Chưa tối ưu: sort/filter có thể lặp mỗi lần body được evaluate.
var body: some View {
    let visible = messages
        .filter { !$0.content.isEmpty }
        .sorted { $0.timestamp > $1.timestamp }
    return List(visible) { MessageRow(message: $0) }
}
```

Cách tốt hơn: chuẩn bị dữ liệu khi input thay đổi, chỉ publish kết quả. Với dữ liệu lớn, đưa CPU work ra khỏi main actor, không chỉ chuyển code từ View sang ViewModel.

```swift
import Foundation
import SwiftUI

struct FeedMessage: Identifiable, Sendable {
    let id: String
    let content: String
    let timestamp: Date
}

actor FeedProcessor {
    func prepare(_ input: [FeedMessage]) -> [FeedMessage] {
        input.filter { !$0.content.isEmpty }
            .sorted { $0.timestamp > $1.timestamp }
    }
}

@MainActor
final class FeedModel: ObservableObject {
    @Published private(set) var messages: [FeedMessage] = []
    private let processor = FeedProcessor()
    private var generation = 0

    func update(_ input: [FeedMessage]) async {
        generation += 1
        let request = generation
        let result = await processor.prepare(input)
        guard request == generation, !Task.isCancelled else { return }
        messages = result
    }
}

struct FeedView: View {
    @ObservedObject var model: FeedModel

    var body: some View {
        List(model.messages) { message in
            Text(message.content)
        }
    }
}
```

Actor riêng cung cấp isolation ngoài MainActor; không bảo đảm một OS thread cụ thể. Generation tránh stale results, cancellation check tránh publish từ task đã cancel; sort đồng bộ vẫn có thể chạy đến hết, cần cooperative checks/batching nếu workload dài. async/Task không mặc định đồng nghĩa background. Không decode, query DB, gọi API hoặc mutate state trong body.

### 9.9. Real-time performance: Chat / Livestream / Socket.IO

Ví dụ nhận hàng trăm event từ socket trong thời gian ngắn:

```text
Per event:
m1 -> update UI
m2 -> update UI
m3 -> update UI
...

Batch:
m1 + m2 + m3 -> buffer -> append once -> update UI
```

Không nhất thiết mỗi event tạo một frame, nhưng giảm số lần publish/apply snapshot có thể giảm CPU/layout overhead.

Ví dụ RxSwift, giả sử messageObservable là Observable<StableMessage> và viewModel thuộc UI layer:

```swift
messageObservable
    .buffer(
        timeSpan: .milliseconds(100),
        count: 50,
        scheduler: SerialDispatchQueueScheduler(qos: .userInitiated)
    )
    .filter { !$0.isEmpty }
    .observe(on: MainScheduler.instance)
    .subscribe(onNext: { [weak self] batch in
        self?.viewModel.appendMessages(batch)
    })
    .disposed(by: disposeBag)
```

```swift
// Trong ViewModel, mutation trên UI isolation phù hợp.
func appendMessages(_ batch: [StableMessage]) {
    messages.append(contentsOf: batch)
}
```

MainScheduler đưa callback về main queue; khi tích hợp Swift strict concurrency cần đảm bảo MainActor isolation theo kiến trúc, không chỉ dựa vào compiler suy luận từ scheduler. 100 ms/50 items là ví dụ, điều chỉnh theo latency, event rate và kết quả đo.

* Tin nhắn: buffer/batch không làm mất event; dedup ID, giữ ordering, pagination, giới hạn history và quản lý reconnect. Không throttle/debounce làm mất tin nhắn cần lưu.
* Viewer count: có thể coalesce/sample latest nếu chỉ cần số mới nhất. Không publish vào mọi ViewModel không liên quan.
* UIKit: insert/reconfigure rows hoặc apply snapshot theo batch; không reloadData mỗi message.
* SwiftUI: stable ID, scope dependency theo row/feature, List hoặc LazyVStack, tránh .id đổi liên tục; hạn chế giữ nhiều snapshot Array lớn gây COW.
* Cả hai: tách ingest/parse/dedup khỏi main actor, image caching/downsampling, auto-scroll chỉ khi user đang ở cuối danh sách; backpressure/bounded queue và persistence nếu cần bảo đảm dữ liệu khi event rate vượt tốc độ xử lý.

WebSocket dùng chung thuộc session/service owner, không reconnect theo mỗi body/onAppear; room-specific subscription có lifetime riêng (xem mục 4).

### 9.10. Khi nào UIKit hoặc SwiftUI có lợi thế?

| Workload | Lựa chọn cân nhắc | Lý do |
| --- | --- | --- |
| Settings, Profile, Form, Paywall | SwiftUI | State-driven, composition, ít boilerplate |
| UI phụ thuộc nhiều state độc lập | SwiftUI | Dependency tracking khi scope đúng |
| Feed/chat rất lớn, custom cell reuse | UIKit hoặc SwiftUI đã profile | UIKit có explicit reuse/prefetch/invalidation |
| Livestream custom scrolling, nhiều loại cell | UIKit hoặc hybrid | Kiểm soát chi tiết, tùy workload |
| Custom layout | UIKit hoặc SwiftUI Layout | API, deployment target, measurement |
| Animation cần CALayer trực tiếp | UIKit/Core Animation hoặc bridge | Kiểm soát layer |
| Legacy SDK/UIKit codebase | UIKit hoặc hybrid | Giảm migration risk |
| UI đơn giản | Cả hai | Chọn theo kiến trúc và team |

Hybrid: SwiftUI cho shell/settings, UICollectionView qua representable cho component cần kiểm soát sâu, hoặc UIKit host SwiftUI qua UIHostingController. Bridge có overhead/lifecycle riêng; đo trước khi migrate. Không coi UIKit luôn nhanh hơn ở list hoặc SwiftUI luôn ít RAM hơn.

### 9.11. Benchmark công bằng bằng Instruments

Thiết kế hai màn hình cùng dataset (ví dụ 10.000 message, cùng loại row, text/image size, pagination và animation), cùng device/iOS, Release build, cùng trạng thái cache và network giả lập. Chạy nhiều lần trên thiết bị thật, đo cold/warm riêng; không suy ra số liệu từ lý thuyết.

| Metric | Tool | Câu hỏi |
| --- | --- | --- |
| Time to first content | os_signpost, Instruments, XCTest | Mở màn hình mất bao lâu? |
| CPU/main-thread time | Time Profiler | Body/layout/image decode có nặng? |
| Memory peak / steady state | Allocations, VM Tracker, XCTMemoryMetric | RAM khi scroll và quay lại có tăng? |
| Allocation count / leak | Allocations, Leaks, Memory Graph | Cell/model/resources có bị giữ? |
| Scroll/animation hitch | Animation Hitches, Core Animation | Frame deadline bị trễ ở đâu? |
| View update frequency/duration | SwiftUI Instrument | View nào update quá nhiều/lâu? |
| Dependency causes | Cause & Effect Graph (Instruments 26) | State nào trigger update? |
| Energy / production metrics | Energy tools, MetricKit | Workload có ảnh hưởng pin? |

SwiftUI Instrument thế hệ mới trong Instruments 26 có các công cụ phân tích long body updates và cause/effect; tính năng phụ thuộc Xcode/toolchain. Có thể thêm Self._printChanges() trong body khi debug để tìm lý do update, nhưng đây là underscored debug API, không dùng làm production contract. Logging nhiều cũng làm sai benchmark.

Quy trình: reproduce hitch -> đo baseline -> tìm hotspot -> thay đổi một yếu tố -> đo lại -> kiểm tra correctness/memory/energy. Không chỉ nhìn FPS trung bình; chú ý hitch count/duration, percentile latency, memory peak và steady state. Chưa có benchmark chạy thực tế trong bài này.

### 9.12. Checklist production

* Stable ID, state scope nhỏ, body nhẹ, cancellation khi phù hợp; không dùng EquatableView/memoization theo thói quen.
* Preview dùng fake repository, không gọi production API; XCUITest dùng accessibilityIdentifier.
* accessibilityLabel, accessibilityValue, Dynamic Type, VoiceOver, contrast, Reduce Motion; giữ accessibility khi tối ưu.
* @EnvironmentObject thiếu injection có thể crash; @StateObject giữ model theo identity, parameter đổi không tự recreate.
* List nested scroll/GeometryReader dễ gây layout bất ngờ; thử size class/iPad, landscape, keyboard.
* Tách data processing khỏi UI executor; cache có giới hạn; tránh duplicate subscriptions, task hoặc request do appearance.
* Đo trước khi tối ưu và kiểm tra regression sau khi sửa.

### 9.13. Câu hỏi phỏng vấn Performance

**Q: SwiftUI có nhanh hơn UIKit vì dùng struct không?** Không. Struct giảm một số chi phí của UI description nhưng SwiftUI vẫn có state/dependency/layout/rendering resources. UIKit có explicit control về update/reuse. Phải đo cùng workload.

**Q: Body chạy lại có render toàn bộ screen không?** Không. Body evaluation khác reconciliation, layout và rendering. Framework có thể bỏ qua subtree hoặc gộp updates.

**Q: Tại sao SwiftUI vẫn dùng nhiều RAM?** View value chỉ là mô tả; state storage, reference models, image caches, rendering resources và retained lazy content vẫn dùng memory.

**Q: List vs LazyVStack vs VStack?** VStack non-lazy; LazyVStack trì hoãn tạo children; List có cơ chế quản lý danh sách riêng. Lazy không phải explicit cell reuse.

**Q: ObservableObject vs @Observable về performance?** Object-level notification có thể invalidate observer không dùng property đổi; Observation theo dõi property access, thu hẹp dependency. Không đảm bảo mọi body chỉ chạy đúng một lần.

**Q: Stable ID giúp gì?** Giữ identity/state, đối chiếu item khi update/reorder, giảm recreation không cần thiết. Không bảo đảm diff O(1).

**Q: Làm sao tối ưu chat/livestream?** Batch events, dedup/order, pagination, stable IDs, scope dependency, cache ảnh, tránh full reload, xử lý CPU work ngoài main actor, đo latency/hitches/memory.

**Q: SwiftUI layout luôn nhanh hơn Auto Layout?** Không. Cả hai có thể nhiều layout passes; profile constraint solving, layout invalidation, geometry feedback loop và dynamic row heights.

**Q: async hoặc Task có tự chạy background không?** Không. Executor/actor isolation quyết định; tránh CPU-heavy work trên MainActor.

**Q: Làm sao đo SwiftUI và UIKit công bằng?** Cùng device/OS/Release/data/UI/cache, nhiều lần chạy; đo CPU, memory, time to content, hitches và energy.

### English interview answer

> SwiftUI is not inherently faster than UIKit just because it uses structs. SwiftUI updates its UI through dependency tracking, view identity and reconciliation, whereas UIKit gives developers more direct control over view instances, cell reuse and incremental updates. For real-time screens, I reduce unnecessary updates, batch events, use stable identities, keep heavy work off the main actor and measure CPU, memory and animation hitches with Instruments. I choose the framework based on the workload and profiling results.

**Bài tập:** tạo cùng một chat list UIKit và SwiftUI với fake data; đo VStack/LazyVStack/List và UITableView; đổi viewerCount khi header chỉ đọc username; thử stable/unstable IDs; so sánh per-event vs batch updates bằng Instruments.

### Tham khảo Performance

* [Apple WWDC21 — Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/)
* [Apple WWDC23 — Demystify SwiftUI performance](https://developer.apple.com/videos/play/wwdc2023/10160/)
* [Apple WWDC25 — Optimize SwiftUI performance with Instruments](https://developer.apple.com/videos/play/wwdc2025/306/)
* [Apple — Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance)
* [Performance trong production](../production/performance.md)

## 10. Q&A phỏng vấn

**Q: SwiftUI là MVC hay MVVM?** Framework UI không bắt buộc architecture. View state local phù hợp feature đơn giản, ViewModel tách nghiệp vụ/API cho feature phức tạp. Domain/data độc lập UI.

**Q: body chạy lại có nghĩa render toàn bộ màn hình?** Không. Body mô tả mới, SwiftUI reconcile theo dependency/identity. Không dựa vào số lần body chạy như lifecycle contract.

**Q: StateObject vs ObservedObject?** Ownership/lifetime. Parent tạo một model, child observe; nếu child tự sở hữu thì StateObject.

**Q: Khi nào @State vs @Binding?** State là source of truth local; Binding đọc/ghi source của owner.

**Q: @Observable khác ObservableObject?** Observation theo property access, iOS 17; ObservableObject phát objectWillChange/@Published, hỗ trợ OS cũ hơn.

**Q: onAppear vs task?** onAppear callback đồng bộ có thể lặp; task hỗ trợ async và cancellation theo view lifetime.

**Q: Có nên migrate cả app UIKit sang SwiftUI?** Không mặc định. Chọn theo deployment target, SDK, chi phí test, complexity. Migrate screen-by-screen qua UIHostingController, chia sẻ domain/repository.

**Q: SwiftUI list hiện sai state sau reorder?** Kiểm tra stable ID, ownership state và ForEach identity.

**Q: Làm sao test ViewModel SwiftUI?** Inject fake repository, test state transitions/async cancellation, UI test luồng người dùng; không cần phụ thuộc body.

### Bài tập thực hành

1. Viết Counter UIKit và SwiftUI, thêm reset và disable khi count = 0.
2. Tạo Product list có loading/empty/error/retry, fake repository trả lỗi sau delay.
3. Thêm search debounce/cancellation, kiểm tra response cũ không ghi đè kết quả mới.
4. Nhúng SwiftUI Product detail vào UIKit navigation, giữ cùng repository.
5. Thử đổi ID trong ForEach, quan sát state; sửa bằng stable ID.

### Tham khảo

* [SwiftUI - Apple](https://developer.apple.com/documentation/swiftui)
* [UIKit - Apple](https://developer.apple.com/documentation/uikit)
* [Observation - Apple](https://developer.apple.com/documentation/observation)
* [SwiftUI - FX Studio](https://fxstudio.dev/category/code/swiftui/page/6/)

## Câu hỏi phỏng vấn tình huống

**Q: Modifier .padding trước .background khác sau?** Modifier wrap view theo thứ tự, background sau padding phủ cả padded area; background trước padding chỉ phủ content.

**Q: NavigationStack path chứa gì?** Stable Hashable route values/IDs, không giữ VC hoặc mutable managed model; navigationDestination map route, deep link validate/auth.

**Q: UIKit representable updateUIView có gọi nhiều lần?** Có, sync state idempotently, không set Binding vô điều kiện gây feedback loop; coordinator refresh parent binding, cleanup observer.

**Q: SwiftUI dùng UIKit delegate như nào?** UIViewRepresentable/UIViewControllerRepresentable, Coordinator chuyển delegate events sang Binding/closure, UI lifecycle theo framework.

**Q: StateObject init nhận parameter thay đổi?** Model lifetime theo view identity, initial parameter mới không mặc định recreate; đổi identity có chủ đích hoặc inject owner model.
