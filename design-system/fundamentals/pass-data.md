# Navigation và truyền dữ liệu giữa màn hình

Trong một ứng dụng nhiều màn hình, chúng ta thường cần truyền dữ liệu từ màn hình A sang B và nhận lại kết quả khi quay về A. Ví dụ, A hiển thị danh sách mặt đồng hồ, B cho phép sửa tên một mặt đồng hồ. Các phương pháp như initializer, delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác), closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) và shared store phù hợp với những nhu cầu khác nhau.

## Mô hình hai chiều

```text
Gallery ── (FaceID / dữ liệu bắt buộc) ──> Detail
Gallery <── (didSelect / didSave result) ── Detail
                                           └─ pop sau khi xác nhận
```

Khi push, dùng initializer injection nếu màn hình Detail không thể hoạt động thiếu FaceID. Khi người dùng chọn hoặc lưu, dùng delegate hay closure để báo kết quả cho Gallery; Gallery sở hữu state, reload hoặc apply snapshot trước/sau transition tùy UI. Storyboard segue có thể truyền qua prepare(for:sender:) nhưng vẫn phải kiểm tra kiểu đích.

NotificationCenter chỉ phù hợp khi nhiều consumer độc lập cần biết event. Không phát secret hoặc dùng như nguồn state toàn cục. Với SwiftUI (framework mô tả giao diện theo state), parent sở hữu @State (nguồn state cục bộ do SwiftUI quản lý), child nhận Binding khi được phép sửa; route value truyền ID.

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

Forward data qua initializer; backward event qua delegate/closure. SwiftUI dùng value props (dữ liệu input của component React), Binding để chỉnh parent state, ObservableObject/Observation (cơ chế quan sát thay đổi) cho shared state, NavigationStack value route. Không truyền password/token qua notification/deep link (liên kết mở một đích trong app); dùng session owner.

## Truyền dữ liệu theo hướng sở hữu

A mở B để sửa title. A giữ source of truth (nguồn dữ liệu gốc); B nhận draft và trả kết quả khi Save; A cập nhật store rồi pop. Nếu nhiều màn hình cần cùng dữ liệu, inject repository/observable (luồng sự kiện có thể subscribe) store thay truyền lại qua nhiều tầng. Chỉ dùng notification cho sự kiện nhiều subscriber (bên nhận giá trị từ Publisher), không biến NotificationCenter thành cơ chế đồng bộ model tùy ý.

## Kiểm tra kiến thức

### 1. Truyền dữ liệu khi pop về màn trước?

Truyền callback hoặc delegate khi tạo B. B xác thực dữ liệu, thực hiện save; nếu thành công, gọi callback với FaceDraft/ID rồi navigationController?.popViewController(animated: true). A xử lý callback để cập nhật state hoặc reload từ repository. Với delegate khai báo weak; closure bắt A weak nếu B/callback có thể giữ A ngoài vòng đời. Với SwiftUI có thể dùng Binding hoặc shared store tùy ownership.

### 2. Delegate vs closure?

Delegate là quy ước nhiều method, hợp với quan hệ giữa hai object và callback lặp lại. Closure đơn giản cho một kết quả hoặc thao tác. Cả hai phải quản lý vòng đời: weak delegate khi đối tượng không sở hữu nhau, capture list phù hợp khi closure được lưu. Không truyền toàn bộ VC để B gọi vào chi tiết UI của A.

### Câu hỏi ôn tập bổ sung

**NotificationCenter vs delegate?**

Broadcast loose coupling vs one-to-one; không dùng broadcast thay state source.

## Bài thực hành

Implement chọn Face từ Detail trả về Gallery qua delegate hoặc closure, kiểm tra pop không làm mất state.

**Bài trước:** [UITableView và UICollectionView: Cell Reuse](reuse-uitableviewcell.md)

**Bài tiếp theo:** [Scroll View, Core Animation, Core Graphics và Text](../ui-+-autolayout/scroll-animation-graphics-text.md)
