# Strategy Pattern: thay đổi thuật toán qua contract

Strategy (mẫu thay đổi thuật toán qua contract) là mẫu thiết kế cho phép thay đổi cách thực hiện một công việc thông qua cùng một giao diện. Ví dụ, xử lý ảnh cho thumbnail, màn hình chi tiết và Apple Watch cần kích thước khác nhau. Thay vì để mọi màn hình chứa cùng chuỗi if–else, chúng ta có thể cung cấp thuật toán thích hợp.

## Cách hoạt động

Caller giữ ImageResizeStrategy abstraction (trừu tượng hóa), chọn phần triển khai khi tạo hoặc theo rule. Khi request resize, bên gọi gọi quy ước chung. Thêm strategy mới không cần sửa bên gọi nếu quy ước và composition (ghép các thành phần để tạo hành vi) đã đúng.

## Các khái niệm và cách sử dụng

Strategy là behavioral pattern: đóng gói các thuật toán có cùng quy ước, thay đổi phần triển khai khi runtime/composition mà bên gọi không cần biết chi tiết. Khác State pattern: State thay behavior theo trạng thái nội bộ; Strategy chọn phương án xử lý. Không cần inheritance (kế thừa từ lớp cha), dùng protocol + composition.

### Ví dụ image processing

```swift
import UIKit

protocol ImageResizeStrategy {
    func resize(_ image: UIImage, to size: CGSize) -> UIImage
}

struct FitResize: ImageResizeStrategy {
    func resize(_ image: UIImage, to size: CGSize) -> UIImage {
        let ratio = min(size.width / image.size.width,
                        size.height / image.size.height)
        let target = CGSize(width: image.size.width * ratio,
                            height: image.size.height * ratio)
        return UIGraphicsImageRenderer(size: target).image { _ in
            image.draw(in: CGRect(origin: .zero, size: target))
        }
    }
}

struct StretchResize: ImageResizeStrategy {
    func resize(_ image: UIImage, to size: CGSize) -> UIImage {
        UIGraphicsImageRenderer(size: size).image { _ in
            image.draw(in: CGRect(origin: .zero, size: size))
        }
    }
}

struct ImageProcessor {
    let strategy: any ImageResizeStrategy
    func process(_ image: UIImage, size: CGSize) -> UIImage {
        strategy.resize(image, to: size)
    }
}
```

Fit giữ aspect ratio; Stretch thay đổi ratio. Validate size > 0 trước call; production ảnh lớn dùng ImageIO downsample thay decode/draw full UIImage. Caller inject strategy theo feature, test bằng fake. Strategy cũng dùng cho cache (bộ nhớ đệm) policy, retry policy, sort, payment provider adapter (không tự xử lý card secret).

### Ưu và nhược điểm

Ưu: OCP (nguyên tắc mở rộng mà hạn chế sửa code có sẵn), tách algorithm khỏi bên gọi, test và thay phần triển khai dễ. Nhược: nhiều types/indirection, caller/composition root (nơi tạo và lắp ghép dependency) phải chọn strategy đúng; không over-engineer nếu chỉ một if đơn giản. DI (cơ chế cấp dependency từ bên ngoài) cung cấp strategy; Factory (mẫu tạo đối tượng) tạo strategy, không đồng nghĩa Strategy.

## Thay chính sách mà không sửa caller

Strategy đóng gói lựa chọn thuật toán dưới một quy ước. Ví dụ ImageProcessor chọn downsample thumbnail hoặc full-size export; Gallery gọi process không biết chi tiết. Khi chỉ có hai trường hợp cố định, switch có thể đơn giản hơn; strategy hữu ích khi chính sách mới thường thêm hoặc cần inject/test độc lập.

## Kiểm tra kiến thức

### 1. Strategy vs Factory?

Strategy biểu diễn cách thực hiện behavior, ví dụ RetryPolicy tính có retry và delay. Factory chịu trách nhiệm tạo object phù hợp, có thể tạo strategy theo environment. Hai pattern phối hợp nhưng không đồng nhất: Factory chọn phần triển khai, Strategy chạy thuật toán qua quy ước.

### 2. Strategy có state không?

Có thể có nếu quy ước cho phép, ví dụ rate limiter giữ số lần retry. Nhưng phải quản lý scope và concurrency; shared strategy mutable giữa request có thể làm policy sai. Với thuật toán thuần, struct immutable dễ test và truyền an toàn hơn.

### Câu hỏi ôn tập bổ sung

**Strategy vs State?**

Strategy là thuật toán thay thế; State phản ánh lifecycle và transition nội bộ.

**Khi nào Strategy tốt hơn switch?**

Nhiều thuật toán thay đổi độc lập, cần test/extension; switch nhỏ exhaustive enum có thể đơn giản hơn.

**Ví dụ retry policy?**

Strategy chọn retry/backoff theo method/status/idempotency, API client inject policy, test 401/429/5xx.

## Bài thực hành

- Tạo retry strategies exponential backoff/no retry, test chọn theo HTTP method/status.
- Tạo hai ImageResizeStrategy và test cùng input với hai output size, không đổi code bên gọi.

**Bài trước:** [Observer Pattern: đăng ký và nhận sự kiện](observer-pattern.md)

**Bài tiếp theo:** [Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER](../architectures/README.md)
