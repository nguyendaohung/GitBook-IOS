# Operation và OperationQueue

Nếu cần dependency giữa download, decode, save và khả năng cancel, OperationQueue cho phép mô tả từng công việc thành object. maxConcurrentOperationCount chỉ hữu ích khi lifecycle operation phản ánh lúc công việc thật sự hoàn thành, không chỉ lúc bắt đầu callback.

## Operation đóng gói một công việc

Operation biểu diễn đơn vị công việc với state và cancellation. Queue nhận operation và bắt đầu khi dependency đã hoàn thành (theo scheduling, dependency và trạng thái queue). Nếu muốn tự start operation thì không đồng thời add vào queue.

```text
Download Operation → Decode Operation → Save Operation
                         dependency
```

maxConcurrentOperationCount giới hạn số operation executing, không phải tự động giới hạn số callback network nếu BlockOperation start request rồi return ngay. Khi một operation thực hiện callback async, cần mô hình async Operation quản lý isExecuting/isFinished đúng.

isSuspended của queue ngăn bắt đầu operation mới; không pause operation chạy rồi. cancel là tín hiệu cooperative, operation cần kiểm tra isCancelled và hủy work đang chạy nếu API hỗ trợ.

## OperationQueue chuyên sâu

```swift
import Foundation

let queue = OperationQueue()
queue.maxConcurrentOperationCount = 2
let decode = BlockOperation { print("Decode") }
let save = BlockOperation { print("Save") }
save.addDependency(decode)
queue.addOperations([decode, save], waitUntilFinished: false)
```

Dependency chờ operation finished, không tự yêu cầu success; nếu decode failed/cancelled, save cần kiểm tra result/cancel policy. OperationQueue tự start, không gọi start() thêm sau enqueue. isSuspended ngăn operation mới bắt đầu, không pause work đang chạy. cancel cooperative, isCancelled flag, custom async Operation phải quản lý isExecuting/isFinished KVO đúng, kết thúc khi URLSession callback xong. BlockOperation chỉ start async URLSession rồi return sẽ đánh dấu finished sớm, maxConcurrentOperationCount không giới hạn request thật.

## Bài tập trong bài

- 3 operations fetch/decode/save, dependency và cancellation; kiểm tra max 2 active, test lỗi dependency.

## Kiểm tra kiến thức

**OperationQueue vs DispatchQueue?**

Operation object dependency/state/cancel/limit; GCD lightweight queue.

**cancelAllOperations có dừng ngay?**

Không, đánh dấu cancel; running work cần cooperate/cancel underlying task.

**Operation dependency có propagate error?**

Không tự động, dependency chỉ finished; thiết kế result/error propagation.

**Download 1000 ảnh dùng BlockOperation start task?**

Không đủ, phải async Operation lifecycle đúng hoặc TaskGroup bounded concurrency.

## Bài thực hành

Tạo ba BlockOperation có dependency, hủy một operation và giải thích cách propagate cancellation theo nghiệp vụ.

**Bài trước:** [DispatchSemaphore: permit và giới hạn tài nguyên](dispatchsemaphore.md)

**Bài tiếp theo:** [Async/Await: suspension, error và cancellation](async-await.md)
