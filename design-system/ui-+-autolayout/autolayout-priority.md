# Autolayout Priority

Link tham khảo: [https://thanhvu.dev/2019/09/16/autolayout-priority/](https://thanhvu.dev/2019/09/16/autolayout-priority/)

**Content hugging priority** là độ ưu tiên quyết định view không bị dãn ra.&#x20;

Ví dụ: có 2 label trong 1 hàng.&#x20;

* Label 1 nếu có hugging lớn hơn Label 2 thì Label 1 sẽ có width bằng với title của nó, còn Label 2 thì lấy đầy phần width còn lại (bị kéo dài ra so với title của nó).
* Label 1 nếu có hugging nhỏ hơn Label 2 thì Label 1 sẽ bị kéo dài ra, còn Label 2 thì có width bằng với title của nó.



**Content compression resistance priority** là độ ưu tiên quyết định view không bị co vào.&#x20;

Ví dụ: có 2 button trong 1 hàng. 2 button này có title dài hơn chiều dài màn hình.

* Button 1 nếu có priority lớn hơn Button 2 thì Button 1 sẽ được kéo dài (so với title của nó) còn Button 2 bị co vào

## Kiến thức bổ sung

### Auto Layout: priority, CHCR và lỗi thực tế

```swift
import UIKit

let title = UILabel()
let value = UILabel()
title.setContentHuggingPriority(.defaultHigh, for: .horizontal)
value.setContentHuggingPriority(.defaultLow, for: .horizontal)
title.setContentCompressionResistancePriority(.required, for: .horizontal)
value.setContentCompressionResistancePriority(.defaultHigh, for: .horizontal)
```

Trong horizontal stack, title chống giãn tốt hơn và chống co tốt hơn value. Hugging: chống lớn hơn intrinsic size; compression resistance: chống nhỏ hơn intrinsic. Priority 1000 required, 1...999 optional (ràng buộc không bắt buộc). Nếu required conflict (xung đột thay đổi), system break constraint và log; nếu thiếu constraints, ambiguous layout. Dùng symbolic breakpoint UIViewAlertForUnsatisfiableConstraints, hasAmbiguousLayout, debug view hierarchy. Không set mọi CHCR required nếu Dynamic Type (cơ chế chữ theo cỡ người dùng chọn) text dài có thể conflict.

## Kiểm tra kiến thức

**Câu 1: Hugging vs compression?**

Content hugging chống bị kéo lớn hơn intrinsic content size; compression resistance chống bị ép nhỏ hơn. Ví dụ label giá muốn giữ đủ chữ, nâng horizontal compression resistance của giá hơn title. Khi dư chỗ, label có hugging thấp hơn có thể giãn. Priority là quan hệ tương đối, kiểm tra trục ngang/dọc và Dynamic Type.

**Câu 2: Vì sao priority 999?**

999 là optional priority rất cao, gần required 1000 nhưng solver có thể bỏ nó khi constraint required khác cần được thỏa. Ví dụ row lý tưởng có chiều cao cố định nhưng chữ lớn phải giãn. Đặt 999 có chủ đích cho điểm được phép nhượng bộ, không giảm priority tùy ý để giấu layout bug.
