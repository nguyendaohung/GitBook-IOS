# VIPER: View, Interactor, Presenter, Entity và Router

Với module nhiều nghiệp vụ, VIPER tách presentation, business và routing thành các vai trò rõ ràng. Đổi lại số interface, wiring và chi phí maintain tăng. Đừng tạo đầy đủ module phức tạp cho một màn hình tĩnh chỉ vì template.

## Cách các thành phần phối hợp

User chạm View, Presenter nhận input và gọi Interactor; Interactor dùng Entity/Repository, trả kết quả để Presenter quyết định presentation. Router nhận route khi cần chuyển màn hình. Đánh giá mỗi interface có thực sự làm giảm coupling hay chỉ tăng boilerplate.

## Khái niệm và vai trò

VIPER = View, Interactor, Presenter, Entity, Router. View hiển thị và forward user actions; Presenter điều phối presentation, gọi Interactor, nhận result và điều hướng qua Router; Interactor xử lý business/use case; Entity là domain data; Router tạo module và navigation.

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

Ví dụ synchronous để minh họa responsibility; production Interactor async + loading/error state, Presenter main actor, Router weak VC để tránh Presenter→Router→VC→Presenter cycle. Module builder lắp ghép dependencies. Entity không chứa UIKit. Test Presenter với mock View/Router, fake Interactor; test Interactor riêng.

### Khi dùng VIPER?

Module nhiều nghiệp vụ, team lớn cần boundary rõ, reuse/test; nhược điểm protocol/file nhiều, navigation complexity. MVP nhẹ hơn (Presenter có thể gọi service), MVVM data binding/state thuận tiện cho SwiftUI/UIKit reactive. Clean Architecture là nguyên tắc dependency, VIPER là tổ chức presentation/module, có thể kết hợp nhưng không bắt buộc.

## Bài tập trong bài

- Tạo article module, test success/not found/navigation, thay repository fake.

## Kiểm tra kiến thức

**Presenter vs Interactor?**

Presenter format UI state và điều phối action; Interactor business rule/domain.

**Router có business logic?**

Không; route/module composition, navigation; auth/business decision ở domain/presenter theo contract.

**VIPER có phù hợp mọi screen?**

Không, nhiều protocol/module builder/boilerplate; chọn khi boundary/testability mang giá trị, MVVM/MVP nhẹ hơn cho feature nhỏ.

**Test Router và Presenter thế nào?**

Mock View/Router ghi calls, fake Interactor trả result; assert render/route. Test business Interactor riêng.

**Router giữ VC mạnh có rủi ro?**

Có, VC→Presenter→Router→VC cycle; weak reference khi phù hợp, owner navigation giữ đúng lifetime.

## Bài thực hành

Tách một feature có điều hướng thành 5 vai trò, dùng fake Interactor/Router để test Presenter.

**Bài trước:** [VIP (Clean Swift): ViewController, Interactor và Presenter](vip.md)

**Bài tiếp theo:** [Dependency Injection và Clean Architecture](../dependency-injection.md)
