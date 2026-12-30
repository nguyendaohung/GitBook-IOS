# INTRODUCE

### Giới thiệu

* Task: Hiểu đơn giản đó là 1 phần của công việc và cần phải thực hiện.​
* Process: Một tiến trình đang chạy, có vùng nhớ và có thể chứa nhiều thread.​
* Thread: Một tập hợp các câu lệnh được thực hiện
* Multi Thread: Khi ứng dụng có nhiều hơn 1 thread
* Công dụng của đa luồng: Tăng hiệu năng của ứng dụng, giúp quản lý những công việc được thực hiện đồng thời

Có 2 loại thread chính: main thread và nhiều background thread. Main thread dùng để khởi tạo và quản lý UI. Background thread dùng để xử lý những task nặng hoặc lâu.

⇒ API mạng bất đồng bộ có thể được khởi tạo từ main thread mà không chặn UI; xử lý nặng ngoài main khi phù hợp, cập nhật UI trên main thread/MainActor.

Ba cơ chế truyền thống để tổ chức công việc đồng thời:

1. Tự tạo và quản lý thread manually
2. Sử dụng GCD
3. Sử dụng Operation Queue

⇒ Thường sử dụng cách 2, một số trường hợp cần sẽ sử dụng cách 3

## Kiến thức bổ sung

### Concurrency vs Parallelism

Process có address space/resources; thread là execution context; queue là abstraction (trừu tượng hóa) lập lịch work, không phải thread cố định. Concurrency là nhiều task tiến triển xen kẽ; parallelism (thực thi thật sự song song) là thực thi đồng thời trên nhiều core. Async có thể chạy trên main actor, không tự tạo thread. URLSession (API Apple để thực hiện network transfer) async/callback có thể được gọi từ main mà không block khi chờ network; CPU-heavy decode/mapping phải có isolation/executor phù hợp, UI update MainActor.

## Kiểm tra kiến thức

**Câu 1: Thread vs queue?**

Thread thực thi instruction; queue là nơi gửi work theo quy tắc ordering. Serial queue chạy từng work một nhưng có thể sử dụng các thread khác nhau theo scheduler; main queue liên quan main thread. Concurrent queue cho nhiều work tiến triển chồng nhau nhưng không bảo đảm số thread hay thời điểm kết thúc.

**Câu 2: Concurrency vs parallelism?**

Concurrency là nhiều việc đang tiến triển trong cùng một khoảng thời gian, ví dụ request A đợi mạng trong khi UI xử lý tap. Parallelism là thật sự thực thi nhiều instruction đồng thời trên nhiều core. Concurrency không cần nhiều core; async không có nghĩa mặc định parallel hoặc background.
