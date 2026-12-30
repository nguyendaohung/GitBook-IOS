# Synchronous và Asynchronous: caller có phải chờ?

Synchronous (đồng bộ) có nghĩa đoạn code gọi hàm phải đợi hàm hoàn thành rồi mới tiếp tục. Asynchronous (bất đồng bộ) cho phép nhận kết quả sau mà không cần giữ luồng thực thi chờ theo cách đó. Hãy xem ví dụ thứ tự in log và chú ý: đồng bộ hay bất đồng bộ không cho biết công việc chạy trên luồng chính hay luồng nền.

## Caller chờ hay tiếp tục?

```text
sync:  caller A ── gửi việc ── chờ hoàn thành ── C
                        work B ─────────┘
async: caller A ── gửi việc ── C
                        work B có thể chạy trước/sau C
```

Với queue.sync, lời gọi chỉ return sau khi block hoàn thành. Nếu work mất lâu, bên gọi bị block. Với queue.async, bên gọi enqueue block và return mà không đợi block đó hoàn thành; thứ tự B và C không cố định khi ở các queue khác nhau.

Trong Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian), await có thể suspend task hiện tại để executor (cơ chế lập lịch thực thi task) xử lý công việc khác; không đồng nghĩa blocking thread (luồng thực thi) như sync. Cần phân biệt hai mô hình này.

## Sync/async thực tế

```swift
let queue = DispatchQueue(label: "work")
print("1")
queue.sync { print("2") }
print("3") // 1,2,3

print("A")
queue.async { print("B") }
print("C") // A trước; B/C có thể theo bất kỳ thứ tự tương đối
```

async enqueue không bảo đảm B sau C; ví dụ cũ có wait nên thường C trước B, không phải quy ước. sync block bên gọi đến khi work hoàn thành, không đồng nghĩa main thread. async/await suspend task khi API (giao diện giao tiếp giữa các thành phần/hệ thống) hỗ trợ, khác GCD (Grand Central Dispatch, cơ chế lập lịch công việc) async fire-and-forget; await không tự chạy CPU-heavy background (đang ở hậu cảnh).

## Đặt câu hỏi ai phải chờ ai

Synchronous nghĩa bên gọi phải đợi hàm hoàn thành rồi chạy dòng tiếp theo. Asynchronous nghĩa bên gọi không phải đợi theo cách blocking đó; kết quả được nhận qua callback (hàm được gọi lại khi có sự kiện hoặc kết quả) hoặc await khi có. Một thao tác sync trên background queue không block main, nhưng nó vẫn block thread thực thi nó. Một Task async trên MainActor (actor dùng cho state và công việc UI) có thể block UI nếu chạy vòng lặp CPU lớn không suspend.

## Kiểm tra kiến thức

### 1. async/await có block thread?

await là điểm mà async task có thể suspend, nhường thread/executor để chạy việc khác khi chưa có kết quả. Không phải mọi await chắc chắn suspend, và code đồng bộ đắt bên trong async vẫn dùng CPU/thread. Ví dụ URLSession (API Apple để thực hiện network transfer) async chờ I/O khác vòng lặp decode nặng trên MainActor; tránh block main với phần CPU nặng.

### 2. Làm sao đợi hai request?

Nếu B cần kết quả A, await A rồi await B để thể hiện dependency. Nếu A/B độc lập và cùng scope, async let chạy hai child task, `try await (a, b)` chờ cả hai. Với số lượng động dùng TaskGroup và giới hạn concurrency. Không dùng semaphore wait trên main để biến request async thành sync.

### Câu hỏi ôn tập bổ sung

**async vs concurrent?**

Async nói bên gọi không chờ theo cách blocking hoặc task có thể suspend; concurrent nói nhiều việc tiến triển trong khoảng thời gian chồng nhau. Serial queue vẫn nhận async block, nhưng chạy từng block; hai synchronous blocks trên hai threads có thể chạy concurrent. Đây là hai trục độc lập.

**Khi nào sync hợp lý?**

Work ngắn cần kết quả ngay, hoặc synchronous access qua isolation queue không reentrant; tránh UI/I/O dài.

## Bài thực hành

In A, B, C với một queue sync rồi async, ghi lại thứ tự khả dĩ; kiểm tra vì sao sync lên main từ main deadlock.

**Bài trước:** [Thread, Queue, Task và Concurrency](introduce.md)

**Bài tiếp theo:** [Serial Queue và Concurrent Queue](serial-vs-concurency-queue.md)
