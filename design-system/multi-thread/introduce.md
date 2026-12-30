# Thread, Queue, Task và Concurrency

Một ứng dụng không nên đứng hình chỉ vì đang tải dữ liệu hoặc xử lý ảnh. Để hiểu cách iOS thực hiện nhiều công việc, chúng ta cần phân biệt Process (tiến trình), Thread (luồng thực thi), Queue (hàng đợi) và Task (tác vụ). Đây là nền tảng trước khi học GCD (Grand Central Dispatch, cơ chế lập lịch công việc), OperationQueue (hàng đợi Operation có trạng thái và dependency) và Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian).

## Từ process đến công việc

| Khái niệm | Vai trò |
| --- | --- |
| Process | Phiên thực thi của ứng dụng với không gian tài nguyên riêng |
| Thread | Luồng thực thi được hệ điều hành lập lịch |
| Queue | Cách sắp xếp các block công việc (GCD) |
| Task | Đơn vị công việc; với Swift Concurrency là công việc async có lifetime/cancellation |
| Actor | Miền isolation bảo vệ mutable state |

Main thread chịu trách nhiệm UI UIKit (framework giao diện truyền thống của iOS). Công việc CPU-heavy hoặc I/O đồng bộ dài trên main có thể gây hitch/hang. Network API (giao diện giao tiếp giữa các thành phần/hệ thống) bất đồng bộ có thể được khởi tạo từ main actor mà không block chờ I/O; xử lý CPU nặng cần executor (cơ chế lập lịch thực thi task) thích hợp trước khi update UI.

Thay vì tự tạo thread cho mỗi công việc, iOS cung cấp GCD, OperationQueue và Swift Concurrency; chúng tổ chức công việc trên tài nguyên do hệ thống quản lý.

## Concurrency vs Parallelism

Process có address space/resources; thread là execution context; queue là abstraction (trừu tượng hóa) lập lịch work, không phải thread cố định. Concurrency là nhiều task tiến triển xen kẽ; parallelism (thực thi thật sự song song) là thực thi đồng thời trên nhiều core. Async có thể chạy trên main actor, không tự tạo thread. URLSession (API Apple để thực hiện network transfer) async/callback có thể được gọi từ main mà không block khi chờ network; CPU-heavy decode/mapping phải có isolation/executor phù hợp, UI update MainActor.

## Từ một thao tác UI đến công việc nền

Thread là đơn vị thực thi do OS lên lịch; queue là abstraction sắp xếp work; task biểu diễn một công việc, có thể suspend và resume theo executor. Một request mạng async không cần giữ thread chỉ để đợi server. Hãy phân biệt latency của công việc và việc main thread có rảnh để xử lý touch/render hay không. Thay vì tạo thread tùy ý, dùng API concurrency phù hợp vòng đời và giới hạn tài nguyên.

## Kiểm tra kiến thức

### 1. Thread vs queue?

Thread thực thi instruction; queue là nơi gửi work theo quy tắc ordering. Serial queue chạy từng work một nhưng có thể sử dụng các thread khác nhau theo scheduler; main queue liên quan main thread. Concurrent queue cho nhiều work tiến triển chồng nhau nhưng không bảo đảm số thread hay thời điểm kết thúc.

### 2. Concurrency vs parallelism?

Concurrency là nhiều việc đang tiến triển trong cùng một khoảng thời gian, ví dụ request A đợi mạng trong khi UI xử lý tap. Parallelism là thật sự thực thi nhiều instruction đồng thời trên nhiều core. Concurrency không cần nhiều core; async không có nghĩa mặc định parallel hoặc background.

### Câu hỏi ôn tập bổ sung

**Race condition là gì?**

Kết quả phụ thuộc timing/interleaving; data race là truy cập memory đồng thời không đồng bộ có write. Dùng actor/lock/serial isolation.

**GCD vs OperationQueue vs async/await?**

GCD queue low-level, Operation dependency/cancel/limit, Swift Concurrency structured tasks/actor isolation.

## Bài thực hành

Vẽ timeline hai tác vụ chờ mạng và một tác vụ CPU; phân biệt concurrency với parallelism.

**Đề cương phần:** [Phần 3. Concurrency và quản lý tác vụ](README.md)

**Bài tiếp theo:** [Synchronous và Asynchronous: caller có phải chờ?](asynchronous-vs-synchronous-tasks.md)
