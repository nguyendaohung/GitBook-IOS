# WidgetKit, App Groups và App Intents

Widget không phải một màn hình trong main app chạy nhỏ lại trên Home Screen. Widget là một extension có thời điểm thực thi và render do hệ thống điều phối. Khi thiết kế widget Favorites cho Watch Faces, mục tiêu là hiển thị thông tin có ích dù main app chưa được mở, trong giới hạn tài nguyên và quyền riêng tư của iOS.

## Main app, shared data và Widget extension

Tạo Widget Extension target (đơn vị sản phẩm build) bằng Xcode. Trong Signing (ký mã hoặc dữ liệu) & Capabilities, thêm cùng App Group (ví dụ group.com.example.watchfaces) vào main app và widget extension; App Group identifier thật thuộc team của bạn và phải khớp ở cả hai targets. Kiểm tra provisioning/entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh), target membership của file dùng chung. Main app và extension có sandbox (phạm vi dữ liệu/quyền riêng của app) riêng, nên UserDefaults (kho thiết lập nhỏ dạng key-value).standard ở hai bên không phải một kho chung.

```text
Main app --> lưu snapshot vào App Group --> yêu cầu reload WidgetCenter
                    |                                    |
                    +--- Widget extension đọc file <--- iOS lên lịch
                               |
                         TimelineEntry
                               |
                         Widget SwiftUI View
```

Ví dụ sau lưu một snapshot nhỏ, không chứa credential (thông tin chứng thực) hoặc dữ liệu riêng tư vượt quá nhu cầu. Hai targets dùng chung model/store. Main app là writer duy nhất của file này; write atomic tránh đọc file dở dang nhưng không giải quyết xung đột nếu có nhiều writer. Với nhiều tiến trình ghi, cần transaction/coordination và conflict policy (quy tắc xử lý xung đột) riêng. Khi chưa có snapshot, widget hiển thị trạng thái chưa có dữ liệu thay vì khẳng định danh sách rỗng.

```swift
import Foundation

struct FavoritesSnapshot: Codable {
    let count: Int
    let updatedAt: Date
}

enum WidgetSnapshotStore {
    static let groupID = "group.com.example.watchfaces"

    private static func fileURL() throws -> URL {
        guard let directory = FileManager.default
            .containerURL(forSecurityApplicationGroupIdentifier: groupID) else {
            throw CocoaError(.fileNoSuchFile)
        }
        return directory.appendingPathComponent("favorites-widget.json")
    }

    static func save(_ snapshot: FavoritesSnapshot) throws {
        let data = try JSONEncoder().encode(snapshot)
        try data.write(to: fileURL(), options: .atomic)
    }

    static func load() throws -> FavoritesSnapshot {
        let data = try Data(contentsOf: fileURL())
        return try JSONDecoder().decode(FavoritesSnapshot.self, from: data)
    }
}
```

Sau khi lưu favorites thành công, main app gọi hàm sau; không gọi reload khi ghi thất bại. Widget kind phải giống với StaticConfiguration ở extension.

```swift
import Foundation
import WidgetKit

func updateFavoritesWidget(count: Int) throws {
    try WidgetSnapshotStore.save(
        FavoritesSnapshot(count: count, updatedAt: Date())
    )
    WidgetCenter.shared.reloadTimelines(ofKind: "FavoritesWidget")
}
```

## Vòng đời TimelineProvider

TimelineProvider (thành phần tạo dữ liệu và timeline widget) đưa nội dung cho hệ thống dưới dạng entry theo thời gian. Các callback (hàm được gọi lại khi có sự kiện hoặc kết quả) không phải UIViewController lifecycle (vòng đời) và không có thứ tự cố định kiểu viewDidLoad rồi viewWillAppear.

| Callback | Khi nào hệ thống có thể gọi | Phần việc |
| --- | --- | --- |
| placeholder(in:) | Cần hình dạng nội dung tạm thời | Trả data mẫu ngay, không gọi API |
| getSnapshot(in:completion:) | Cần một ảnh chụp trạng thái, ví dụ ở widget gallery | Trả một entry nhanh; context.isPreview cho preview |
| getTimeline(in:completion:) | Cần timeline mới để hiển thị và lên lịch lần sau | Đọc snapshot hoặc fetch có giới hạn, trả timeline và policy |

Mỗi TimelineEntry (mục dữ liệu widget có thời điểm hiển thị) có date cho biết thời điểm nội dung trở nên phù hợp. Policy .atEnd đề nghị lấy timeline sau entry cuối, .after(date) đề nghị không sớm hơn thời điểm đó, .never không đặt lịch refresh từ timeline (app có thể yêu cầu reload, hệ thống vẫn có thể chạy lại vì điều kiện khác). Không dùng timeline làm timer cập nhật từng giây. System quyết định theo ngân sách refresh, khả năng hiển thị, tài nguyên và các sự kiện khác.

