# Access Control: phạm vi truy cập và bảo vệ invariant

Khi tách app thành framework hoặc Swift Package, cần quyết định API nào là public, chi tiết nào chỉ được phép thay đổi bên trong. Access control không phải cơ chế bảo mật dữ liệu, mà là công cụ giúp compiler bảo vệ ranh giới thiết kế.

## Các mức truy cập trong Swift

| Mức | Phạm vi |
| --- | --- |
| private | Declaration và extension của type trong cùng file |
| fileprivate | Mọi declaration trong cùng file |
| internal | Trong module, mặc định khi không chỉ định |
| package | Các module cùng Swift package (Swift 5.9+) |
| public | API dùng từ module khác |
| open | Class/member có thể được kế thừa hoặc override ngoài module theo điều kiện access |

Khi viết framework, module không nhất thiết là toàn bộ Xcode project. Một target build độc lập thường tạo một module. Chỉ mở access rộng hơn khi caller thật sự cần.

## public khác open ở đâu?

```swift
// Module First
open class A {
    public init() {}
    open func perform() {}
}
public class B {
    public init() {}
}

// Module Second (ví dụ tách file/module)
import First
class C: A {
    override func perform() {}
}
// class D: B {} // lỗi: không subclass B từ module khác
```

public cho phép caller khởi tạo B thông qua public init nhưng không cho kế thừa ngoài module; open cho phép mở rộng qua subclass và override các member open.

final không phải access level. Nó ngăn subclass hoặc override trong phạm vi được khai báo; compiler có thể tối ưu dispatch nhưng không có bảo đảm luôn nhanh hơn.

## Kiến thức bổ sung và phỏng vấn

Access control hiện có open, public, package (Swift 5.9), internal, fileprivate, private. package cho các modules trong cùng Swift package; internal trong cùng module. Module thường là target build độc lập, không đồng nhất project. open chỉ cho class/class members, cho phép subclass/override từ module khác nếu member được open; public vẫn có thể sử dụng ngoài module nhưng không override ngoài module. final không phải access level, mà ngăn subclass/override.

```swift
public final class Counter {
    public private(set) var value = 0
    public init() {}
    public func increment() { value += 1 }
}
```

public class không tự làm initializer/members public; khai báo public init/method cần thiết. private(set) cho đọc theo access của property nhưng giới hạn ghi. private dùng trong declaration và extension cùng file của type; fileprivate rộng hơn cho mọi code trong file.

## Kiểm tra kiến thức

**public và open khác gì?**

public cho truy cập ngoài module; open thêm subclass/override phù hợp.

**private vs fileprivate?**

private giới hạn theo declaration/extension cùng file; fileprivate cho mọi code trong file.

**package vs internal?**

package có thể chia sẻ giữa modules cùng package, internal chỉ trong module.

**final có luôn làm app nhanh hơn?**

Không phải cam kết performance; compiler có thể devirtualize, mục đích chính là ngăn override/subclass.

**Vì sao dùng private(set)?**

Bảo vệ invariant, caller đọc được state nhưng chỉ owner mutate qua method.

## Bài thực hành

Tạo Counter với public private(set) value, thử ghi từ module khác; dự đoán lỗi biên dịch.

**Bài trước:** [Protocol-Oriented Programming (POP)](pop.md)

**Bài tiếp theo:** [Type Method: class func và static func](class-func-va-static-func-swift.md)
