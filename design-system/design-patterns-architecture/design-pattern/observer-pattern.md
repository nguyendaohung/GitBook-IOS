# Observer Pattern: đăng ký và nhận sự kiện

Observer (bên nhận sự kiện) là mẫu thiết kế cho phép nhiều thành phần đăng ký nhận thông báo khi dữ liệu hoặc sự kiện thay đổi. Ví dụ, khi người dùng thay đổi trạng thái đăng nhập, nhiều màn hình có thể cần cập nhật. Bên phát thông báo không cần biết chi tiết mọi màn hình đang quan sát.

## Cách hoạt động

Mỗi observation (cơ chế quan sát thay đổi) có ba giai đoạn: đăng ký, nhận event và hủy. NotificationCenter broadcast khi có notification, KVO/Combine/Rx có quy ước khác về dữ liệu và vòng đời. Hãy xem callback (hàm được gọi lại khi có sự kiện hoặc kết quả) được gọi ở đâu và ai giữ token/subscription.

## Các khái niệm và cách sử dụng

Observer là behavioral pattern: subject (đối tượng vừa nhận vừa phát sự kiện) phát thay đổi tới một hoặc nhiều observer mà không cần biết phần triển khai cụ thể. Ví dụ notification, KVO, Combine publisher (nguồn phát giá trị trong Combine), Rx observable (luồng sự kiện có thể subscribe). One-to-many khác Delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) thường one-to-one; callback đơn giản phù hợp một consumer. NotificationCenter broadcast trong process, không đồng nghĩa APNs (Apple Push Notification service).

### Ví dụ NotificationCenter

```swift
import Foundation

extension Notification.Name {
    static let sessionDidChange = Notification.Name("sessionDidChange")
}

final class SessionObserver {
    private var token: NSObjectProtocol?

    func start() {
        guard token == nil else { return }
        token = NotificationCenter.default.addObserver(
            forName: .sessionDidChange, object: nil, queue: .main
        ) { [weak self] notification in
            self?.handle(notification)
        }
    }

    func stop() {
        if let token { NotificationCenter.default.removeObserver(token) }
        token = nil
    }

    private func handle(_ notification: Notification) {
        // Refresh state from authoritative source.
    }

    deinit { stop() }
}
```

Post: NotificationCenter.default.post(name: .sessionDidChange, object: nil). Không gửi token/PII trong userInfo. Block observer giữ token và remove khi vòng đời kết thúc; weak capture tránh cycle. queue nil callback trên posting thread (luồng thực thi); queue main cho UI nhưng vẫn chú ý actor isolation. NotificationCenter không guarantee replay/latest state; khi screen mở cần đọc source hiện tại.

### So sánh

| Pattern | Use case | Lưu ý |
| --- | --- | --- |
| Delegate | Một owner nhận action/callback | weak delegate, protocol |
| NotificationCenter | Broadcast loose coupling | String/name schema, lifetime, khó trace |
| KVO | Quan sát property ObjC-compatible | @objc dynamic, observation token |
| Combine/Rx | Stream có operators/lifecycle | cancel/dispose, scheduler |
| SwiftUI Observation | UI property dependencies | identity và main actor |

## Sự kiện và state không phải một loại dữ liệu

Observer cho subscriber nhận thay đổi từ publisher/subject. Ví dụ favorite update cần nhiều màn hình quan sát source state, còn toast chỉ là event một lần. NotificationCenter phù hợp thông báo decoupled nhưng không replay state; khi màn hình subscribe sau sự kiện, cần đọc store hiện tại nếu muốn render đúng.

## Kiểm tra kiến thức

### 1. NotificationCenter có replay event cũ?

Không mặc định. Subscriber đăng ký sau post không nhận lại notification đã qua. Nếu Gallery mở lại phải biết favorites mới nhất, đọc state/repository hoặc dùng publisher có latest state phù hợp. Notification chỉ là tín hiệu để refresh; tránh coi nó là datastore đáng tin.

### 2. Observer cleanup vì sao?

Observer có thể giữ closure/dependency hoặc tiếp tục nhận event sau vòng đời mong muốn, làm cập nhật trùng và leak. Block-based NotificationCenter token cần remove theo quy ước; Combine/Rx subscription cancel/dispose theo owner. Với view bị pop, kiểm tra không còn event tác động UI cũ.

### Câu hỏi ôn tập bổ sung

**Observer có tránh coupling hoàn toàn?**

Không; phụ thuộc event schema/contract, khó debug event chain. Dùng typed state khi phù hợp.

**NotificationCenter queue nil chạy ở đâu?**

Thường đồng bộ trên posting thread; UI consumer chuyển MainActor/main queue, không assume main.

## Bài thực hành

- Post logout event, observer refresh UI, remove observer; so sánh với Combine subject.
- Tạo observer nghe session change, teardown khi owner không còn; phân biệt NotificationCenter và reactive stream.

**Bài trước:** [Singleton: một instance và vấn đề Global State](singleton.md)

**Bài tiếp theo:** [Strategy Pattern: thay đổi thuật toán qua contract](strategy-pattern.md)
