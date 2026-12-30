# MVC: Model, View và Controller

Với UIKit, controller là đầu mối nối model với view và nhận event. MVC là cách đơn giản để tổ chức một màn hình; vấn đề xuất hiện khi controller nhận quá nhiều responsibility. Cần tách service và presentation formatting theo nhu cầu.

## Luồng dữ liệu

```text
User → View → Controller → Model/Service
                 ← kết quả ──────┘
             → View hiển thị dữ liệu
```

Model giữ dữ liệu, invariant và business logic phù hợp; View hiển thị và phát event; Controller nhận event, điều phối và cập nhật View. UIKit UIViewController thường đảm nhiệm vai trò Controller, nhưng không bắt buộc mọi business logic nằm ở nó.

MVC có ít abstraction, thuận tiện cho feature đơn giản và có thể mở rộng khi service/dependency rõ. Massive View Controller xảy ra nếu Controller xử lý thêm networking, parse, cache, navigation và validation. Tách các trách nhiệm đó, không đổ lỗi cho tên architecture.

## MVC thực tế

```swift
import UIKit

struct Item { let title: String }
final class ItemsController: UITableViewController {
    private var items = [Item(title: "Coffee")]

    override func tableView(_ tableView: UITableView,
                            numberOfRowsInSection section: Int) -> Int {
        items.count
    }

    override func tableView(_ tableView: UITableView,
                            cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = UITableViewCell(style: .default, reuseIdentifier: nil)
        cell.textLabel?.text = items[indexPath.row].title
        return cell
    }
}
```

Ví dụ tối giản để thấy controller kết nối Model và View; production register/dequeue cell, repository fetch, state loading/error, cancellation. MVC không buộc controller chứa network/business logic; tách service/domain, child VC, data source, coordinator để tránh massive VC. Dùng MVC cho feature đơn giản hoặc app lớn có boundary rõ, không giới hạn project nhỏ.

## Kiểm tra kiến thức

**Massive ViewController là gì?**

VC làm quá nhiều network/business/layout/navigation; tách responsibilities và dependency.

**MVC có test được?**

Domain/service thuần test dễ, controller phụ thuộc UI test phức tạp hơn; inject dependencies.

**MVC vs MVP?**

MVP presenter điều phối passive view qua protocol, tách presentation logic khỏi VC.

**MVC vs MVVM?**

MVVM expose UI state/binding; MVC controller tự điều phối update. Chọn theo complexity/testability.

## Bài thực hành

Chuyển logic fetch trong VC sang service, giữ controller phụ trách cập nhật UI.

**Bài trước:** [Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER](README.md)

**Bài tiếp theo:** [MVP: Model, View và Presenter](mvp.md)
