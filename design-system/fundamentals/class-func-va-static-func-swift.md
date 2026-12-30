# Type Method: class func và static func

Có những hành vi thuộc về kiểu, chẳng hạn mô tả tên formatter, chứ không thuộc riêng một instance. Khi type method cần thay đổi ở subclass, class func cho phép override; static func cố định implementation. Cùng thử một lời gọi qua metatype để thấy sự khác biệt.

## So sánh

| Đặc điểm | static func | class func |
| --- | --- | --- |
| Gọi qua type | Có | Có |
| struct, enum | Có | Không |
| class | Có | Có |
| Override ở subclass | Không | Có nếu không final và access phù hợp |

Ví dụ Formatter có version cố định nhưng mỗi loại formatter cần một tên riêng. Chúng ta sẽ cho phép override name, còn version vẫn được kế thừa mà không thể override. Type method có thể gọi static/class member khác, nhưng muốn đọc instance property phải có instance.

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

static method của class có thể được kế thừa nhưng không override; class func có dynamic dispatch. struct/enum dùng static, không class func. Type method không cần instance, có thể truy cập static/class members phù hợp; không truy cập instance properties nếu không có instance.

## Kiểm tra kiến thức

**static vs class?**

static không override; class func override trong subclass.

**final class func có ý nghĩa?**

Ngăn override như static đối với method class; chọn API rõ ràng.

**Protocol static requirement dùng class func implement được?**

Class có thể đáp ứng bằng static/class method theo requirement; dynamic behavior tùy implementation.

## Bài thực hành

Thêm một subclass Formatter, override class func name và thử override static func version; giải thích kết quả.

**Bài trước:** [Access Control: phạm vi truy cập và bảo vệ invariant](access-levels.md)

**Bài tiếp theo:** [Any, AnyObject, any Protocol và some Protocol](any-object.md)
