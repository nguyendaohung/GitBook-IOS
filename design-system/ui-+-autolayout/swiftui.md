# SwiftUI: nhập môn giao diện declarative

SwiftUI (framework mô tả giao diện theo state) là framework xây dựng giao diện của Apple sử dụng cách viết khai báo (Declarative UI). Thay vì yêu cầu từng Label hay Button thay đổi trực tiếp, chúng ta mô tả giao diện tương ứng với dữ liệu hiện tại. Hãy bắt đầu bằng ví dụ bộ đếm để nhìn thấy sự khác nhau với UIKit (framework giao diện truyền thống của iOS).

## Tư duy declarative

Khi làm màn hình Counter với SwiftUI, ta không giữ UILabel rồi gọi text = ... sau mỗi tap. State là nguồn dữ liệu, body mô tả UI tương ứng; khi state mà UI đọc thay đổi, SwiftUI tính lại phần mô tả cần thiết, đối chiếu identity (định danh để nhận biết cùng một thực thể) và cập nhật giao diện.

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

Mở Preview hoặc đặt FavoriteCounter() làm root trong project SwiftUI (iOS 13+). Khi tap Add favorite, count tăng và dòng Text thay đổi; Reset đưa count về 0, nút Reset disabled. Đây là ví dụ học data flow (luồng dữ liệu), không lưu favorite vào database.

## View, Modifier và Composition

View là protocol mô tả một phần UI. Một struct có thể conform View bằng computed property (thuộc tính được tính khi truy cập) body: some View. Thay vì subclass để tái sử dụng giao diện, SwiftUI thường composition (ghép các thành phần để tạo hành vi) các view nhỏ. Modifier như font, padding, background (đang ở hậu cảnh) trả mô tả view mới, không mutate một UILabel như UIKit.

Ví dụ Text trong VStack nhận modifier font; VStack nhận padding. Nếu cần một component FaceCard, hãy tách thành một View có input title/image; parent sở hữu dữ liệu, child nhận input. Đừng làm I/O hoặc thay đổi state không kiểm soát trong body.

## Học tiếp

1. [State, Binding, Observation và Layout](swiftui-state-layout.md).
2. [Lifecycle, Identity và Task](swiftui-lifecycle.md).
3. [MVVM, REST API và Navigation](swiftui-feature.md).
4. [So sánh UIKit và SwiftUI, interop và Performance](swiftui-uikit-performance.md).

[Apple — SwiftUI](https://developer.apple.com/documentation/swiftui)

## Từ thao tác trực tiếp sang giao diện mô tả theo state

Trong UIKit, khi favorite đổi, controller có thể gán label.text, thay ảnh button và cập nhật row. Trong SwiftUI, View mô tả UI cho state hiện tại: nếu isFavorite là true thì hiện ngôi sao đầy, nếu false hiện ngôi sao rỗng. Khi nguồn state thay đổi, framework đánh giá các dependency cần thiết và cập nhật interface. Không dùng body làm nơi chạy side effect như gọi API (giao diện giao tiếp giữa các thành phần/hệ thống) hoặc ghi database.

## Kiểm tra kiến thức

### 1. Declarative UI có nghĩa SwiftUI tự xử lý mọi thứ không?

Không. Developer mô tả giao diện và các dependency, còn SwiftUI quản lý reconciliation/rendering. Developer vẫn chịu trách nhiệm nguồn dữ liệu, async cancellation (yêu cầu hủy tác vụ), lỗi, navigation, accessibility và performance. Ví dụ state loading/loaded/failed do ViewModel quản lý; body chỉ chuyển state đó thành UI.

### 2. View là struct nên mỗi lần body chạy có mất state không?

Không. Giá trị View struct có thể được tạo nhiều lần, trong khi SwiftUI lưu state theo identity của view trong hierarchy. Nếu identity thay đổi hoặc view bị loại bỏ, state có thể reset. Vì vậy không suy luận lifecycle từ init/deinit của một giá trị View; xem bài Lifecycle và State.

### 3. Vì sao thứ tự modifier quan trọng?

Modifier bọc hoặc biến đổi view trước đó. Text.padding().background(...) tạo background bao gồm cả padding; Text.background(...).padding() thêm khoảng trống ngoài background. Hãy hình dung mỗi modifier như một layer mới trong cây view, không phải danh sách property có thể đổi thứ tự tùy ý.

## Bài thực hành

Viết Counter với nút tăng và reset; dự đoán body được tính lại khi state thay đổi.

**Bài trước:** [Scroll View, Core Animation, Core Graphics và Text](scroll-animation-graphics-text.md)

**Bài tiếp theo:** [SwiftUI: State, Binding, Observation và Layout](swiftui-state-layout.md)
