# Type Method: class func và static func

Thông thường, để gọi phương thức của một Class, chúng ta cần tạo đối tượng. Tuy nhiên, một số phương thức thuộc về chính kiểu dữ liệu và có thể gọi qua tên kiểu. Trong Swift, static func và class func đều phục vụ mục đích này; điểm khác nhau quan trọng là khả năng ghi đè ở Class con.

## So sánh

| Đặc điểm | static func | class func |
| --- | --- | --- |
| Gọi qua type | Có | Có |
| struct, enum | Có | Không |
| class | Có | Có |
| Override ở subclass | Không | Có nếu không final và access phù hợp |

Ví dụ Formatter có version cố định nhưng mỗi loại formatter cần một tên riêng. Chúng ta sẽ cho phép override (ghi đè phương thức kế thừa) name, còn version vẫn được kế thừa mà không thể override. Type method có thể gọi static/class member khác, nhưng muốn đọc instance property phải có instance.

## Ví dụ chạy được

```swift
class Formatter {
    class func name() -> String { "Base" }
    static func version() -> Int { 1 }
}
final class JSONFormatter: Formatter {
    override class func name() -> String { "JSON" }
}
let type: Formatter.Type = JSONFormatter.self
print(type.name()) // JSON
print(JSONFormatter.version()) // 1, inherited
```

static method của class có thể được kế thừa nhưng không override; class func có dynamic dispatch (lựa chọn triển khai hàm lúc chạy). struct/enum dùng static, không class func. Type method không cần instance, có thể truy cập static/class members phù hợp; không truy cập instance properties nếu không có instance.

## Type method và lựa chọn khả năng mở rộng

Type method (phương thức của kiểu) được gọi bằng tên kiểu, không cần tạo instance. Ví dụ FaceFormatter.format(...) không cần object riêng nếu chỉ chuyển đổi dữ liệu. Nếu công thức phụ thuộc config từng người dùng, dùng instance với dependency rõ ràng thay vì global static state. Trong class, class func cho phép subclass override nếu không bị final, static func không override.

## Kiểm tra kiến thức

### 1. static vs class?

Cả hai có thể khai báo type method trong class; static là không override, class cho phép override với access level phù hợp. Struct/enum dùng static. Ví dụ BaseFormatter.class func format cho subclass cung cấp phần triển khai riêng; utility static func chuẩn hóa ID không cần override. Dùng đúng quy ước, không chọn chỉ vì nghĩ static nhanh hơn.

### 2. Protocol static requirement dùng class func implement được?

Có, một class có thể đáp ứng requirement static bằng class func phù hợp, cho phép override ở subclass khi thiết kế cần. Khi gọi API (giao diện giao tiếp giữa các thành phần/hệ thống) trên metatype, phần triển khai được chọn theo quy ước protocol và kiểu cụ thể. Protocol mô tả type-level behavior chứ không yêu cầu tạo instance.

### Câu hỏi ôn tập bổ sung

**final class func có ý nghĩa?**

Ngăn override như static đối với method class; chọn API rõ ràng.

## Bài thực hành

Thêm một subclass Formatter, override class func name và thử override static func version; giải thích kết quả.

**Bài trước:** [Access Control: phạm vi truy cập và bảo vệ invariant](access-levels.md)

**Bài tiếp theo:** [Any, AnyObject, any Protocol và some Protocol](any-object.md)
