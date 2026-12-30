# Grand Central Dispatch (GCD)

GCD (Grand Central Dispatch) là cơ chế của Apple giúp lập lịch và thực hiện các công việc mà chúng ta không phải tự tạo Thread (luồng thực thi) cho mỗi tác vụ. Một ví dụ phổ biến là xử lý dữ liệu rồi cập nhật giao diện trên main queue. Ngoài ra, GCD có các API (giao diện giao tiếp giữa các thành phần/hệ thống) hỗ trợ đồng bộ, ưu tiên và quản lý nhóm công việc.

## Các thành phần của GCD

DispatchQueue cung cấp cách submit block, không yêu cầu bên gọi quản lý từng thread. Main queue serial thực thi trên main thread, global queues concurrent, và private queue có thể serial hoặc concurrent. Chọn QoS (mức ưu tiên chất lượng dịch vụ) theo mức quan trọng với người dùng, không chỉ theo độ nặng của việc.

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

Không dùng sync trên chính serial queue (hàng đợi thực thi từng việc) đang thực thi block nếu tạo vòng chờ. Không dùng barrier (công việc độc quyền trên queue thích hợp) trên global queue để suy ra độc quyền như private concurrent queue (hàng đợi cho phép nhiều việc tiến triển).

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

Mọi access qua cùng custom concurrent queue. barrier exclusive chỉ trong queue này; không áp dụng global queue để bảo vệ arbitrary state. Write async trả trước commit (bản ghi thay đổi mã nguồn); nếu bên gọi cần completion, cung cấp callback/async API. Không gọi queue.sync từ block đang chạy trên cùng serial queue hoặc barrier gây deadlock (các công việc chờ nhau không thể tiến triển). Swift 6 strict concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) cần isolation/Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency) phù hợp; actor thường đơn giản hơn.

DispatchWorkItem.cancel đánh dấu cancellation (yêu cầu hủy tác vụ), work đang chạy phải check flag/cooperate. asyncAfter(deadline:) schedule delayed work, không đảm bảo chính xác khi system bận. QoS mô tả importance/latency/energy, không phải chỉ định thread; userInitiated cho người dùng chờ, utility dài có progress, background (đang ở hậu cảnh) maintenance. Không dùng QoS để thực hiện UIKit off main.

## GCD quản lý work, không tạo thread thủ công

GCD (Grand Central Dispatch, hệ thống lập lịch block) nhận công việc kèm QoS và chọn thread phù hợp. Dùng queue riêng để serialize state, main queue để UI, concurrent queue khi work độc lập. DispatchWorkItem.cancel báo hủy cho work chưa chạy hoặc giúp work kiểm tra trạng thái; không ép thread dừng giữa dòng code.

## Kiểm tra kiến thức

### 1. Barrier hoạt động trên global concurrent queue?

Barrier dùng trên concurrent queue tùy chỉnh để bảo đảm các block trước hoàn tất, barrier chạy độc quyền rồi block sau mới tiếp tục. Trên global concurrent queue, barrier không cung cấp cơ chế isolation chung tương tự. Mọi access cache phải qua queue riêng; nếu không barrier không bảo vệ được.

### 2. GCD vs Actor?

GCD thao tác bằng queue/block, lập trình viên tự đảm bảo tất cả access đúng queue. Actor mô tả isolation của state trong type system Swift Concurrency, nhưng actor có thể reenter tại await. Chọn actor khi code async và cần chia sẻ mutable state an toàn; GCD hữu ích với legacy API/callback và queue quy ước. Không trộn bừa hai cơ chế bảo vệ cùng state.

### Câu hỏi ôn tập bổ sung

**GCD cancel task đang chạy?**

DispatchWorkItem.cancel đánh dấu canceled; work chưa chạy có thể không được thực thi theo API, work đã chạy không bị ép ngừng giữa chừng. Bên trong long work kiểm tra cancellation và dọn resource; với URLSessionTask hủy underlying request riêng. Không giả định cancel đảo ngược side effect server.

**Deadlock vs race?**

Deadlock là các công việc chờ điều kiện nhau và không tiến triển được, ví dụ main.sync từ main. Race condition là kết quả phụ thuộc timing, ví dụ response A muộn ghi đè B; data race là truy cập concurrent không đồng bộ có ghi. Dùng đúng isolation, ordering và tránh blocking wait vòng.

## Bài thực hành

- Cache concurrent read/write, test state consistency; mô phỏng deadlock bằng lý thuyết, không chạy main.sync trên main.
- Đưa công việc CPU nặng vào queue phù hợp, cập nhật UI qua main; tạo private concurrent queue và thử barrier với tài nguyên chia sẻ.

**Bài trước:** [Serial Queue và Concurrent Queue](serial-vs-concurency-queue.md)

**Bài tiếp theo:** [DispatchGroup: đợi nhiều công việc hoàn thành](dispatchgroup.md)
