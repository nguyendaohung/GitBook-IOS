# Serial Queue và Concurrent Queue

Khi nhiều việc được đưa vào một queue, loại queue xác định cách các block có thể chồng lấp. Serial không đồng nghĩa main thread; concurrent không bảo đảm parallel ở mọi thời điểm. Kết hợp với sync/async sẽ tạo bốn tình huống khác nhau.

## Serial và Concurrent

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.37.17.png" alt="Serial queue"><figcaption>Serial queue: các block chạy lần lượt.</figcaption></figure>

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-13 at 09.38.12.png" alt="Concurrent queue"><figcaption>Concurrent queue: các block có thể overlap, thứ tự hoàn thành không xác định.</figcaption></figure>

| | Sync | Async |
| --- | --- | --- |
| Serial queue | Caller chờ; work tuần tự | Caller không chờ; work tuần tự |
| Concurrent queue | Caller chờ block riêng | Caller không chờ; các block có thể overlap |

Main queue là serial queue đặc biệt thực thi trên main thread. Private serial queue có thể được dùng để serialize state, không đồng nghĩa với main queue. Không dựa vào queue start order để suy ra completion order của công việc async được khởi động bên trong block.

## Queue ordering và synchronization

```swift
let serial = DispatchQueue(label: "serial")
serial.async { print("A") }
serial.async { print("B") } // A hoàn thành block trước B
let concurrent = DispatchQueue(label: "concurrent", attributes: .concurrent)
concurrent.async { print("A") }
concurrent.async { print("B") } // completion order không đảm bảo
```

Serial queue không đồng nghĩa một thread cố định. Concurrent queue lấy work theo thứ tự enqueue nhưng execution/completion có thể overlap. Nếu block chỉ start URLSession rồi return, serial queue không serialize lifetime request; cần async completion/TaskGroup/concatMap. Queue khác sync/async: sync chờ block hoàn thành, async enqueue rồi return. barrier trên custom concurrent queue chờ work trước và exclusive trong queue.

## Kiểm tra kiến thức

**Serial queue có thể chạy background?**

Có, custom serial queue không phải main.

**concurrent queue + sync có concurrent với caller không?**

Caller đợi block; work khác trong queue vẫn có thể concurrent.

**Vì sao main.sync từ main deadlock?**

Main đang chờ block được queue main chạy nhưng main không thể xử lý khi đang chờ.

**Serial queue có tránh mọi race?**

Chỉ nếu mọi truy cập state được cô lập qua queue; async work ngoài queue có thể race.

## Bài thực hành

Dùng 2 queue với 3 block có delay khác nhau, dự đoán thứ tự start/finish và không dựa vào thứ tự finish để đồng bộ.

**Bài trước:** [Synchronous và Asynchronous: caller có phải chờ?](asynchronous-vs-synchronous-tasks.md)

**Bài tiếp theo:** [Grand Central Dispatch (GCD)](gcd.md)
