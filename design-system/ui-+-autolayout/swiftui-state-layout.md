# SwiftUI: State, Binding, Observation và Layout

Khi màn hình Edit cập nhật tiêu đề, UI phải phản ánh nguồn state thật sự. Cần biết ai owns state, ai chỉ đọc/ghi qua Binding, và framework đề xuất kích thước cho child như thế nào. Đây là nền tảng để tránh state reset, cập nhật thừa và layout khó hiểu.

## State và Data Flow

Hãy xác định owner của một giá trị trước khi chọn property wrapper. Khi parent có @State và truyền $value vào child, Binding là đường đọc/ghi vào state của parent chứ không tạo storage thứ hai. Mỗi thao tác của child làm state owner đổi, framework cập nhật những view đọc state đó.

```text
Parent @State  ── value / Binding ──> Child View
      ^                                  |
      └────── người dùng thay đổi ────────┘
```

| Wrapper | Ownership | Sử dụng |
| --- | --- | --- |
| @State | View sở hữu storage | Giá trị local, ví dụ showSheet, selectedTab; iOS 17 có thể giữ @Observable reference |
| @Binding | Không sở hữu, đọc/ghi storage của owner | Child chỉnh state của parent |
| @StateObject | View sở hữu ObservableObject | Model tạo một lần theo identity, iOS 14+ |
| @ObservedObject | Không sở hữu lifetime | Model được parent/DI truyền vào |
| @EnvironmentObject | Không sở hữu | ObservableObject được inject vào environment |
| @Environment | Đọc environment value | dismiss, colorScheme, locale, dependency |
| @Observable (macro) / @Bindable (wrapper) | Observation iOS 17+ | Theo dõi property được đọc; tạo binding tới model |

```swift
import SwiftUI

struct SettingsView: View {
    @State private var notificationsEnabled = false

    var body: some View {
        VStack {
            NotificationToggle(isEnabled: $notificationsEnabled)
            Text(notificationsEnabled ? "Enabled" : "Disabled")
        }
    }
}

struct NotificationToggle: View {
    @Binding var isEnabled: Bool

    var body: some View {
        Toggle("Notifications", isOn: $isEnabled)
    }
}
```

$notificationsEnabled là projected value kiểu Binding<Bool>. Child không copy giá trị sang @State vì sẽ tạo hai nguồn sự thật khác nhau. Binding không tự lưu vào server/UserDefaults; persistence là trách nhiệm model/service.

### ObservableObject (iOS 13+), @StateObject (iOS 14+) và Observation (iOS 17+)

```swift
import SwiftUI

@MainActor
final class LegacyProfileModel: ObservableObject {
    @Published var name = ""
    @Published private(set) var isSaving = false

    func save() async {
        guard !isSaving else { return }
        isSaving = true
        defer { isSaving = false }
        // Gọi repository thực tế tại đây.
    }
}

struct LegacyProfileView: View {
    @StateObject private var model = LegacyProfileModel()

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            Button("Save") {
                Task { await model.save() }
            }
            .disabled(model.isSaving)
        }
    }
}
```

Nếu parent đã sở hữu model, child dùng @ObservedObject var model: LegacyProfileModel. Không tạo @ObservedObject inline rồi kỳ vọng lifetime ổn định.

```swift
import SwiftUI
import Observation

@Observable
@MainActor
final class ProfileModel {
    var name = ""
    var email = ""
}

struct ModernProfileView: View {
    @State private var model = ProfileModel()

    var body: some View {
        ProfileForm(model: model)
    }
}

struct ProfileForm: View {
    @Bindable var model: ProfileModel

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            TextField("Email", text: $model.email)
        }
    }
}
```

Observation theo dõi property được đọc trong body; không cần @Published. @Bindable tạo binding, không tạo ownership. Cả hai mô hình cần main actor cho UI state; Observation không tự đảm bảo thread safety.

## Layout: Parent đề xuất, Child chọn, Parent đặt

UIKit giải hệ constraint theo priority/intrinsic size. SwiftUI dùng size proposal: parent đề xuất kích thước, child chọn size, parent đặt child. Modifier tạo view mới bao quanh view cũ, thứ tự quan trọng.

```swift
Text("Hello")
    .padding(16)
    .background(Color.blue) // background bao cả padding

Text("Hello")
    .background(Color.blue)
    .padding(16) // padding nằm ngoài background
```

* VStack/HStack tương tự stack view nhưng không đồng nhất constraint. Spacer() chiếm không gian linh hoạt; layoutPriority hỗ trợ phân bổ size, không phải Auto Layout priority 1000.
* .frame(maxWidth: .infinity, alignment: .leading) nhận width đề xuất; không đặt width cứng theo UIScreen để hỗ trợ split view.
* GeometryReader nhận proposal và thường chiếm không gian có sẵn; dùng khi thực sự cần geometry, không lồng tùy ý.
* safeAreaInset, safe area, ScrollView, Dynamic Type; fixedSize chỉ khi cần intrinsic size, tránh text overflow.
* LazyVStack/LazyVGrid tạo content khi cần; List có behavior row/selection/swipe, không mặc định giống UITableView cell lifecycle.

### Thực hành layout: Card trong Gallery

```swift
import SwiftUI

struct FaceCard: View {
    let name: String
    var body: some View {
        HStack(alignment: .center, spacing: 12) {
            Image(systemName: "applewatch")
                .font(.title)
                .frame(width: 56, height: 56)
                .background(Color.gray.opacity(0.15))
                .cornerRadius(12)

            VStack(alignment: .leading, spacing: 4) {
                Text(name).font(.headline)
                Text("Watch face").font(.caption)
            }
            .layoutPriority(1)

            Spacer(minLength: 0)
            Image(systemName: "heart")
                .foregroundStyle(.secondary) // iOS 15+
        }
        .padding(12)
        .frame(maxWidth: .infinity, alignment: .leading)
        .background(Color.gray.opacity(0.08))
        .cornerRadius(16)
    }
}
```

Với FaceCard(name: "Ocean"), UI gồm icon đồng hồ 56 × 56, tên và caption xếp dọc ở giữa, icon trái tim ở cuối hàng. HStack đề xuất không gian cho các child; text có layoutPriority để được ưu tiên nhận không gian trong hàng. Spacer hấp thụ khoảng dư. padding bao quanh nội dung; frame linh hoạt nhận width mà parent cho phép. Thử text dài và Dynamic Type để kiểm tra co giãn; không đặt width cố định theo kích thước toàn màn hình.

```text
┌─────────────────────────────────────────┐
│  [ Watch ]  Ocean               ♡      │
│             Watch face                 │
└─────────────────────────────────────────┘
```

Sơ đồ là minh họa layout, không phải screenshot từ simulator. Stack phù hợp cho bố cục hàng/cột; ZStack dùng overlay, LazyVGrid cho Gallery nhiều item và ScrollView cho nội dung vượt viewport. Chọn List khi cần hành vi danh sách hệ thống.

## Bài thực hành

Tạo FavoriteToggle có state ở parent, binding ở child; đổi thứ tự padding/background và quan sát kích thước.

**Bài trước:** [SwiftUI: nhập môn giao diện declarative](swiftui.md)

**Bài tiếp theo:** [SwiftUI: View Lifecycle, Identity và Task](swiftui-lifecycle.md)
