# DispatchGroup: đợi nhiều công việc hoàn thành

DispatchGroup (nhóm đếm các công việc chưa hoàn thành) giúp theo dõi một nhóm công việc và nhận thông báo khi cả nhóm đã hoàn thành. Ví dụ, màn hình Home cần tải danh sách mặt đồng hồ và quyền premium từ hai API (giao diện giao tiếp giữa các thành phần/hệ thống) độc lập. Chúng ta muốn biết khi cả hai kết quả đã về, nhưng không muốn làm giao diện đứng lại trong lúc đợi.

## Cách hoạt động

1. Tạo DispatchGroup. Với callback (hàm được gọi lại khi có sự kiện hoặc kết quả) async, gọi enter trước khi bắt đầu mỗi request.
2. Khi callback kết thúc (thành công hoặc lỗi), gọi leave đúng một lần.
3. notify thực thi trên queue được chọn sau khi số work chưa leave trở về 0.

```text
request A ──── completion/leave ──┐
request B ───────── completion/leave ─┼─ notify (main) → render
request C ─ completion/leave ─────┘
```

Thứ tự A/B/C kết thúc không cố định. Group không tự tạo thread (luồng thực thi), không tự lưu response và không tự hủy các task. Nếu các callback ghi vào cùng collection, cần serialize hoặc isolation. Trong project mới, async let/TaskGroup (nhóm tác vụ con có phạm vi quản lý) có thể diễn đạt kết quả và error rõ hơn.

## DispatchGroup: completion và error

DispatchGroup đếm work, không schedule task, không giữ result/error, không đảm bảo order hoàn thành. enter trước start async, leave đúng một lần mỗi enter, kể cả error/cancel. notify khi count về 0; wait block thread, tránh main. Nếu callback có thể không gọi, thiết kế timeout/lifetime (khoảng thời gian tồn tại), không leave nhiều lần.

```swift
let group = DispatchGroup()
for id in [1, 2, 3] {
    group.enter()
    DispatchQueue.global().async {
        defer { group.leave() }
        print("Work", id)
    }
}
group.notify(queue: .main) { print("All done") }
```

Work 1/2/3 completion order bất kỳ; All done cuối. Shared result dictionary cần lock/actor/serial queue (hàng đợi thực thi từng việc), group không bảo vệ memory. Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) async let/TaskGroup có result/error/cancellation (yêu cầu hủy tác vụ) và structured scope; dùng khi API async.

## Đếm công việc, không đếm thread

DispatchGroup thích hợp đợi nhóm callback API độc lập hoàn thành. enter tăng số công việc pending, leave giảm; khi về 0 notify được lên lịch. Group không hiểu lỗi, không tự hủy và không bảo vệ các biến kết quả được ghi đồng thời. Khi chuyển callback thành group, bảo đảm mỗi đường completion/error đều leave đúng một lần.

## Kiểm tra kiến thức

### 1. enter/leave lệch?

enter mà quên leave khiến group không đạt 0 và notify không chạy; leave dư vi phạm quy ước có thể crash. Đặt enter trước khởi tạo callback, defer leave trong callback nếu callback luôn đúng một lần. Nếu API có nhiều callback progress, chỉ leave ở completion cuối.

### 2. notify vs wait?

notify đăng ký công việc chạy sau khi group hoàn tất mà không block bên gọi. wait block thread hiện tại tới khi group về 0 hoặc timeout; dùng sai trên main có thể treo UI, thậm chí deadlock nếu completion cần main. Với UI, chọn notify hoặc async/await; xử lý lỗi riêng.

### Câu hỏi ôn tập bổ sung

**DispatchGroup vs DispatchSemaphore?**

Group chờ tập work, Semaphore giới hạn permit/đồng bộ blocking.

**Group có cancel task?**

Không, quản lý task handles riêng.

## Bài thực hành

Mô phỏng hai callback, một trả lỗi; dùng notify để kết thúc đúng một lần, kiểm tra cả hai leave.

**Bài trước:** [Grand Central Dispatch (GCD)](gcd.md)

**Bài tiếp theo:** [DispatchSemaphore: permit và giới hạn tài nguyên](dispatchsemaphore.md)
