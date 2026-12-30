# Extension

Khi làm dự án iOS, chúng ta thường thấy các extension của String, UIViewController hoặc Array. Mục đích của extension (mở rộng kiểu) là bổ sung chức năng cho một kiểu đã tồn tại mà không cần kế thừa hoặc sửa nơi khai báo ban đầu. Nó khác App Extension (target riêng được hệ thống quản lý như Widget Extension).

## 1. Khai báo Extension

```swift
import Foundation

extension String {
    var trimmed: String {
        trimmingCharacters(in: .whitespacesAndNewlines)
    }

    var isBlank: Bool {
        trimmed.isEmpty
    }
}

let input = "  Ocean  "
print(input.trimmed) // Ocean
print("   ".isBlank) // true
```

trimmed là computed property (thuộc tính tính toán): mỗi lần truy cập sẽ tính từ giá trị String hiện có. Extension không tạo một kiểu mới; String có thêm các member này trong phạm vi module có thể truy cập chúng.

## 2. Extension làm được và không làm được gì?

| Chức năng | Extension |
| --- | --- |
| Thêm instance/type method | Có |
| Thêm computed property, subscript | Có |
| Thêm nested type (kiểu lồng nhau) | Có |
| Thêm protocol conformance | Có, nếu thỏa yêu cầu |
| Thêm initializer | Có, theo quy tắc từng kiểu |
| Thêm instance stored property | Không |
| Thêm property observer cho thuộc tính hiện có | Không |
| Thêm designated initializer/deinit cho class | Không |
| Thay đổi implementation của member có sẵn bằng override thông thường | Không |

Ví dụ, nếu cần lưu thêm token cho mỗi instance UIViewController, extension không thể khai báo var token: String? như stored property. Hãy đặt state vào subclass phù hợp hoặc ViewModel (thành phần giữ trạng thái màn hình); ưu tiên composition thay vì dùng Objective-C associated object tùy tiện.

Một extension có thể khai báo static stored property trên một số kiểu không generic theo các quy tắc của Swift, nhưng không dùng nó để lưu state riêng của từng instance.

## 3. Mở rộng Struct bằng initializer

```swift
struct FaceSize {
    let width: Double
    let height: Double
}

extension FaceSize {
    init(square side: Double) {
        self.init(width: side, height: side)
    }
}

let rectangle = FaceSize(width: 20, height: 40)
let square = FaceSize(square: 30)
print(square.height) // 30.0
```

Custom initializer được đặt trong extension cùng module giúp giữ memberwise initializer (hàm khởi tạo theo thuộc tính) của struct khi điều kiện tổng hợp được đáp ứng. Nếu tự khai báo initializer trong thân struct, Swift không tự cung cấp memberwise initializer theo cách đó. Với class, extension có thể bổ sung convenience initializer (khởi tạo tiện ích), không thêm designated initializer.

## 4. Thêm protocol conformance và tổ chức code

```swift
struct Face {
    let id: String
    let title: String
}

extension Face: CustomStringConvertible {
    var description: String {
        "\(id): \(title)"
    }
}

print(Face(id: "f1", title: "Ocean")) // f1: Ocean
```

CustomStringConvertible là protocol của Swift, yêu cầu description. Cách tách conformance vào extension giúp dễ đọc; đừng đưa dữ liệu nhạy cảm vào description nếu nó có thể xuất hiện trong log.

Trong UIKit, thường tách từng nhóm chức năng của ViewController:

```swift
import UIKit

final class GalleryController: UIViewController {
    let titles = ["Ocean", "Night"]
}

extension GalleryController: UITableViewDataSource {
    func tableView(_ tableView: UITableView,
                   numberOfRowsInSection section: Int) -> Int {
        titles.count
    }

    func tableView(_ tableView: UITableView,
                   cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "Cell",
                                                 for: indexPath)
        cell.textLabel?.text = titles[indexPath.row]
        return cell
    }
}
```

Đây là phần data source; trước khi dùng hãy register cell identifier "Cell", gán tableView.dataSource = controller và bố trí table view. Extension chỉ giúp tổ chức code, không tự đăng ký data source.

Private member của một kiểu có thể được truy cập từ extension của chính kiểu đó trong cùng file; extension ở file khác không có quyền private như vậy. Xem [Access Levels](access-levels.md).

## 5. Conditional extension và protocol extension

Khi muốn thêm chức năng chỉ cho Array có phần tử Equatable (so sánh bằng nhau):

```swift
extension Array where Element: Equatable {
    func containsDuplicate() -> Bool {
        for (index, element) in enumerated() {
            if dropFirst(index + 1).contains(element) {
                return true
            }
        }
        return false
    }
}

print([1, 2, 1].containsDuplicate()) // true
```

where là generic constraint (ràng buộc kiểu). Method này chỉ khả dụng với Array có Element conform Equatable. Thuật toán trên có thể O(n²) ở trường hợp xấu. Nếu Element: Hashable, có thể dùng Set để giảm chi phí kiểm tra trùng trong thực tế. Xem [Collections](collections-algorithms.md).

Protocol extension có thể cung cấp default implementation của requirement. Cần phân biệt với extension-only member khi gọi qua protocol; bài [Protocol](protocols.md) có ví dụ hoàn chỉnh.

Hạn chế việc mở rộng type/protocol đều thuộc thư viện bên ngoài (retroactive conformance), bởi module khác có thể thêm conformance tương tự gây xung đột. Ưu tiên wrapper hoặc kiểu do project sở hữu; nếu dùng Swift 6, lưu ý compiler có chẩn đoán về dạng conformance này.

## Kiểm tra kiến thức

**Câu 1: Extension khác kế thừa class thế nào?**

Extension bổ sung member vào kiểu hiện có, không tạo subclass hay thêm stored state riêng cho instance. Kế thừa tạo kiểu con với identity và quy tắc override. Struct và enum không kế thừa class nhưng vẫn dùng extension.

**Câu 2: Vì sao không thể thêm một stored property instance vào extension?**

Stored property thay đổi cấu trúc lưu trữ và điều kiện khởi tạo của kiểu. Extensions trong Swift không được mở rộng storage layout (bố cục lưu trữ) của từng instance theo cách đó. Dùng computed property để tính từ state đã có, hoặc định nghĩa kiểu sở hữu state nếu cần lưu dữ liệu mới.

**Câu 3: Khi nào nên tách UITableViewDataSource vào extension?**

Khi muốn phân nhóm các method thuộc cùng protocol, để phần thân ViewController tập trung lifecycle và state. Điều này không tự giảm coupling (mức phụ thuộc) hoặc làm controller ít trách nhiệm hơn. Nếu data source có nghiệp vụ riêng lớn, cân nhắc tách đối tượng và test độc lập.

**Câu 4: Extension có thể dùng để viết helper mọi nơi không?**

Có thể, nhưng tên method cần rõ nghiệp vụ. Ví dụ format giá tiền thuộc formatter/locale phù hợp hơn một method String chung chung. Tránh extension quá rộng hoặc ghi đè tên dễ xung đột; chỉ mở public API nếu cần cho module khác.

**Bài thực hành:** Viết extension String kiểm tra chuỗi trống và extension cho model Face để tạo mô tả hiển thị. Tách một protocol conformance thành extension, kiểm tra quyền truy cập private khi chuyển sang file khác.

[Tài liệu Swift – Extensions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/extensions/)

**Bài trước:** [Protocol](protocols.md)

**Bài tiếp theo:** [POP](pop.md)
