# Swift Code Style và tổ chức mã nguồn

Code Style là các quy ước giúp nhiều lập trình viên đọc và sửa cùng một dự án dễ hơn. Một tên hàm rõ ràng và một file có trách nhiệm hợp lý giúp giảm thời gian tìm lỗi. Những quy tắc sau đây nên được áp dụng nhất quán, nhưng mục tiêu chính vẫn là code dễ hiểu và dễ bảo trì.

## Đọc code như đọc ý định

Một convention tốt giúp nhận ra source của event, tên action và vai trò của type ngay từ chữ ký. Swift có [API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/); dự án nên thống nhất thêm formatter/linter. Các ví dụ sau là quy ước, không phải một yêu cầu ngôn ngữ bắt buộc.

## Delegates

Khi thiết kế API (giao diện giao tiếp giữa các thành phần/hệ thống) delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác), tham số đầu tiên thường là source phát event; tên method mô tả hành động của source và tên label theo guideline.

Nên:

```swift
func namePickerView(_ namePickerView: NamePickerView, didSelectName name: String)
func namePickerViewShouldReload(_ namePickerView: NamePickerView) -> Bool
```

Không nên:

```swift
func didSelectName(namePicker: NamePickerViewController, name: String)
func namePickerShouldReload() -> Bool
```

## Use Type Inferred Context (Sử dụng bối cảnh suy luận)

Trình biên dịch (compiler) có thể tự suy luận ra ngữ cảnh phù hợp để giúp code ngắn và rõ ràng hơn.

Nên:

```swift
let selector = #selector(viewDidLoad)
view.backgroundColor = .red
let toView = context.view(forKey: .to)
let view = UIView(frame: .zero)
```

Không nên:

```swift
let selector = #selector(ViewController.viewDidLoad)
view.backgroundColor = UIColor.red
let toView = context.view(forKey: UITransitionContextViewKey.to)
let view = UIView(frame: CGRect.zero)
```

## Code Organization

Sử dụng extensions để tổ chức code theo từng khối logic chức năng (logical blocks of functionality). Nên thêm // MARK: - để thể hiện chức năng của khối lệnh đó.

### Protocol Conformance

Khi thêm protocol thì cũng nên chia ra theo từng khối extension.

Nên:

```swift
class MyViewController: UIViewController {
  // class stuff here
}

// MARK: - UITableViewDataSource
extension MyViewController: UITableViewDataSource {
  // table view data source methods
}

// MARK: - UITableViewDelegate
extension MyViewController: UITableViewDelegate {
  // table view delegate methods
}
```

Không nên:

```swift
class MyViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
  // all methods
}
```

### Unused Code

Bỏ những dòng code không sử dụng. Ví dụ như code do template tự tạo ra, hoặc là những placeholder (nội dung tạm/mẫu trước khi có dữ liệu) comment khi tạo file mới.

Nên:

```swift
override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
  return Database.contacts.count
}
```

Không nên:

```swift
override func didReceiveMemoryWarning() {
  super.didReceiveMemoryWarning()
  // Dispose of any resources that can be recreated.
}

override func numberOfSections(in tableView: UITableView) -> Int {
  // #warning Incomplete implementation, return the number of sections
  return 1
}

override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
  // #warning Incomplete implementation, return the number of rows
  return Database.contacts.count
}
```

⇒ Lưu ý: Không cần thêm hàm numberOfSections. Vì mặc định của UITableView nó sẽ có 1 section rồi. Không cần hàm didReceiveMemoryWarning vì chúng ta không sử dụng gì đến nó.

### Minimal Imports

Chỉ import những thư viện cần thiết

Nên:

```swift
import UIKit
var view: UIView
var deviceModels: [String]
```

Không nên:

```swift
import Foundation
import UIKit
var view: UIView
var deviceModels: [String]
```

UIKit (framework giao diện truyền thống của iOS) thường re-export Foundation (framework cung cấp dịch vụ hệ thống cơ bản) trên iOS. Import Foundation rõ ràng khi file dùng Foundation APIs nếu convention dự án yêu cầu; import lặp không tự gây lỗi hay tăng runtime (thời điểm chương trình thực thi) memory.

### Spacing

Nên:

```swift
if user.isHappy {
  // Do something
} else {
  // Do something else
}
```

Không nên:

```swift
if user.isHappy
{
  // Do something
}
else {
  // Do something else
}
```

\======

Nên:

```swift
let user = try await getUser(for: userID, 
                             on: connection)
```

Hoặc:

```swift
let user = try await getUser(
  for: userID,
  on: connection
)
```

Không nên:

```swift
let user = try await getUser
(
  for: userID,
  on: connection
)
```

\======

Nên:

```swift
class TestDatabase: Database {
  var data: [String: CGFloat] = ["A": 1.2, "B": 3.2]
}
```

Không nên:

```swift
class TestDatabase : Database {
  var data :[String:CGFloat] = ["A" : 1.2, "B":3.2]
}
```

⇒ Chú ý trước và sau dấu “:”

## Code review đọc ý định trước định dạng

Một tên hàm tốt mô tả kết quả và side effect (tác động bên ngoài). loadFavorites có thể gọi network, favoriteTitle chỉ nên đọc dữ liệu. Chia file theo vai trò để người bảo trì tìm được nơi thay đổi: UI rendering, binding, delegate, dependency. Nhất quán convention giúp đọc nhanh, nhưng không biến mỗi rule style thành một lý do tạo thêm lớp.

## Kiểm tra kiến thức

### 1. SwiftLint có thay code review?

Không. SwiftLint tự kiểm những rule cú pháp/style như unused import hoặc naming theo config. Tool không biết logic refresh token (token yêu cầu access token mới) có race, người dùng có nhìn thấy lỗi hay backend (máy chủ cung cấp dữ liệu và nghiệp vụ) có authorize đúng. CI chạy lint giúp giảm lỗi cơ học, reviewer vẫn cần hiểu quy ước nghiệp vụ, ownership (quyền sở hữu và quản lý vòng đời), security và tests.

### 2. Có nên force unwrap vì code ngắn?

Chỉ khi có invariant (điều kiện phải luôn được bảo toàn) được bảo đảm và lỗi phải được phát hiện sớm theo thiết kế; production input, mạng, người dùng defaults hoặc permission không phù hợp vì có thể nil. guard/if let giúp phân loại thiếu dữ liệu. Một dòng code ngắn gây crash sẽ khó bảo trì hơn vài dòng xử lý error đúng.

### Câu hỏi ôn tập bổ sung

**Tại sao chia protocol conformance theo extension?**

Nhóm trách nhiệm dễ đọc/review; không làm type đổi identity (định danh để nhận biết cùng một thực thể), tránh extension chỉ để che dependency phức tạp.

**Naming delegate thế nào?**

First argument thường source, tên event mô tả intent, không lặp type không cần. Ví dụ tableView(_:didSelectRowAt:).

**Khi nào dùng // MARK:?**

Nhóm lifecycle (vòng đời), setup, actions, delegate/data source; không dùng để che massive type, tách trách nhiệm khi cần.

## Bài thực hành

Chọn một ViewController dài, đổi tên action theo intent, tách protocol conformance; review để chắc behavior giữ nguyên.

**Bài trước:** [Property Wrapper và cách quản lý thuộc tính](property-wrapper.md)

**Bài tiếp theo:** [Xcode: Target, Scheme, Configuration và Environment](scheme-target-enviroment.md)
