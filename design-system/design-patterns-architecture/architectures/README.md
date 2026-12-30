# Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER

Các architecture khác nhau chủ yếu ở việc ai nhận input, xử lý logic, giữ state và cập nhật view. Hãy theo dõi cùng một feature để thấy cách chia vai trò, không đánh giá kiến trúc qua số lớp.

* [MVC](mvc.md)
* [MVP](mvp.md)
* [MVVM](mvvm.md)
* [VIP](vip.md)
* [VIPER](viper.md)

## Chọn kiến trúc bằng nhu cầu của feature

MVC (Model–View–Controller, kiến trúc lớp trình bày), MVP (Model–View–Presenter, kiến trúc lớp trình bày), MVVM (Model–View–ViewModel, kiến trúc lớp trình bày), VIP (View–Interactor–Presenter, luồng Clean Swift) và VIPER (View–Interactor–Presenter–Entity–Router) khác cách phân chia presentation, nghiệp vụ và navigation. Hãy xét source of truth (nguồn dữ liệu chuẩn), hướng dependency, khả năng kiểm thử, team convention và độ phức tạp. Không có architecture tốt nhất cho mọi màn hình; feature nhỏ có thể dùng cùng ranh giới domain/data nhưng UI đơn giản hơn.

## Kiểm tra kiến thức

### 1. Một app có thể dùng MVC và MVVM cùng lúc?

Có, nhất là migration (nâng cấp cấu trúc dữ liệu) từng module. Giữ boundary domain/repository (ranh giới truy xuất dữ liệu) thống nhất, adapter (mẫu chuyển đổi giao diện tương thích) phù hợp UIKit/SwiftUI. Tránh hai model cùng sở hữu một state gây inconsistency. Chọn module migration dựa trên bug/change frequency và kiểm thử, không rewrite toàn app chỉ vì tên kiến trúc.

### Câu hỏi ôn tập bổ sung

**MVC/MVP/MVVM khác ở UI update?**

MVC controller điều phối trực tiếp; MVP presenter gọi passive view; MVVM expose observable state/binding.

**VIP và VIPER khác gì?**

VIP unidirectional ViewController→Interactor→Presenter→ViewController; VIPER module View/Interactor/Presenter/Entity/Router.

**Clean Architecture có bắt buộc VIPER?**

Không, Clean định hướng dependency vào domain, presentation có thể MVC/MVVM/VIPER.

## Bài thực hành

Vẽ flow load danh sách và route detail cho MVC, MVP và MVVM; nêu lớp nào có thể test độc lập.

**Bài trước:** [Strategy Pattern: thay đổi thuật toán qua contract](../design-pattern/strategy-pattern.md)

**Bài tiếp theo:** [MVC: Model, View và Controller](mvc.md)
