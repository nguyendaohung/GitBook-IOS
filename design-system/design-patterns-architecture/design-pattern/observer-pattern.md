# Observer Pattern: đăng ký và nhận sự kiện

Khi session thay đổi, nhiều màn hình cần cập nhật mà service session không nên biết từng controller. Observer phân phối event theo subscription, khác với delegate 1-1. Cần xác định state nào có replay và event nào chỉ được xử lý một lần.

## Cách các thành phần phối hợp

Mỗi observation có ba giai đoạn: đăng ký, nhận event và hủy. NotificationCenter broadcast khi có notification, KVO/Combine/Rx có contract khác về dữ liệu và lifetime. Hãy xem callback được gọi ở đâu và ai giữ token/subscription.

## Khái niệm và vai trò

Observer là behavioral pattern: subject phát thay đổi tới một hoặc nhiều observer mà không cần biết concrete implementation. Ví dụ notification, KVO, Combine publisher, Rx observable. One-to-many khác Delegate thường one-to-one; callback đơn giản phù hợp một consumer. NotificationCenter broadcast trong process, không đồng nghĩa APNs.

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

Post: NotificationCenter.default.post(name: .sessionDidChange, object: nil). Không gửi token/PII trong userInfo. Block observer giữ token và remove khi lifetime kết thúc; weak capture tránh cycle. queue nil callback trên posting thread; queue main cho UI nhưng vẫn chú ý actor isolation. NotificationCenter không guarantee replay/latest state; khi screen mở cần đọc source hiện tại.

### So sánh

| Pattern | Use case | Lưu ý |
| --- | --- | --- |
| Delegate | Một owner nhận action/callback | weak delegate, protocol |
| NotificationCenter | Broadcast loose coupling | String/name schema, lifetime, khó trace |
| KVO | Quan sát property ObjC-compatible | @objc dynamic, observation token |
| Combine/Rx | Stream có operators/lifecycle | cancel/dispose, scheduler |
| SwiftUI Observation | UI property dependencies | identity và main actor |

## Bài tập trong bài

- Post logout event, observer refresh UI, remove observer; so sánh với Combine subject.

## Kiểm tra kiến thức

**Observer có tránh coupling hoàn toàn?**

Không; phụ thuộc event schema/contract, khó debug event chain. Dùng typed state khi phù hợp.

**NotificationCenter có replay event cũ?**

Không mặc định. State cần source of truth/BehaviorRelay/current value; subscriber mới đọc current state.

**Observer cleanup vì sao?**

Block observer/token hoặc subscription có thể giữ owner/work; remove/cancel theo lifetime, weak capture đúng ownership.

**NotificationCenter queue nil chạy ở đâu?**

Thường đồng bộ trên posting thread; UI consumer chuyển MainActor/main queue, không assume main.

## Bài thực hành

Tạo observer nghe session change, teardown khi owner không còn; phân biệt NotificationCenter và reactive stream.

**Bài trước:** [Singleton: một instance và vấn đề Global State](singleton.md)

**Bài tiếp theo:** [Strategy Pattern: thay đổi thuật toán qua contract](strategy-pattern.md)
