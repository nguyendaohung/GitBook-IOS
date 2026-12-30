# Property Wrapper và cách quản lý thuộc tính

Property Wrapper (cơ chế bọc thuộc tính) giúp đưa quy tắc đọc và ghi thuộc tính vào một kiểu riêng để có thể sử dụng lại. Ví dụ, nhiều trường tên cần xóa khoảng trắng thừa khi gán giá trị. Thay vì viết cùng một đoạn xử lý ở từng thuộc tính, chúng ta có thể đóng gói quy tắc đó trong Wrapper.

## Vì sao cần Property Wrapper?

Nếu nhiều property dùng chung quy tắc giới hạn hoặc chuẩn hóa, viết setter thủ công cho mỗi property dễ lặp lại. Wrapper được khai báo bằng @propertyWrapper và cung cấp wrappedValue (giao diện đọc/ghi). Khi áp dụng @Clamped, compiler tạo backing storage cho wrapper; nếu wrapper có projectedValue, bên gọi truy cập được qua cú pháp $property.

Ví dụ Trimmed có thể chuẩn hóa name, nhưng không tự ý trim password vì có thể làm thay đổi credential (thông tin chứng thực). Ví dụ tiếp theo dùng volume có phạm vi rõ ràng.

## wrappedValue, projectedValue và storage

```swift
@propertyWrapper
struct Clamped {
    private var value: Int
    private let range: ClosedRange<Int>

    init(wrappedValue: Int, _ range: ClosedRange<Int>) {
        self.range = range
        value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }

    var wrappedValue: Int {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }
}

struct Settings {
    @Clamped(0...100) var volume = 50
}
var settings = Settings()
settings.volume = 150 // 100
```

Compiler sinh backing storage _volume; wrappedValue là property interface; projectedValue nếu khai báo tạo $volume. SwiftUI (framework mô tả giao diện theo state) @State (nguồn state cục bộ do SwiftUI quản lý) có projected Binding, @Published có projected Publisher (nguồn phát giá trị trong Combine), @AppStorage liên kết UserDefaults (kho thiết lập nhỏ dạng key-value). Wrapper không tự thread-safe, không dùng trim password vì có thể thay credential người dùng nhập. SwiftData (framework lưu trữ dùng model Swift) @Model (macro khai báo model lưu trữ SwiftData) và Observation (cơ chế quan sát thay đổi) @Observable (macro tổng hợp cơ chế quan sát) là macro, không phải property wrapper.

## Nhìn wrapper như một lớp quản lý truy cập thuộc tính

Property wrapper (lớp bọc thuộc tính) tách quy tắc đọc/ghi khỏi nơi khai báo property. `wrappedValue` là giá trị người dùng thường đọc/ghi, projectedValue có thể công bố một giao diện khác qua dấu $. Ví dụ @Binding cung cấp truy cập tới nguồn state của owner; không phải wrapper nào cũng là nguồn state. Cần đọc quy ước cụ thể của từng wrapper thay vì cho rằng cứ thêm @ là property tự observable.

## Kiểm tra kiến thức

### 1. @State vs @Binding?

@State là nguồn dữ liệu do SwiftUI lưu theo identity của view, thích hợp UI state local. @Binding là quyền đọc/ghi state của nơi khác mà không tạo thêm nguồn dữ liệu. Parent giữ `@State var isFavorite`; child nhận `@Binding var isFavorite` và toggle. Nếu child tự tạo @State từ input rồi sửa riêng, parent có thể không nhận thay đổi.

### 2. Property wrapper vs macro?

Wrapper tạo cơ chế storage/access thông qua wrappedValue và projectedValue. Macro tạo hoặc biến đổi source declaration theo quy tắc compiler, ví dụ @Observable tổng hợp logic quan sát. Cùng dùng ký hiệu @ nhưng không đồng nghĩa. Đừng đoán vòng đời hoặc data flow chỉ từ syntax, hãy đọc semantics của tính năng.

### Câu hỏi ôn tập bổ sung

**Wrapper có thay computed property?**

Wrapper phù hợp logic tái sử dụng nhiều property; computed property đơn giản khi chỉ một chỗ.

## Bài thực hành

- Viết wrapper range validation, test initial value và mutation; so sánh @Published với @State.
- Tạo wrapper Clamped cho volume 0...100; kiểm tra giá trị lúc khởi tạo và sau khi gán 150.

**Bài trước:** [ARC, Memory Leak và Retain Cycle](memory-leaks.md)

**Bài tiếp theo:** [Swift Code Style và tổ chức mã nguồn](style-convention.md)
