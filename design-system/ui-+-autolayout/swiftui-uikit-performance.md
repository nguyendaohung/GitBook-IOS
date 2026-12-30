# UIKit và SwiftUI: Interoperability và Performance

UIKit (framework giao diện truyền thống của iOS) và SwiftUI (framework mô tả giao diện theo state) là hai framework xây dựng giao diện iOS có thể cùng tồn tại trong một dự án. Câu hỏi không chỉ là framework nào mới hay nhanh hơn, mà là cách mỗi framework tạo, cập nhật, bố trí và hiển thị View. Chúng ta sẽ so sánh cùng một chức năng để hiểu ưu, nhược điểm và cách đo.

## So sánh cách hai framework cập nhật UI

SwiftUI là framework declarative (mô tả giao diện theo trạng thái) UI của Apple (iOS 13+). Thay vì trực tiếp thay đổi từng UIView, ta mô tả UI tương ứng với state hiện tại. Khi dependency thay đổi, SwiftUI tính lại body cần thiết, đối chiếu identity (định danh để nhận biết cùng một thực thể) và cập nhật UI.

UIKit là imperative (điều khiển từng thao tác cập nhật) UI: tạo UIView/UIViewController, cấu hình constraint (ràng buộc bố cục), quản lý lifecycle (vòng đời), nhận event rồi gọi code thay đổi view (set text, reloadData...). UIKit vẫn là framework native hiện đại; SwiftUI không thay thế mọi API (giao diện giao tiếp giữa các thành phần/hệ thống) UIKit.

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

* App UIKit lớn, UI tùy chỉnh phức tạp, SDK (bộ công cụ và thư viện phát triển) phụ thuộc UIKit hoặc hỗ trợ OS cũ: giữ UIKit, migrate từng màn hình.
* Feature mới có UI theo state (settings, paywall, form, gallery): SwiftUI giảm boilerplate, dễ composition (ghép các thành phần để tạo hành vi).
* Không kết luận framework nào luôn nhanh hơn. Profile launch, scrolling, memory, layout trên device thật. SwiftUI có thể tốn chi phí nếu identity không ổn định hoặc body làm việc nặng; UIKit có thể lag khi main thread (luồng thực thi) xử lý layout/image decode.

## Cùng một màn hình Counter bằng hai framework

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

@State (nguồn state cục bộ do SwiftUI quản lý) là storage do SwiftUI quản lý theo identity của CounterView. Khi count đổi, body được đánh giá lại; không cần giữ UILabel hay gọi render(). View struct có thể được tạo lại nhiều lần mà state vẫn còn nếu identity không đổi.

## UIKit ↔ SwiftUI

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

makeUIView tạo view, updateUIView đồng bộ khi state đổi; Coordinator (đối tượng điều phối điều hướng) chuyển delegate/event về Binding. Không set state vô điều kiện trong updateUIView, dễ vòng lặp. UIViewControllerRepresentable cho SDK có UIViewController. dismantleUIView để cleanup observer/resource.

## Performance: UIKit vs SwiftUI

SwiftUI không mặc định nhanh hơn UIKit vì dùng struct. View value chỉ là mô tả UI; cả hai framework vẫn phải quản lý layout, rendering, bộ nhớ và tài nguyên hệ thống. Chọn framework theo khối lượng công việc, khả năng kiểm soát, deployment target (phiên bản hệ điều hành tối thiểu) và kết quả profiling (đo và phân tích việc dùng tài nguyên).

| Tiêu chí | UIKit | SwiftUI |
| --- | --- | --- |
| UI update | Cập nhật UIView trực tiếp hoặc binding | State-driven, dependency tracking và reconciliation |
| Memory | ARC, UIView/CALayer, cell reuse | View value, identity/state storage, dependency graph, reference resources |
| Layout | Auto Layout hoặc manual layout | Size proposal, measurement, placement |
| List | UITableView/UICollectionView, explicit reuse | List, LazyVStack/LazyVGrid |
| Animation | UIView animation, Core Animation | State-driven animation, Transaction |
| Granularity | Developer kiểm soát item/property cập nhật | Framework xác định từ dependency và identity |
| Tối ưu | Kiểm soát sâu reuse, prefetch, invalidation | Thu hẹp dependency, stable identity, giữ body nhẹ |

### 1. Cơ chế cập nhật UI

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
* Reconciliation (đối chiếu mô tả cũ và mới để cập nhật): xác định thay đổi dựa trên identity/dependencies.
* Layout: xác định size/position.
* Rendering/compositing (ghép các lớp nội dung hiển thị): tạo và hiển thị frame.

Body chạy lại không đồng nghĩa toàn bộ UI render lại. Framework có thể coalesce nhiều state changes; không giả định mỗi assignment tương ứng một frame. UIKit cũng hỗ trợ reactive binding, nên không phải mọi UIKit app đều update bằng tay.

