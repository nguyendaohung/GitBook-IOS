# Closure: capture, escaping và non-escaping

Closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) là một đoạn code có thể được lưu vào biến, truyền vào hàm hoặc gọi lại khi cần. Ví dụ, khi tải ảnh từ mạng, chúng ta muốn truyền một hàm để cập nhật giao diện khi tải xong. Điểm cần hiểu là hàm đó được gọi ngay hay được giữ lại để dùng sau, và nó đang giữ những đối tượng nào.

## Closure là gì?

Closure là một giá trị kiểu function có thể giữ context (capture). Có thể gán vào biến, truyền vào function, trả từ function hoặc lưu trong property. Capture list (danh sách quy định cách closure giữ biến) cho phép chủ động chọn kiểu tham chiếu hoặc snapshot một giá trị.

## Non-escaping và escaping

| | Non-escaping | @escaping |
| --- | --- | --- |
| Contract | Không thoát ra ngoài lifetime của lời gọi hàm | Có thể được giữ lại để gọi sau |
| Khai báo | Mặc định với closure parameter | Thêm @escaping |
| Ví dụ | map, transform đồng bộ | completion của request, event callback lưu trong property |
| Lưu ý | Không bắt buộc phải được gọi | Không đồng nghĩa background hoặc async |

Hãy tưởng tượng transform (phép biến đổi hình học) dùng closure ngay để chuyển một giá trị rồi trả kết quả. Worker lưu completion lại trong property; bên gọi đã return nhưng closure vẫn sống. Nếu closure giữ owner và owner giữ closure, có cycle.

## Ví dụ và ownership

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

## Closure sống bao lâu và giữ gì

Một closure là giá trị có thể ghi lại hành vi cùng dữ liệu được capture (nắm giữ từ phạm vi bên ngoài). Nếu closure chỉ chạy trong hàm rồi kết thúc, bên gọi không cần lo nó tồn tại sau return. Nếu được lưu làm callback (hàm được gọi lại khi có sự kiện hoặc kết quả) của network, timer hoặc button, closure có thể tồn tại lâu hơn object tạo nó. Khi chọn capture list, hãy xác định owner và vòng đời trước: callback có nên giữ màn hình sống tới khi xong hay chỉ cập nhật nếu màn hình còn tồn tại?

## Kiểm tra kiến thức

### 1. Closure escaping khi nào?

Escaping closure có thể được gọi sau khi hàm nhận closure đã return, hoặc được lưu vào property. Swift yêu cầu @escaping cho closure parameter kiểu này (theo quy tắc ngôn ngữ). Ví dụ completion của URLSession (API Apple để thực hiện network transfer) có thể chạy khi bên gọi đã kết thúc. Một hàm map đồng bộ nhận closure thông thường không cần escaping. Escaping nói về vòng đời, không nói về thread (luồng thực thi).

### 2. weak self luôn cần?

Không. Closure đồng bộ ngắn, không được lưu bởi self, thường không có cycle. Với self giữ callback hoặc task dài và closure giữ self, cần xem đồ thị ownership (quyền sở hữu và quản lý vòng đời). Có trường hợp giữ self strong là đúng để công việc hoàn tất; [weak self] phù hợp khi mất owner thì bỏ cập nhật UI. Đừng thêm weak một cách máy móc rồi làm mất sự kiện bắt buộc.

### Câu hỏi ôn tập bổ sung

**Capture biến var như nào?**

Closure có thể capture storage của biến var từ scope ngoài, nên đọc giá trị mới nhất nếu biến được đổi theo semantics. Capture list `[value]` sao chép giá trị tại lúc tạo closure; nếu value là class thì copy reference chứ không deep copy. Ví dụ callback chọn item capture stable ID trước khi danh sách reorder.

**@escaping có đồng nghĩa background?**

Không. @escaping chỉ nói closure có thể tồn tại sau khi hàm return. Nó có thể được gọi trên main, background hoặc ngay lập tức tùy API. Đọc queue/actor quy ước và chuyển UI mutation về MainActor; không thêm DispatchQueue.main.async vào mọi callback một cách máy móc.

## Bài thực hành

Vẽ ownership của worker và completion, thử strong capture rồi weak capture; quan sát deinit.

**Bài trước:** [Generics, Optional và Codable](generics-codable.md)

**Bài tiếp theo:** [ARC, Memory Leak và Retain Cycle](memory-leaks.md)
