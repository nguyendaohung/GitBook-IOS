# SwiftUI: State, Binding, Observation và Layout

Trong SwiftUI (framework mô tả giao diện theo state), giao diện thay đổi khi dữ liệu mà nó phụ thuộc thay đổi. State (trạng thái) là dữ liệu hiện tại, Binding là cách một View đọc và thay đổi dữ liệu thuộc về View khác. Bài học này làm rõ ai quản lý dữ liệu, cách truyền dữ liệu giữa các View và cách SwiftUI bố trí giao diện.

## State và Data Flow

Trước hết, chúng ta cần xác định View nào chịu trách nhiệm lưu trạng thái. Ví dụ, GalleryView giữ `@State var isFavorite` và truyền `$isFavorite` vào FavoriteButton. Nút FavoriteButton nhận `@Binding` (liên kết tới state của owner khác), có thể đọc và thay đổi giá trị do GalleryView sở hữu, nhưng không tạo thêm một biến độc lập. Khi người dùng bấm nút, giá trị tại GalleryView thay đổi và SwiftUI cập nhật những View đang sử dụng giá trị đó.

Hãy đọc sơ đồ theo chiều từ View cha xuống View con; khi View con sửa Binding, thay đổi được truyền về nguồn dữ liệu ban đầu.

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

$notificationsEnabled là projected value kiểu Binding<Bool>. Child không copy giá trị sang @State (nguồn state cục bộ do SwiftUI quản lý) vì sẽ tạo hai nguồn sự thật khác nhau. Binding không tự lưu vào server/UserDefaults (kho thiết lập nhỏ dạng key-value); persistence (lưu dữ liệu bền qua vòng đời tiến trình) là trách nhiệm model/service.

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

Nếu parent đã sở hữu model, child dùng @ObservedObject (wrapper quan sát model được cung cấp) var model: LegacyProfileModel. Không tạo @ObservedObject inline rồi kỳ vọng vòng đời ổn định.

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

Observation (cơ chế quan sát thay đổi) theo dõi property được đọc trong body; không cần @Published. @Bindable (tạo binding tới thuộc tính observable) tạo binding, không tạo ownership (quyền sở hữu và quản lý vòng đời). Cả hai mô hình cần main actor cho UI state; Observation không tự đảm bảo thread safety (tính an toàn khi truy cập đa luồng).

## Layout: Parent đề xuất, Child chọn, Parent đặt

UIKit (framework giao diện truyền thống của iOS) giải hệ constraint (ràng buộc bố cục) theo priority/intrinsic size. SwiftUI dùng size proposal: parent đề xuất kích thước, child chọn size, parent đặt child. Modifier tạo view mới bao quanh view cũ, thứ tự quan trọng.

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

## Xác định ai là owner của từng nguồn dữ liệu

Một Gallery screen có query (UI local), danh sách faces từ API (feature state) và session (app-wide dependency). query có thể @State; feature model được owner giữ và child quan sát; session inject qua Environment hoặc dependency. Mỗi giá trị có một source of truth, không tạo bản @State khác từ input rồi mong chúng tự đồng bộ. Layout cũng đi theo quan hệ cha–con: parent propose kích thước, child chọn giá trị phù hợp, parent đặt vị trí; frame có thể giới hạn hoặc mở rộng vùng bố trí chứ không ép mọi child vẽ giống kích thước đề xuất.

## Kiểm tra kiến thức

### 1. @StateObject và @ObservedObject khác gì?

Khi dùng ObservableObject, @StateObject dành cho view chịu trách nhiệm tạo và duy trì model theo identity; @ObservedObject quan sát model được owner khác inject. Nếu child tự tạo ObservedObject, lần rebuild có thể tạo model mới. Nếu dùng Observation iOS 17+, owner thường giữ @Observable model qua @State và child dùng giá trị/ @Bindable khi cần binding.

### 2. @Binding có phải biến riêng của child?

Không. Binding là một getter/setter hoặc quyền truy cập tới state owner. Parent @State isPinned, child @Binding isPinned; toggle ở child ghi vào nguồn parent. Nếu child muốn Save/Cancel, dùng draft @State riêng rồi commit qua callback; binding trực tiếp sẽ thay đổi dữ liệu ngay.

### 3. @Environment khác @EnvironmentObject?

Environment truyền giá trị hoặc dependency theo view tree qua key, ví dụ colorScheme/dismiss hoặc observable model theo API mới. EnvironmentObject là cách inject ObservableObject theo type ở view tree cũ. Thiếu EnvironmentObject mà child yêu cầu có thể lỗi runtime. Inject ở ancestor phù hợp, tránh dùng environment như kho global cho mọi dependency.

### 4. Vì sao Spacer và .frame(maxWidth: .infinity) cho kết quả khác mong đợi?

Spacer nhận không gian dư theo stack và priority; frame tạo view wrapper có đề xuất riêng. Nếu parent chỉ đề xuất kích thước nhỏ hoặc layout scroll không giới hạn trên trục, không có chiều rộng vô hạn thực tế. Kiểm tra parent proposal, intrinsic content và modifier order bằng border/debug preview.

## Bài thực hành

Tạo FavoriteToggle có state ở parent, binding ở child; đổi thứ tự padding/background và quan sát kích thước.

**Bài trước:** [SwiftUI: nhập môn giao diện declarative](swiftui.md)

**Bài tiếp theo:** [SwiftUI: View Lifecycle, Identity và Task](swiftui-lifecycle.md)
