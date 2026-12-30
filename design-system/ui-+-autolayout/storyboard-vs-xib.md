# Storyboard, XIB và Programmatic UIKit

UIKit hỗ trợ nhiều cách tạo view. Storyboard mô tả scene và transition, XIB tái sử dụng một tập object được archive, code tạo UI rõ bằng initializer và constraint. Cách chọn ảnh hưởng maintainability, merge conflict và testability hơn là một lời khẳng định tuyệt đối về tốc độ.

## Chọn cách tạo giao diện

| Phương án | Điểm mạnh | Trade-off |
| --- | --- | --- |
| Storyboard | Thấy nhiều scene và segue trực quan | Diff/merge, runtime identifier và outlet |
| XIB | Dùng lại một object graph, ví dụ custom cell/view | Cần register/load/awakeFromNib và cấu hình đúng |
| Programmatic | DI qua init, review code và dynamic composition | Viết setup constraint nhiều hơn |

Không có yêu cầu Storyboard chỉ nên dùng cho app nhỏ. Hiệu năng chịu ảnh hưởng bởi số object thực sự load và layout; đo thời gian instantiate thay vì cho rằng Storyboard load tất cả scene ngay lúc mở app.

## Storyboard, XIB và programmatic UI

Storyboard mô tả nhiều scene/segue; XIB mô tả object graph (UIView/VC/custom cell), không bắt buộc một màn hình. Storyboard không tải mọi scene cùng lúc mặc định; performance phụ thuộc instantiation/layout/assets, cần profile. Programmatic UI dễ review diff/DI/dynamic layout, nhiều setup code; storyboard/XIB trực quan nhưng merge conflicts/outlet/runtime configuration.

```swift
import UIKit

let storyboard = UIStoryboard(name: "Main", bundle: nil)
let detail = storyboard.instantiateViewController(withIdentifier: "Detail")
let nib = UINib(nibName: "ProductCell", bundle: nil)
// tableView.register(nib, forCellReuseIdentifier: "ProductCell")
```

Identifier/module/class/outlet phải đúng; XIB custom view init(coder:), awakeFromNib; programmatic init(frame:) hoặc init(nibName:bundle:). Storyboard segue prepare(for:sender:) truyền data, initializer injection có creator API khi phù hợp. Không mặc định storyboard cho app lớn, XIB cho nhỏ; chia feature scene và team workflow.

## Kiểm tra kiến thức

**XIB vs storyboard?**

XIB reusable object graph; storyboard scene/navigation graph, có thể kết hợp.

**Storyboard load tất cả VC?**

Không, instantiate scenes theo navigation/identifier.

**Programmatic UI có ưu điểm?**

DI rõ, diff/merge dễ, dynamic composition; đổi lại boilerplate/layout code.

**IBOutlet nil vì sao?**

Sai connection/class, truy cập trước view load, nib/identifier/target membership sai.

## Bài thực hành

Tạo một custom FaceCell bằng XIB và programmatic, register/dequeue cả hai, so sánh cách injection.

**Bài trước:** [Vòng đời UIViewController: từ init đến deinit](../fundamentals/uiviewcontroller-lifecycle.md)

**Bài tiếp theo:** [Frame, Bounds, Center và hệ tọa độ UIKit](../fundamentals/frame-vs-bounds.md)