### 2. Memory management: struct không đồng nghĩa không có heap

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

UIKit giữ class instances và có thể cập nhật/tái sử dụng chúng thay vì tạo mới. Chi phí có thể gồm heap allocation (cấp phát bộ nhớ), ARC, hierarchy, layer, constraints.

SwiftUI View thường là struct nhẹ; View value có thể tạo lại trong khi state và resource vẫn được giữ theo identity. SwiftUI vẫn sử dụng bộ nhớ cho dependency graph, layout, rendering và reference objects (ViewModel, backing storage, platform views). Không thể suy ra RAM/CPU chỉ từ MemoryLayout<View> hoặc struct vs class.

@StateObject ổn định vòng đời của owned model theo identity; @State với @Observable giữ reference theo identity nhưng không nên đặt initialization nặng trong View init. COW collection giúp giảm copy khi chỉ đổi field khác; giữ snapshot lớn và mutate liên tục có thể tăng memory/CPU. Xem [Struct vs Class](../fundamentals/struct-vs-class.md).

### 3. Danh sách lớn: UITableView/UICollectionView vs List/LazyVStack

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

Lazy không đồng nghĩa cell reuse hoặc giải phóng row ngay khi offscreen. Không dựa vào phần triển khai UIKit bên dưới List vì có thể thay đổi theo OS. Với List/ForEach, ID cần ổn định, tính ID phải rẻ; lọc collection trước ForEach thay vì condition làm số row thay đổi bên trong từng element nếu phù hợp. Tránh AnyView không cần thiết khi nó che cấu trúc view; đo thay vì cấm tuyệt đối.

UIKit tránh reloadData mỗi event khi có thể update item cụ thể (batch updates, diffable data source, reconfigureItems iOS 15+). Diffable snapshot cũng có chi phí, không apply toàn bộ snapshot liên tục khi không cần.

### 4. Dependency tracking: ObservableObject vs Observation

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

### 5. Identity và incremental updates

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

### 6. Layout performance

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

### 7. Rendering, animation và frame budget

| Refresh rate | Khoảng thời gian giữa frame |
| --- | ---: |
| 60 Hz | ~16.67 ms |
| 120 Hz | ~8.33 ms |

Đây là frame interval lý thuyết, không phải toàn bộ thời gian CPU dành cho app. ProMotion có refresh rate thay đổi. Hitches có thể do main-thread update/layout, render server/GPU hoặc image decoding/compositing; cần phân biệt bằng Instruments.

* UIKit: UIView.animate/CALayer cho phép điều khiển animation trực tiếp; tránh block main thread, excessive layout và implicit animation ngoài ý muốn.
* SwiftUI: withAnimation thay đổi state trong transaction; .animation(_:value:) giới hạn trigger; tránh animate toàn bộ list khi nhận batch lớn.
* Cả hai: downsample ảnh theo kích thước hiển thị, cache có giới hạn, tránh decode ảnh lớn trên main, giảm overdraw/offscreen rendering nếu đã xác định bottleneck.
* Không mặc định dùng drawingGroup/rasterization: có thêm chi phí texture/offscreen rendering, chỉ bật sau khi đo.

### 8. Giữ body nhẹ và chuyển work đúng executor

```swift
// Chưa tối ưu: sort/filter có thể lặp mỗi lần body được evaluate.
var body: some View {
    let visible = messages
        .filter { !$0.content.isEmpty }
        .sorted { $0.timestamp > $1.timestamp }
    return List(visible) { MessageRow(message: $0) }
}
```

Cách tốt hơn: chuẩn bị dữ liệu khi input thay đổi, chỉ publish kết quả. Với dữ liệu lớn, đưa công việc tính toán ra khỏi main actor, không chỉ chuyển code từ View sang ViewModel.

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

Actor riêng cung cấp isolation ngoài MainActor; không bảo đảm một OS thread cụ thể. Generation tránh stale results, cancellation check tránh publish từ task đã cancel; sort đồng bộ vẫn có thể chạy đến hết, cần cooperative checks/batching nếu khối lượng công việc dài. async/Task không mặc định đồng nghĩa background. Không decode, query DB, gọi API hoặc mutate state trong body.

### 9. Real-time performance: Chat / Livestream / Socket.IO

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
* Cả hai: tách ingest/parse/dedup khỏi main actor, image caching/downsampling, auto-scroll chỉ khi người dùng đang ở cuối danh sách; backpressure/bounded queue và persistence nếu cần bảo đảm dữ liệu khi event rate vượt tốc độ xử lý.

WebSocket dùng chung thuộc session/service owner, không reconnect theo mỗi body/onAppear; room-specific subscription có vòng đời riêng (xem mục 4).

