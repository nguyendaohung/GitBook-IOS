# Storyboard vs Xib

**Storyboard và XIB** là hai cách để thiết kế giao diện người dùng trong Swift. Dưới đây là so sánh giữa hai cách này:

1. **Tổ chức dự án:**

Storyboard cho phép bạn tạo nhiều màn hình giao diện người dùng trong cùng một file, trong khi XIB chỉ cho phép tạo một màn hình giao diện người dùng trong một file. Vì vậy, nếu dự án của bạn có nhiều màn hình, bạn có thể dễ dàng quản lý chúng bằng cách sử dụng storyboard.

2. **Hiệu suất:**

Storyboard có thể làm cho hiệu suất của ứng dụng của bạn chậm đi khi nó cố gắng phải tải nhiều màn hình giao diện người dùng cùng một lúc. Trong khi đó, XIB có thể giúp tăng hiệu suất của ứng dụng bằng cách tách mỗi màn hình giao diện người dùng thành một tệp riêng biệt.

3. **Tính linh hoạt:**

Storyboard có tính linh hoạt cao hơn so với XIB. Bạn có thể thực hiện nhiều chức năng bằng cách sử dụng Segues và các kết nối giữa các màn hình khác nhau. Tuy nhiên, XIB cho phép bạn tùy chỉnh nhiều hơn vì bạn có thể chỉnh sửa từng màn hình một cách độc lập.

4. **Khả năng tái sử dụng:**

XIB cho phép bạn tái sử dụng các thành phần giao diện người dùng. Bạn có thể sử dụng một XIB chung để tạo các màn hình giao diện người dùng khác nhau. Trong khi đó, với Storyboard, bạn cần phải tạo các màn hình giao diện người dùng riêng biệt cho từng màn hình trong ứng dụng của mình.

\=> _Về cơ bản, chúng ta có thể sử dụng **Storyboard** cho các dự án có nhiều màn hình và có tính tương tác phức tạp giữa chúng, đồng thời tận dụng tính linh hoạt của **Segues** để chuyển đổi giữa các màn hình. Các dự án có một màn hình hoặc một vài màn hình đơn giản hơn thì có thể sử dụng **XIB**, đồng thời tận dụng khả năng **tái sử dụng** của **XIB** để tạo các thành phần giao diện người dùng chung cho các màn hình khác nhau._

## Kiến thức bổ sung

### Storyboard, XIB và programmatic UI

Storyboard mô tả nhiều scene/segue; XIB mô tả object graph (UIView/VC/custom cell), không bắt buộc một màn hình. Storyboard không tải mọi scene cùng lúc mặc định; performance phụ thuộc instantiation/layout/assets, cần profile. Programmatic UI dễ review diff/DI/dynamic layout, nhiều setup code; storyboard/XIB trực quan nhưng merge (gộp lịch sử nhánh) conflicts/outlet/runtime (thời điểm chương trình thực thi) configuration (tập tham số cấu hình).

```swift
import UIKit

let storyboard = UIStoryboard(name: "Main", bundle: nil)
let detail = storyboard.instantiateViewController(withIdentifier: "Detail")
let nib = UINib(nibName: "ProductCell", bundle: nil)
// tableView.register(nib, forCellReuseIdentifier: "ProductCell")
```

Identifier/module/class/outlet phải đúng; XIB custom view init(coder:), awakeFromNib; programmatic init(frame:) hoặc init(nibName:bundle:). Storyboard segue prepare(for:sender:) truyền data, initializer injection có creator API (giao diện giao tiếp giữa các thành phần/hệ thống) khi phù hợp. Không mặc định storyboard cho app lớn, XIB cho nhỏ; chia feature scene và team workflow.

## Kiểm tra kiến thức

**Câu 1: Storyboard load tất cả VC?**

Không. UIKit tạo controller và view theo quá trình instantiate, navigation và load view; storyboard không có nghĩa toàn bộ screen tồn tại cùng lúc trong RAM. Tuy nhiên storyboard lớn có thể khó maintain, conflict và liên kết runtime khó phát hiện. Chọn module hóa scene phù hợp.

**Câu 2: IBOutlet nil vì sao?**

Outlet thường được nối sau khi nib/storyboard load view. Nếu truy cập trong init hoặc instantiate controller sai cách, connection có thể chưa có; cũng có thể outlet bị mất kết nối trong Interface Builder. Setup phụ thuộc outlet trong viewDidLoad sau khi load. Không force unwrap để che lỗi wiring.
