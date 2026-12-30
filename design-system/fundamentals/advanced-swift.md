# Swift nâng cao: Memory Safety, Availability, Nested Types và Macro

Những phần trước đủ để viết các model, giao diện và API phổ biến. Trong một dự án thực tế còn gặp các compiler rules (quy tắc trình biên dịch) giúp code an toàn hơn, đặc biệt khi hỗ trợ nhiều phiên bản iOS hoặc nhiều module.

## 1. Memory Safety và exclusive access

Memory safety (an toàn truy cập bộ nhớ) khác với ARC (quản lý vòng đời class). Swift yêu cầu tránh truy cập chồng lấn vào một vùng dữ liệu trong cùng khoảng thời gian nếu ít nhất một truy cập ghi và không được phép đồng thời.

```swift
func balance(_ first: inout Int, _ second: inout Int) {
    let total = first + second
    first = total / 2
    second = total - first
}

var a = 3
var b = 7
balance(&a, &b)
print(a, b) // 5 5
// balance(&a, &a) // Lỗi: truy cập inout chồng lấn cùng giá trị
```

Hai tham số inout cần quyền truy cập độc quyền trong lúc hàm chạy. Đừng truyền cùng biến vào hai tham số mutable. Quy tắc này không thay thế thread safety; hai task đồng thời sửa state vẫn cần isolation (actor, MainActor, lock/queue phù hợp). Xem [Structured Concurrency](../multi-thread/structured-concurrency.md).

Unsafe pointers (con trỏ không được compiler bảo đảm an toàn) thường chỉ cần khi tương tác C/low-level SDK. Với Data.withUnsafeBytes, con trỏ chỉ hợp lệ trong closure theo contract, không lưu nó để truy cập sau. Ưu tiên API Swift typed và đọc kỹ tài liệu SDK.

## 2. Nested Type và typealias

```swift
struct Gallery {
    enum State {
        case idle, loading, loaded
    }

    typealias FaceID = String
    let id: FaceID
    var state: State = .idle
}
let gallery = Gallery(id: "f1")
print(gallery.id)
```

Nested type (kiểu lồng) giữ những khái niệm liên quan trong phạm vi hợp lý, Gallery.State phân biệt với State của màn hình khác. typealias (bí danh kiểu) giúp tên dễ hiểu nhưng không tạo kiểu mới; Gallery.FaceID vẫn là String. Nếu cần compiler không cho nhầm UserID và FaceID, dùng struct riêng chứa rawValue.

## 3. OptionSet và bit flags

Enum thường biểu diễn đúng một case. OptionSet (tập hợp tùy chọn dựa trên bit) phù hợp khi nhiều tùy chọn có thể cùng bật, ví dụ cấu hình hiển thị.

```swift
struct GalleryOptions: OptionSet {
    let rawValue: UInt8

    static let showTitle = GalleryOptions(rawValue: 1 << 0)
    static let showPrice = GalleryOptions(rawValue: 1 << 1)
    static let allowShare = GalleryOptions(rawValue: 1 << 2)
}

var options: GalleryOptions = [.showTitle, .allowShare]
print(options.contains(.showTitle)) // true
options.insert(.showPrice)
options.remove(.allowShare)
```

Mỗi option độc lập có một bit riêng. Đây là kỹ thuật bitwise (thao tác trên bit); với dữ liệu nghiệp vụ không cần flag bit, Set hoặc struct Bool có thể rõ ràng hơn. Khi lưu rawValue lâu dài, không đổi vị trí bit tùy ý.

Swift còn cho phép định nghĩa custom operators, nhưng chỉ cân nhắc khi ý nghĩa toán học hoặc nghiệp vụ cực kỳ rõ ràng; tên hàm thường dễ đọc, tránh biến code dự án thành ngôn ngữ riêng.

## 4. Availability và conditional compilation

Khi app có deployment target (phiên bản OS tối thiểu được hỗ trợ) thấp hơn API mới, dùng #available để kiểm tra runtime; annotation @available giới hạn nơi được gọi.

```swift
import UIKit

func refreshSymbol() -> UIImage? {
    if #available(iOS 15.0, *) {
        // UIImage.SymbolConfiguration(hierarchicalColor:) có từ iOS 15
        let config = UIImage.SymbolConfiguration(hierarchicalColor: .systemBlue)
        return UIImage(systemName: "arrow.clockwise", withConfiguration: config)
    } else {
        return UIImage(systemName: "arrow.clockwise") // SF Symbols iOS 13+
    }
}
```

Ví dụ deployment target iOS 13+, SDK phải biết API iOS 15 khi compile. #available không giúp compiler cũ nhận được symbol chưa có trong SDK. Với nhiều target, #if là conditional compilation (chọn mã tại thời điểm biên dịch), khác if runtime.

