# Pass Data

Thường dùng:

* Delegate: Sử dụng cho quan hệ callback rõ ràng giữa hai object, có thể có nhiều action; delegate thường khai báo weak
* Closure: Sử dụng cho một callback hoặc kết quả trả về; chú ý capture và vòng đời
* Notification: Sử dụng khi 2 màn hình không liên quan gì nhau hoặc cần truyền dữ liệu sang nhiều nơi trong ứng dụng

Ngoài ra còn có:&#x20;

1. Sử dụng Segue: Sử dụng segue để chuyển từ một màn hình đến một màn hình khác, bạn có thể truyền dữ liệu từ màn hình nguồn đến màn hình đích bằng cách sử dụng phương thức `prepare(for:sender:)`.

## Kiến thức bổ sung

### Truyền dữ liệu giữa màn hình: cách chọn

| Cách | Khi dùng | Lưu ý |
| --- | --- | --- |
| Constructor injection | Push detail với ID/model | Dependency bắt buộc, testable |
| Delegate | Child trả action về owner | Protocol AnyObject, weak delegate |
| Closure | Một vài callbacks | Capture/lifetime |
| NotificationCenter | Broadcast nhiều consumer | Event schema, observer cleanup |
| Shared ViewModel/store | State giữa màn hình có cùng owner | Không dùng global singleton tùy ý |
| Coordinator/Router | Navigation/deep link | Route typed, auth guard |

```swift
import UIKit

protocol DetailDelegate: AnyObject {
    func didSelect(id: Int)
}

final class DetailController: UIViewController {
    let productID: Int
    weak var delegate: (any DetailDelegate)?

    init(productID: Int) {
        self.productID = productID
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { nil }

    func confirm() { delegate?.didSelect(id: productID) }
}
```

Forward data qua initializer; backward event qua delegate/closure. SwiftUI dùng value dữ liệu đầu vào của View, Binding để chỉnh parent state, ObservableObject/Observation (cơ chế quan sát thay đổi) cho shared state, NavigationStack value route. Không truyền password/token qua notification/deep link (liên kết mở một đích trong app); dùng session owner.

## Kiểm tra kiến thức

**Câu 1: Truyền dữ liệu khi pop về màn trước?**

Truyền callback hoặc delegate khi tạo B. B xác thực dữ liệu, thực hiện save; nếu thành công, gọi callback với dữ liệu vừa nhập hoặc ID đã chọn rồi navigationController?.popViewController(animated: true). A xử lý callback để cập nhật state hoặc reload từ repository. Với delegate khai báo weak; closure bắt A weak nếu B/callback có thể giữ A ngoài lifetime. Với SwiftUI có thể dùng Binding hoặc shared store tùy ownership.

**Câu 2: Delegate vs closure?**

Delegate là contract nhiều method, hợp với quan hệ giữa hai object và callback lặp lại. Closure đơn giản cho một kết quả hoặc thao tác. Cả hai phải quản lý lifetime: weak delegate khi đối tượng không sở hữu nhau, capture list phù hợp khi closure được lưu. Không truyền toàn bộ VC để B gọi vào chi tiết UI của A.
