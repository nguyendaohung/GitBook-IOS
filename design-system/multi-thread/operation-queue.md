# Operation và OperationQueue

OperationQueue (hàng đợi Operation có trạng thái và dependency) cho phép biểu diễn công việc bằng Operation có trạng thái, mức ưu tiên và quan hệ phụ thuộc. Ví dụ, một công việc đọc file chỉ được bắt đầu sau khi công việc tải file kết thúc. Bài này giải thích khi nào Operation thật sự hoàn thành và cách giới hạn, hủy công việc đúng.

## Operation đóng gói một công việc

Operation biểu diễn đơn vị công việc với state và cancellation (yêu cầu hủy tác vụ). Queue nhận operation và bắt đầu khi dependency đã hoàn thành (theo scheduling, dependency và trạng thái queue). Nếu muốn tự start operation thì không đồng thời add vào queue.

```text
Download Operation → Decode Operation → Save Operation
                         dependency
```

maxConcurrentOperationCount giới hạn số operation executing, không phải tự động giới hạn số callback (hàm được gọi lại khi có sự kiện hoặc kết quả) network nếu BlockOperation start request rồi return ngay. Khi một operation thực hiện callback async, cần mô hình async Operation quản lý isExecuting/isFinished đúng.

isSuspended của queue ngăn bắt đầu operation mới; không pause operation chạy rồi. cancel là tín hiệu cooperative, operation cần kiểm tra isCancelled và hủy work đang chạy nếu API (giao diện giao tiếp giữa các thành phần/hệ thống) hỗ trợ.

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

Dependency chờ operation finished, không tự yêu cầu success; nếu decode failed/cancelled, save cần kiểm tra result/cancel policy. OperationQueue tự start, không gọi start() thêm sau enqueue. isSuspended ngăn operation mới bắt đầu, không pause work đang chạy. cancel cooperative, isCancelled flag, custom async Operation phải quản lý isExecuting/isFinished KVO đúng, kết thúc khi URLSession (API Apple để thực hiện network transfer) callback xong. BlockOperation chỉ start async URLSession rồi return sẽ đánh dấu finished sớm, maxConcurrentOperationCount không giới hạn request thật.

## Khi một công việc có trạng thái và dependency

Operation mô tả work với isReady/isExecuting/isFinished và cancellation. Queue chọn Operation đủ điều kiện theo dependencies và maxConcurrentOperationCount. Dependency chỉ biểu diễn hoàn tất trước, không mặc định thành công; nếu download dependency fail, parse operation phải kiểm tra result. Async Operation cần báo state completion đúng; BlockOperation tạo Task rồi return có thể kết thúc operation trước khi task xong.

## Kiểm tra kiến thức

### 1. Operation dependency có propagate error?

Không. Khi operation A finished, B có thể được ready dù A fail/cancel; B cần kiểm tra output/error và điều kiện dependency. Ví dụ parse chỉ chạy khi download trả file hợp lệ. Thiết kế shared result an toàn hoặc compose task thay vì dựa vào dependency như error pipeline (chuỗi bước xử lý).

### 2. Download 1000 ảnh dùng BlockOperation start task?

Không chỉ tạo URLSessionTask rồi return từ BlockOperation và nghĩ maxConcurrentOperationCount giới hạn toàn bộ download. Operation đã finished trong lúc request còn chạy, queue tiếp tục khởi động nhiều request. Dùng asynchronous (bất đồng bộ) Operation báo finished khi callback kết thúc, hoặc Swift TaskGroup (nhóm tác vụ con có phạm vi quản lý) giới hạn số task; hỗ trợ cancel và giải phóng resource.

### Câu hỏi ôn tập bổ sung

**OperationQueue vs DispatchQueue?**

Operation object dependency/state/cancel/limit; GCD (Grand Central Dispatch, cơ chế lập lịch công việc) lightweight queue.

**cancelAllOperations có dừng ngay?**

Không, đánh dấu cancel; running work cần cooperate/cancel underlying task.

## Bài thực hành

- 3 operations fetch/decode/save, dependency và cancellation; kiểm tra max 2 active, test lỗi dependency.
- Tạo ba BlockOperation có dependency, hủy một operation và giải thích cách propagate cancellation theo nghiệp vụ.

**Bài trước:** [DispatchSemaphore: permit và giới hạn tài nguyên](dispatchsemaphore.md)

**Bài tiếp theo:** [Async/Await: suspension, error và cancellation](async-await.md)
