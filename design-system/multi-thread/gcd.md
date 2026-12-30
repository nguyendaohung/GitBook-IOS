# Grand Central Dispatch (GCD)

GCD là cách đặt công việc vào dispatch queue và kiểm soát thứ tự/lifetime ở mức queue. Bài học hướng đến đọc code legacy, chọn QoS, chuyển kết quả về main và hiểu barrier thay vì tạo thread tùy ý.

## Các thành phần của GCD

DispatchQueue cung cấp cách submit block, không yêu cầu caller quản lý từng thread. Main queue serial thực thi trên main thread, global queues concurrent, và private queue có thể serial hoặc concurrent. Chọn QoS theo mức quan trọng với người dùng, không chỉ theo độ nặng của việc.

| QoS | Tình huống |
| --- | --- |
| userInteractive | Công việc gắn trực tiếp phản hồi tương tác |
| userInitiated | User đang đợi kết quả |
| default | Công việc thông thường |
| utility | Tác vụ lâu có thể báo progress |
| background | Maintenance/prefetch ít ảnh hưởng trực tiếp |
| unspecified | Không chỉ định QoS rõ ràng |

QoS là thông tin lập lịch, không cấp quyền chạy khi app bị suspend và không bảo đảm tốc độ.

## Các API cần nắm

| API | Vai trò |
| --- | --- |
| queue.async | Submit block, caller không chờ |
| queue.sync | Đợi block hoàn thành |
| queue.asyncAfter(deadline:) | Enqueue sau deadline, không hứa thời điểm chính xác |
| queue.async(flags: .barrier) | Barrier trên private concurrent queue thích hợp |
| DispatchGroup | Thông báo khi nhóm work kết thúc |
| DispatchSemaphore | Permit, có thể block thread khi phải chờ |
| DispatchWorkItem | Wrapper công việc; cancel có tính cooperative |

Không dùng sync trên chính serial queue đang thực thi block nếu tạo vòng chờ. Không dùng barrier trên global queue để suy ra độc quyền như private concurrent queue.

## GCD thực hành: QoS, barrier, cancellation

```swift
import Foundation

final class Cache {
    private let queue = DispatchQueue(label: "cache", attributes: .concurrent)
    private var storage: [String: Data] = [:]

    func read(_ key: String) -> Data? {
        queue.sync { storage[key] }
    }

    func write(_ data: Data, key: String) {
        queue.async(flags: .barrier) {
            self.storage[key] = data
        }
    }
}
```

Mọi access qua cùng custom concurrent queue. barrier exclusive chỉ trong queue này; không áp dụng global queue để bảo vệ arbitrary state. Write async trả trước commit; nếu caller cần completion, cung cấp callback/async API. Không gọi queue.sync từ block đang chạy trên cùng serial queue hoặc barrier gây deadlock. Swift 6 strict concurrency cần isolation/Sendable phù hợp; actor thường đơn giản hơn.

DispatchWorkItem.cancel đánh dấu cancellation, work đang chạy phải check flag/cooperate. asyncAfter(deadline:) schedule delayed work, không đảm bảo chính xác khi system bận. QoS mô tả importance/latency/energy, không phải chỉ định thread; userInitiated cho user chờ, utility dài có progress, background maintenance. Không dùng QoS để thực hiện UIKit off main.

## Bài tập trong bài

- Cache concurrent read/write, test state consistency; mô phỏng deadlock bằng lý thuyết, không chạy main.sync trên main.

## Kiểm tra kiến thức

**Barrier hoạt động trên global concurrent queue?**

Không dùng global để đảm bảo exclusive như custom concurrent queue.

**GCD cancel task đang chạy?**

Cooperative; không forcibly kill block. URLSession task cần cancel riêng.

**Deadlock vs race?**

Deadlock chờ vòng tròn không tiến triển; race phụ thuộc interleaving. Lock/queue sai có thể gây cả hai.

**GCD vs Actor?**

GCD manual synchronization, Actor compiler isolation/structured concurrency integration, vẫn logical race qua await.

## Bài thực hành

Đưa công việc CPU nặng vào queue phù hợp, cập nhật UI qua main; tạo private concurrent queue và thử barrier với tài nguyên chia sẻ.

**Bài trước:** [Serial Queue và Concurrent Queue](serial-vs-concurency-queue.md)

**Bài tiếp theo:** [DispatchGroup: đợi nhiều công việc hoàn thành](dispatchgroup.md)
