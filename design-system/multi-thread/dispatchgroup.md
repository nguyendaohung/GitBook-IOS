# DispatchGroup: đợi nhiều công việc hoàn thành

Catalog cần dữ liệu danh sách và trạng thái premium trước khi hiện UI. DispatchGroup cho biết khi tất cả công việc đã leave, nhưng không tự gom kết quả, giới hạn số request hay truyền lỗi. Điều quan trọng là pair enter/leave và bảo vệ state.

## Cơ chế hoạt động

1. Tạo DispatchGroup. Với callback async, gọi enter trước khi bắt đầu mỗi request.
2. Khi callback kết thúc (thành công hoặc lỗi), gọi leave đúng một lần.
3. notify thực thi trên queue được chọn sau khi số work chưa leave trở về 0.

```text
request A ──── completion/leave ──┐
request B ───────── completion/leave ─┼─ notify (main) → render
request C ─ completion/leave ─────┘
```

Thứ tự A/B/C kết thúc không cố định. Group không tự tạo thread, không tự lưu response và không tự hủy các task. Nếu các callback ghi vào cùng collection, cần serialize hoặc isolation. Trong project mới, async let/TaskGroup có thể diễn đạt kết quả và error rõ hơn.

## DispatchGroup: completion và error

DispatchGroup đếm work, không schedule task, không giữ result/error, không đảm bảo order hoàn thành. enter trước start async, leave đúng một lần mỗi enter, kể cả error/cancel. notify khi count về 0; wait block thread, tránh main. Nếu callback có thể không gọi, thiết kế timeout/lifetime, không leave nhiều lần.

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

Work 1/2/3 completion order bất kỳ; All done cuối. Shared result dictionary cần lock/actor/serial queue, group không bảo vệ memory. Swift Concurrency async let/TaskGroup có result/error/cancellation và structured scope; dùng khi API async.

## Kiểm tra kiến thức

**enter/leave lệch?**

leave nhiều hơn enter có thể crash; thiếu leave notify không chạy.

**notify vs wait?**

notify async callback, wait block caller; ưu tiên notify cho UI.

**DispatchGroup vs DispatchSemaphore?**

Group chờ tập work, Semaphore giới hạn permit/đồng bộ blocking.

**Group có cancel task?**

Không, quản lý task handles riêng.

## Bài thực hành

Mô phỏng hai callback, một trả lỗi; dùng notify để kết thúc đúng một lần, kiểm tra cả hai leave.

**Bài trước:** [Grand Central Dispatch (GCD)](gcd.md)

**Bài tiếp theo:** [DispatchSemaphore: permit và giới hạn tài nguyên](dispatchsemaphore.md)
