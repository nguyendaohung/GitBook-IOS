# Enum (Enumeration)

Giả sử ứng dụng Watch Faces có ba loại tài khoản: miễn phí, premium và khách. Nếu lưu loại tài khoản dưới dạng String, lập trình viên có thể vô tình gán "premuim", dù API chỉ chấp nhận "premium". Enum giúp giới hạn tập giá trị hợp lệ ngay trong kiểu dữ liệu, nhờ đó Compiler (trình biên dịch) phát hiện nhiều lỗi trước khi app chạy.

## 1. Khai báo và sử dụng

```swift
enum AccountType {
    case guest
    case free
    case premium
}

let account: AccountType = .premium

switch account {
case .guest:
    print("Mời đăng nhập")
case .free:
    print("Hiển thị gói nâng cấp")
case .premium:
    print("Mở nội dung premium")
}
```

Enum là value type (kiểu giá trị), giống Struct về ngữ nghĩa khi gán. Mỗi giá trị của enum là một case (trường hợp) cụ thể. Compiler yêu cầu switch bao phủ tất cả trường hợp (exhaustive switch). Nếu sau này thêm case trial, những switch chưa xử lý trial có thể báo lỗi lúc biên dịch. Đây là lợi thế so với việc kiểm tra nhiều String rời rạc.

Một enum có thể có methods (phương thức), computed properties (thuộc tính tính toán) và tuân theo protocol. Enum thông thường không có instance stored property (thuộc tính lưu trữ riêng cho mỗi giá trị) như struct; dữ liệu riêng của một case được biểu diễn bằng associated values.

## 2. Raw Value và Associated Value

**Raw value (giá trị thô)** là một giá trị được gắn cố định cho từng case. Thường dùng khi trao đổi dữ liệu đơn giản với server hoặc lưu một lựa chọn.

```swift
enum FaceCategory: String, CaseIterable, Codable {
    case classic
    case sport
    case digital = "digital_face"
}

let category = FaceCategory.digital
print(category.rawValue) // digital_face

let decoded = FaceCategory(rawValue: "classic") // Optional(.classic)
let unknown = FaceCategory(rawValue: "new_category") // nil
print(FaceCategory.allCases.count) // 3
```

CaseIterable cho phép duyệt các case khi compiler có thể tổng hợp allCases (thường là enum không có associated value). RawRepresentable cung cấp rawValue và init?(rawValue:). Không thay đổi raw value đã dùng cho dữ liệu được lưu lâu dài nếu chưa có migration (chuyển đổi dữ liệu cũ).

**Associated value (giá trị đi kèm)** là dữ liệu có thể khác nhau mỗi lần tạo case. Ví dụ trạng thái tải dữ liệu cần chứa kết quả hoặc thông tin lỗi:

```swift
enum GalleryState {
    case idle
    case loading
    case loaded([String])
    case failed(message: String)
}

func render(_ state: GalleryState) -> String {
    switch state {
    case .idle:
        return "Chưa tải dữ liệu"
    case .loading:
        return "Đang tải..."
    case .loaded(let faces):
        return faces.isEmpty ? "Chưa có mặt đồng hồ" : "Có \(faces.count) mặt đồng hồ"
    case .failed(let message):
        return message
    }
}

print(render(.loaded(["Ocean", "Night"])))
// Có 2 mặt đồng hồ
```

Raw value là một giá trị cố định được định nghĩa sẵn; associated value là dữ liệu truyền vào lúc tạo một giá trị enum. Swift không cho enum có raw type và case chứa associated value đồng thời. Với enum associated value, cấu trúc JSON do Codable tổng hợp không nhất thiết giống JSON của backend; quy định rõ schema và viết custom decode nếu cần.

## 3. Dùng enum thay cho nhiều biến Bool

Nếu ViewModel có isLoading, isSuccess, isError và data, rất dễ tạo trạng thái mâu thuẫn (ví dụ isLoading và isSuccess cùng true dù màn hình chỉ có một chế độ). Với GalleryState, mỗi thời điểm chỉ có một case hợp lệ. Khi bắt đầu tải, gán .loading; khi nhận dữ liệu, gán .loaded; khi lỗi, gán .failed.

```text
idle -- load --> loading -- success --> loaded(data)
                          |
                          +-- failure --> failed(message)
                                             |
                                           retry --> loading
```

Nếu cần hiển thị danh sách cũ trong lúc refresh, hãy mô hình hóa rõ trạng thái đó, chẳng hạn case refreshing(previous: [String]), thay vì ép mọi màn hình vào bốn case trên. Enum mô tả trạng thái, còn ViewModel quyết định phép chuyển trạng thái.

