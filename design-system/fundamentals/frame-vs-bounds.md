# Frame, Bounds, Center và hệ tọa độ UIKit

Frame và Bounds đều mô tả kích thước hoặc vị trí của một View, nhưng chúng sử dụng hai hệ tọa độ khác nhau. Hãy tưởng tượng một chiếc ảnh nằm bên trong chiếc khung: vị trí chiếc khung so với màn hình và vị trí nội dung bên trong chiếc khung không phải là cùng một khái niệm.

## Hệ tọa độ bên ngoài và bên trong

<figure><img src="../.gitbook/assets/image.png" alt="Minh họa frame và bounds"><figcaption>Frame được hiểu trong hệ tọa độ cha; bounds trong hệ tọa độ của view.</figcaption></figure>

Với view đặt ở (20, 30), kích thước 100 × 50 point, không có transform (phép biến đổi hình học):

- frame = (x: 20, y: 30, width: 100, height: 50) trong superview.
- bounds thường = (x: 0, y: 0, width: 100, height: 50) trong view.
- center = (70, 55) trong superview.

Khi bounds.origin thay đổi, hệ tọa độ nội dung dịch theo nó; khi bounds.size thay đổi, kích thước local cũng đổi. Không kết luận frame.width luôn bằng bounds.width khi view có transform. Nếu cần chuyển điểm từ view sang window, gọi convert(_:to:) thay vì cộng origin thủ công.

## Frame, Bounds, Center và Transform

UIKit (framework giao diện truyền thống của iOS) layout dùng point, không phải pixel. Pixel = point × scale của render target (đơn vị sản phẩm build). frame là rectangle trong coordinate space của superview; bounds là rectangle trong local coordinate space, origin thường (0,0) nhưng có thể khác (scrolling). center là vị trí trung tâm trong superview. Khi transform không identity (định danh để nhận biết cùng một thực thể), không dùng frame để set layout; dùng bounds/center/constraints.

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

Thay bounds.origin đổi local coordinate mapping/content, không phải vị trí view trong parent. frame không phải tọa độ màn hình nếu nhiều ancestor; dùng convert(_:to:) / convert(_:from:) và window coordinate space. Auto Layout tính frame sau layout pass (một lượt tính toán bố cục); đọc bounds trong viewDidLayoutSubviews khi cần size cuối.

## Hai hệ tọa độ của cùng một view

Frame là vùng bao của view trong hệ tọa độ superview (view cha); bounds là hệ tọa độ nội bộ mà view dùng để bố trí/draw nội dung. Khi UIScrollView cuộn, hệ tọa độ nội bộ dịch chuyển để hiển thị vùng khác mà không cần đổi vị trí scroll view trong màn hình. Khi transform xoay view, frame là bounding rectangle và không còn là cơ sở đáng tin để chỉnh layout trực tiếp.

## Kiểm tra kiến thức

### 1. Vì sao frame.size có thể khác bounds.size?

Khi view không transform, hai size thường bằng nhau. Scale/rotate thay đổi vùng bao bên ngoài nhưng bounds vẫn là kích thước hệ tọa độ nội bộ. Ví dụ xoay hình chữ nhật 45°, hình bao song song trục có width khác. Với view có transform, dùng bounds và center cho kích thước/vị trí, hoặc convert tọa độ khi cần.

### 2. Lấy vị trí view trên màn hình?

Frame chỉ có ý nghĩa trong superview trực tiếp. Dùng view.convert(view.bounds, to: window) hoặc convert điểm sang view đích để quy đổi qua nhiều tầng hierarchy. Nếu view chưa gắn window, chưa layout hoặc đang animation, kết quả có thể không biểu diễn frame cuối; chọn đúng thời điểm và hệ tọa độ.

### Câu hỏi ôn tập bổ sung

**contentOffset liên quan bounds?**

UIScrollView cuộn bằng thay đổi coordinate origin/contentOffset (độ dịch nội dung cuộn), adjustedContentInset tính safe area (vùng bố trí tránh phần bị che của hệ thống).

## Bài thực hành

Đặt view kích thước 100×60 ở (20, 30), thay đổi bounds.origin rồi rotate. Quan sát frame/bounds/center; dùng convert để lấy điểm.

**Bài trước:** [Storyboard, XIB và Programmatic UIKit](../ui-+-autolayout/storyboard-vs-xib.md)

**Bài tiếp theo:** [Auto Layout: Constraint Priority, Hugging và Compression Resistance](../ui-+-autolayout/autolayout-priority.md)
