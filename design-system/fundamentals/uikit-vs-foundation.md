# UIKit vs Foundation

1. **UIKit** là một framework để xây dựng giao diện người dùng trên iOS, macOS, và tvOS. Nó cung cấp các lớp cho các thành phần giao diện người dùng chính như button, label, textfield, vv. Nó cũng cung cấp các lớp để quản lý và xử lý sự kiện, các animation, và các hiệu ứng giao diện người dùng.
2. **Foundation** là một framework cơ bản của iOS, macOS, và tvOS. Nó cung cấp các lớp cơ bản cho lập trình, bao gồm các kiểu dữ liệu như String, Array, và Dictionary, các lớp để làm việc với dữ liệu và thời gian, các lớp để xử lý mạng và file, và rất nhiều lớp hỗ trợ khác.

Có thể nói rằng, UIKit là một framework để xây dựng giao diện người dùng và quản lý sự kiện trong iOS, macOS, và tvOS, trong khi Foundation cung cấp các kiểu dữ liệu cơ bản và các lớp hỗ trợ cho lập trình.

3. Trong iOS, một **Bundle** là một đối tượng dùng để quản lý tập hợp các tài nguyên liên quan đến một ứng dụng, chẳng hạn như các tập tin .storyboard, .xib, hình ảnh, âm thanh và các tập tin tài nguyên khác. Bundle cung cấp một cách tiện lợi để truy cập và sử dụng các tài nguyên trong ứng dụng của bạn.<br>

## Kiến thức bổ sung

### Foundation, Swift Standard Library và UIKit

String, Array, Dictionary, Optional (kiểu có thể chứa giá trị hoặc nil) là Swift Standard Library, không phải types do Foundation định nghĩa; Foundation cung cấp Data, Date, URL, URLSession (API Apple để thực hiện network transfer), JSONDecoder, FileManager, NotificationCenter, Bundle, NSError và bridging. UIKit cung cấp UIView/UIViewController, gestures, layout, rendering/event; macOS native dùng AppKit, UIKit trên Mac qua Mac Catalyst/iOS apps trên thiết bị hỗ trợ, không phải AppKit. SwiftUI dùng declarative (mô tả giao diện theo trạng thái) UI và có thể interop UIKit.

```swift
import Foundation
struct UserDTO: Codable { let id: Int; let name: String }
func decode(_ data: Data) throws -> UserDTO {
    try JSONDecoder().decode(UserDTO.self, from: data)
}
```

Domain/network code không cần import UIKit; UI layer dùng UIKit. Bundle.main.url(forResource:withExtension:) tìm resource theo target, Bundle.module cho SPM resources; không ghi cố định absolute sandbox path.

## Kiểm tra kiến thức

**Câu 1: Foundation vs standard library?**

Standard Library cung cấp kiểu và thuật toán cốt lõi của ngôn ngữ như Int, String, Array, Optional, Protocol. Foundation cung cấp dịch vụ hệ thống như Date, JSONEncoder/Decoder, URLSession, FileManager. Không cần Foundation chỉ để dùng Array, nhưng cần import thích hợp khi code trực tiếp dùng một API Foundation.

**Câu 2: UIKit API gọi background được không?**

Phần lớn thao tác với view và UI state phải thực hiện trên main thread/main actor. Work như decode dữ liệu, tính toán hoặc fetch không nên giữ main bị bận. Sau khi lấy kết quả, chuyển về main actor để update UIKit. Không suy ra mọi API Foundation hay UIKit đều có cùng thread contract; kiểm tra tài liệu từng API.
