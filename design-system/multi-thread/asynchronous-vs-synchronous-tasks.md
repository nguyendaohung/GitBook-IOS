# Asynchronous vs synchronous tasks

**Synchronous**: sẽ trả về chỉ sau khi task được hoàn thành. Có nghĩa là khả năng block thread hiện tại nếu sử dụng để thực thi một task tốn nhiều thời gian (request APIs, download media content,…)

**Asynchronous**: sẽ trả về ngay lập tức mà không cần phải chờ. Dễ hiểu hơn là nó sẽ add task vào queue vào tiếp tục thực hiện các công việc khác mà không gây block

#### Ví dụ: <a href="#vi-du-2" id="vi-du-2"></a>

```none
print("Exe 1") 
synchronous {
   wait(10)
   print("Exe 2")
}
print("Exe 3")
```

Với đoạn code trên thì output sẽ là:

```none
Exe 1
Exe 2
Exe 3
```

Trường hợp asynchronous

```none
print("Exe 1") 
asynchronous {
   wait(10)
   print("Exe 2")
}
print("Exe 3")
```

Một output có thể xảy ra (do ví dụ giả định tác vụ đợi 10 đơn vị thời gian):

```none
Exe 1
Exe 3
Exe 2
```

## Kiến thức bổ sung

### Sync/async thực tế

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

## Kiểm tra kiến thức

**Câu 1: async/await có block thread?**

await là điểm mà async task có thể suspend, nhường thread/executor để chạy việc khác khi chưa có kết quả. Không phải mọi await chắc chắn suspend, và code đồng bộ đắt bên trong async vẫn dùng CPU/thread. Ví dụ URLSession async chờ I/O khác vòng lặp decode nặng trên MainActor; tránh block main với phần CPU nặng.

**Câu 2: Làm sao đợi hai request?**

Nếu B cần kết quả A, await A rồi await B để thể hiện dependency. Nếu A/B độc lập và cùng scope, async let chạy hai child task, `try await (a, b)` chờ cả hai. Với số lượng động dùng TaskGroup và giới hạn concurrency. Không dùng semaphore wait trên main để biến request async thành sync.
