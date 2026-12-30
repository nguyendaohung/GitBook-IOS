# DispatchSemaphore: permit và giới hạn tài nguyên

Khi có một tài nguyên giới hạn, semaphore phân phối permit. wait có thể block thread, vì vậy cách dùng phải phù hợp với GCD legacy, tránh main thread và cooperative executor. Với async tasks, giới hạn worker theo cấu trúc task thường thích hợp hơn.

## Permit khác số lượng thread

DispatchSemaphore(value: 2) cung cấp hai permit để hai công việc giữ tài nguyên cùng lúc. Một waiter lấy permit bằng wait; nếu không còn permit, thread có thể bị block. signal trả lại permit. Khi callback network giữ permit đến khi hoàn thành, lượng request in-flight có thể bị giới hạn, nhưng số block/thread đang chờ không được kiểm soát.

Ví dụ enqueue 1.000 block, mỗi block wait rồi mới gọi URLSession là cách dễ làm hệ thống phát sinh nhiều waiter và lãng phí thread. Không sử dụng nó trên main queue hoặc cooperative executor để chờ async. Chọn bounded TaskGroup cho số worker giới hạn hoặc async OperationQueue đúng lifetime.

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

## Bài tập trong bài

- So sánh bounded TaskGroup với semaphore legacy, test cancel và error không leak permit.

## Kiểm tra kiến thức

**Semaphore value 2 có giới hạn thread đúng 2?**

Giới hạn số holder permits, không giới hạn số threads được scheduler tạo.

**Semaphore có bảo đảm thứ tự?**

Không; dùng serial queue/dependencies/concatMap khi cần ordering.

**Semaphore vs lock?**

Semaphore permit count có thể >1; mutex bảo vệ critical section độc quyền, ownership rules khác.

**Tại sao wait trên main nguy hiểm?**

Block UI, nếu signal cần main callback sẽ deadlock.

## Bài thực hành

Mô phỏng ba worker nhưng chỉ hai permit, xác minh mọi đường lỗi đều signal; so với bounded TaskGroup.

**Bài trước:** [DispatchGroup: đợi nhiều công việc hoàn thành](dispatchgroup.md)

**Bài tiếp theo:** [Operation và OperationQueue](operation-queue.md)