### 10. Khi nào UIKit hoặc SwiftUI có lợi thế?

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

### 11. Benchmark công bằng bằng Instruments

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

SwiftUI Instrument thế hệ mới trong Instruments 26 có các công cụ phân tích long body updates và cause/effect; tính năng phụ thuộc Xcode/toolchain. Có thể thêm Self._printChanges() trong body khi debug để tìm lý do update, nhưng đây là underscored debug API, không dùng làm production quy ước. Logging nhiều cũng làm sai benchmark.

Quy trình: reproduce hitch -> đo baseline -> tìm hotspot -> thay đổi một yếu tố -> đo lại -> kiểm tra correctness/memory/energy. Không chỉ nhìn FPS trung bình; chú ý hitch count/duration, percentile latency, memory peak và steady state. Chưa có benchmark chạy thực tế trong bài này.

### 12. Checklist production

* Stable ID, state scope nhỏ, body nhẹ, cancellation khi phù hợp; không dùng EquatableView/memoization theo thói quen.
* Preview dùng fake repository, không gọi production API; XCUITest dùng accessibilityIdentifier.
* accessibilityLabel, accessibilityValue, Dynamic Type, VoiceOver, contrast, Reduce Motion; giữ accessibility khi tối ưu.
* @EnvironmentObject thiếu injection có thể crash; @StateObject giữ model theo identity, parameter đổi không tự recreate.
* List nested scroll/GeometryReader dễ gây layout bất ngờ; thử size class/iPad, landscape, keyboard.
* Tách data processing khỏi UI executor; cache có giới hạn; tránh duplicate subscriptions, task hoặc request do appearance.
* Đo trước khi tối ưu và kiểm tra regression sau khi sửa.

### English interview answer

> SwiftUI is not inherently faster than UIKit just because it uses structs. SwiftUI updates its UI through dependency tracking, view identity and reconciliation, whereas UIKit gives developers more direct control over view instances, cell reuse and incremental updates. For real-time screens, I reduce unnecessary updates, batch events, use stable identities, keep heavy work off the main actor and measure CPU, memory and animation hitches with Instruments. I choose the framework based on the workload and profiling results.

### Tham khảo Performance

