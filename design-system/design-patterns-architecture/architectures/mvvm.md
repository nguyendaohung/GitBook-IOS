# MVVM: Model, View và ViewModel

MVVM (Model–View–ViewModel, kiến trúc lớp trình bày) là viết tắt của Model, View và ViewModel (thành phần xử lý state và intent cho View). ViewModel chuẩn bị dữ liệu và trạng thái để View hiển thị, đồng thời nhận các thao tác của người dùng và phối hợp với lớp nghiệp vụ. Ví dụ, khi bấm tải lại Gallery, ViewModel chuyển từ loading sang content hoặc error và View cập nhật theo kết quả.

## Ai giữ state và ai render?

```text
View input (tap, query, appear)
           ↓
ViewModel → UseCase/Repository → data
           ↓ (state)
View render loading/content/empty/error
```

Trong UIKit (framework giao diện truyền thống của iOS), UIViewController có thể đóng vai trò View, nhận event và bind state qua closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài), delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác), notification, Combine hay RxSwift. Trong SwiftUI (framework mô tả giao diện theo state), View đọc state observable (luồng sự kiện có thể subscribe) trực tiếp; không nhất thiết phải có controller trung gian. Two-way binding chỉ dùng nếu thật sự cần đọc/ghi và không phải định nghĩa bắt buộc của MVVM.

ViewModel quản lý presentation state và điều phối use case, không trực tiếp giữ UILabel hoặc UIViewController. Model có thể mang rule/invariant (điều kiện phải luôn được bảo toàn); không chỉ là dữ liệu thụ động. Điều hướng có thể qua Coordinator/Router. Khi reuse ViewModel giữa màn hình, cần đảm bảo state/lifetime (khoảng thời gian tồn tại) và dependency thật sự phù hợp.

Ưu điểm là logic state dễ test và UI ít coupling (mức độ phụ thuộc giữa các thành phần); nhược điểm là có thêm binding, vòng đời và state management. MVVM không tự ngăn ViewModel phình to, vì vậy giới hạn trách nhiệm và dùng UseCase/Repository (ranh giới truy xuất dữ liệu) cho nghiệp vụ phức tạp.

## MVVM chuyên sâu: State, Binding và testability

MVVM không bắt buộc two-way binding. UIKit có thể dùng closure, delegate, RxSwift/Combine; SwiftUI có state observation (cơ chế quan sát thay đổi). ViewModel nhận thao tác người dùng, gọi UseCase/Repository, trả UI state; View render. Business rule phức tạp nằm ở Domain, không dồn toàn bộ vào ViewModel. ViewModel không phụ thuộc UIViewController/UIView.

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

## ViewModel là owner state của feature

GalleryView gửi retry/search/select; ViewModel quyết định state và gọi use case/repository; View chỉ quan sát state để render. UI state là dữ liệu hiện tại có thể render lại (loading/content/empty/failure); navigation/toast là one-shot effect cần delivery policy. Không đưa button/UIView vào ViewModel nếu không cần phụ thuộc UI.

## Kiểm tra kiến thức

### 1. Massive ViewModel giải quyết thế nào?

Xem các lý do thay đổi: download ảnh, auth refresh, DB mapping, entitlement, navigation. Đưa logic chia sẻ hoặc nghiệp vụ vào dependency/use case, đưa route handling vào coordinator nếu phức tạp. ViewModel giữ orchestration/UI state; không tạo nhiều lớp chỉ để giảm số dòng. Test chuyển đổi trạng thái với fake repository.

### 2. MVVM + Clean có trùng nhau?

Không. MVVM tổ chức presentation; Clean quy định boundary và dependency direction. ViewModel gọi UseCase thuộc domain, domain phụ thuộc Repository abstraction, data implement. Nếu feature đơn giản, có thể ViewModel gọi repository trực tiếp mà vẫn giữ separation; đừng sao chép logic giữa ViewModel và UseCase.

### 3. ViewModel emit navigation thế nào?

Có thể phát route intent qua callback, stream event hoặc state path tùy UI framework. Coordinator/router sở hữu transition nếu dùng; ViewModel không giữ VC strong. Phân biệt route durable (deep link cần reconcile) với toast một lần. Test không phát trùng khi state repeat/subscribe lại.

### Câu hỏi ôn tập bổ sung

**ViewModel nên import UIKit?**

Ưu tiên không phụ thuộc UIKit nếu muốn reuse/test; UI-specific presentation model có thể giữ types hợp lý, không cần dogmatic.

**Two-way binding có bắt buộc?**

Không. Input action → ViewModel → state → View thường dễ theo dõi một chiều. Binding hai chiều hữu ích với text field/toggle khi owner cho phép chỉnh trực tiếp. Nếu cần Save/Cancel, dùng draft và commit explicit; đừng bind thẳng persistent model khi người dùng chưa xác nhận.

**ViewModel test loading state async?**

Inject fake repository điều khiển thời điểm trả kết quả. Bắt đầu load, chờ signal request start rồi assert loading; cho fake trả success/error, assert state cuối; test cancellation và query cũ. Không sleep một số mili giây rồi mong timing ổn định.

## Bài thực hành

- Implement CatalogViewModel, bind cùng state vào UIKit và SwiftUI (thay observation adapter), fake success/empty/error/cancel. Xem [DI](../dependency-injection.md).
- Tạo fake repository trả lỗi rồi thành công, test ViewModel transitions và View chỉ render state.

**Bài trước:** [MVP: Model, View và Presenter](mvp.md)

**Bài tiếp theo:** [VIP (Clean Swift): ViewController, Interactor và Presenter](vip.md)
