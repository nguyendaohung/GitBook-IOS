# DispatchSemaphore: permit và giới hạn tài nguyên

DispatchSemaphore (semaphore của GCD) là cơ chế dùng số lượng quyền truy cập (permit) để giới hạn số công việc có thể cùng sử dụng tài nguyên. Ví dụ, nếu chỉ muốn ba lượt tải ảnh hoạt động cùng lúc, semaphore (cơ chế đếm quyền truy cập) có thể hỗ trợ điều phối trong code GCD (Grand Central Dispatch, cơ chế lập lịch công việc). Cần hiểu wait và signal (trait RxCocoa cho event không replay) vì sử dụng sai có thể chặn luồng chính.

## Permit khác số lượng thread

DispatchSemaphore(value: 2) cung cấp hai permit để hai công việc giữ tài nguyên cùng lúc. Một waiter lấy permit bằng wait; nếu không còn permit, thread (luồng thực thi) có thể bị block. signal trả lại permit. Khi callback (hàm được gọi lại khi có sự kiện hoặc kết quả) network giữ permit đến khi hoàn thành, lượng request in-flight có thể bị giới hạn, nhưng số block/thread đang chờ không được kiểm soát.

Ví dụ enqueue 1.000 block, mỗi block wait rồi mới gọi URLSession (API Apple để thực hiện network transfer) là cách dễ làm hệ thống phát sinh nhiều waiter và lãng phí thread. Không sử dụng nó trên main queue hoặc cooperative executor (cơ chế lập lịch thực thi task) để chờ async. Chọn bounded TaskGroup (nhóm tác vụ con có phạm vi quản lý) cho số worker giới hạn hoặc async OperationQueue đúng vòng đời.

Trong trường hợp critical section đồng bộ ngắn, semaphore có thể minh họa cơ chế acquire/release; lock/actor/private queue có thể phù hợp hơn cho shared state. Không assume FIFO, đừng signal nếu wait timeout thất bại.

## Semaphore: permit, giới hạn và rủi ro

DispatchSemaphore(value: N) có N permits; wait lấy permit hoặc block khi không có, signal trả permit. Không bảo đảm FIFO/order, không tự tránh deadlock. Nếu wait timeout thất bại thì không signal tương ứng; nếu thành công luôn trả permit bằng defer.

```swift
let semaphore = DispatchSemaphore(value: 1)
func withPermit<T>(_ work: () throws -> T) rethrows -> T {
    semaphore.wait()
    defer { semaphore.signal() }
    return try work()
}
```

Chỉ minh họa synchronous critical section ngắn; không dùng semaphore.wait trên main/cooperative executor để chờ async network. Ví dụ cũ download 1000 ảnh enqueue 1000 blocks chờ permit có thể gây thread explosion/starvation. Ưu tiên bounded TaskGroup (xem Swift Concurrency) hoặc async OperationQueue đúng lifecycle; RxSwift merge(maxConcurrent:) với cold sources. Không ghi file lớn trên main.

## Giới hạn tài nguyên thay vì chặn UI

Semaphore giữ số permit (quyền truy cập) còn lại. Ví dụ tải tối đa 3 ảnh, mỗi công việc lấy permit trước khi thực thi và trả permit sau khi kết thúc; semaphore không tự tạo ba thread. Nếu dùng Swift Concurrency, không giữ cooperative executor bị block bằng semaphore.wait; dùng nhóm task có giới hạn hoặc async limiter.

## Kiểm tra kiến thức

### 1. Semaphore value 2 có giới hạn thread đúng 2?

Không. Có tối đa hai công việc giữ permit đồng thời nếu code cân bằng wait/signal; nhiều thread khác có thể đang chờ, và một công việc có thể sử dụng API async. Đây là giới hạn số quyền truy cập tài nguyên, không phải số thread hệ điều hành.

### 2. Tại sao wait trên main nguy hiểm?

wait khi permit bằng 0 block thread, UI không xử lý touch/render; nếu công việc signal cần main thì deadlock. Với API callback, giữ flow async rồi notify. Với concurrency, dùng mechanism suspend task, không block main hoặc cooperative pool.

### Câu hỏi ôn tập bổ sung

**Semaphore có bảo đảm thứ tự?**

Không; dùng serial queue/dependencies/concatMap khi cần ordering.

**Semaphore vs lock?**

Semaphore permit count có thể >1; mutex bảo vệ critical section độc quyền, ownership rules khác.

## Bài thực hành

- So sánh bounded TaskGroup với semaphore legacy, test cancel và error không leak permit.
- Mô phỏng ba worker nhưng chỉ hai permit, xác minh mọi đường lỗi đều signal; so với bounded TaskGroup.

**Bài trước:** [DispatchGroup: đợi nhiều công việc hoàn thành](dispatchgroup.md)

**Bài tiếp theo:** [Operation và OperationQueue](operation-queue.md)
