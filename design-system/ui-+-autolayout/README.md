# Phần 2. UIKit và SwiftUI

Một ứng dụng có hai vòng đời cần phân biệt: vòng đời app/scene (phiên giao diện ứng dụng) và vòng đời màn hình. Sau khi hiểu chúng, ta có thể bố trí UI, hiển thị dữ liệu, truyền dữ liệu giữa màn hình rồi tiến tới SwiftUI (framework mô tả giao diện theo state). Học cách framework cập nhật giao diện trước khi bàn đến tối ưu.

**Mục tiêu:** Xây màn hình danh sách và chi tiết, quản lý layout và lifecycle (vòng đời), biết chọn UIKit (framework giao diện truyền thống của iOS), SwiftUI hoặc kết hợp.

## Lộ trình trong phần này

1. [Vòng đời ứng dụng iOS: App, Scene và Background](../fundamentals/ios-app-lifecycle.md) — Khi người dùng đang xem Gallery rồi khóa máy, màn hình không còn tương tác nhưng không nhất thiết app bị terminate.
2. [Vòng đời UIViewController: từ init đến deinit](../fundamentals/uiviewcontroller-lifecycle.md) — Mở Gallery, push Detail rồi pop lại Gallery.
3. [Storyboard, XIB và Programmatic UIKit](storyboard-vs-xib.md) — UIKit hỗ trợ nhiều cách tạo view.
4. [Frame, Bounds, Center và hệ tọa độ UIKit](../fundamentals/frame-vs-bounds.md) — Khi một ảnh bị lệch hoặc chạm sai vị trí, rất có thể ta đang đọc tọa độ trong nhầm coordinate space.
5. [Auto Layout: Constraint Priority, Hugging và Compression Resistance](autolayout-priority.md) — Hai UILabel đặt cùng hàng, một label tên mặt đồng hồ, label còn lại là giá.
6. [UITableView và UICollectionView: Cell Reuse](../fundamentals/reuse-uitableviewcell.md) — Gallery có hàng trăm ảnh nhưng chỉ vài ảnh hiện trong viewport (vùng nội dung đang hiển thị).
7. [Navigation và truyền dữ liệu giữa màn hình](../fundamentals/pass-data.md) — Gallery mở Detail bằng ID của mặt đồng hồ.
8. [Scroll View, Core Animation, Core Graphics và Text](scroll-animation-graphics-text.md) — Một màn hình có ảnh, nội dung dài và animation đòi hỏi nhiều kỹ thuật: viewport quản lý cuộn, layer quản lý hiển thị, Core Graphics vẽ hình và attributed string thể hiện style text.
9. [SwiftUI: nhập môn giao diện declarative](swiftui.md) — Với UIKit, ta thường cập nhật view sau mỗi sự kiện; SwiftUI khuyến khích biểu diễn UI như hàm của state.
10. [SwiftUI: State, Binding, Observation và Layout](swiftui-state-layout.md) — Khi màn hình Edit cập nhật tiêu đề, UI phải phản ánh nguồn state thật sự.
11. [SwiftUI: View Lifecycle, Identity và Task](swiftui-lifecycle.md) — View SwiftUI là value mô tả, có thể được khởi tạo hoặc tính body nhiều lần.
12. [SwiftUI: MVVM, REST API và Navigation](swiftui-feature.md) — Bây giờ ghép kiến thức state và lifecycle thành một feature danh sách thật: View nhận state, ViewModel (thành phần xử lý state và intent cho View) điều phối loading và repository (ranh giới truy xuất dữ liệu) trả dữ liệu.
13. [UIKit và SwiftUI: Interoperability và Performance](swiftui-uikit-performance.md) — Hai framework tương thích và có thể cùng tồn tại trong một app.
14. [SnapKit, Kingfisher và Image Pipeline](snapkit-image-performance.md) — Gallery dễ giật nếu mỗi lần cuộn lại tạo constraint (ràng buộc bố cục) hoặc decode ảnh kích thước quá lớn.
15. [Texture (AsyncDisplayKit) và rendering bất đồng bộ](texture-asyncdisplaykit.md) — Khi feed chứa nhiều text/ảnh phức tạp, một phần công việc chuẩn bị rendering có thể được làm ngoài main thread (luồng thực thi).

## Thực hành cuối phần

Tạo Gallery và Detail. Sau đó thêm chọn ảnh/favorite, truyền dữ liệu khi pop, cập nhật layout theo kích thước, quản lý request khi screen biến mất. Học SwiftUI sau khi nắm scope state và identity.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
