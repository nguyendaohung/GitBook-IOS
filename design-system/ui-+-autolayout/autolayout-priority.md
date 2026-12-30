# Auto Layout: Constraint Priority, Hugging và Compression Resistance

Auto Layout là cơ chế để iOS tính vị trí và kích thước View từ các ràng buộc (Constraint). Ví dụ, hai Label cần nằm cạnh nhau nhưng màn hình quá nhỏ để chứa toàn bộ chữ. Priority cho biết ràng buộc nào phải ưu tiên và View nào được phép co hoặc giãn.

## Khi hai view không đủ chỗ

Auto Layout giải hệ constraint. Priority 1000 là required, các constraint còn lại có thể bị phá theo mức ưu tiên. Với intrinsic content size (kích thước nội dung tự nhiên), Content Hugging (ưu tiên chống kéo giãn nội dung) Priority chống view bị kéo giãn lớn hơn kích thước tự nhiên; Compression Resistance (ưu tiên chống ép nhỏ nội dung) Priority chống view bị nén nhỏ hơn kích thước tự nhiên.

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

Trong horizontal stack, title chống giãn tốt hơn và chống co tốt hơn value. Hugging: chống lớn hơn intrinsic size; compression resistance: chống nhỏ hơn intrinsic. Priority 1000 required, 1...999 optional (kiểu có thể chứa giá trị hoặc nil). Nếu required conflict (xung đột thay đổi), system break constraint và log; nếu thiếu constraints, ambiguous layout. Dùng symbolic breakpoint UIViewAlertForUnsatisfiableConstraints, hasAmbiguousLayout, debug view hierarchy. Không set mọi CHCR required nếu Dynamic Type (cơ chế chữ theo cỡ người dùng chọn) text dài có thể conflict.

## Tại sao hai label tranh nhau chiều rộng

Auto Layout giải hệ ràng buộc để chọn frame thỏa constraint. Với title dài và giá ở cuối row, nếu không đủ chiều rộng, compression resistance quyết định label nào bị thu nhỏ; hugging quyết định label nào ưu tiên giữ kích thước intrinsic khi dư chỗ. Không đặt mọi constraint 1000 nếu có trạng thái màn hình nhỏ hoặc chữ Accessibility (khả năng tiếp cận của người dùng) lớn dễ xung đột.

## Kiểm tra kiến thức

### 1. Hugging vs compression?

Content hugging chống bị kéo lớn hơn intrinsic content size; compression resistance chống bị ép nhỏ hơn. Ví dụ label giá muốn giữ đủ chữ, nâng horizontal compression resistance của giá hơn title. Khi dư chỗ, label có hugging thấp hơn có thể giãn. Priority là quan hệ tương đối, kiểm tra trục ngang/dọc và Dynamic Type.

### 2. Vì sao priority 999?

999 là optional priority rất cao, gần required 1000 nhưng solver có thể bỏ nó khi constraint required khác cần được thỏa. Ví dụ row lý tưởng có chiều cao cố định nhưng chữ lớn phải giãn. Đặt 999 có chủ đích cho điểm được phép nhượng bộ, không giảm priority tùy ý để giấu layout bug.

### Câu hỏi ôn tập bổ sung

**translatesAutoresizingMaskIntoConstraints?**

Programmatic constraints thường false để không sinh mask constraints xung đột; storyboard system quản lý.

**Auto Layout vs SwiftUI layoutPriority?**

Auto Layout constraint solver/CHCR, SwiftUI (framework mô tả giao diện theo state) proposal/size selection; layoutPriority không tương đương 1000 required.

## Bài thực hành

- Hai labels trong stack, test title dài/RTL/Dynamic Type và thay CHCR.
- Tạo hai label với text dài, đổi hugging/compression theo trục ngang và test Dynamic Type.

**Bài trước:** [Frame, Bounds, Center và hệ tọa độ UIKit](../fundamentals/frame-vs-bounds.md)

**Bài tiếp theo:** [UITableView và UICollectionView: Cell Reuse](../fundamentals/reuse-uitableviewcell.md)
