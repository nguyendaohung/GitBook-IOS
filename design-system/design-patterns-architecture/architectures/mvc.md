# MVC

### Định nghĩa

&#x20;Là 1 mẫu kiến trúc Model-View-Controller, trong đó:

* Model: Là nơi chứa những đối tượng, dữ liệu mình tự định nghĩa, đóng gói các đối tượng và logic của dữ liệu đó.
* View: Là đối tượng mà user có thể nhìn thấy, có thể thao tác lên đó.
* Controller: Là đối tượng nằm giữa Model và View. Nhận trách nhiệm quản lý điều khiển mọi logic giữa View và Model. Ví dụ như là nhận action từ View rồi xử lý dữ liệu ở Model

### Ưu nhược điểm

* Có 2 luồn chính trong MVC:
  * View ⇒ Controller ⇒ Model: Khi user thao tác trên View dẫn đến data thay đổi ở Model.
  * Model ⇒ Controller ⇒ View: Khi data thay đổi ở Model và View được thông báo để thay đổi theo cho phù hợp.

#### Ưu điểm:

* Là kiến trúc phổ biến và dễ sử dụng nhất trong lập trình iOS
* Nó giúp mình thiết kế hệ thống 1 cách rõ ràng hơn. Giúp mình định nghĩa luồng dữ liệu 1 cách rõ ràng

#### Nhược điểm

* Controller nhận quá nhiều trách nhiệm, dẫn đến phình to controller. Hầu như mọi thứ trong app đều được xử lý ở controller ⇒ Chỉ sử dụng trong dự án vừa và nhỏ.
* Khó kiểm thử. Vì View và Controller trong iOS dính quá chặt với nhau. Nguyên nhân: Controller (UIViewController) quản lý life cycle của View.

## Kiến thức bổ sung

### MVC thực tế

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

## Kiểm tra kiến thức

**Câu 1: Massive ViewController là gì?**

Là hiện tượng controller phình vì giữ quá nhiều trách nhiệm và dependency, không chỉ vì số dòng. Dấu hiệu sửa API phải sửa layout/controller, unit test khó dựng dependencies. Tách repository, formatter, flow coordinator; controller giữ lifecycle/render/action. Đừng tạo 10 lớp nếu thực sự chỉ có screen rất đơn giản.

**Câu 2: MVC có test được?**

Có. Test model/domain/service thuần và inject fake vào controller; kiểm tra state/rendering mapping phù hợp. Nếu logic nghiệp vụ nằm hết trong UIViewController, test khó và phụ thuộc UI. Vấn đề là ranh giới responsibility chứ không phải chữ MVC.