```swift
#if DEBUG
let environmentLabel = "Debug"
#else
let environmentLabel = "Release"
#endif
print(environmentLabel)
```

DEBUG phụ thuộc compilation condition của target; không dựa vào nó để bảo vệ secret hoặc quyết định quyền người dùng. Xem [Scheme, Target, Enviroment](scheme-target-enviroment.md).

## 5. Macro và Observation (Swift 5.9+)

Macro là cơ chế compiler mở rộng code trong lúc biên dịch. Ví dụ @Observable là attached macro (macro gắn vào khai báo) phổ biến trong SwiftUI hiện đại; #fileID/#line là các biểu thức đặc biệt lấy thông tin vị trí nguồn.

```swift
import Observation

@available(iOS 17.0, *)
@Observable
final class GalleryModel {
    var title = "Watch Faces"
}
```

Ví dụ cần Swift 5.9/Xcode 15 trở lên cùng SDK hỗ trợ Observation; trên iOS trước 17, dùng cách quản lý state phù hợp như ObservableObject. Macro @Observable tạo phần mã hỗ trợ theo dõi truy cập/thay đổi property, không tự đảm bảo thread safety. Với state của UI, thường áp dụng MainActor khi thiết kế thực tế.

Property wrapper (@State, @Published...) bọc quyền truy cập property theo quy tắc wrappedValue/projectedValue. Macro mở rộng code tại compile time; hai cơ chế có thể phối hợp nhưng không đồng nhất. Đọc [Property Wrapper](property-wrapper.md), [SwiftUI State và Layout](../ui-+-autolayout/swiftui-state-layout.md). Không cần tự viết macro cho project nếu chỉ cần một helper bình thường; macro tùy chỉnh cần Swift compiler plugin và test phần code sinh ra.

## 6. Một số chủ đề đọc tiếp khi project yêu cầu

* Generics nâng cao, opaque type, type erasure: [Generics](generics-codable.md).
* Strict concurrency checking, Actor/Sendable: [Structured Concurrency](../multi-thread/structured-concurrency.md). Các quy tắc isolation phụ thuộc language mode và toolchain; không tắt kiểm tra để né lỗi data race.
* Copyable/noncopyable (~Copyable), borrowing/consuming: tính năng kiểm soát ownership nâng cao trong Swift hiện đại, chủ yếu gặp khi tạo resource API hoặc tối ưu low-level. Với UIKit/SwiftUI thông thường cần nắm value/reference và ARC trước; tra [Swift Language Guide](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/) theo phiên bản toolchain khi áp dụng.
* Interoperability Objective-C, @objc/dynamic: gặp trong selector, KVO và dự án UIKit cũ; không khai báo @objc trên mọi Swift method. Chỉ các declaration tương thích Objective-C mới dùng được; cần kiểm tra yêu cầu API của framework.

## Kiểm tra kiến thức

**Câu 1: Tại sao balance(&a, &a) lỗi dù a là một Int đơn giản?**

Cả hai inout có quyền ghi trong cùng lời gọi. Hai quyền truy cập ghi chồng lên cùng giá trị vi phạm exclusivity. Swift phát hiện một số trường hợp khi compile và một số khi runtime; dùng hai giá trị độc lập hoặc thiết kế lại hàm.

**Câu 2: #available khác #if thế nào?**

#available quyết định đường thực thi dựa trên OS đang chạy và dẫn đường cho kiểm tra availability của compiler; #if chọn mã được biên dịch dựa trên condition, nền tảng hoặc phiên bản compiler. Hai cơ chế không thay thế nhau.

**Câu 3: typealias FaceID = String có giúp compiler cấm nhầm UserID với FaceID không?**

Không. Alias chỉ đổi cách gọi cùng kiểu. Tạo hai struct riêng có rawValue kiểu String nếu muốn compiler bắt lỗi truyền nhầm.

**Câu 4: @Observable có thay thế ARC hay concurrency không?**

Không. Observation chỉ theo dõi truy cập/thay đổi property để framework sử dụng. Class vẫn có ARC; state chia sẻ vẫn cần isolation rõ ràng. Không coi việc thêm macro là đã giải quyết retain cycle hoặc data race.

**Bài thực hành:** Tạo OptionSet cho các nút hiển thị, tạo nested enum State, thêm branch #available cho một API giao diện. Kiểm tra target thấp nhất và build với toolchain của project.

[Tài liệu Swift – Memory Safety](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/memorysafety/), [Nested Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/nestedtypes/), [Macros](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/macros/)

**Bài trước:** [Property Wrapper](property-wrapper.md)

**Bài tiếp theo:** [🧝‍♀️ Design Patterns/Architecture](../design-patterns-architecture/README.md)
