# SwiftData: CRUD, SwiftUI, UIKit và Relationships

CRUD (tạo, đọc, cập nhật, xóa dữ liệu) là viết tắt của Create, Read, Update và Delete: tạo, đọc, cập nhật và xóa dữ liệu. Trong bài này, chúng ta xây dựng tính năng danh sách yêu thích bằng SwiftData (framework lưu trữ dùng model Swift), từ model cho tới thao tác trong SwiftUI (framework mô tả giao diện theo state) hoặc UIKit (framework giao diện truyền thống của iOS). Cần đặc biệt phân biệt chỉnh sửa trực tiếp trên model với chỉ lưu khi người dùng bấm Save.

## Ví dụ Model và CRUD

Ví dụ app Favorites, target (đơn vị sản phẩm build) iOS 17+. Các ví dụ CRUD và concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) tiếp theo sử dụng model Favorite này; không cần dependency bên thứ ba.

```swift
import Foundation
import SwiftData

@Model
final class Favorite {
    @Attribute(.unique) var remoteID: String
    var title: String
    var isPinned: Bool
    var createdAt: Date

    init(remoteID: String, title: String,
         isPinned: Bool = false, createdAt: Date = .now) {
        self.remoteID = remoteID
        self.title = title
        self.isPinned = isPinned
        self.createdAt = createdAt
    }
}
```

@Attribute(.unique) yêu cầu uniqueness trên attribute trong schema (cấu trúc và quy tắc dữ liệu) hỗ trợ; insert trùng có thể dẫn đến upsert (thêm mới hoặc cập nhật theo ID). Không thay business merge/conflict policy (quy tắc xử lý xung đột). Model này dành cho local-only store; CloudKit-backed schema không hỗ trợ unique constraints như trên.

### Khởi tạo container

```swift
import SwiftData

@MainActor
func makeContainer(inMemory: Bool = false) throws -> ModelContainer {
    let schema = Schema([Favorite.self])
    let configuration = ModelConfiguration(
        schema: schema,
        isStoredInMemoryOnly: inMemory,
        cloudKitDatabase: .none
    )
    return try ModelContainer(for: schema, configurations: [configuration])
}
```

App root tạo và giữ container, inject vào repository/UI. Nếu lỗi mở store hoặc migration (nâng cấp cấu trúc dữ liệu), hiển thị recovery/error, log đã redact; không tự xóa database người dùng. Preview/test dùng inMemory: true để không ghi store thật.

### CRUD qua ModelContext

```swift
import Foundation
import SwiftData

@MainActor
final class FavoritesStore {
    private let context: ModelContext

    init(context: ModelContext) {
        self.context = context
    }

    func all() throws -> [Favorite] {
        try context.fetch(FetchDescriptor<Favorite>(
            sortBy: [SortDescriptor(\.createdAt, order: .reverse)]
        ))
    }

    func find(id: String) throws -> Favorite? {
        var descriptor = FetchDescriptor<Favorite>(
            predicate: #Predicate { $0.remoteID == id }
        )
        descriptor.fetchLimit = 1
        return try context.fetch(descriptor).first
    }

    func upsert(id: String, title: String) throws {
        if let item = try find(id: id) {
            item.title = title
        } else {
            context.insert(Favorite(remoteID: id, title: title))
        }
        try context.save()
    }

    func togglePinned(id: String) throws {
        guard let item = try find(id: id) else { return }
        item.isPinned.toggle()
        try context.save()
    }

    func delete(id: String) throws {
        guard let item = try find(id: id) else { return }
        context.delete(item)
        try context.save()
    }
}
```

SwiftData theo dõi property mutation trên model thuộc context, không cần update() riêng. Upsert tìm theo remoteID để refresh title mà không ghi đè isPinned local. Khi save fail, xử lý error/retry/rollback (hoàn tác thay đổi chưa commit theo phạm vi) theo nghiệp vụ; context.rollback() hoàn tác tất cả unsaved changes trong context, không chỉ một operation. Nếu cần isolation cho transaction, dùng context riêng và không rollback main context bừa bãi.