* [Apple WWDC21 — Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/)
* [Apple WWDC23 — Demystify SwiftUI performance](https://developer.apple.com/videos/play/wwdc2023/10160/)
* [Apple WWDC25 — Optimize SwiftUI performance with Instruments](https://developer.apple.com/videos/play/wwdc2025/306/)
* [Apple — Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance)
* [Performance trong production](../production/performance.md)


## Tài liệu tham khảo

* [SwiftUI - Apple](https://developer.apple.com/documentation/swiftui)
* [UIKit - Apple](https://developer.apple.com/documentation/uikit)
* [Observation - Apple](https://developer.apple.com/documentation/observation)
* [SwiftUI - FX Studio](https://fxstudio.dev/category/code/swiftui/page/6/)


Ôn ownership, binding, Observation và layout theo [State và Layout](swiftui-state-layout.md); lifecycle, StateObject và task theo [View Lifecycle](swiftui-lifecycle.md); navigation theo [MVVM, REST API và Navigation](swiftui-feature.md). Những câu dưới tập trung vào hiệu năng và interoperability.

## So sánh bằng cùng một trải nghiệm người dùng

Cùng màn hình 1.000 ảnh Watch Faces, nếu UIKit downsample và reuse còn SwiftUI tải ảnh full-size và dependency toàn màn hình, kết quả chênh lệch không chứng minh framework nào nhanh hơn. Chuẩn hóa data, image pipeline, row height, refresh policy, device và build mode. Xem hitch rate, time to content, peak memory và energy. Số lần body evaluated chỉ là tín hiệu tìm nguyên nhân, không phải thước đo cuối.

## Kiểm tra kiến thức

### 1. SwiftUI có nhanh hơn UIKit vì dùng struct không?

Không. View struct là mô tả giá trị nhẹ, nhưng state, reference model, caching, layout, rendering và bridge vẫn tiêu thụ tài nguyên. UIKit có control rõ về cell reuse/layout updates; SwiftUI có automatic dependency tracking và diffing. Năng lực mỗi framework phụ thuộc khối lượng công việc và phần triển khai. Cùng feature phải đo cùng thiết bị và dữ liệu.

### 2. Body chạy lại có render toàn bộ screen không?

Không. Body evaluation tạo mô tả view mới. SwiftUI reconcile identity/dependency, quyết định layout/display cần thiết; không đồng nghĩa vẽ lại mọi pixel. Tuy vậy body tốn CPU nếu thực hiện sort/decode nặng. Tách subview, thu hẹp dependency và move work khỏi body; kiểm tra thực tế bằng Instruments.

### 3. Làm sao đo SwiftUI và UIKit công bằng?

Tạo hai bản cùng data, số lượng row và hành vi ảnh/cache/prefetch giống nhau. Chạy Release trên thiết bị thật, warm/cold riêng và nhiều lượt; dùng Time Profiler, Allocations, animation hitches/signposts. So sánh startup, scrolling, memory và latency. Không dựa vào FPS simulator hoặc một lần chạy.

### Câu hỏi ôn tập bổ sung

**Tại sao SwiftUI vẫn dùng nhiều RAM?**

View value chỉ là mô tả; state storage, reference models, image caches, rendering resources và retained lazy content vẫn dùng memory.

**List vs LazyVStack vs VStack?**

VStack non-lazy; LazyVStack trì hoãn tạo children; List có cơ chế quản lý danh sách riêng. Lazy không phải explicit cell reuse.

**ObservableObject vs @Observable về performance?**

Object-level notification có thể invalidate observer không dùng property đổi; Observation theo dõi property access, thu hẹp dependency. Không đảm bảo mọi body chỉ chạy đúng một lần.

**Stable ID giúp gì?**

Stable ID cho framework nhận ra item cũ và mới là cùng thực thể khi insert/reorder. State local, diff và async image association theo item ổn định thay vì index. ID không đảm bảo mọi update O(1); đo diff/layout với khối lượng công việc thật.

**Làm sao tối ưu chat/livestream?**

Batch events, dedup/order, pagination, stable IDs, scope dependency, cache ảnh, tránh full reload, xử lý công việc tính toán ngoài main actor, đo latency/hitches/memory.

**SwiftUI layout luôn nhanh hơn Auto Layout?**

Không. Cả hai có thể nhiều layout passes; profile constraint solving, layout invalidation, geometry feedback loop và dynamic row heights.

**async hoặc Task có tự chạy background không?**

Không. Actor context/executor và code cụ thể quyết định nơi thực thi. Task tạo từ MainActor có thể kế thừa isolation; sync công việc tính toán trong đó vẫn làm main bận. API async I/O thường suspend, nên phân biệt offload CPU và chờ network.

**SwiftUI là MVC hay MVVM?**

Framework UI không bắt buộc architecture. View state local phù hợp feature đơn giản, ViewModel tách nghiệp vụ/API cho feature phức tạp. Domain/data độc lập UI.

**Có nên migrate cả app UIKit sang SwiftUI?**

Không mặc định. Chọn theo deployment target, SDK, chi phí test, complexity. Migrate screen-by-screen qua UIHostingController, chia sẻ domain/repository.

**SwiftUI list hiện sai state sau reorder?**

Kiểm tra ForEach dùng stable ID hay index/UUID mới, state local có owner đúng item không, async result giữ ID nào. Đừng gắn state theo vị trí nếu server reorder. Dùng ID nghiệp vụ và recheck khi response về sau, test insert/delete/reorder.

**Làm sao test ViewModel SwiftUI?**

Tách ViewModel khỏi View body, inject fake Repository/clock, gọi action load/search/toggle và assert các lần chuyển trạng thái, cancellation/error. State UI @MainActor được test theo actor quy ước. UI test bổ sung navigation, interaction và accessibility, không cố assert số lần body được gọi.

**UIKit representable updateUIView có gọi nhiều lần?**

Có, sync state idempotently, không set Binding vô điều kiện gây feedback loop; coordinator refresh parent binding, cleanup observer.

**SwiftUI dùng UIKit delegate như nào?**

UIViewRepresentable/UIViewControllerRepresentable, Coordinator chuyển delegate events sang Binding/closure, UI lifecycle theo framework.

## Bài thực hành

1. Viết Counter UIKit và SwiftUI, thêm reset và disable khi count = 0.
2. Tạo Product list có loading/empty/error/retry, fake repository trả lỗi sau delay.
3. Thêm search debounce/cancellation, kiểm tra response cũ không ghi đè kết quả mới.
4. Nhúng SwiftUI Product detail vào UIKit navigation, giữ cùng repository.
5. Thử đổi ID trong ForEach, quan sát state; sửa bằng stable ID.

- tạo cùng một chat list UIKit và SwiftUI với fake data; đo VStack/LazyVStack/List và UITableView; đổi viewerCount khi header chỉ đọc username; thử stable/unstable IDs; so sánh per-event vs batch updates bằng Instruments.
- Nhúng một SwiftUI detail vào UIKit, dùng chung model; đo scrolling và startup trên cùng device thay vì so bằng cảm giác.

**Bài trước:** [SwiftUI: MVVM, REST API và Navigation](swiftui-feature.md)

**Bài tiếp theo:** [SnapKit, Kingfisher và Image Pipeline](snapkit-image-performance.md)
