# Any, AnyObject, any Protocol và some Protocol

Khi khai báo biến hoặc tham số mà chưa biết chính xác kiểu dữ liệu, Swift cung cấp Any, AnyObject, generic (tham số hóa kiểu dữ liệu) và các dạng protocol khác nhau. Không phải những kiểu này dùng thay thế cho nhau. Chúng ta sẽ xét từng trường hợp để biết khi nào nên cho phép kiểu linh hoạt và khi nào cần giới hạn để compiler kiểm tra lỗi.

## Chọn đúng mức độ trừu tượng

| Kiểu | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| Any | Giá trị thuộc mọi type | Boundary JSON động, bridging, dữ liệu heterogenous |
| AnyObject | Class reference hoặc giá trị qua Objective-C bridging phù hợp | Protocol delegate class-bound |
| any P | Một giá trị conform P, concrete type có thể khác nhau | Lưu nhiều implementation |
| some P | Một concrete type ẩn nhưng nhất quán | Return type SwiftUI, factory che implementation |
| T: P | Generic giữ type relationship | Thuật toán type-safe |

Ví dụ delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) được đánh dấu AnyObject để có thể giữ weak reference (tham chiếu yếu). Đừng dùng Any cho mọi model chỉ vì linh hoạt; bên gọi sẽ phải cast runtime (thời điểm chương trình thực thi) và có thể sai kiểu.

## Any, AnyObject, any Protocol và some Protocol

Any chứa giá trị bất kỳ (struct, class, enum, function); AnyObject là class-bound existential (kiểu bao gói một giá trị tuân protocol), có Objective-C bridging khi tương tác Foundation (framework cung cấp dịch vụ hệ thống cơ bản). any Protocol chứa conforming value, có thể là struct/class nếu protocol không class-bound. some Protocol che một kiểu cụ thể cố định; generic giữ type relationship (quan hệ giữa các bản ghi).

```swift
protocol EventHandler: AnyObject {
    func handle()
}

final class Owner {
    weak var delegate: (any EventHandler)?
}

let values: [Any] = [1, "Swift", true]
for value in values {
    if let number = value as? Int { print(number) }
}
```

## Giữ kiểu dữ liệu cụ thể lâu nhất có thể

Bạn muốn inject nguồn FavoritesRepository mà không phụ thuộc API (giao diện giao tiếp giữa các thành phần/hệ thống) hay local database. `any FavoritesRepository` giữ một giá trị thực thi protocol, giúp thay phần triển khai lúc chạy. Không nên dùng Any rồi cast trong ViewModel (thành phần xử lý state và intent cho View), vì compiler không còn biết các method hợp lệ; lỗi sẽ dồn về runtime. Dùng generics hoặc protocol theo quy ước; dùng Any khi thực sự phải nhận dữ liệu không đồng nhất như payload bridge.

## Kiểm tra kiến thức

### 1. Any vs any Protocol?

Any có thể chứa bất kỳ giá trị Swift nào và không cam kết interface. any Protocol là existential type (kiểu bao gói một implementation tuân protocol), bên gọi chỉ gọi các requirement của protocol. Ví dụ any ImageLoader đảm bảo có hàm load, Any buộc cast lại mới biết có hàm gì. Dùng protocol existential khi muốn thay phần triển khai mà không đánh mất quy ước.

### 2. Tại sao delegate thường AnyObject?

Class-bound protocol bằng AnyObject giới hạn phần triển khai là reference type, nên property delegate có thể khai báo weak (weak cần tham chiếu đối tượng). Điều này phù hợp quan hệ màn hình gọi callback về owner mà không muốn giữ owner sống. Không phải mọi protocol đều cần AnyObject; nếu mô tả behavior thuần như Formatter, struct có thể conform.

### Câu hỏi ôn tập bổ sung

**as? vs as!?**

as? thử cast và trả Optional, nil nếu không phù hợp; as! ép cast và trap/crash nếu sai. Với JSON/NSObject hoặc API runtime input, xử lý cast fail rõ ràng. Nếu có thể, dùng typed generic/protocol để tránh cast. Chỉ force cast khi invariant đã được bảo đảm và hiểu rủi ro.

**AnyObject có phải mọi Swift type?**

Không, chỉ class reference trong type system; một số value có thể bridge sang Foundation object.

## Bài thực hành

Viết một delegate class-bound và một protocol không class-bound, thử conform bằng struct; so sánh with generic T.

**Bài trước:** [Type Method: class func và static func](class-func-va-static-func-swift.md)

**Bài tiếp theo:** [Generics, Optional và Codable](generics-codable.md)
