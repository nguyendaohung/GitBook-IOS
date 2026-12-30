# Storyboard, XIB và Programmatic UIKit

UIKit (framework giao diện truyền thống của iOS) cho phép xây dựng giao diện bằng Storyboard, XIB hoặc trực tiếp bằng Swift. Storyboard thường mô tả nhiều màn hình và đường điều hướng; XIB thường dùng cho một View hoặc thành phần riêng; Programmatic UI dùng code để tạo giao diện. Hãy so sánh từ nhu cầu sử dụng và bảo trì dự án.

## Chọn cách tạo giao diện

| Phương án | Điểm mạnh | Trade-off |
| --- | --- | --- |
| Storyboard | Thấy nhiều scene và segue trực quan | Diff/merge, runtime identifier và outlet |
| XIB | Dùng lại một object graph, ví dụ custom cell/view | Cần register/load/awakeFromNib và cấu hình đúng |
| Programmatic | DI qua init, review code và dynamic composition | Viết setup constraint nhiều hơn |

Không có yêu cầu Storyboard chỉ nên dùng cho app nhỏ. Hiệu năng chịu ảnh hưởng bởi số object thực sự load và layout; đo thời gian instantiate thay vì cho rằng Storyboard load tất cả scene (phiên giao diện ứng dụng) ngay lúc mở app.

## Storyboard, XIB và programmatic UI

Storyboard mô tả nhiều scene/segue; XIB mô tả object graph (UIView/VC/custom cell), không bắt buộc một màn hình. Storyboard không tải mọi scene cùng lúc mặc định; performance phụ thuộc instantiation/layout/assets, cần profile. Programmatic UI dễ review diff/DI/dynamic layout, nhiều setup code; storyboard/XIB trực quan nhưng merge (gộp lịch sử nhánh) conflicts/outlet/runtime (thời điểm chương trình thực thi) configuration (tập tham số cấu hình).

```swift
import UIKit

let storyboard = UIStoryboard(name: "Main", bundle: nil)
let detail = storyboard.instantiateViewController(withIdentifier: "Detail")
let nib = UINib(nibName: "ProductCell", bundle: nil)
// tableView.register(nib, forCellReuseIdentifier: "ProductCell")
```

Identifier/module/class/outlet phải đúng; XIB custom view init(coder:), awakeFromNib; programmatic init(frame:) hoặc init(nibName:bundle:). Storyboard segue prepare(for:sender:) truyền data, initializer injection có creator API (giao diện giao tiếp giữa các thành phần/hệ thống) khi phù hợp. Không mặc định storyboard cho app lớn, XIB cho nhỏ; chia feature scene và team workflow.

## Cân nhắc cách dựng giao diện theo quy mô nhóm

Storyboard mô tả screen và chuyển cảnh qua Interface Builder, XIB chứa một view hoặc component riêng, còn programmatic UI tạo hierarchy bằng code. Với màn hình nhỏ một dev, storyboard có thể nhanh. Với module cần tái sử dụng, nhiều người cùng sửa hoặc layout động, XIB/programmatic có lợi tùy dự án. Không kết luận một phương pháp luôn tốt hơn nếu chưa xét merge conflict (xung đột thay đổi), test, visibility và team conventions.

## Kiểm tra kiến thức

### 1. Storyboard load tất cả VC?

Không. UIKit tạo controller và view theo quá trình instantiate, navigation và load view; storyboard không có nghĩa toàn bộ screen tồn tại cùng lúc trong RAM. Tuy nhiên storyboard lớn có thể khó maintain, conflict và liên kết runtime khó phát hiện. Chọn module hóa scene phù hợp.

### 2. IBOutlet nil vì sao?

Outlet thường được nối sau khi nib/storyboard load view. Nếu truy cập trong init hoặc instantiate controller sai cách, connection có thể chưa có; cũng có thể outlet bị mất kết nối trong Interface Builder. Setup phụ thuộc outlet trong viewDidLoad sau khi load. Không force unwrap (ép mở Optional, có thể crash nếu nil) để che lỗi wiring.

### Câu hỏi ôn tập bổ sung

**XIB vs storyboard?**

XIB reusable object graph; storyboard scene/navigation graph, có thể kết hợp.

**Programmatic UI có ưu điểm?**

DI (cơ chế cấp dependency từ bên ngoài) rõ, diff/merge dễ, dynamic composition; đổi lại boilerplate/layout code.

## Bài thực hành

Tạo một custom FaceCell bằng XIB và programmatic, register/dequeue cả hai, so sánh cách injection.

**Bài trước:** [Vòng đời UIViewController: từ init đến deinit](../fundamentals/uiviewcontroller-lifecycle.md)

**Bài tiếp theo:** [Frame, Bounds, Center và hệ tọa độ UIKit](../fundamentals/frame-vs-bounds.md)
