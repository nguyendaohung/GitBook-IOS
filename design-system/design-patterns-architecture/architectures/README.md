# Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER

Các architecture khác nhau chủ yếu ở việc ai nhận input, xử lý logic, giữ state và cập nhật view. Hãy theo dõi cùng một feature để thấy cách chia vai trò, không đánh giá kiến trúc qua số lớp.

* [MVC](mvc.md)
* [MVP](mvp.md)
* [MVVM](mvvm.md)
* [VIP](vip.md)
* [VIPER](viper.md)

## Kiểm tra kiến thức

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
