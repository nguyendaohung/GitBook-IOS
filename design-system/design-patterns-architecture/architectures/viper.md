# VIPER: View, Interactor, Presenter, Entity và Router

VIPER (View–Interactor–Presenter–Entity–Router) chia một module thành View, Interactor (thành phần thực thi nghiệp vụ), Presenter (thành phần chuyển dữ liệu thành nội dung hiển thị), Entity và Router. Mục đích là tách việc hiển thị, xử lý nghiệp vụ, dữ liệu và điều hướng thành các thành phần rõ ràng. Càng nhiều thành phần thì việc lắp ghép và bảo trì càng cần cân nhắc; không nhất thiết dùng VIPER cho mọi màn hình.

## Cách hoạt động

User chạm View, Presenter nhận input và gọi Interactor; Interactor dùng Entity/Repository (ranh giới truy xuất dữ liệu), trả kết quả để Presenter quyết định presentation. Router nhận route khi cần chuyển màn hình. Đánh giá mỗi interface có thực sự làm giảm coupling (mức độ phụ thuộc giữa các thành phần) hay chỉ tăng boilerplate.

## Các khái niệm và cách sử dụng

VIPER = View, Interactor, Presenter, Entity, Router. View hiển thị và forward các thao tác người dùng; Presenter điều phối presentation, gọi Interactor, nhận result và điều hướng qua Router; Interactor xử lý business/use case; Entity là domain data; Router tạo module và navigation.

```text
View <-> Presenter <-> Interactor -> Repository
              |
            Router
Entity đi qua domain/presentation mapping
```

### Ví dụ module

```swift
struct Article {
    let id: Int
    let title: String
}

protocol ArticleInteractor {
    func article(id: Int) -> Article?
}

protocol ArticleView: AnyObject {
    func show(title: String)
    func showError()
}

protocol ArticleRouter: AnyObject {
    func close()
}

final class ArticlePresenter {
    weak var view: (any ArticleView)?
    private let interactor: any ArticleInteractor
    private let router: any ArticleRouter

    init(interactor: any ArticleInteractor, router: any ArticleRouter) {
        self.interactor = interactor
        self.router = router
    }

    func didLoad(id: Int) {
        guard let article = interactor.article(id: id) else {
            view?.showError()
            return
        }
        view?.show(title: article.title)
    }

    func didTapClose() { router.close() }
}
```

Ví dụ synchronous (đồng bộ, caller phải chờ) để minh họa trách nhiệm; production Interactor async + loading/error state, Presenter main actor, Router weak VC để tránh Presenter→Router→VC→Presenter cycle. Module builder lắp ghép dependencies. Entity không chứa UIKit (framework giao diện truyền thống của iOS). Test Presenter với mock View/Router, fake Interactor; test Interactor riêng.

### Khi dùng VIPER?

Module nhiều nghiệp vụ, team lớn cần boundary rõ, reuse/test; nhược điểm protocol/file nhiều, navigation complexity. MVP (Model–View–Presenter, kiến trúc lớp trình bày) nhẹ hơn (Presenter có thể gọi service), MVVM (Model–View–ViewModel, kiến trúc lớp trình bày) data binding/state thuận tiện cho SwiftUI/UIKit reactive. Clean Architecture là nguyên tắc dependency, VIPER là tổ chức presentation/module, có thể kết hợp nhưng không bắt buộc.

## Tách module theo trách nhiệm khi feature đủ phức tạp

VIPER phân View, Interactor, Presenter, Entity và Router. Presenter nhận intent, Interactor thực hiện nghiệp vụ, Presenter chuẩn bị state, View render, Router điều hướng và lắp ghép module. Với detail đơn giản, lượng quy ước có thể nhiều hơn lợi ích; với module phức tạp có nhiều flow và dependency, separation dễ test hơn.

## Kiểm tra kiến thức

### 1. Router có business logic?

Router điều hướng, tạo destination/module và chuyển route parameters phù hợp. Quyết định người dùng có quyền premium hay voucher hợp lệ thuộc Interactor/use case/backend, không nằm ở router. Presenter có thể quyết định route intent dựa trên response; router thực hiện transition.

### 2. Router giữ VC mạnh có rủi ro?

Nếu VC sở hữu presenter/router, router strong trỏ lại VC tạo vòng. Dùng weak reference khi router không sở hữu VC, hoặc coordinator có vòng đời riêng. Khi pop, kiểm tra dismissal/child coordinator cleanup và hủy callback. Không chọn weak bừa nếu object thật sự cần owner.

### Câu hỏi ôn tập bổ sung

**Presenter vs Interactor?**

Presenter format UI state và điều phối action; Interactor business rule/domain.

**VIPER có phù hợp mọi screen?**

Không, nhiều protocol/module builder/boilerplate; chọn khi boundary/testability mang giá trị, MVVM/MVP nhẹ hơn cho feature nhỏ.

**Test Router và Presenter thế nào?**

Mock View/Router ghi calls, fake Interactor trả result; assert render/route. Test business Interactor riêng.

## Bài thực hành

- Tạo article module, test success/not found/navigation, thay repository fake.
- Tách một feature có điều hướng thành 5 vai trò, dùng fake Interactor/Router để test Presenter.

**Bài trước:** [VIP (Clean Swift): ViewController, Interactor và Presenter](vip.md)

**Bài tiếp theo:** [Dependency Injection và Clean Architecture](../dependency-injection.md)
