# MVC: Model, View và Controller

MVC (Model–View–Controller, kiến trúc lớp trình bày) là viết tắt của Model, View và Controller. Model chứa dữ liệu và logic liên quan, View hiển thị và nhận thao tác của người dùng, Controller kết nối hai phần này. Hãy theo dõi một lần người dùng bấm nút Favorite để hiểu dữ liệu đi qua các thành phần ra sao.

## Luồng dữ liệu

```text
User → View → Controller → Model/Service
                 ← kết quả ──────┘
             → View hiển thị dữ liệu
```

Model giữ dữ liệu, invariant (điều kiện phải luôn được bảo toàn) và logic nghiệp vụ phù hợp; View hiển thị và phát event; Controller nhận event, điều phối và cập nhật View. UIKit (framework giao diện truyền thống của iOS) UIViewController thường đảm nhiệm vai trò Controller, nhưng không bắt buộc mọi logic nghiệp vụ nằm ở nó.

MVC có ít abstraction (trừu tượng hóa), thuận tiện cho feature đơn giản và có thể mở rộng khi service/dependency rõ. Massive View Controller xảy ra nếu Controller xử lý thêm networking, parse, cache (bộ nhớ đệm), navigation và validation. Tách các trách nhiệm đó, không đổ lỗi cho tên architecture.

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

Ví dụ tối giản để thấy controller kết nối Model và View; production register/dequeue cell, repository (ranh giới truy xuất dữ liệu) fetch, state loading/error, cancellation (yêu cầu hủy tác vụ). MVC không buộc controller chứa network/business logic; tách service/domain, child VC, data source, coordinator (đối tượng điều phối điều hướng) để tránh massive VC. Dùng MVC cho feature đơn giản hoặc app lớn có boundary rõ, không giới hạn project nhỏ.

## MVC không có nghĩa Controller làm tất cả

Controller tiếp nhận input, kết nối Model và View. Với Gallery, model/repository trả faces, controller quản lý màn hình và render list. Nếu controller phải tự tạo URLRequest, decode, quản lý cache, payment và navigation toàn app, trách nhiệm trở nên khó test. MVC có thể sạch khi logic ngoài UI được tách thành service/domain.

## Kiểm tra kiến thức

### 1. Massive ViewController là gì?

Là hiện tượng controller phình vì giữ quá nhiều trách nhiệm và dependency, không chỉ vì số dòng. Dấu hiệu sửa API (giao diện giao tiếp giữa các thành phần/hệ thống) phải sửa layout/controller, unit test khó dựng dependencies. Tách repository, formatter, flow coordinator; controller giữ lifecycle/render/action. Đừng tạo 10 lớp nếu thực sự chỉ có screen rất đơn giản.

### 2. MVC có test được?

Có. Test model/domain/service thuần và inject fake vào controller; kiểm tra state/rendering mapping phù hợp. Nếu logic nghiệp vụ nằm hết trong UIViewController, test khó và phụ thuộc UI. Vấn đề là ranh giới trách nhiệm chứ không phải chữ MVC.

### Câu hỏi ôn tập bổ sung

**MVC vs MVP?**

MVP presenter điều phối passive view qua protocol, tách presentation logic khỏi VC.

**MVC vs MVVM?**

MVVM expose UI state/binding; MVC controller tự điều phối update. Chọn theo complexity/testability.

## Bài thực hành

Chuyển logic fetch trong VC sang service, giữ controller phụ trách cập nhật UI.

**Bài trước:** [Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER](README.md)

**Bài tiếp theo:** [MVP: Model, View và Presenter](mvp.md)
