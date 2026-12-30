# Closure: capture, escaping và non-escaping

Khi truyền hàm vào API, điều quan trọng không chỉ là cú pháp mà là thời điểm closure được thực thi và object nào được giữ sống. Ví dụ callback của button có thể được lưu lâu hơn lời gọi cấu hình, còn map xử lý ngay trong call. Hãy theo dõi lifetime của closure trước khi thêm weak self.

## Closure là gì?

Closure là một giá trị kiểu function có thể giữ context (capture). Có thể gán vào biến, truyền vào function, trả từ function hoặc lưu trong property. Capture list cho phép chủ động chọn kiểu tham chiếu hoặc snapshot một giá trị.

## Non-escaping và escaping

| | Non-escaping | @escaping |
| --- | --- | --- |
| Contract | Không thoát ra ngoài lifetime của lời gọi hàm | Có thể được giữ lại để gọi sau |
| Khai báo | Mặc định với closure parameter | Thêm @escaping |
| Ví dụ | map, transform đồng bộ | completion của request, event callback lưu trong property |
| Lưu ý | Không bắt buộc phải được gọi | Không đồng nghĩa background hoặc async |

Hãy tưởng tượng transform dùng closure ngay để chuyển một giá trị rồi trả kết quả. Worker lưu completion lại trong property; caller đã return nhưng closure vẫn sống. Nếu closure giữ owner và owner giữ closure, có cycle.

## Ví dụ và ownership

Closure là function value có thể capture biến/context. Tham số closure mặc định nonescaping; @escaping cho phép lưu hoặc gọi sau khi hàm trả về. Nonescaping không bắt buộc phải được gọi; có thể gọi 0 hoặc nhiều lần trong lifetime cho phép. Escaping không đồng nghĩa async: closure có thể được gọi đồng bộ dù khai báo escaping.

```swift
func transform(_ value: Int, using work: (Int) -> Int) -> Int {
    work(value)
}

final class Worker {
    var completion: (() -> Void)?
    func setCompletion(_ completion: @escaping () -> Void) {
        self.completion = completion
    }
}

let worker = Worker()
worker.setCompletion { [weak worker] in
    print(worker != nil)
}
```

Capture list [weak self] không giữ owner; unowned không giữ nhưng trap nếu owner deallocated. Strong capture có thể đúng nếu work cần owner sống và không tạo cycle. Nonescaping parameter tự nó không sống quá function call; code bên trong vẫn có thể tạo một escaping closure khác/cycle. @Sendable khác @escaping, liên quan an toàn truyền closure qua concurrency boundary.

## Kiểm tra kiến thức

**Closure escaping khi nào?**

Khi có thể sống ngoài call, lưu property hoặc truyền vào API escaping.

**Capture biến var như nào?**

Closure thường capture storage; capture list [value] lấy snapshot tại thời điểm tạo closure.

**weak self luôn cần?**

Không, phụ thuộc ownership/lifetime. Cycle khi owner giữ closure và closure giữ owner.

**@escaping có đồng nghĩa background?**

Không. Scheduler/executor do API quyết định.

## Bài thực hành

Vẽ ownership của worker và completion, thử strong capture rồi weak capture; quan sát deinit.

**Bài trước:** [Generics, Optional và Codable](generics-codable.md)

**Bài tiếp theo:** [ARC, Memory Leak và Retain Cycle](memory-leaks.md)
