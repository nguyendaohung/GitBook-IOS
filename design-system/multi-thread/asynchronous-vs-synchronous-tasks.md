# Synchronous và Asynchronous: caller có phải chờ?

Một function có thể chạy trên background queue nhưng vẫn khiến caller chờ nếu gọi sync. Ngược lại async gửi công việc rồi trả quyền điều khiển lại; nó không hứa hẹn thread nào. Hãy dự đoán thứ tự log bằng contract thay vì đoán theo tên API.

## Caller chờ hay tiếp tục?

```text
sync:  caller A ── gửi việc ── chờ hoàn thành ── C
                        work B ─────────┘
async: caller A ── gửi việc ── C
                        work B có thể chạy trước/sau C
```

Với queue.sync, lời gọi chỉ return sau khi block hoàn thành. Nếu work mất lâu, caller bị block. Với queue.async, caller enqueue block và return mà không đợi block đó hoàn thành; thứ tự B và C không cố định khi ở các queue khác nhau.

Trong Swift Concurrency, await có thể suspend task hiện tại để executor xử lý công việc khác; không đồng nghĩa blocking thread như sync. Cần phân biệt hai mô hình này.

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

async enqueue không bảo đảm B sau C; ví dụ cũ có wait nên thường C trước B, không phải contract. sync block caller đến khi work hoàn thành, không đồng nghĩa main thread. async/await suspend task khi API hỗ trợ, khác GCD async fire-and-forget; await không tự chạy CPU-heavy background.

## Kiểm tra kiến thức

**async vs concurrent?**

Async liên quan caller có đợi hay không; concurrent liên quan nhiều work overlap. Serial async vẫn serial.

**async/await có block thread?**

Await có thể suspend; synchronous work bên trong async vẫn block executor/thread.

**Làm sao đợi hai request?**

async let/TaskGroup, DispatchGroup notify cho callback; không semaphore.wait trên main.

**Khi nào sync hợp lý?**

Work ngắn cần kết quả ngay, hoặc synchronous access qua isolation queue không reentrant; tránh UI/I/O dài.

## Bài thực hành

In A, B, C với một queue sync rồi async, ghi lại thứ tự khả dĩ; kiểm tra vì sao sync lên main từ main deadlock.

**Bài trước:** [Thread, Queue, Task và Concurrency](introduce.md)

**Bài tiếp theo:** [Serial Queue và Concurrent Queue](serial-vs-concurency-queue.md)
