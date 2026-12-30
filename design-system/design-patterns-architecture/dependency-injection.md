# Dependency Injection và Clean Architecture

Dependency Injection (DI – cung cấp thành phần phụ thuộc từ bên ngoài) giúp một đối tượng không cần tự tạo tất cả những thứ nó sử dụng. Ví dụ, ViewModel (thành phần xử lý state và intent cho View) nhận Repository (ranh giới truy xuất dữ liệu) khi được khởi tạo thay vì tự tạo APIClient. Nhờ đó có thể sử dụng dữ liệu thật khi chạy app và dữ liệu giả khi kiểm thử. Chúng ta sẽ kết hợp DI với Clean Architecture (tổ chức lớp với quy tắc phụ thuộc hướng vào nghiệp vụ).

## Cách hoạt động

Composition root (nơi tạo và lắp ghép dependency) tạo concrete API (giao diện giao tiếp giữa các thành phần/hệ thống) client, repository và use case, inject vào ViewModel; ViewModel chỉ thấy quy ước cần dùng. Khi test, thay repository bằng fake. Hướng phụ thuộc mã nguồn khác với luồng gọi lúc chạy: UI gọi domain, phần triển khai Data conform protocol Domain.

## Các khái niệm và cách sử dụng

DI là cung cấp dependency từ bên ngoài thay vì để object tự tạo dependency. DIP (nguyên tắc đảo ngược phụ thuộc) là nguyên lý phụ thuộc abstraction (trừu tượng hóa); DI là một kỹ thuật để thực hiện DIP, không đồng nghĩa với framework DI.

```swift
protocol VoucherRepository {
    func vouchers() async throws -> [String]
}

final class VoucherViewModel {
    private let repository: any VoucherRepository

    init(repository: any VoucherRepository) {
        self.repository = repository
    }

    func load() async throws -> [String] {
        try await repository.vouchers()
    }
}

struct StubVoucherRepository: VoucherRepository {
    func vouchers() async throws -> [String] {
        ["Coffee voucher"]
    }
}
```

### Cách áp dụng

* Constructor injection: dependency bắt buộc, immutable; ưu tiên cho ViewModel/UseCase (đơn vị nghiệp vụ hoặc ca sử dụng).
* Property injection: phù hợp dependency tùy chọn, dễ quên khởi tạo.
* Method injection: dependency chỉ cần cho một hành động.
* Composition root (App/Coordinator) tạo service, repository, use case, view model; tránh Service Locator/global singleton (mẫu quản lý một instance dùng chung) ẩn dependency.
* Scope: app-wide cho service có state chung; screen/session cho state theo màn hình/user. Không giữ ViewController trong singleton.

### Clean Architecture

Domain chứa entity, use case, repository protocol; Data implement repository, mapping DTO (đối tượng truyền dữ liệu), remote/local data source. Presentation gọi use case và biến kết quả thành UI state. Dependency source code hướng vào Domain; runtime (thời điểm chương trình thực thi) có thể gọi Data qua protocol. Coordinator quản lý navigation, không chứa nghiệp vụ.

**Liên hệ:** Map4D MVVM + Clean Architecture; dùng fake repository để kiểm thử tìm địa chỉ không cần Map4D SDK/backend.

## Thiết kế module thực tế

### Dependency direction và composition root

```text
Presentation -> Domain (UseCase -> Repository protocol)
Data -> Domain (Repository implementation)
App/Composition root -> tất cả các module để lắp ghép
```

Ví dụ luồng danh sách sản phẩm: DTO từ server có snake_case; repository chuyển DTO sang Product domain; use case lọc sản phẩm còn hàng; ViewModel chuyển kết quả thành loading/content/error. ViewModel không cần biết URLSession (API Apple để thực hiện network transfer) hay Core Data. Nếu đổi API client, chỉ Data thay đổi.

```swift
struct Item: Sendable {
    let id: Int
    let inStock: Bool
}

protocol ItemRepository: Sendable {
    func allItems() async throws -> [Item]
}

struct LoadAvailableItems: Sendable {
    let repository: any ItemRepository

    func execute() async throws -> [Item] {
        try await repository.allItems().filter(\.inStock)
    }
}

struct FakeItems: ItemRepository {
    func allItems() async throws -> [Item] {
        [Item(id: 1, inStock: true), Item(id: 2, inStock: false)]
    }
}
```

Composition root tạo RemoteItemRepository(client:...), rồi LoadAvailableItems(repository:...), ViewModel(useCase:...). Test thay FakeItems mà không sửa production code.

### So sánh MVC, MVP, MVVM và Clean