## SwiftUI + SwiftData: Favorites List

```swift
import SwiftUI
import SwiftData

@main
struct FavoritesApp: App {
    var body: some Scene {
        WindowGroup {
            FavoritesView()
        }
        .modelContainer(for: Favorite.self)
    }
}

struct FavoritesView: View {
    @Environment(\.modelContext) private var context
    @Query(sort: \Favorite.createdAt, order: .reverse)
    private var favorites: [Favorite]

    @State private var title = ""
    @State private var errorMessage: String?

    var body: some View {
        NavigationStack {
            List {
                Section("Add favorite") {
                    TextField("Title", text: $title)
                    Button("Add", action: add)
                        .disabled(title.trimmingCharacters(
                            in: .whitespacesAndNewlines).isEmpty)
                }

                Section("Favorites") {
                    ForEach(favorites) { item in
                        NavigationLink {
                            FavoriteEditor(item: item)
                        } label: {
                            Label(item.title,
                                  systemImage: item.isPinned ? "pin.fill" : "star")
                        }
                    }
                    .onDelete(perform: remove)
                }
            }
            .navigationTitle("Favorites")
            .alert("Save failed", isPresented: Binding(
                get: { errorMessage != nil },
                set: { if !$0 { errorMessage = nil } }
            )) {
                Button("OK", role: .cancel) { errorMessage = nil }
            } message: {
                Text(errorMessage ?? "")
            }
        }
    }

    private func add() {
        let name = title.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !name.isEmpty else { return }
        context.insert(Favorite(remoteID: UUID().uuidString, title: name))
        do {
            try context.save()
            title = ""
        } catch {
            context.rollback() // Demo: không có thao tác khác cần giữ lại.
            errorMessage = "Could not save favorite"
        }
    }

    private func remove(at offsets: IndexSet) {
        let items = offsets.map { favorites[$0] }
        items.forEach { context.delete($0) }
        do {
            try context.save()
        } catch {
            context.rollback()
            errorMessage = "Could not delete favorite"
        }
    }
}

// Đây là editor chỉnh trực tiếp model, không phải form Save/Cancel.
struct FavoriteEditor: View {
    @Bindable var item: Favorite

    var body: some View {
        Form {
            TextField("Title", text: $item.title)
            Toggle("Pinned", isOn: $item.isPinned)
        }
    }
}
```

Giải thích:

1. .modelContainer(for:) cung cấp container/context cho view tree. Production có thể inject container tạo bằng makeContainer để kiểm soát configuration (tập tham số cấu hình) và migration.
2. @Query (wrapper truy vấn SwiftData tích hợp SwiftUI) theo dõi collection; insert/delete/edit cập nhật SwiftUI theo dependency, không gọi reloadData().
3. @Bindable (tạo binding tới thuộc tính observable) tạo binding tới property @Model (macro khai báo model lưu trữ SwiftData) để TextField/Toggle chỉnh trực tiếp.
4. Editor là live editing, dùng autosave. Nếu cần Save/Cancel, dùng @State draft rồi validate và ghi khi Save; không bind trực tiếp model rồi kỳ vọng Cancel tự hoàn tác.
5. Add/Delete hiển thị lỗi save; production phải quyết định giữ pending changes để retry, undo/rollback riêng operation hoặc reload theo nghiệp vụ.
6. ForEach dùng model identity; remoteID dùng mapping backend. Không dùng index khi list reorder.

Khi save thất bại, `rollback()` đưa mọi thay đổi chưa lưu trong context về trạng thái đã lưu. Demo giả định không có thao tác đang chờ từ màn hình khác. Trong app thật có nhiều editor, tách context hoặc dùng bản sao draft và chỉ ghi model khi người dùng chọn Save; không rollback toàn bộ shared context một cách tùy tiện.

### @Query search/filter động

