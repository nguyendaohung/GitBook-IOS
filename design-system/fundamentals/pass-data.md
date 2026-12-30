# Navigation và truyền dữ liệu giữa màn hình

Gallery mở Detail bằng ID của mặt đồng hồ. Sau khi Edit xác nhận, Gallery cần cập nhật state rồi màn hình con mới được pop. Hai hướng truyền khác nhau: dữ liệu bắt buộc khi tạo màn hình và kết quả hành động trả về owner.

## Mô hình hai chiều

```text
Gallery ── (FaceID / dữ liệu bắt buộc) ──> Detail
Gallery <── (didSelect / didSave result) ── Detail
                                           └─ pop sau khi xác nhận
```

Khi push, dùng initializer injection nếu màn hình Detail không thể hoạt động thiếu FaceID. Khi user chọn hoặc lưu, dùng delegate hay closure để báo kết quả cho Gallery; Gallery sở hữu state, reload hoặc apply snapshot trước/sau transition tùy UI. Storyboard segue có thể truyền qua prepare(for:sender:) nhưng vẫn phải kiểm tra kiểu đích.

NotificationCenter chỉ phù hợp khi nhiều consumer độc lập cần biết event. Không phát secret hoặc dùng như nguồn state toàn cục. Với SwiftUI, parent sở hữu @State, child nhận Binding khi được phép sửa; route value truyền ID.

## Truyền dữ liệu giữa màn hình: cách chọn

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

Forward data qua initializer; backward event qua delegate/closure. SwiftUI dùng value props, Binding để chỉnh parent state, ObservableObject/Observation cho shared state, NavigationStack value route. Không truyền password/token qua notification/deep link; dùng session owner.

## Kiểm tra kiến thức

**Delegate vs closure?**

Delegate rõ nhiều methods/contract, weak ownership; closure nhẹ cho callback đơn lẻ.

**NotificationCenter vs delegate?**

Broadcast loose coupling vs one-to-one; không dùng broadcast thay state source.

**Truyền dữ liệu khi pop về màn trước?**

Delegate/closure/shared store, update state rồi pop; tránh tìm VC trong navigation stack tùy tiện.

## Bài thực hành

Implement chọn Face từ Detail trả về Gallery qua delegate hoặc closure, kiểm tra pop không làm mất state.

**Bài trước:** [UITableView và UICollectionView: Cell Reuse](reuse-uitableviewcell.md)

**Bài tiếp theo:** [Scroll View, Core Animation, Core Graphics và Text](../ui-+-autolayout/scroll-animation-graphics-text.md)
