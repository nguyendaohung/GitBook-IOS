# Optional và Type Casting

Trong app Watch Faces, user có thể chưa đăng nhập, chưa chọn ảnh đại diện hoặc cache chưa có dữ liệu. Đây là những trường hợp bình thường, nên Swift yêu cầu biểu diễn rõ khả năng thiếu giá trị thay vì để đến lúc sử dụng mới phát hiện lỗi.

## 1. Optional hoạt động như thế nào?

Optional<T> là enum có hai case: .some(T) (có một giá trị kiểu T) và .none (không có giá trị). String? là cách viết ngắn của Optional<String>.

```swift
var selectedID: String? = nil
selectedID = "f1"

switch selectedID {
case .some(let id):
    print(id)
case .none:
    print("Chưa chọn")
}
```

Unwrapping (mở Optional) là lấy giá trị bên trong khi chắc chắn có dữ liệu. Không đồng nhất nil với String rỗng, 0 hay false.

## 2. if let, guard let, nil coalescing và optional chaining

```swift
struct Profile {
    let displayName: String?
}

let profile: Profile? = Profile(displayName: nil)
let title = profile?.displayName ?? "Guest"
print(title) // Guest

func openDetails(id: String?) {
    guard let id, !id.isEmpty else {
        print("Chưa có ID hợp lệ")
        return
    }
    print("Mở chi tiết:", id)
}

openDetails(id: nil)
```

* if let: dùng giá trị trong nhánh if thành công, nếu không có thì có thể xử lý else.
* guard let: thoát scope nếu dữ liệu bắt buộc thiếu, giá trị dùng được ở phần còn lại của scope.
* ?.: optional chaining (chuỗi truy cập an toàn); nếu gặp nil, phần truy cập tiếp theo không chạy và kết quả là Optional.
* ??: nil-coalescing (giá trị thay thế khi nil); vế sau chỉ được đánh giá khi vế trước nil. Chỉ dùng giá trị mặc định nếu có ý nghĩa nghiệp vụ.

Force unwrap (ép mở Optional) dùng dấu !. Nếu giá trị là nil, app trap. Không dùng cho dữ liệu server, input người dùng, lookup cache hoặc tài nguyên có thể thiếu. Implicitly unwrapped optional (Optional tự ép mở, ví dụ IBOutlet) có thể nil trước khi view load. Nếu dùng như giá trị non-optional lúc nil cũng crash; không phải loại đảm bảo có giá trị.

## 3. map và flatMap trên Optional

```swift
let text: String? = "42"
let length: Int? = text.map { $0.count }
let number: Int? = text.flatMap { Int($0) }
let absent: Int? = Optional<String>.none.flatMap { Int($0) }

print(length as Any) // Optional(2)
print(number as Any) // Optional(42)
print(absent as Any) // nil
```

map biến đổi giá trị khi có .some. Nếu closure trả Optional, map có thể tạo Optional lồng nhau. flatMap dùng khi phép biến đổi đã có thể thất bại (Int(String) trả Int?); kết quả được làm phẳng thay vì Int??. Tương tự về ý tưởng nhưng không đồng nhất với map/flatMap của Collection hay RxSwift.

## 4. Type casting

Type casting (kiểm tra hoặc ép kiểu) dùng khi một giá trị có kiểu tổng quát nhưng ta cần xác định kiểu cụ thể. Trong UIKit, ví dụ thường gặp là kiểm tra UIViewController hiện tại thuộc subclass nào.

```swift
class Screen {}
final class DetailScreen: Screen {
    let faceID = "f1"
}

let screen: Screen = DetailScreen() // upcasting tự động
if let detail = screen as? DetailScreen {
    print(detail.faceID) // f1
}
print(screen is DetailScreen) // true
```

| Cú pháp | Ý nghĩa |
| --- | --- |
| is | Kiểm tra có phải kiểu tương thích hay không, trả Bool |
| as | Chuyển kiểu compiler biết hợp lệ, ví dụ upcast (kiểu con sang kiểu cha) |
| as? | Downcast/conditional cast, thất bại trả nil |
| as! | Force cast, thất bại trap |

as? không thay đổi class thực của instance, chỉ kiểm tra và cho phép sử dụng giao diện cụ thể hơn. Không dùng as! với dữ liệu không chắc chắn. Với Swift/Objective-C bridging (chuyển biểu diễn giữa hai hệ kiểu), một số cast chuyển representation hợp lệ; không dựa vào as để parse một String thành Int, hãy dùng Int(text).

## 5. Ví dụ khi xử lý dữ liệu không đúng kiểu

Với response thực tế, không dùng force cast hoặc fatalError; nên decode bằng Codable hoặc biểu diễn lỗi có nguyên nhân. Ví dụ xử lý an toàn bằng một hàm:

```swift
struct FaceSummary {
    let id: String
    let isPremium: Bool
}

func parse(_ payload: [String: Any]) -> FaceSummary? {
    guard let id = payload["id"] as? String,
          let premium = payload["isPremium"] as? Bool else {
        return nil
    }
    return FaceSummary(id: id, isPremium: premium)
}
```

Trong dự án, ưu tiên model typed Codable; dùng Any khi boundary cần dữ liệu động. Đọc thêm [Any Object](any-object.md) và [Generics, Optional và Codable](generics-codable.md).

## Kiểm tra kiến thức

**Câu 1: guard let khác if let và force unwrap?**

guard let phù hợp khi giá trị là điều kiện để tiếp tục hàm. if let phù hợp khi cả có dữ liệu và thiếu dữ liệu đều là nhánh cần thực hiện. Cả hai kiểm tra Optional an toàn; force unwrap giả định có dữ liệu, nil sẽ trap.

**Câu 2: Optional chaining khác force unwrap như thế nào?**

Chaining ?. ngừng truy cập khi gặp nil, trả Optional. ! cố lấy giá trị bất kể nội dung. Ví dụ delegate?.didSelect(...) bỏ qua khi delegate không còn sống; delegate!.didSelect(...) sẽ crash nếu nil.

**Câu 3: as? thất bại trả gì, và khác as! ra sao?**

as? trả nil nếu giá trị không thể cast sang kiểu yêu cầu; kết quả có kiểu Optional. as! ép cast và gây lỗi runtime nếu giả định sai. Ưu tiên as? hoặc mô hình hóa bằng protocol/generic để giảm nhu cầu cast.

**Câu 4: Dùng try? hay Optional khi hàm không có kết quả?**

Optional phù hợp khi thiếu kết quả là trạng thái bình thường, như cache miss. try? bỏ nguyên nhân lỗi của hàm throwing và chuyển thành nil; chỉ dùng khi mọi lỗi có thể được xử lý giống nhau. Nếu caller phải phân biệt network, permission, invalid data thì dùng throws và catch.

**Bài thực hành:** Tạo struct Profile chứa avatarURL optional, viết hàm tạo tiêu đề với guard/if let, sau đó thử cast danh sách [Any] chứa String, Int, Bool. Không dùng ! để làm ví dụ chạy bằng dữ liệu chưa xác minh.

[Tài liệu Swift – Optional Chaining](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/optionalchaining/), [Type Casting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/typecasting/)

**Bài trước:** [Enum (Enumeration)](enums.md)

**Bài tiếp theo:** [Error Handling: throws, do-catch, try, try? và try!](error-handling.md)