```swift
import SwiftUI
import SwiftData

struct FilteredFavorites: View {
    @Query private var items: [Favorite]

    init(search: String, pinnedOnly: Bool) {
        let term = search.trimmingCharacters(in: .whitespacesAndNewlines)
        _items = Query(
            filter: #Predicate<Favorite> { item in
                (term.isEmpty || item.title.localizedStandardContains(term))
                    && (!pinnedOnly || item.isPinned)
            },
            sort: [SortDescriptor(\.createdAt, order: .reverse)]
        )
    }

    var body: some View {
        List(items) { item in Text(item.title) }
    }
}

struct FavoritesSearchView: View {
    @State private var search = ""
    @State private var pinnedOnly = false

    var body: some View {
        NavigationStack {
            VStack {
                Toggle("Pinned only", isOn: $pinnedOnly)
                FilteredFavorites(search: search, pinnedOnly: pinnedOnly)
            }
            .searchable(text: $search)
        }
    }
}
```

Parent state đổi tạo query configuration mới. #Predicate tạo expression để store translate; không phải mọi Swift method/custom function đều translate được. Nếu predicate phức tạp fail trên OS target, đơn giản hóa, kiểm tra availability và test disk store thật. Debounce search khi dataset lớn, tránh fetch toàn bộ rồi filter trong body.

## SwiftData với UIKit

UIKit không có @Query tự render UITableView. Inject container/context/repository, fetch và render snapshot; refresh theo completion hoặc domain event khi dữ liệu thay đổi.

```swift
import UIKit
import SwiftData

@MainActor
final class FavoritesViewController: UITableViewController {
    private let store: FavoritesStore
    private var items: [Favorite] = []

    init(container: ModelContainer) {
        store = FavoritesStore(context: container.mainContext)
        super.init(style: .insetGrouped)
    }

    required init?(coder: NSCoder) { nil }

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Favorites"
        tableView.register(UITableViewCell.self,
                           forCellReuseIdentifier: "Favorite")
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        reloadFavorites()
    }

    private func reloadFavorites() {
        do {
            items = try store.all()
            tableView.reloadData()
        } catch {
            showError()
        }
    }

    private func showError() {
        let alert = UIAlertController(title: "Data error",
                                      message: "Please try again.",
                                      preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }

    override func tableView(_ tableView: UITableView,
                            numberOfRowsInSection section: Int) -> Int {
        items.count
    }

    override func tableView(_ tableView: UITableView,
                            cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(
            withIdentifier: "Favorite", for: indexPath
        )
        var content = cell.defaultContentConfiguration()
        content.text = items[indexPath.row].title
        cell.contentConfiguration = content
        return cell
    }

    override func tableView(_ tableView: UITableView,
                            commit editingStyle: UITableViewCell.EditingStyle,
                            forRowAt indexPath: IndexPath) {
        guard editingStyle == .delete else { return }
        do {
            try store.delete(id: items[indexPath.row].remoteID)
            reloadFavorites()
        } catch {
            showError()
            // Reconcile pending changes according to application policy.
        }
    }
}
```

| SwiftUI | UIKit |
| --- | --- |
| @Environment modelContext | Inject container/context/repository |
| @Query | context.fetch + state/snapshot |
| @Bindable | TextField delegate/target-action → update |
| List phản ánh thay đổi | reloadData/diffable snapshot |
| View identity | VC/cell lifecycle |

Production UIKit có thể dùng value DTO + UITableViewDiffableDataSource với stable ID. Không giả định background save tự reload table; refresh sau import và reconcile theo OS/context. Có thể dùng UIHostingController nhúng FavoritesView vào UIKit, truyền cùng container bằng .modelContainer(container). Không giữ model reference qua context/actor khác.

## Relationships, delete rule và attribute

### Category – FavoriteItem (một-nhiều)

Ví dụ model độc lập với Favorite phía trên; đăng ký cả hai model trong container.

