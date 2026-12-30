# Access Control: phạm vi truy cập và bảo vệ invariant

Access Control (kiểm soát phạm vi truy cập) cho phép lập trình viên quyết định phần code nào được sử dụng ở bên ngoài một kiểu, một file hoặc một module. Ví dụ, ViewModel (thành phần xử lý state và intent cho View) có thể cho View đọc trạng thái nhưng không cho View tự sửa trạng thái ấy. Hãy xem từng mức truy cập và cách chọn khi xây dựng framework hoặc ứng dụng.

## Các mức truy cập trong Swift

| Mức | Phạm vi |
| --- | --- |
| private | Declaration và extension của type trong cùng file |
| fileprivate | Mọi declaration trong cùng file |
| internal | Trong module, mặc định khi không chỉ định |
| package | Các module cùng Swift package (Swift 5.9+) |
| public | API dùng từ module khác |
| open | Class/member có thể được kế thừa hoặc override ngoài module theo điều kiện access |

Khi viết framework, module không nhất thiết là toàn bộ Xcode project. Một target (đơn vị sản phẩm build) build độc lập thường tạo một module. Chỉ mở access rộng hơn khi bên gọi thật sự cần.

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

public cho phép bên gọi khởi tạo B thông qua public init nhưng không cho kế thừa ngoài module; open cho phép mở rộng qua subclass và override (ghi đè phương thức kế thừa) các member open.

final không phải access level. Nó ngăn subclass hoặc override trong phạm vi được khai báo; compiler có thể tối ưu dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) nhưng không có bảo đảm luôn nhanh hơn.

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

## Bảo vệ invariant của ViewModel

Ví dụ ViewModel có trạng thái loading và content. View được đọc state để render nhưng không tự đặt loading thành false khi request còn chạy; setter cần nằm trong owner của state. Access control (kiểm soát phạm vi truy cập) nói rõ ai được dùng API (giao diện giao tiếp giữa các thành phần/hệ thống) và ai có quyền thay đổi. Nó không phải một cơ chế security chống người chỉnh binary, mà là quy ước ở compile time (thời điểm biên dịch).

## Kiểm tra kiến thức

### 1. public và open khác gì?

public cho module khác gọi hoặc sử dụng declaration theo access level. Với class/method public, module ngoài không thể subclass/override mặc định. open mở thêm quyền đó cho class và member phù hợp. Khi phát hành SDK (bộ công cụ và thư viện phát triển), chọn public nếu chỉ muốn bên ngoài dùng API, open khi chủ động hỗ trợ extension qua inheritance (kế thừa từ lớp cha) và chấp nhận trách nhiệm duy trì quy ước.

### 2. Vì sao dùng private(set)?

Đọc state từ bên ngoài nhưng chỉ owner được ghi. Ví dụ `private(set) var state: State` cho phép View quan sát state; View gọi load() thay vì tự thay `.loaded` hoặc `.loading`. Điều này bảo vệ transition và dễ test. Nếu state cần public across module, dùng access modifier tương ứng; private(set) một mình không làm getter public.

### Câu hỏi ôn tập bổ sung

**private vs fileprivate?**

private giới hạn theo declaration và extension phù hợp cùng file; fileprivate cho các declaration khác trong cùng file truy cập. Nếu helper chỉ phục vụ một type, private thể hiện phạm vi rõ. Dùng fileprivate khi một nhóm type trong file thật sự cần phối hợp, không mở rộng tất cả property vì tiện.

**package vs internal?**

internal cho code trong cùng module, là mặc định phổ biến. package cho code thuộc các module cùng Swift package truy cập theo cấu hình phù hợp, nhưng không công bố ra client package ngoài. Chọn access level thấp nhất đáp ứng integration, đặc biệt khi phát hành SDK.

**final có luôn làm app nhanh hơn?**

Không phải cam kết performance; compiler có thể devirtualize, mục đích chính là ngăn override/subclass.

## Bài thực hành

Tạo Counter với public private(set) value, thử ghi từ module khác; dự đoán lỗi biên dịch.

**Bài trước:** [Protocol-Oriented Programming (POP)](pop.md)

**Bài tiếp theo:** [Type Method: class func và static func](class-func-va-static-func-swift.md)
