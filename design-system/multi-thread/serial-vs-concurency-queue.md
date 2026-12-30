# Serial Queue và Concurrent Queue

Serial Queue (hàng đợi thực thi từng việc) là hàng đợi thực hiện từng công việc một. Concurrent Queue (hàng đợi cho phép nhiều việc tiến triển) cho phép nhiều công việc tiến triển trong cùng khoảng thời gian. Khi kết hợp với sync hoặc async, chúng ta có bốn cách thực thi khác nhau. Bài học sẽ giải thích thứ tự thực hiện và trường hợp có thể gây deadlock (các công việc chờ nhau không thể tiến triển).

## Serial và Concurrent

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.37.17.png" alt="Serial queue"><figcaption>Serial queue: các block chạy lần lượt.</figcaption></figure>

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.38.12.png" alt="Concurrent queue"><figcaption>Concurrent queue: các block có thể overlap, thứ tự hoàn thành không xác định.</figcaption></figure>

| | Sync | Async |
| --- | --- | --- |
| Serial queue | Caller chờ; work tuần tự | Caller không chờ; work tuần tự |
| Concurrent queue | Caller chờ block riêng | Caller không chờ; các block có thể overlap |

Main queue là serial queue đặc biệt thực thi trên main thread (luồng thực thi). Private serial queue có thể được dùng để serialize state, không đồng nghĩa với main queue. Không dựa vào queue start order để suy ra completion order của công việc async được khởi động bên trong block.

## Queue ordering và synchronization

```swift
let serial = DispatchQueue(label: "serial")
serial.async { print("A") }
serial.async { print("B") } // A hoàn thành block trước B
let concurrent = DispatchQueue(label: "concurrent", attributes: .concurrent)
concurrent.async { print("A") }
concurrent.async { print("B") } // completion order không đảm bảo
```

Serial queue không đồng nghĩa một thread cố định. Concurrent queue lấy work theo thứ tự enqueue nhưng execution/completion có thể overlap. Nếu block chỉ start URLSession (API Apple để thực hiện network transfer) rồi return, serial queue không serialize vòng đời request; cần async completion/TaskGroup/concatMap. Queue khác sync/async: sync chờ block hoàn thành, async enqueue rồi return. barrier (công việc độc quyền trên queue thích hợp) trên custom concurrent queue chờ work trước và exclusive trong queue.

## Ordering không đồng nghĩa hoàn thành cùng thứ tự

Serial queue chỉ thực thi một block tại một thời điểm trong chính queue đó; concurrent queue có thể bắt đầu block theo thứ tự enqueue nhưng thời điểm hoàn thành khác nhau. Nếu cache (bộ nhớ đệm) được bảo vệ bởi serial queue mà getter đọc trực tiếp ngoài queue thì quy ước isolation bị phá. Tất cả read/write cần đi qua cùng cơ chế, không chỉ write.

## Kiểm tra kiến thức

### 1. Vì sao main.sync từ main deadlock?

Main thread gọi sync rồi chờ block trên main queue hoàn thành. Nhưng main queue chỉ có thể chạy block mới sau khi công việc hiện tại kết thúc; công việc hiện tại đang chờ chính block mới. Đây là circular wait. Nếu đã ở main, thực thi trực tiếp; nếu ở background (đang ở hậu cảnh), dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) async hoặc MainActor.run phù hợp.

### 2. Serial queue có tránh mọi race?

Chỉ nếu mọi truy cập state liên quan được serialize bởi đúng queue và thao tác đa bước có scope phù hợp. Nếu code bên ngoài đọc/ghi hoặc check rồi enqueue mutation riêng, kết quả vẫn có thể stale. Với Swift Concurrency, actor giúp isolation nhưng invariant qua await vẫn cần recheck.

### Câu hỏi ôn tập bổ sung

**Serial queue có thể chạy background?**

Có, custom serial queue không phải main.

**concurrent queue + sync có concurrent với caller không?**

Caller đợi block; work khác trong queue vẫn có thể concurrent.

## Bài thực hành

Dùng 2 queue với 3 block có delay khác nhau, dự đoán thứ tự start/finish và không dựa vào thứ tự finish để đồng bộ.

**Bài trước:** [Synchronous và Asynchronous: caller có phải chờ?](asynchronous-vs-synchronous-tasks.md)

**Bài tiếp theo:** [Grand Central Dispatch (GCD)](gcd.md)
