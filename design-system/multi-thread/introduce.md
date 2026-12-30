# Thread, Queue, Task và Concurrency

Mạng và xử lý ảnh không được làm giao diện đứng lại. Trước khi chọn GCD hay async/await, hãy hiểu thread là tài nguyên thực thi, queue quản lý công việc và concurrency mô tả các tiến trình có thể tiến triển chồng lấp. Parallelism cần khả năng thực thi thực sự đồng thời.

## Từ process đến công việc

| Khái niệm | Vai trò |
| --- | --- |
| Process | Phiên thực thi của ứng dụng với không gian tài nguyên riêng |
| Thread | Luồng thực thi được hệ điều hành lập lịch |
| Queue | Cách sắp xếp các block công việc (GCD) |
| Task | Đơn vị công việc; với Swift Concurrency là công việc async có lifetime/cancellation |
| Actor | Miền isolation bảo vệ mutable state |

Main thread chịu trách nhiệm UI UIKit. Công việc CPU-heavy hoặc I/O đồng bộ dài trên main có thể gây hitch/hang. Network API bất đồng bộ có thể được khởi tạo từ main actor mà không block chờ I/O; xử lý CPU nặng cần executor thích hợp trước khi update UI.

Thay vì tự tạo thread cho mỗi công việc, iOS cung cấp GCD, OperationQueue và Swift Concurrency; chúng tổ chức công việc trên tài nguyên do hệ thống quản lý.

## Concurrency vs Parallelism

Process có address space/resources; thread là execution context; queue là abstraction lập lịch work, không phải thread cố định. Concurrency là nhiều task tiến triển xen kẽ; parallelism là thực thi đồng thời trên nhiều core. Async có thể chạy trên main actor, không tự tạo thread. URLSession async/callback có thể được gọi từ main mà không block khi chờ network; CPU-heavy decode/mapping phải có isolation/executor phù hợp, UI update MainActor.

## Kiểm tra kiến thức

**Thread vs queue?**

Thread thực thi instructions; queue sắp xếp work, scheduler chọn thread; main queue gắn main thread.

**Concurrency vs parallelism?**

Concurrency nhiều work in progress; parallelism thực thi cùng lúc, phụ thuộc hardware/scheduler.

**Race condition là gì?**

Kết quả phụ thuộc timing/interleaving; data race là truy cập memory đồng thời không đồng bộ có write. Dùng actor/lock/serial isolation.

**GCD vs OperationQueue vs async/await?**

GCD queue low-level, Operation dependency/cancel/limit, Swift Concurrency structured tasks/actor isolation.

## Bài thực hành

Vẽ timeline hai tác vụ chờ mạng và một tác vụ CPU; phân biệt concurrency với parallelism.

**Đề cương phần:** [Phần 3. Concurrency và quản lý tác vụ](README.md)

**Bài tiếp theo:** [Synchronous và Asynchronous: caller có phải chờ?](asynchronous-vs-synchronous-tasks.md)