Mẫu này cần iOS 14+ cho WidgetKit (framework quản lý widget), dùng .after khoảng 30 phút như một **yêu cầu** chứ không phải cam kết. Thêm file dưới vào Widget Extension có target membership cho WidgetSnapshotStore. Nếu Xcode đã tạo WidgetBundle với @main, đăng ký FavoritesWidget trong bundle đó thay vì tạo @main thứ hai.

```swift
import SwiftUI
import WidgetKit

struct FavoriteEntry: TimelineEntry {
    let date: Date
    let snapshot: FavoritesSnapshot?
}

struct FavoritesProvider: TimelineProvider {
    func placeholder(in context: Context) -> FavoriteEntry {
        FavoriteEntry(date: Date(),
                      snapshot: FavoritesSnapshot(count: 3, updatedAt: Date()))
    }

    func getSnapshot(in context: Context,
                     completion: @escaping (FavoriteEntry) -> Void) {
        let entry = context.isPreview ? placeholder(in: context) : currentEntry()
        completion(entry)
    }

    func getTimeline(in context: Context,
                     completion: @escaping (Timeline<FavoriteEntry>) -> Void) {
        let entry = currentEntry()
        let next = Date().addingTimeInterval(30 * 60)
        completion(Timeline(entries: [entry], policy: .after(next)))
    }

    private func currentEntry() -> FavoriteEntry {
        FavoriteEntry(date: Date(), snapshot: try? WidgetSnapshotStore.load())
    }
}

struct FavoritesWidgetView: View {
    let entry: FavoriteEntry

    var body: some View {
        VStack(alignment: .leading) {
            Text("Favorites")
            if let snapshot = entry.snapshot {
                Text("\(snapshot.count)").font(.largeTitle)
                Text(snapshot.updatedAt, style: .relative)
                    .font(.caption)
            } else {
                Text("Open app to sync").font(.caption)
            }
        }
        .padding()
    }
}

struct FavoritesWidget: Widget {
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: "FavoritesWidget", provider: FavoritesProvider()) { entry in
            if #available(iOS 17.0, *) {
                FavoritesWidgetView(entry: entry)
                    .containerBackground(.fill.tertiary, for: .widget)
            } else {
                FavoritesWidgetView(entry: entry)
            }
        }
        .configurationDisplayName("Favorite watch faces")
        .description("See your latest saved faces.")
        .supportedFamilies([.systemSmall, .systemMedium])
    }
}
```

## Khi main app bị kill thì widget cập nhật thế nào?

Hệ thống có thể khởi động extension để tạo timeline khi main app không chạy. Widget đọc snapshot lưu từ trước hoặc lấy dữ liệu theo khả năng của extension; không dựa vào biến in-memory, timer hay Task trong main app để giữ widget sống. Nếu app đã bị người dùng force-quit, không dựa vào background (đang ở hậu cảnh) execution của app để ghi dữ liệu mới. Timeline có thể vẫn hiển thị entry đã được cung cấp. Khi người dùng mở app và main app ghi snapshot mới, reloadTimelines yêu cầu lên lịch lại; không bảo đảm callback tức thời, cũng không bảo đảm mỗi lần gọi đều sinh một render riêng.

Nếu cần cập nhật dữ liệu từ server, thiết kế endpoint (địa chỉ hoặc thao tác API) nhanh, cache (bộ nhớ đệm), lỗi offline, thời gian hết hạn và policy phù hợp; không cho extension vòng lặp polling không giới hạn. Không hiển thị dữ liệu nhạy cảm trên Lock Screen khi không cần, dùng redaction/privacySensitive theo ngữ cảnh và kiểm thử lúc thiết bị bị khóa. Live Activities phù hợp tiến trình đang diễn ra có vòng đời riêng, không đồng nhất với timeline widget.

## App Intents và tương tác trực tiếp

Thông thường tap vào widget mở app qua widgetURL/deep link. Từ iOS 17, interactive widget hỗ trợ Button/Toggle với AppIntent thay vì bắt buộc mở app. Ví dụ nút đánh dấu người dùng đã xem nội dung: Intent thực hiện một thao tác local nhỏ, ghi vào App Group trước khi trả kết quả rồi yêu cầu widget cập nhật. Không giả định perform chạy trong main app process; cấu hình target membership và chỉ dùng dependency phù hợp môi trường chạy.

