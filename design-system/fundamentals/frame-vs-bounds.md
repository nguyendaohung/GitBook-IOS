# Frame, Bounds, Center và hệ tọa độ UIKit

Khi một ảnh bị lệch hoặc chạm sai vị trí, rất có thể ta đang đọc tọa độ trong nhầm coordinate space. frame thuộc superview, bounds mô tả hệ tọa độ bên trong view; center và transform nối hai không gian đó.

## Hệ tọa độ bên ngoài và bên trong

<figure><img src="../.gitbook/assets/image.png" alt="Minh họa frame và bounds"><figcaption>Frame được hiểu trong hệ tọa độ cha; bounds trong hệ tọa độ của view.</figcaption></figure>

Với view đặt ở (20, 30), kích thước 100 × 50 point, không có transform:

- frame = (x: 20, y: 30, width: 100, height: 50) trong superview.
- bounds thường = (x: 0, y: 0, width: 100, height: 50) trong view.
- center = (70, 55) trong superview.

Khi bounds.origin thay đổi, hệ tọa độ nội dung dịch theo nó; khi bounds.size thay đổi, kích thước local cũng đổi. Không kết luận frame.width luôn bằng bounds.width khi view có transform. Nếu cần chuyển điểm từ view sang window, gọi convert(_:to:) thay vì cộng origin thủ công.

## Frame, Bounds, Center và Transform

UIKit layout dùng point, không phải pixel. Pixel = point × scale của render target. frame là rectangle trong coordinate space của superview; bounds là rectangle trong local coordinate space, origin thường (0,0) nhưng có thể khác (scrolling). center là vị trí trung tâm trong superview. Khi transform không identity, không dùng frame để set layout; dùng bounds/center/constraints.

```swift
import UIKit

let parent = UIView(frame: CGRect(x: 0, y: 0, width: 300, height: 300))
let child = UIView(frame: CGRect(x: 20, y: 30, width: 100, height: 50))
parent.addSubview(child)
print(child.frame.origin)  // 20,30
print(child.bounds.origin) // 0,0
child.bounds.origin.x = 10
let localPoint = CGPoint(x: 10, y: 0)
let inParent = child.convert(localPoint, to: parent)
print(inParent)
```

Thay bounds.origin đổi local coordinate mapping/content, không phải vị trí view trong parent. frame không phải tọa độ màn hình nếu nhiều ancestor; dùng convert(_:to:) / convert(_:from:) và window coordinate space. Auto Layout tính frame sau layout pass; đọc bounds trong viewDidLayoutSubviews khi cần size cuối.

## Kiểm tra kiến thức

**Vì sao frame.size có thể khác bounds.size?**

Transform rotation/scale; frame là bounding rectangle trong parent, bounds local.

**contentOffset liên quan bounds?**

UIScrollView cuộn bằng thay đổi coordinate origin/contentOffset, adjustedContentInset tính safe area.

**Lấy vị trí view trên màn hình?**

convert rectangle/point sang window hoặc coordinate space cần, không chỉ đọc frame.

## Bài thực hành

Đặt view kích thước 100×60 ở (20, 30), thay đổi bounds.origin rồi rotate. Quan sát frame/bounds/center; dùng convert để lấy điểm.

**Bài trước:** [Storyboard, XIB và Programmatic UIKit](../ui-+-autolayout/storyboard-vs-xib.md)

**Bài tiếp theo:** [Auto Layout: Constraint Priority, Hugging và Compression Resistance](../ui-+-autolayout/autolayout-priority.md)
