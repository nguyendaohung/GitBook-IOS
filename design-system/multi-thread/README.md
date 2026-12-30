# Phần 3. Concurrency và quản lý tác vụ

Vì giao diện cần phản hồi liên tục trong khi mạng, ảnh và cơ sở dữ liệu có thể chậm, ta phải tổ chức task và bảo vệ state. Hãy phân biệt thread (luồng thực thi), queue, task và actor trước khi học API (giao diện giao tiếp giữa các thành phần/hệ thống). GCD (Grand Central Dispatch, cơ chế lập lịch công việc) và OperationQueue (hàng đợi Operation có trạng thái và dependency) quan trọng cho dự án hiện hữu; Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) giúp thiết kế code bất đồng bộ hiện đại.

**Mục tiêu:** Mô tả được bên gọi có chờ hay không, task chạy chồng nhau ra sao, giới hạn concurrency, hủy task và tránh data race/deadlock (các công việc chờ nhau không thể tiến triển).

## Lộ trình trong phần này

1. [Thread, Queue, Task và Concurrency](introduce.md) — Mạng và xử lý ảnh không được làm giao diện đứng lại.
2. [Synchronous và Asynchronous: caller có phải chờ?](asynchronous-vs-synchronous-tasks.md) — Một function có thể chạy trên background (đang ở hậu cảnh) queue nhưng vẫn khiến bên gọi chờ nếu gọi sync.
3. [Serial Queue và Concurrent Queue](serial-vs-concurency-queue.md) — Khi nhiều việc được đưa vào một queue, loại queue xác định cách các block có thể chồng lấp.
4. [Grand Central Dispatch (GCD)](gcd.md) — GCD là cách đặt công việc vào dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) queue và kiểm soát thứ tự/lifetime (khoảng thời gian tồn tại) ở mức queue.
5. [DispatchGroup: đợi nhiều công việc hoàn thành](dispatchgroup.md) — Catalog cần dữ liệu danh sách và trạng thái premium trước khi hiện UI.
6. [DispatchSemaphore: permit và giới hạn tài nguyên](dispatchsemaphore.md) — Khi có một tài nguyên giới hạn, semaphore phân phối permit.
7. [Operation và OperationQueue](operation-queue.md) — Nếu cần dependency giữa download, decode, save và khả năng cancel, OperationQueue cho phép mô tả từng công việc thành object.
8. [Async/Await: suspension, error và cancellation](async-await.md) — Callback lồng nhau làm khó theo dõi thứ tự.
9. [Swift Concurrency: Task, TaskGroup, Actor và Sendable](structured-concurrency.md) — Khi nhiều người dùng thao tác cùng lúc hoặc nhiều request trả 401, state phải được quản lý đúng isolation.

## Thực hành cuối phần

Tạo hai tác vụ load metadata và tải ảnh; so sánh callback GCD với async/await và bounded TaskGroup. Kiểm tra không có kết quả cũ không còn phù hợp hoặc UI update ngoài isolation.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