## 4. Method, pattern matching và recursive enum

```swift
enum DownloadState {
    case waiting
    case downloading(progress: Double)
    case finished

    var title: String {
        switch self {
        case .waiting: return "Đang chờ"
        case .downloading(let progress):
            return "\(Int(progress * 100))%"
        case .finished: return "Hoàn tất"
        }
    }
}

let state = DownloadState.downloading(progress: 0.5)
if case .downloading(let progress) = state {
    print(progress) // 0.5
}
```

if case là pattern matching (so khớp mẫu dữ liệu), dùng khi chỉ quan tâm một case. Với ví dụ progress, caller cần bảo đảm giá trị hữu hạn từ 0 đến 1.

Enum có thể tự chứa chính kiểu của nó qua indirect case (gián tiếp qua vùng lưu trữ do compiler quản lý). Ví dụ cây biểu thức:

```swift
indirect enum Expression {
    case number(Int)
    case add(Expression, Expression)
}

func evaluate(_ expression: Expression) -> Int {
    switch expression {
    case .number(let number): return number
    case .add(let lhs, let rhs): return evaluate(lhs) + evaluate(rhs)
    }
}
print(evaluate(.add(.number(2), .number(3)))) // 5
```

Optional cũng là một enum với .some(Wrapped) và .none; xem [Optional và Type Casting](optionals-type-casting.md).

## 5. Khi nào nên dùng enum, struct, class?

* Enum: tập lựa chọn, event (sự kiện), route (đích điều hướng), UI state hoặc error có các trường hợp rõ ràng.
* Struct: một dữ liệu gồm nhiều thuộc tính cùng tồn tại, chẳng hạn Face có id, title và category.
* Class hoặc actor: đối tượng cần identity (định danh đối tượng) hoặc sở hữu trạng thái/tài nguyên dùng chung. Không dùng enum để thay toàn bộ ViewModel.

Lưu ý với API: nếu server có thể đưa thêm category, việc khởi tạo enum raw value từ chuỗi lạ trả nil. Với Codable tổng hợp, raw type không hợp lệ gây lỗi decode. Cần quyết định rõ trường hợp unknown được bỏ qua, hiển thị fallback hay phải báo lỗi; không mặc nhiên đổi unknown thành premium.

## Kiểm tra kiến thức

**Câu 1: Tại sao không dùng String thay enum?**

String chấp nhận mọi chuỗi, kể cả lỗi chính tả. Enum giới hạn giá trị nên compiler hỗ trợ kiểm tra switch và gợi ý case. Tuy nhiên nếu dữ liệu mở rộng tự do (ví dụ tên mặt đồng hồ do người dùng đặt), String vẫn là kiểu phù hợp.

**Câu 2: Raw value khác associated value ở điểm nào?**

Raw value của mỗi case cố định: .digital luôn có rawValue "digital_face". Associated value khác nhau theo từng instance: .loaded(["Ocean"]) và .loaded(["Night"]) có cùng case nhưng dữ liệu khác nhau. Raw value hợp với mã trạng thái đơn giản; associated value hợp với trạng thái mang dữ liệu.

**Câu 3: Enum có chứa một class được không?**

Có, thông qua associated value hoặc computed property. Nếu hai giá trị enum chứa cùng reference tới một class, sửa object đó có thể được nhìn thấy từ cả hai. Value type không đảm bảo deep copy (sao chép toàn bộ đồ thị tham chiếu). Xem [Struct vs Class](struct-vs-class.md).

**Câu 4: Có nên thêm default vào mọi switch không?**

Không. Với enum do mình định nghĩa và các case đã biết, switch exhaustive giúp phát hiện case mới khi biên dịch. Với enum non-frozen của framework bên ngoài có thể dùng @unknown default để xử lý case tương lai, đồng thời compiler cảnh báo khi case đã biết bị bỏ sót.

**Bài thực hành:** Tạo enum PurchaseState gồm idle, purchasing, pending, success và failed(Error). Viết hàm sinh thông báo cho từng case. Phân biệt giao dịch pending với failure; quyền premium chỉ được cấp sau khi xác minh giao dịch.

[Tài liệu Swift – Enumerations](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/enumerations/)

**Bài trước:** [Collections, Higher-order Functions và độ phức tạp](collections-algorithms.md)

**Bài tiếp theo:** [Optional và Type Casting](optionals-type-casting.md)
