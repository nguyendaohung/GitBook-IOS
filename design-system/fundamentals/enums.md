# Enum (Enumeration)

Enum (kiểu liệt kê) dùng để định nghĩa một kiểu dữ liệu chỉ có một số trường hợp đã xác định. Ví dụ một đèn giao thông chỉ có ba trạng thái: đỏ, vàng và xanh. Thay vì dùng String và cho phép bất kỳ chuỗi nào, ta khai báo:

```swift
enum TrafficLight {
    case red
    case yellow
    case green
}

let light: TrafficLight = .red
```

Kiểu của light là TrafficLight. Dấu chấm trong .red có nghĩa Swift đã biết ta đang sử dụng case red thuộc kiểu TrafficLight. Ta không thể gán "red" hay .blue cho biến này vì chúng không thuộc tập giá trị đã khai báo.

## 1. Sử dụng enum với switch

```swift
switch light {
case .red:
    print("Dừng lại")
case .yellow:
    print("Chú ý")
case .green:
    print("Đi")
}
// Dừng lại
```

Đoạn code dùng tiếp biến light ở trên. Swift yêu cầu switch xử lý đủ mọi case (exhaustive switch). Nếu sau này thêm case mới và switch chưa xử lý, compiler (trình biên dịch) có thể báo lỗi. Đây là lợi ích rất quan trọng của enum: tránh bỏ sót trường hợp trong dữ liệu.

Enum là value type (kiểu giá trị) giống struct. Tuy nhiên, struct mô tả một dữ liệu gồm nhiều thuộc tính cùng tồn tại, enum mô tả một trong các trường hợp đã định nghĩa.

## 2. Raw value (giá trị cố định)

Raw value là giá trị được gắn cố định cho từng case. Khi cần chuyển enum thành String hoặc Int, ta thường dùng raw value.

```swift
enum Direction: String {
    case north = "Bắc"
    case south = "Nam"
    case east = "Đông"
    case west = "Tây"
}

let direction = Direction.north
print(direction.rawValue) // Bắc

let value = Direction(rawValue: "Nam")
print(value == .south) // true

let invalid = Direction(rawValue: "Không hợp lệ")
print(invalid == nil) // true
```

Direction(rawValue:) trả Optional vì chuỗi đầu vào có thể không tương ứng với case nào. Nếu khai báo enum có raw type Int, Swift có thể tự tăng giá trị số nguyên theo thứ tự; nếu là String và không chỉ định giá trị, compiler dùng tên case.

## 3. Associated value (giá trị đi kèm)

Khác raw value cố định, associated value là dữ liệu được truyền khi tạo một giá trị enum.

```swift
enum Shape {
    case circle(radius: Double)
    case rectangle(width: Double, height: Double)
}

let first = Shape.circle(radius: 2)
let second = Shape.rectangle(width: 3, height: 4)

func area(of shape: Shape) -> Double {
    switch shape {
    case .circle(let radius):
        return Double.pi * radius * radius
    case .rectangle(let width, let height):
        return width * height
    }
}

print(area(of: second)) // 12.0
```

Hai hình tròn cùng case circle nhưng bán kính có thể khác nhau. Khi switch lấy radius, width, height ra gọi là pattern matching (so khớp mẫu). Enum có raw type không được có case chứa associated value. Nếu enum dùng để decode dữ liệu bên ngoài (Codable), raw value không được nhận diện thường làm decode thất bại; quyết định cách xử lý giá trị lạ theo quy ước dữ liệu.

| Raw value | Associated value |
| --- | --- |
| Cố định từ lúc khai báo case | Truyền vào lúc tạo giá trị |
| Ví dụ north luôn là "Bắc" | circle(radius: 2) và circle(radius: 5) khác nhau |
| Một kiểu raw value chung | Mỗi case có thể mang dữ liệu khác nhau |

## 4. Property, method và CaseIterable

