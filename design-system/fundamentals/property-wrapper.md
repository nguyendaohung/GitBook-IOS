# Property Wrapper và cách quản lý thuộc tính

Nhiều field có quy tắc giống nhau: giới hạn volume hoặc chuẩn hóa tên hiển thị. Property wrapper đóng gói logic đọc/ghi vào một kiểu để không lặp lại setter. Đây cũng là cách đọc cú pháp @State và @Published mà không nhầm chúng với macro.

## Vì sao cần Property Wrapper?

Nếu nhiều property dùng chung quy tắc giới hạn hoặc chuẩn hóa, viết setter thủ công cho mỗi property dễ lặp lại. Wrapper được khai báo bằng @propertyWrapper và cung cấp wrappedValue (giao diện đọc/ghi). Khi áp dụng @Clamped, compiler tạo backing storage cho wrapper; nếu wrapper có projectedValue, caller truy cập được qua cú pháp $property.

Ví dụ Trimmed có thể chuẩn hóa name, nhưng không tự ý trim password vì có thể làm thay đổi credential. Ví dụ tiếp theo dùng volume có phạm vi rõ ràng.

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

Compiler sinh backing storage _volume; wrappedValue là property interface; projectedValue nếu khai báo tạo $volume. SwiftUI @State có projected Binding, @Published có projected Publisher, @AppStorage liên kết UserDefaults. Wrapper không tự thread-safe, không dùng trim password vì có thể thay credential người dùng nhập. SwiftData @Model và Observation @Observable là macro, không phải property wrapper.

## Bài tập trong bài

- Viết wrapper range validation, test initial value và mutation; so sánh @Published với @State.

## Kiểm tra kiến thức

**@State vs @Binding?**

State sở hữu storage; Binding đọc/ghi storage của owner.

**Property wrapper vs macro?**

Wrapper đóng gói access/storage behavior một property; macro sinh/biến đổi code theo vai trò, ví dụ @Model.

**Wrapper có thay computed property?**

Wrapper phù hợp logic tái sử dụng nhiều property; computed property đơn giản khi chỉ một chỗ.

## Bài thực hành

Tạo wrapper Clamped cho volume 0...100; kiểm tra giá trị lúc khởi tạo và sau khi gán 150.

**Bài trước:** [ARC, Memory Leak và Retain Cycle](memory-leaks.md)

**Bài tiếp theo:** [Swift Code Style và tổ chức mã nguồn](style-convention.md)
