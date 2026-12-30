# OPERATION QUEUE

## Operation Queue

Cũng là một cách để thực hiện đa luồng trong iOS. Giúp quản lý/tracking sâu hơn vào 1 tác vụ (operation) trong queue.Operation: Sẽ đóng gói và thực hiện 1 task.

OperationQueue: Là nơi chứa nhiều operation. Operation hỗ trợ yêu cầu hủy (cancel) hợp tác; suspend queue chỉ ngăn bắt đầu operation mới, không tự dừng operation đang chạy. Cũng có thể kiểm tra trạng thái của task đó như thế nào (Đang làm, làm xong rồi).An operation can be in several states, depending on its current execution status.

<figure><img src="https://2560383644-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FJJeHgPhibgG2MUnhhB9K%2Fuploads%2F63BstCXvYQxZQZHerPhq%2Fmultiple-threads-operation-queue.png?alt=media&#x26;token=8db66fda-e895-48a7-a4d8-5a6609062f95" alt=""><figcaption></figcaption></figure>

* **Ready:** It’s prepared to start
* **Executing:** The task is currently running
* **Finished:** Once the process is completed
* **Cancelled:** The task cancelled

Chúng ta thêm task vào hàng đợi bằng cách sử dụng BlockOperation. Có thể sử dụng method start() để bắt đầu task hoặc thêm BlockOperation đó vào OperationQueue (khuyến khích cách này)

**Ưu điểm:** là 1 số ý đã nêu ở nhược điểm GCD

## Kiến thức bổ sung

### OperationQueue chuyên sâu

```swift
import Foundation

let queue = OperationQueue()
queue.maxConcurrentOperationCount = 2
let decode = BlockOperation { print("Decode") }
let save = BlockOperation { print("Save") }
save.addDependency(decode)
queue.addOperations([decode, save], waitUntilFinished: false)
```

Dependency chờ operation finished, không tự yêu cầu success; nếu decode failed/cancelled, save cần kiểm tra result/cancel policy. OperationQueue tự start, không gọi start() thêm sau enqueue. isSuspended ngăn operation mới bắt đầu, không pause work đang chạy. cancel cooperative, isCancelled flag, custom async Operation phải quản lý isExecuting/isFinished KVO đúng, kết thúc khi URLSession (API Apple để thực hiện network transfer) callback xong. BlockOperation chỉ start async URLSession rồi return sẽ đánh dấu finished sớm, maxConcurrentOperationCount không giới hạn request thật.

## Kiểm tra kiến thức

**Câu 1: Operation dependency có propagate error?**

Không. Khi operation A finished, B có thể được ready dù A fail/cancel; B cần kiểm tra output/error và điều kiện dependency. Ví dụ parse chỉ chạy khi download trả file hợp lệ. Thiết kế shared result an toàn hoặc compose task thay vì dựa vào dependency như error pipeline.

**Câu 2: Download 1000 ảnh dùng BlockOperation start task?**

Không chỉ tạo URLSessionTask rồi return từ BlockOperation và nghĩ maxConcurrentOperationCount giới hạn toàn bộ download. Operation đã finished trong lúc request còn chạy, queue tiếp tục khởi động nhiều request. Dùng asynchronous Operation báo finished khi callback kết thúc, hoặc Swift TaskGroup giới hạn số task; hỗ trợ cancel và giải phóng resource.