| Mô hình | Trách nhiệm UI | Business logic | Hạn chế |
| --- | --- | --- | --- |
| MVC | Controller điều phối View | Model/service | Massive ViewController nếu thiếu boundary |
| MVP | View passive, Presenter điều phối | Presenter/use case | Nhiều protocol, callback |
| MVVM | View render state | ViewModel/use case | Massive ViewModel, binding phức tạp |
| Clean | Presentation là một layer | Domain độc lập | Nhiều mapping/module nếu áp dụng quá mức |

Clean Architecture không phải đối thủ MVVM; MVVM là cách tổ chức Presentation. Không bắt buộc mỗi button có UseCase. Tách khi có nghiệp vụ/reuse/testability rõ ràng.

### Dependency lifetime và Coordinator

App scope (API client, database stack), session scope (token cache, authenticated services), screen scope (ViewModel, task). Logout phải hủy task, clear session/cache phù hợp; tránh global singleton giữ người dùng cũ. Coordinator nhận route và tạo màn hình; child coordinator cần remove khi flow kết thúc để tránh leak.

```swift
protocol Routing: AnyObject {
    func showDetail(id: Int)
}

final class ListPresenter {
    weak var router: (any Routing)?

    func didSelect(id: Int) {
        router?.showDetail(id: id)
    }
}
```

Weak router tránh vòng giữ giữa coordinator → screen/presenter → coordinator; bảo đảm owner thật vẫn giữ router.

## Lắp ghép một feature ở composition root

Ở composition root (nơi tạo và nối dependency), app tạo APIClient, SecureSessionStore, repository rồi inject vào UseCase/ViewModel. ViewModel không tự quyết định server URL hay Keychain phần triển khai; nó chỉ làm việc với quy ước cần thiết. Scope cũng quan trọng: dependency dùng toàn app, mỗi session hay mỗi màn hình có vòng đời khác; logout cần hủy session dependencies và purge private data.

## Kiểm tra kiến thức

### 1. Tại sao không tạo API service trực tiếp trong ViewModel?

Nếu ViewModel khởi tạo concrete service, test phải gọi network hoặc mock sâu qua global state; khó đổi cache/offline. Inject protocol hoặc concrete dependency có quy ước rõ giúp test loading/error với fake. Việc cấu hình môi trường/auth nên ở composition root. Không bắt buộc DI framework; initializer thường đủ.

### 2. Có cần UseCase cho từng CRUD?

Không mặc định. UseCase thích hợp khi có business policy như xác nhận entitlement trước download, merge offline hoặc validate action. Nếu chỉ truyền một hàm fetch không thêm logic và feature nhỏ, ViewModel gọi repository trực tiếp có thể dễ đọc hơn. Tách layer khi có trách nhiệm thật.

### 3. Session-scoped dependency logout xử lý gì?

Khi đổi A sang B, session container A không được reuse cache/token của A cho B. Hủy requests/tasks, tăng session generation, dọn credential và dữ liệu private theo policy, tạo dependencies B mới. Late response từ session A phải bị reject trước commit hoặc UI update.

### Câu hỏi ôn tập bổ sung

**DI framework bắt buộc không?**

Không. Constructor injection dễ trace và test; container hữu ích graph lớn nhưng có thể che dependency và lỗi resolution runtime.

**Repository có phải chỉ bọc API?**

Không nhất thiết. Repository định nghĩa cách feature đọc/ghi dữ liệu; phần triển khai phối hợp API, database/cache, mapping DTO và conflict/error. Ví dụ favorite offline lưu local rồi sync server. Feature nhỏ có thể trực tiếp API client nếu không cần boundary, tránh lớp chỉ forward không thêm giá trị.

**DI vs Service Locator?**

Dependency Injection biểu diễn dependency rõ trong initializer/property; caller/composition root chọn phần triển khai. Service Locator gọi container global/locator để resolve bên trong, làm dependency ẩn và scope khó test. Với ViewModel nhận repository trực tiếp, test thay fake không cần reset global container.

**Mock vs fake repository?**

Mock verify interactions; fake có phần triển khai đơn giản, stub trả kết quả cố định. Test behavior.

## Bài thực hành

- Tách màn hình API đang gọi trực tiếp URLSession khỏi VC thành Repository, UseCase, ViewModel; test success/empty/failure với fake.
- Inject fake repository vào UseCase và ViewModel, test cùng logic không cần API; vẽ hướng dependency giữa Presentation, Domain, Data.

**Phần tiếp theo:** [Phần 7. Reactive Programming với RxSwift và Combine](../rxswift-+-mvvm-+-clean-architure/README.md)

**Bài trước:** [VIPER](architectures/viper.md)

**Bài tiếp theo:** [👌 MULTI THREAD](../multi-thread/README.md)
