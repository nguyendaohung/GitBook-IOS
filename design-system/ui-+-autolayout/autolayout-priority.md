# Auto Layout: Constraint Priority, Hugging và Compression Resistance

Hai UILabel đặt cùng hàng, một label tên mặt đồng hồ, label còn lại là giá. Khi chiều ngang nhỏ hơn tổng kích thước nội dung, Auto Layout phải biết view nào được phép co hoặc giãn. Priority giúp nêu rõ ý định thiết kế.

## Khi hai view không đủ chỗ

Auto Layout giải hệ constraint. Priority 1000 là required, các constraint còn lại có thể bị phá theo mức ưu tiên. Với intrinsic content size, Content Hugging Priority chống view bị kéo giãn lớn hơn kích thước tự nhiên; Compression Resistance Priority chống view bị nén nhỏ hơn kích thước tự nhiên.

Ví dụ title và price trong horizontal stack:
- Nếu dư chỗ, view có hugging thấp hơn được phép kéo giãn trước.
- Nếu thiếu chỗ, view có compression resistance thấp hơn được phép co trước.
- Thiết lập theo trục ngang/dọc riêng, tránh đặt tất cả là required.

[Tham khảo Auto Layout Priority](https://thanhvu.dev/2019/09/16/autolayout-priority/)

## Auto Layout: priority, CHCR và lỗi thực tế

```swift
import UIKit

let title = UILabel()
let value = UILabel()
title.setContentHuggingPriority(.defaultHigh, for: .horizontal)
value.setContentHuggingPriority(.defaultLow, for: .horizontal)
title.setContentCompressionResistancePriority(.required, for: .horizontal)
value.setContentCompressionResistancePriority(.defaultHigh, for: .horizontal)
```

Trong horizontal stack, title chống giãn tốt hơn và chống co tốt hơn value. Hugging: chống lớn hơn intrinsic size; compression resistance: chống nhỏ hơn intrinsic. Priority 1000 required, 1...999 optional. Nếu required conflict, system break constraint và log; nếu thiếu constraints, ambiguous layout. Dùng symbolic breakpoint UIViewAlertForUnsatisfiableConstraints, hasAmbiguousLayout, debug view hierarchy. Không set mọi CHCR required nếu Dynamic Type text dài có thể conflict.

## Bài tập trong bài

- Hai labels trong stack, test title dài/RTL/Dynamic Type và thay CHCR.

## Kiểm tra kiến thức

**Hugging vs compression?**

Hugging chống stretch, compression chống shrink.

**Vì sao priority 999?**

Optional gần required tạo đường thoát khi conflict; dùng có lý do, không che layout bug.

**translatesAutoresizingMaskIntoConstraints?**

Programmatic constraints thường false để không sinh mask constraints xung đột; storyboard system quản lý.

**Auto Layout vs SwiftUI layoutPriority?**

Auto Layout constraint solver/CHCR, SwiftUI proposal/size selection; layoutPriority không tương đương 1000 required.

## Bài thực hành

Tạo hai label với text dài, đổi hugging/compression theo trục ngang và test Dynamic Type.

**Bài trước:** [Frame, Bounds, Center và hệ tọa độ UIKit](../fundamentals/frame-vs-bounds.md)

**Bài tiếp theo:** [UITableView và UICollectionView: Cell Reuse](../fundamentals/reuse-uitableviewcell.md)
