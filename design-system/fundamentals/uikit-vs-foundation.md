# Swift Standard Library, Foundation và UIKit

Khi tạo một project iOS, chúng ta thường thấy import UIKit hoặc Foundation. Ba lớp thư viện này giải quyết ba phạm vi khác nhau: ngôn ngữ và cấu trúc dữ liệu, dịch vụ nền tảng, cuối cùng là giao diện. Hiểu ranh giới giúp một service không phụ thuộc UI và dễ dùng lại trong extension hay unit test.

## Ba tầng kiến thức

| Tầng | Giải quyết việc gì? | Ví dụ |
| --- | --- | --- |
| Swift Standard Library | Kiểu dữ liệu, collection và thuật toán cơ bản của Swift | String, Array, Dictionary, Optional, map |
| Foundation | Làm việc với dữ liệu, ngày giờ, file, URL và các dịch vụ nền tảng | Data, Date, URLSession, JSONDecoder |
| UIKit | Xây dựng và quản lý UI iOS | UIView, UIViewController, UILabel |

Trong một feature, API Client dùng Foundation để decode JSON thành model; UIKit nhận model và hiển thị nó. Nhờ không import UIKit vào tầng dữ liệu, ta có thể test logic độc lập hoặc tái sử dụng cho Watch/extension. SwiftUI là một framework UI khác, không thay thế Foundation.

## Foundation, Swift Standard Library và UIKit

String, Array, Dictionary, Optional là Swift Standard Library, không phải types do Foundation định nghĩa; Foundation cung cấp Data, Date, URL, URLSession, JSONDecoder, FileManager, NotificationCenter, Bundle, NSError và bridging. UIKit cung cấp UIView/UIViewController, gestures, layout, rendering/event; macOS native dùng AppKit, UIKit trên Mac qua Mac Catalyst/iOS apps trên thiết bị hỗ trợ, không phải AppKit. SwiftUI dùng declarative UI và có thể interop UIKit.

```swift
import Foundation
struct UserDTO: Codable { let id: Int; let name: String }
func decode(_ data: Data) throws -> UserDTO {
    try JSONDecoder().decode(UserDTO.self, from: data)
}
```

Domain/network code không cần import UIKit; UI layer dùng UIKit. Bundle.main.url(forResource:withExtension:) tìm resource theo target, Bundle.module cho SPM resources; không hardcode absolute sandbox path.

## Kiểm tra kiến thức

**Foundation vs standard library?**

Foundation APIs hệ thống/data/network; standard library primitive/collection/protocol Swift.

**UIKit có re-export Foundation không?**

Thường import UIKit cho phép dùng Foundation types; import Foundation trực tiếp ở module không cần UI để thể hiện dependency.

**Bundle.main vs Bundle.module?**

main bundle app executable, module SPM resource bundle; framework có bundle riêng.

**UIKit API gọi background được không?**

UI creation/mutation theo MainActor/main-thread contract, Foundation không đồng nghĩa mọi API thread-safe.

## Bài thực hành

Tách một hàm parse JSON và một hàm tạo UILabel. Xác định hàm nào chỉ cần Foundation, hàm nào cần UIKit.

**Bài tiếp theo:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)