Enum có thể chứa computed property (thuộc tính tính toán), method (phương thức) và tuân theo protocol. Nó không có instance stored property (thuộc tính lưu trữ riêng) như struct; muốn lưu dữ liệu riêng cho case thì dùng associated value.

```swift
enum Day: String, CaseIterable {
    case monday, tuesday, wednesday
    case thursday, friday, saturday, sunday

    var isWeekend: Bool {
        self == .saturday || self == .sunday
    }
}

print(Day.sunday.isWeekend) // true
print(Day.allCases.count) // 7
```

CaseIterable cung cấp allCases. Swift tự tổng hợp allCases cho nhiều enum không có associated value. Với associated value, không có sẵn một danh sách hữu hạn mọi giá trị có thể xảy ra.

## 5. Enum dùng để biểu diễn trạng thái

```swift
enum LoadingState {
    case idle
    case loading
    case success(data: String)
    case failure(message: String)
}

let state = LoadingState.success(data: "Hello")

if case .success(let data) = state {
    print(data) // Hello
}
```

Ở mỗi thời điểm, state chỉ nhận một trường hợp. Nếu dùng hai biến Bool isLoading và isSuccess riêng, ta có thể gán cả hai true dù không muốn. Enum giúp quy định các trạng thái rõ ràng. Nếu nghiệp vụ thực sự cho phép vừa tải vừa giữ dữ liệu cũ, hãy thêm case phù hợp thay vì tạo trạng thái mâu thuẫn.

## 6. Đọc thêm: recursive enum và Optional

Recursive enum (enum đệ quy) có thể chứa chính kiểu của nó bằng indirect.

```swift
indirect enum Expression {
    case number(Int)
    case add(Expression, Expression)
}

func evaluate(_ expression: Expression) -> Int {
    switch expression {
    case .number(let number): return number
    case .add(let lhs, let rhs):
        return evaluate(lhs) + evaluate(rhs)
    }
}

print(evaluate(.add(.number(2), .number(3)))) // 5
```

Optional cũng là enum với hai case .some và .none. Ta sẽ học sâu hơn ở bài [Optional](optionals-type-casting.md).

## Kiểm tra kiến thức

**Enum khác String như thế nào?**

String có thể nhận mọi chuỗi, bao gồm lỗi chính tả. Enum chỉ nhận các case hợp lệ. Khi dữ liệu thực sự là một tập lựa chọn xác định, enum giúp kiểm tra kiểu và xử lý từng trường hợp rõ ràng.

**Raw value khác associated value như thế nào?**

Raw value gắn cố định với case, chẳng hạn Direction.north luôn là "Bắc". Associated value là dữ liệu đi kèm một giá trị enum, chẳng hạn Shape.circle(radius: 2) và Shape.circle(radius: 5).

**Khi nào dùng enum, khi nào dùng struct?**

Enum biểu diễn một lựa chọn/trạng thái; struct biểu diễn dữ liệu có nhiều thuộc tính cùng tồn tại, chẳng hạn Student gồm id, name và age. Enum có thể chứa struct hoặc class thông qua associated value.

**Enum có thể chứa class không?**

Có. Nếu case chứa tham chiếu đến class, hai giá trị enum có thể cùng tham chiếu một object. Value type không đồng nghĩa sao chép sâu mọi object bên trong.

**Có nên thêm default vào mọi switch không?**

Không. Với enum của mình, liệt kê đủ case giúp compiler báo khi có case mới. @unknown default hữu ích đối với enum không cố định từ framework bên ngoài.

**Bài tập:** Tạo enum Month gồm 12 tháng; tạo enum CalculationResult có success(Double) và failure(String). Viết switch in kết quả cho từng trường hợp.

[Tài liệu Swift – Enumerations](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/enumerations/)

**Bài trước:** [Collections, Higher-order Functions và độ phức tạp](collections-algorithms.md)

**Bài tiếp theo:** [Optional và Type Casting](optionals-type-casting.md)
