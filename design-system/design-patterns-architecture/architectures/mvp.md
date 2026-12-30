# MVP: Model, View và Presenter

MVP (Model–View–Presenter, kiến trúc lớp trình bày) là viết tắt của Model, View và Presenter (thành phần chuyển dữ liệu thành nội dung hiển thị). Thay vì đặt phần lớn logic hiển thị trong ViewController, Presenter điều phối việc nhận thao tác, lấy dữ liệu và yêu cầu View hiển thị kết quả thông qua một giao thức. Cách này giúp chúng ta kiểm thử phần trình bày mà không cần dựng cả màn hình.

## Vai trò và đường đi của một sự kiện

```text
View (UIViewController) ── user action ──> Presenter
        ^                                  │
        │ showLoading/showContent          v
        └────────────────────────── Model/Service
```

View nhận input, thiết lập layout, render; nó không quyết định quy tắc nghiệp vụ. Presenter điều phối việc load dữ liệu và format kết quả thành thứ View hiển thị. Model/UseCase/Service quản lý dữ liệu và rule nghiệp vụ; không cần đưa tất cả API (giao diện giao tiếp giữa các thành phần/hệ thống) code vào Presenter.

View giữ Presenter; Presenter có thể giữ weak View protocol để tránh retain cycle (vòng tham chiếu mạnh). Contract rõ cho phép đưa fake View vào unit test (kiểm thử đơn vị logic). Presenter không cần import UIKit (framework giao diện truyền thống của iOS) trong cách tổ chức passive view dưới đây.

Trade-off: số protocol và wiring tăng so với MVC (Model–View–Controller, kiến trúc lớp trình bày). Nếu View và Presenter chỉ forward mọi lời gọi không thêm giá trị, hãy xem lại độ phức tạp cần thiết. Nếu nghiệp vụ tăng, tách repository/use case để Presenter không trở thành Massive Presenter.

## MVP thực tế: passive view và Presenter

```swift
protocol ProfileView: AnyObject {
    func showLoading(_ value: Bool)
    func showName(_ name: String)
    func showError(_ message: String)
}

protocol ProfileService {
    func loadName() async throws -> String
}

@MainActor
final class ProfilePresenter {
    weak var view: (any ProfileView)?
    private let service: any ProfileService

    init(service: any ProfileService) { self.service = service }

    func load() async {
        view?.showLoading(true)
        defer { view?.showLoading(false) }
        do {
            let name = try await service.loadName()
            try Task.checkCancellation()
            view?.showName(name)
        } catch is CancellationError {
            return
        } catch {
            view?.showError("Could not load")
        }
    }
}
```

VC conform ProfileView, giữ presenter, gọi load từ lifecycle/action; presenter weak view, service inject. Presenter biết View protocol, View biết Presenter quy ước, không biết phần triển khai cụ thể tùy thiết kế. Business rules phức tạp tách UseCase/domain; presenter điều phối presentation. Production cần generation/loading ownership (quyền sở hữu và quản lý vòng đời) khi load overlap.

## Presenter điều khiển passive view qua contract

Trong MVP, người dùng tap Refresh, View chuyển event sang Presenter; Presenter gọi dependency rồi yêu cầu View showLoading/showContent/showError. Passive view không tự thực hiện nghiệp vụ. Presenter biết một view interface nhưng không cần UIKit nếu protocol đủ nhỏ. Ownership phải rõ để View và Presenter không giữ nhau mạnh.

## Kiểm tra kiến thức

### 1. Vì sao weak View?

Thường VC sở hữu Presenter và Presenter tham chiếu view để render. Nếu hai bên strong, pop VC vẫn giữ vòng. `weak var view: (any GalleryView)?` với protocol class-bound phá vòng; callback (hàm được gọi lại khi có sự kiện hoặc kết quả) kiểm tra view còn tồn tại. Đảm bảo presenter có owner khác đủ vòng đời nếu view không giữ.

### 2. Test Presenter như thế nào?

Inject repository fake có kết quả điều khiển được và spy view ghi lại showLoading/showContent/showError. Gọi presenter.refresh, xác nhận sequence và chuyển đổi lỗi, không cần tạo UICollectionView. Test cancellation hoặc view đã detach để không cập nhật màn hình mất.

### Câu hỏi ôn tập bổ sung

**MVP vs MVVM?**

MVP gọi view methods; MVVM expose state/binding để view observe.

**Massive Presenter xử lý?**

Tách use case/repository/mapper/coordinator, presenter giữ presentation logic.

## Bài thực hành

Dùng fake View protocol ghi lại showLoading/showItems; test Presenter mà không load storyboard.

**Bài trước:** [MVC: Model, View và Controller](mvc.md)

**Bài tiếp theo:** [MVVM: Model, View và ViewModel](mvvm.md)
