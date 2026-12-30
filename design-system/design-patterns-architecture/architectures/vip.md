# VIP (Clean Swift): ViewController, Interactor và Presenter

VIP (ViewController, Interactor, Presenter) thường được biết đến trong Clean Swift. Một hành động của người dùng đi từ ViewController tới Interactor để thực hiện nghiệp vụ, qua Presenter để chuẩn bị dữ liệu hiển thị rồi trở lại ViewController. Hãy hiểu nhiệm vụ từng phần thông qua một ví dụ.

## Cách hoạt động

Ví dụ LoadFavorites: ViewController gửi Request chứa người dùng intent, Interactor đọc Repository (ranh giới truy xuất dữ liệu) và tạo Response, Presenter format title/count thành ViewModel (thành phần xử lý state và intent cho View) rồi ViewController display. Navigation là trách nhiệm của Router; Interactor không dùng UIView.

## Các khái niệm và cách sử dụng

VIP = ViewController, Interactor, Presenter. Flow unidirectional: ViewController gửi Request → Interactor xử lý business → Presenter format Response thành ViewModel → ViewController display. Router điều hướng/data passing; Worker hỗ trợ service/API/DB. Clean Swift áp dụng boundary theo scene (phiên giao diện ứng dụng), không phải tất cả Clean Architecture (tổ chức lớp với quy tắc phụ thuộc hướng vào nghiệp vụ) đều VIP.

```text
ViewController -> Interactor -> Presenter -> ViewController
      |                |
    Router           Worker/UseCase
```

### Ví dụ scene

```swift
enum ProfileScene {
    struct Request { let name: String }
    struct Response { let normalizedName: String }
    struct ViewModel { let title: String }
}

protocol ProfileDisplay: AnyObject {
    func display(_ viewModel: ProfileScene.ViewModel)
}

final class ProfilePresenter {
    weak var view: (any ProfileDisplay)?

    func present(_ response: ProfileScene.Response) {
        view?.display(.init(title: "Hello, " + response.normalizedName))
    }
}

final class ProfileInteractor {
    let presenter: ProfilePresenter

    init(presenter: ProfilePresenter) { self.presenter = presenter }

    func load(_ request: ProfileScene.Request) {
        let name = request.name.trimmingCharacters(in: .whitespacesAndNewlines)
        presenter.present(.init(normalizedName: name))
    }
}
```

Ví dụ cần Foundation (framework cung cấp dịch vụ hệ thống cơ bản); VC conform ProfileDisplay, inject interactor/presenter, gọi load Request. Presenter weak view tránh cycle. Với async API (giao diện giao tiếp giữa các thành phần/hệ thống), Interactor gọi Worker/UseCase (đơn vị nghiệp vụ hoặc ca sử dụng), Presenter format loading/error/content, UI update main actor. Router quản lý navigation. Không đưa logic UI vào Interactor.

### Ưu/nhược điểm

Ưu: separation rõ, test Interactor/Presenter, flow predictable; phù hợp module lớn. Nhược: nhiều file/protocol/model Request/Response/ViewModel, boilerplate cho màn hình nhỏ. MVVM (Model–View–ViewModel, kiến trúc lớp trình bày) thường nhẹ hơn, ViewModel trực tiếp expose state. VIP Presenter không phải MVP (Model–View–Presenter, kiến trúc lớp trình bày) Presenter hoàn toàn; Interactor giữ business.

## Theo dõi một vòng Request–Response–ViewModel

Trong VIP (Clean Swift), ViewController gửi Request, Interactor thực thi use case trả Response, Presenter chuyển Response thành ViewModel có dữ liệu hiển thị, ViewController render. ViewModel ở đây thường là DTO presentation chứ không nhất thiết là object MVVM giữ state. Router xử lý navigation/data passing theo thiết kế.

## Kiểm tra kiến thức

### 1. Request, Response, ViewModel khác nhau?

Request biểu diễn input từ UI, Response là output của interactor theo nghiệp vụ, ViewModel là dữ liệu đã format để render. Ví dụ request favorite ID, response chứa title/isPinned, ViewModel chứa localized label/icon. Tách giúp test interactor không phụ thuộc cách trình bày và presenter không gọi API.

### 2. VIP có tránh retain cycle tự động?

Không. Wiring ViewController → Interactor → Presenter → ViewController có thể tạo strong cycle. Presenter thường dùng weak display logic reference; review router/coordinator closures, tasks và subscriptions. Architecture cho ranh giới, không thay ARC hay vòng đời management.

### Câu hỏi ôn tập bổ sung

**VIP vs VIPER?**

VIP tập trung unidirectional scene cycle; VIPER có View/Interactor/Presenter/Entity/Router, Presenter điều phối View và Interactor theo module.

**Worker và Interactor khác gì?**

Worker thao tác API/DB/service; Interactor điều phối use case/business, không format UI.

## Bài thực hành

- Scene load profile success/error, test Interactor bằng fake worker và Presenter format.
- Vẽ một flow LoadFavorites qua Request, Response, ViewModel; test Interactor không dùng UIKit.

**Bài trước:** [MVVM: Model, View và ViewModel](mvvm.md)

**Bài tiếp theo:** [VIPER: View, Interactor, Presenter, Entity và Router](viper.md)
