# Swift Standard Library, Foundation và UIKit

Khi mở một file Swift, chúng ta thường thấy import UIKit (framework giao diện truyền thống của iOS) hoặc import Foundation (framework cung cấp dịch vụ hệ thống cơ bản). Hai thư viện này không làm cùng một nhiệm vụ. Swift Standard Library (thư viện chuẩn Swift) cung cấp các kiểu dữ liệu cơ bản; Foundation cung cấp những tiện ích như xử lý JSON (định dạng dữ liệu văn bản có cấu trúc), thời gian và file; UIKit cung cấp các thành phần giao diện iOS. Biết sự khác nhau giúp chúng ta chỉ phụ thuộc thư viện thật sự cần thiết.

## Ba tầng kiến thức

| Tầng | Giải quyết việc gì? | Ví dụ |
| --- | --- | --- |
| Swift Standard Library | Kiểu dữ liệu, collection và thuật toán cơ bản của Swift | String, Array, Dictionary, Optional, map |
| Foundation | Làm việc với dữ liệu, ngày giờ, file, URL và các dịch vụ nền tảng | Data, Date, URLSession, JSONDecoder |
| UIKit | Xây dựng và quản lý UI iOS | UIView, UIViewController, UILabel |

Trong một feature, API (giao diện giao tiếp giữa các thành phần/hệ thống) Client dùng Foundation để decode JSON thành model; UIKit nhận model và hiển thị nó. Nhờ không import UIKit vào tầng dữ liệu, ta có thể test logic độc lập hoặc tái sử dụng cho Watch/extension. SwiftUI (framework mô tả giao diện theo state) là một framework UI khác, không thay thế Foundation.

## Foundation, Swift Standard Library và UIKit

String, Array, Dictionary, Optional (kiểu có thể chứa giá trị hoặc nil) là Swift Standard Library, không phải types do Foundation định nghĩa; Foundation cung cấp Data, Date, URL, URLSession (API Apple để thực hiện network transfer), JSONDecoder, FileManager, NotificationCenter, Bundle, NSError và bridging. UIKit cung cấp UIView/UIViewController, gestures, layout, rendering/event; macOS native dùng AppKit, UIKit trên Mac qua Mac Catalyst/iOS apps trên thiết bị hỗ trợ, không phải AppKit. SwiftUI dùng declarative (mô tả giao diện theo trạng thái) UI và có thể interop UIKit.

```swift
import Foundation
struct UserDTO: Codable { let id: Int; let name: String }
func decode(_ data: Data) throws -> UserDTO {
    try JSONDecoder().decode(UserDTO.self, from: data)
}
```

Domain/network code không cần import UIKit; UI layer dùng UIKit. Bundle.main.url(forResource:withExtension:) tìm resource theo target, Bundle.module cho SPM resources; không ghi cố định absolute sandbox path.

## Nhận biết API thuộc tầng nào

Ví dụ model Watch Face chỉ cần String, Array, enum; đây là Swift Standard Library (thư viện chuẩn). Xử lý JSON bằng JSONDecoder, request bằng URLSession hoặc đường dẫn file bằng URL cần Foundation. UIViewController và UIImageView thuộc UIKit. Tách model/domain không import UIKit khi không cần giúp test độc lập với màn hình và tái sử dụng cùng SwiftUI.

## Kiểm tra kiến thức

### 1. Foundation vs standard library?

Standard Library cung cấp kiểu và thuật toán cốt lõi của ngôn ngữ như Int, String, Array, Optional, Protocol. Foundation cung cấp dịch vụ hệ thống như Date, JSONEncoder/Decoder, URLSession, FileManager. Không cần Foundation chỉ để dùng Array, nhưng cần import thích hợp khi code trực tiếp dùng một API Foundation.

### 2. UIKit API gọi background được không?

Phần lớn thao tác với view và UI state phải thực hiện trên main thread/main actor. Work như decode dữ liệu, tính toán hoặc fetch không nên giữ main bị bận. Sau khi lấy kết quả, chuyển về main actor để update UIKit. Không suy ra mọi API Foundation hay UIKit đều có cùng thread quy ước; kiểm tra tài liệu từng API.

### Câu hỏi ôn tập bổ sung

**UIKit có re-export Foundation không?**

Thường import UIKit cho phép dùng Foundation types; import Foundation trực tiếp ở module không cần UI để thể hiện dependency.

**Bundle.main vs Bundle.module?**

main bundle app executable, module SPM resource bundle; framework có bundle riêng.

## Bài thực hành

Tách một hàm parse JSON và một hàm tạo UILabel. Xác định hàm nào chỉ cần Foundation, hàm nào cần UIKit.

**Bài tiếp theo:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)
