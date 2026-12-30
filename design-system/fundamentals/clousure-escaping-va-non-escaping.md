# Clousure: Escaping và Non-escaping

### Mục đích sử dụng Closure

* Sử dụng chúng như là biến/hằng
* Sử dụng như các tham số trong khai báo 1 function.
* Sử dụng làm đối số để truyền vào các lời gọi hàm.
* Sử dụng như là các property trong class, struct, enum.
* Tái sử dụng hay kế thừa lại.

&#x20;**Non-escaping (mặc định):** Một closure (hoặc hàm) là non-escaping khi nó chỉ có thể được gọi trong phạm vi hàm trong cùng một scope (phạm vi), và không được truyền ra ngoài scope đó hoặc lưu trữ trong một biến để sử dụng sau này.

* Life cycle của một **non-escaping closure** rất đơn giản:
  * Closure được pass vào function argument.
  * Function excute closure. Closure được giải phóng khỏi bộ nhớ.
  * Function return.
* Khi sử dụng **non-escaping closure,** tham số không được lưu để chạy sau khi hàm kết thúc. Không cần capture weak chỉ vì closure truy cập self.

&#x20;**@escaping:** Một closure (hoặc hàm) là escaping khi nó được truyền ra ngoài scope hiện tại hoặc lưu trữ trong một biến để sử dụng sau này. Vì vậy, nó có thể được gọi hoặc sử dụng sau khi scope ban đầu đã kết thúc.

* Sử dụng **@escaping** khi cần giữ lại closure thành property của class để chờ excute sau.
  * Để closure có thể được giữ lại trong bộ nhớ sau khi function excute xong và return compiler

## Kiến thức bổ sung

### Ví dụ và ownership

Closure là function value có thể capture biến/context. Tham số closure mặc định nonescaping; @escaping cho phép lưu hoặc gọi sau khi hàm trả về. Nonescaping không bắt buộc phải được gọi; có thể gọi 0 hoặc nhiều lần trong vòng đời cho phép. Escaping không đồng nghĩa async: closure có thể được gọi đồng bộ dù khai báo escaping.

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

Capture list [weak self] không giữ owner; unowned không giữ nhưng trap nếu owner deallocated. Strong capture có thể đúng nếu work cần owner sống và không tạo cycle. Nonescaping parameter tự nó không sống quá function call; code bên trong vẫn có thể tạo một escaping closure (closure có thể tồn tại sau khi hàm trả về) khác/cycle. @Sendable khác @escaping, liên quan an toàn truyền closure qua concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) boundary.

## Kiểm tra kiến thức

**Câu 1: weak self luôn cần?**

Không. Closure đồng bộ ngắn, không được lưu bởi self, thường không có cycle. Với self giữ callback hoặc task dài và closure giữ self, cần xem đồ thị ownership. Có trường hợp giữ self strong là đúng để công việc hoàn tất; [weak self] phù hợp khi mất owner thì bỏ cập nhật UI. Đừng thêm weak một cách máy móc rồi làm mất sự kiện bắt buộc.

Xem [Function và tham số](functions-parameters.md) để hiểu function type, inout, argument label và [Collections](collections-algorithms.md) để áp dụng closure trong map/filter/reduce.