```swift
import SwiftData

@Model
final class Category {
    var name: String

    @Relationship(deleteRule: .cascade, inverse: \FavoriteItem.category)
    var items: [FavoriteItem] = []

    init(name: String) { self.name = name }
}

@Model
final class FavoriteItem {
    var title: String
    var category: Category?

    init(title: String, category: Category? = nil) {
        self.title = title
        self.category = category
    }
}

@MainActor
func addCategory(context: ModelContext) throws {
    let category = Category(name: "Coffee")
    category.items.append(FavoriteItem(title: "Latte"))
    category.items.append(FavoriteItem(title: "Espresso"))
    context.insert(category)
    try context.save()
}
```

SwiftData quản lý graph và inverse relationship; insert root có thể insert related models mới. Giữ graph cùng context; không gán object từ context khác. Inverse duy trì quan hệ hai chiều. Many-to-many có metadata như createdAt/order có thể dùng model trung gian.

| Delete rule | Khi xóa owner |
| --- | --- |
| .nullify | Bỏ liên kết, giữ related model nếu hợp lệ |
| .cascade | Xóa related model theo relationship |
| .deny | Không cho xóa khi còn related objects |
| .noAction | Không tự xử lý liên kết; developer chịu trách nhiệm |

Cascade phù hợp child thuộc ownership của parent. Nếu xóa category chỉ muốn bỏ nhóm chứ không mất favorites, dùng nullify và optional relationship phù hợp. Test xóa parent/child/inverse/orphan.

### Attribute options

* @Attribute(.unique): uniqueness local store; không thay authorization/business conflict policy.
* @Attribute(.externalStorage): binary data có thể được framework lưu ngoài store; không thay image cache.
* @Transient: property không persist, ví dụ UI state tạm thời; có default phù hợp.
* @Attribute(originalName: "oldName"): hỗ trợ rename attribute khi migration tương thích.
* #Index và #Unique (compound uniqueness) từ iOS 18; kiểm tra deployment target. Index giảm query cost phù hợp nhưng tăng write/storage cost.

## Tách thao tác edit, save và undo

Khi người dùng sửa mặt đồng hồ trong FavoriteEditor thông qua @Bindable, mutation tác động trực tiếp model đang thuộc context. Nếu app có nút Cancel, không thể giả định Cancel sẽ khôi phục vì autosave có thể đã ghi. Tạo draft value type, validate rồi áp dụng khi Save; nếu save thất bại xử lý rollback/retry đúng scope, không rollback shared context nếu có pending changes không liên quan.

## Kiểm tra kiến thức

### 1. @Query và FetchDescriptor khác gì?

@Query tích hợp SwiftUI để fetch và phản ánh dữ liệu theo query trong view. FetchDescriptor mô tả predicate/sort/limit cho context.fetch, phù hợp repository hoặc UIKit cần điều khiển thời điểm fetch. Không dùng @Query ngoài view tùy ý; với UIKit, load và apply snapshot khi cần refresh theo context/OS.

### 2. Có phải gọi save sau mọi mutation?

Main context được SwiftData thiết lập autosave trong một số integration, nhưng thời điểm autosave không phải cam kết transaction nghiệp vụ. Nếu người dùng bấm Save, thanh toán/đồng bộ cần durability hoặc phải báo lỗi, gọi try context.save rõ ràng, xử lý lỗi và batch hợp lý. Không save từng item trong import lớn nếu transaction/batch tốt hơn.

### 3. Cascade và nullify khác nhau?

Cascade xóa các đối tượng liên quan theo relationship khi owner bị delete; nullify gỡ liên kết nếu schema cho phép, giữ object liên quan. Ví dụ xóa category không nhất thiết nên xóa từng favorite nếu favorite có tồn tại độc lập. Chọn delete rule theo nghiệp vụ, thiết lập inverse và test bằng store thật.

## Bài thực hành

Xây Favorites List có tìm kiếm và draft editor; kiểm tra xóa category theo delete rule và restart app.

**Bài trước:** [SwiftData: Model, Container và Context](swift-data.md)

**Bài tiếp theo:** [SwiftData nâng cao: Concurrency, Migration, CloudKit và Testing](swift-data-production.md)