```swift
import AppIntents
import Foundation
import WidgetKit

@available(iOS 17.0, *)
struct MarkWidgetViewedIntent: AppIntent {
    static var title: LocalizedStringResource = "Mark preview as viewed"

    func perform() async throws -> some IntentResult {
        guard let defaults = UserDefaults(suiteName: WidgetSnapshotStore.groupID) else {
            throw CocoaError(.fileNoSuchFile)
        }
        defaults.set(true, forKey: "widgetPreviewViewed")
        WidgetCenter.shared.reloadTimelines(ofKind: "FavoritesWidget")
        return .result()
    }
}
```

Để hoàn chỉnh thao tác, thêm thuộc tính viewed vào entry, đọc đúng key từ shared defaults trong provider, hiển thị “Viewed” nếu giá trị true, còn lại dùng Button(intent: MarkWidgetViewedIntent()) bên trong widget view có kiểm tra iOS 17. Ví dụ Intent không thay đổi danh sách favorites thực tế và không ghi vào file snapshot của main app, tránh hai writer cùng sửa một file. AppIntentConfiguration dùng cho widget có cấu hình người dùng (chẳng hạn chọn album), là một mục đích khác với intent chạy khi bấm nút.

## Theo dõi một lần cập nhật từ app đến Home Screen

User thêm một Watch Face yêu thích. Main app cập nhật store, ghi snapshot nhỏ thành công vào App Group, gọi WidgetCenter reload đúng kind. WidgetKit có quyền lên lịch lại; khi provider chạy, đọc snapshot và tạo TimelineEntry. System render Widget View khi phù hợp. Nếu app bị kill, snapshot vẫn tồn tại, OS có thể chạy extension theo policy; app không được giả định timer hoặc background Task tiếp tục. App Intent cho tương tác trên widget cần làm việc với dependency sẵn có ở extension, lưu state trước hoàn thành.

## Kiểm tra kiến thức

### 1. placeholder, getSnapshot, getTimeline được gọi khi nào?

placeholder cung cấp hình dạng nội dung mẫu nhanh, không fetch API; getSnapshot cung cấp entry tại một thời điểm, ví dụ gallery preview, xét context.isPreview. getTimeline tạo một hoặc nhiều entry kèm reload policy để hệ thống lên lịch. Hệ thống quyết định khi gọi; không có thứ tự cố định như init/viewDidLoad. Completion phải trả kết quả kể cả khi dùng fallback.

### 2. App bị kill thì widget còn cập nhật không?

Widget extension được hệ thống chạy độc lập với main app khi có điều kiện. Nó có thể đọc app group snapshot đã lưu và dùng timeline entries sẵn có. Nếu main app force-quit, không dựa vào background work của nó để tạo dữ liệu mới. Widget không tự giữ process chạy liên tục; hệ thống quyết định refresh theo budget. ReloadTimelines là yêu cầu, không bảo đảm chạy ngay.

### 3. .atEnd, .after và .never khác nhau thế nào?

atEnd yêu cầu timeline mới sau entry cuối; after(date) đề nghị không sớm hơn date; never không đặt lịch lấy timeline mới từ policy (hệ thống vẫn có thể refresh vì điều kiện khác, app có thể yêu cầu reload). Chọn theo tốc độ thay đổi dữ liệu; không dùng 1 giây để tạo realtime timer.

### 4. App Intent làm gì trong widget?

Từ iOS 17, Button/Toggle có thể invoke AppIntent.perform để thực hiện action mà không bắt buộc mở app. Ví dụ đánh dấu đã xem preview, ghi state vào shared storage rồi trả kết quả/reload. Không dựa vào ViewModel in-memory của main app. AppIntentConfiguration biểu diễn user-configurable widget, khác intent xử lý nút.

## Bài thực hành

Thiết lập Widget Extension và App Group trên dự án Watch Faces. Test gallery preview, chưa có snapshot, lưu thành công, lỗi ghi file, main app không chạy, force-quit, extension được hệ thống gọi lại và thiết bị offline. Quan sát entry date và log không nhạy cảm thay vì kỳ vọng reload tức thì. Với phần tương tác, test intent cập nhật state đúng dù main app không mở và khi widget chưa được refresh.

Tài liệu: [WidgetKit](https://developer.apple.com/documentation/widgetkit), [Keeping a widget up to date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date), [Adding interactivity to widgets and Live Activities](https://developer.apple.com/documentation/widgetkit/adding-interactivity-to-widgets-and-live-activities), [Configuring App Groups](https://developer.apple.com/documentation/xcode/configuring-app-groups).

**Phần tiếp theo:** [Phần 9. Apple Watch và CarPlay](../apple-watch/README.md)

**Bài trước:** [External Payment và QR Code](payment-qr.md)

**Bài tiếp theo:** [Apple Watch và CarPlay](../apple-watch/README.md)
