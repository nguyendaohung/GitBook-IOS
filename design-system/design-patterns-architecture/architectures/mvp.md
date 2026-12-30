# MVP: Model, View và Presenter

Nếu muốn kiểm thử logic hiển thị không cần UIViewController, Presenter có thể nhận event và gọi một View protocol. View đóng vai trò passive, Presenter điều phối. Sự khác nhau cốt lõi với MVC là ranh giới và cách cập nhật UI.

## Vai trò và đường đi của một sự kiện

```text
View (UIViewController) ── user action ──> Presenter
        ^                                  │
        │ showLoading/showContent          v
        └────────────────────────── Model/Service
```

View nhận input, thiết lập layout, render; nó không quyết định quy tắc nghiệp vụ. Presenter điều phối việc load dữ liệu và format kết quả thành thứ View hiển thị. Model/UseCase/Service quản lý dữ liệu và rule nghiệp vụ; không cần đưa tất cả API code vào Presenter.

View giữ Presenter; Presenter có thể giữ weak View protocol để tránh retain cycle. Contract rõ cho phép đưa fake View vào unit test. Presenter không cần import UIKit trong cách tổ chức passive view dưới đây.

Trade-off: số protocol và wiring tăng so với MVC. Nếu View và Presenter chỉ forward mọi lời gọi không thêm giá trị, hãy xem lại độ phức tạp cần thiết. Nếu nghiệp vụ tăng, tách repository/use case để Presenter không trở thành Massive Presenter.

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

VC conform ProfileView, giữ presenter, gọi load từ lifecycle/action; presenter weak view, service inject. Presenter biết View protocol, View biết Presenter contract, không biết concrete implementation tùy thiết kế. Business rules phức tạp tách UseCase/domain; presenter điều phối presentation. Production cần generation/loading ownership khi load overlap.

## Kiểm tra kiến thức

**MVP vs MVVM?**

MVP gọi view methods; MVVM expose state/binding để view observe.

**Vì sao weak View?**

VC giữ presenter, presenter strong VC tạo retain cycle.

**Test Presenter như thế nào?**

Mock View ghi calls, fake service trả success/error, assert loading và render.

**Massive Presenter xử lý?**

Tách use case/repository/mapper/coordinator, presenter giữ presentation logic.

## Bài thực hành

Dùng fake View protocol ghi lại showLoading/showItems; test Presenter mà không load storyboard.

**Bài trước:** [MVC: Model, View và Controller](mvc.md)

**Bài tiếp theo:** [MVVM: Model, View và ViewModel](mvvm.md)
