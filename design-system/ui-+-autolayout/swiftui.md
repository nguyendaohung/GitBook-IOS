# SwiftUI: nhập môn giao diện declarative

Với UIKit, ta thường cập nhật view sau mỗi sự kiện; SwiftUI khuyến khích biểu diễn UI như hàm của state. Bắt đầu từ một Counter nhỏ để thấy sự khác biệt, rồi học state, identity, layout và navigation theo từng bài riêng.

## Tư duy declarative

Khi làm màn hình Counter với SwiftUI, ta không giữ UILabel rồi gọi text = ... sau mỗi tap. State là nguồn dữ liệu, body mô tả UI tương ứng; khi state mà UI đọc thay đổi, SwiftUI tính lại phần mô tả cần thiết, đối chiếu identity và cập nhật giao diện.

```text
User Event → State thay đổi → View mô tả UI mới → Framework cập nhật UI
```

```swift
import SwiftUI

struct FavoriteCounter: View {
    @State private var count = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("Favorites: " + String(count))
                .font(.headline)
            Button("Add favorite") {
                count += 1
            }
            Button("Reset") {
                count = 0
            }
            .disabled(count == 0)
        }
        .padding()
    }
}
```

Mở Preview hoặc đặt FavoriteCounter() làm root trong project SwiftUI (iOS 13+). Khi tap Add favorite, count tăng và dòng Text thay đổi; Reset đưa count về 0, nút Reset disabled. Đây là ví dụ học data flow, không lưu favorite vào database.

## View, Modifier và Composition

View là protocol mô tả một phần UI. Một struct có thể conform View bằng computed property body: some View. Thay vì subclass để tái sử dụng giao diện, SwiftUI thường composition các view nhỏ. Modifier như font, padding, background trả mô tả view mới, không mutate một UILabel như UIKit.

Ví dụ Text trong VStack nhận modifier font; VStack nhận padding. Nếu cần một component FaceCard, hãy tách thành một View có input title/image; parent sở hữu dữ liệu, child nhận input. Đừng làm I/O hoặc thay đổi state không kiểm soát trong body.

## Học tiếp

1. [State, Binding, Observation và Layout](swiftui-state-layout.md).
2. [Lifecycle, Identity và Task](swiftui-lifecycle.md).
3. [MVVM, REST API và Navigation](swiftui-feature.md).
4. [So sánh UIKit và SwiftUI, interop và Performance](swiftui-uikit-performance.md).

[Apple — SwiftUI](https://developer.apple.com/documentation/swiftui)

## Bài thực hành

Viết Counter với nút tăng và reset; dự đoán body được tính lại khi state thay đổi.

**Bài trước:** [Scroll View, Core Animation, Core Graphics và Text](scroll-animation-graphics-text.md)

**Bài tiếp theo:** [SwiftUI: State, Binding, Observation và Layout](swiftui-state-layout.md)
