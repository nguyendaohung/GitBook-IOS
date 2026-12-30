# MVVM: Model, View và ViewModel

Thay vì ViewModel điều khiển từng UILabel, ta để nó cung cấp state cho View. Input như tap/search dẫn tới state idle/loading/content/empty/error; View render theo state. Binding hai chiều có thể có nhưng không phải điều kiện bắt buộc của MVVM.

## Ai giữ state và ai render?

```text
View input (tap, query, appear)
           ↓
ViewModel → UseCase/Repository → data
           ↓ (state)
View render loading/content/empty/error
```

Trong UIKit, UIViewController có thể đóng vai trò View, nhận event và bind state qua closure, delegate, notification, Combine hay RxSwift. Trong SwiftUI, View đọc state observable trực tiếp; không nhất thiết phải có controller trung gian. Two-way binding chỉ dùng nếu thật sự cần đọc/ghi và không phải định nghĩa bắt buộc của MVVM.

ViewModel quản lý presentation state và điều phối use case, không trực tiếp giữ UILabel hoặc UIViewController. Model có thể mang rule/invariant; không chỉ là dữ liệu thụ động. Điều hướng có thể qua Coordinator/Router. Khi reuse ViewModel giữa màn hình, cần đảm bảo state/lifetime và dependency thật sự phù hợp.

Ưu điểm là logic state dễ test và UI ít coupling; nhược điểm là có thêm binding, lifetime và state management. MVVM không tự ngăn ViewModel phình to, vì vậy giới hạn responsibility và dùng UseCase/Repository cho nghiệp vụ phức tạp.

## MVVM chuyên sâu: State, Binding và testability

MVVM không bắt buộc two-way binding. UIKit có thể dùng closure, delegate, RxSwift/Combine; SwiftUI có state observation. ViewModel nhận user action, gọi UseCase/Repository, trả UI state; View render. Business rule phức tạp nằm ở Domain, không dồn toàn bộ vào ViewModel. ViewModel không phụ thuộc UIViewController/UIView.

```text
View action -> ViewModel -> UseCase/Repository -> Result
View <- UI state (idle/loading/content/empty/error) <- ViewModel
```

### Ví dụ ViewModel dùng Swift Concurrency

```swift
import Foundation

struct CatalogItem: Identifiable, Sendable {
    let id: Int
    let title: String
}

protocol CatalogRepository: Sendable {
    func load() async throws -> [CatalogItem]
}

@MainActor
final class CatalogViewModel {
    enum State {
        case idle, loading, content([CatalogItem]), empty, error(String)
    }

    private let repository: any CatalogRepository
    private(set) var state: State = .idle {
        didSet { onState?(state) }
    }
    var onState: ((State) -> Void)?
    private var generation = 0

    init(repository: any CatalogRepository) {
        self.repository = repository
    }

    func load() async {
        generation += 1
        let id = generation
        state = .loading
        do {
            let items = try await repository.load()
            try Task.checkCancellation()
            guard id == generation else { return }
            state = items.isEmpty ? .empty : .content(items)
        } catch {
            guard id == generation else { return }
            state = Task.isCancelled ? .idle : .error("Loading failed")
        }
    }
}
```

UIKit VC giữ VM, bind onState = { [weak self] state in self?.render(state) }, gọi load qua Task, update table snapshot/loading/error trong render. Callback đơn giản chỉ một subscriber; nếu nhiều observers dùng Combine/RxSwift hoặc observation. SwiftUI có thể dùng ObservableObject/@Published hoặc @Observable, không cần callback manual. Không giữ closure capture VC mạnh trong VM.

### MVC/MVP/MVVM/Clean và state ownership

MVC controller xử lý event/render và điều phối; MVP presenter gọi passive view protocol; MVVM exposes state để view bind; Clean tách domain dependency. Với feature nhỏ, MVC hoặc MVVM nhẹ đủ; khi có nghiệp vụ, offline cache, nhiều data source, test, thêm repository/use case. Coordinator/router quản lý navigation, ViewModel phát route intent, không trực tiếp push VC. Không dùng Singleton cho mọi service.

### UI state vs event

State có latest value (loading/content/error), event một lần (navigate/toast). Không replay navigation khi view subscribe lại. Rx Driver/Signal, Combine subject hoặc event handler tùy architecture. Pagination giữ cursor/isLoading/hasMore và generation; refresh giữ content nếu UX cần. Error state phân biệt empty/no connection/permission.

## Bài tập trong bài

- Implement CatalogViewModel, bind cùng state vào UIKit và SwiftUI (thay observation adapter), fake success/empty/error/cancel. Xem [DI](../dependency-injection.md).

## Kiểm tra kiến thức

**Massive ViewModel giải quyết thế nào?**

Tách use cases, validation, mapper, pagination/session state, coordinator; không tạo layer chỉ forward.

**ViewModel nên import UIKit?**

Ưu tiên không phụ thuộc UIKit nếu muốn reuse/test; UI-specific presentation model có thể giữ types hợp lý, không cần dogmatic.

**MVVM + Clean có trùng nhau?**

Không, MVVM là presentation pattern; Clean là boundary/dependency architecture.

**Two-way binding có bắt buộc?**

Không. Input actions -> state one-way dễ kiểm soát; Binding chỉ dùng khi thật sự cần two-way editing.

**ViewModel emit navigation thế nào?**

Route intent/event một lần cho Coordinator/View; không replay navigation như state. Auth check/business rule ở domain.

**ViewModel test loading state async?**

Inject controllable fake repository/scheduler, assert state transition và stale/cancellation, không sleep thực.

## Bài thực hành

Tạo fake repository trả lỗi rồi thành công, test ViewModel transitions và View chỉ render state.

**Bài trước:** [MVP: Model, View và Presenter](mvp.md)

**Bài tiếp theo:** [VIP (Clean Swift): ViewController, Interactor và Presenter](vip.md)
