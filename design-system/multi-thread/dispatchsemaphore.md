# DispatchSemaphore

Sử dụng dispatch semaphore để giới hạn số lượng công việc được thực thi cùng lúc.

Bạn nên sử dụng Dispatch Semaphore trong các trường hợp sau:

1. Khi có nhiều luồng cần truy cập vào tài nguyên chia sẻ như một mảng, một đối tượng, hoặc một biến cùng một lúc.
2. Khi cần giới hạn số công việc đồng thời; semaphore không bảo đảm thứ tự.
3. Khi cần bảo vệ tài nguyên bằng permit phù hợp; semaphore dùng sai vẫn gây race hoặc deadlock.
4. Khi bạn muốn giảm tải cho các luồng bằng cách hạn chế số lượng luồng được truy cập tài nguyên chia sẻ cùng một lúc.

Ví dụ:&#x20;

```
func downloadImages(_ urls: [URL]) {
let semaphore = DispatchSemaphore(value: 2) // Giới hạn số tác vụ download đang giữ permit là 2
let queue = DispatchQueue.global(qos: .userInitiated)
for url in urls {
    queue.async {
        semaphore.wait()
        
        URLSession.shared.dataTask(with: url) { data, response, error in
            defer {
                semaphore.signal()
            }
            
            if let error = error {
                print("Error downloading image from url \(url.absoluteString): \(error)")
                return
            }
            
            guard let data = data, let image = UIImage(data: data) else {
                print("Invalid data or image format downloaded from url \(url.absoluteString)")
                return
            }
            
            // Do something with the downloaded image
            DispatchQueue.main.async {
                // Update UI; ghi file ở queue thích hợp ngoài main
            }
        }.resume()
    }
}
}
```

Trong ví dụ này, chúng ta sử dụng Dispatch Semaphore để giới hạn số download đang giữ permit là 2 bằng cách khởi tạo Semaphore với giá trị ban đầu là 2. Mỗi lần một luồng muốn tải xuống ảnh, nó phải yêu cầu giảm giá trị Semaphore trước khi tải xuống, và khi đã tải xong thì luồng đó sẽ tăng giá trị Semaphore lên.

Khi hết permit (giá trị còn lại bằng 0), tác vụ khác gọi wait sẽ bị chặn cho đến khi có công việc hoàn thành và signal trả lại permit.

Với ví dụ này, chúng ta sử dụng `URLSession` để tải xuống ảnh từ các URL được cung cấp. Sau khi tải xuống xong, chúng ta có thể cập nhật UI bằng DispatchQueue.main.async; ghi ảnh lớn xuống đĩa nên thực hiện ngoài main thread. Ví dụ này là minh họa GCD legacy, không nên enqueue hàng nghìn block chờ semaphore.

<br>

## Kiến thức bổ sung

### Semaphore: permit, giới hạn và rủi ro

DispatchSemaphore(value: N) có N permits; wait lấy permit hoặc block khi không có, signal trả permit. Không bảo đảm FIFO/order, không tự tránh deadlock. Nếu wait timeout thất bại thì không signal tương ứng; nếu thành công luôn trả permit bằng defer.

```swift
let semaphore = DispatchSemaphore(value: 1)
func withPermit<T>(_ work: () throws -> T) rethrows -> T {
    semaphore.wait()
    defer { semaphore.signal() }
    return try work()
}
```

Chỉ minh họa synchronous critical section ngắn; không dùng semaphore.wait trên main/cooperative executor để chờ async network. Ví dụ cũ download 1000 ảnh enqueue 1000 blocks chờ permit có thể gây thread explosion/starvation. Ưu tiên bounded TaskGroup (xem Swift Concurrency) hoặc async OperationQueue đúng lifecycle; RxSwift merge(maxConcurrent:) với cold sources. Không ghi file lớn trên main.

## Kiểm tra kiến thức

**Câu 1: Semaphore value 2 có giới hạn thread đúng 2?**

Không. Có tối đa hai công việc giữ permit đồng thời nếu code cân bằng wait/signal; nhiều thread khác có thể đang chờ, và một công việc có thể sử dụng API async. Đây là giới hạn số quyền truy cập tài nguyên, không phải số thread hệ điều hành.

**Câu 2: Tại sao wait trên main nguy hiểm?**

wait khi permit bằng 0 block thread, UI không xử lý touch/render; nếu công việc signal cần main thì deadlock. Với API callback, giữ flow async rồi notify. Với concurrency, dùng mechanism suspend task, không block main hoặc cooperative pool.
