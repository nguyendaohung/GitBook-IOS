# SwiftData nâng cao: Concurrency, Migration, CloudKit và Testing

App đã release phải giữ dữ liệu khi schema đổi, import lớn không làm lag UI và xử lý sync/offline. Những vấn đề đó thuộc lớp persistence và data ownership, không phải lựa chọn property wrapper.

## Concurrency và ModelActor

ModelContext có isolation; mainContext thuộc MainActor. Không truyền trực tiếp @Model instance qua actor/context rồi mutate background. Truyền Sendable DTO, business ID hoặc PersistentIdentifier hợp lệ, fetch lại record ở context đích.

```swift
import Foundation
import SwiftData

struct FavoriteDTO: Sendable {
    let id: String
    let title: String
}

@ModelActor
actor FavoritesImporter {
    func importItems(_ incoming: [FavoriteDTO]) throws {
        do {
            for dto in incoming {
                let id = dto.id
                var descriptor = FetchDescriptor<Favorite>(
                    predicate: #Predicate { $0.remoteID == id }
                )
                descriptor.fetchLimit = 1

                if let existing = try modelContext.fetch(descriptor).first {
                    existing.title = dto.title
                } else {
                    modelContext.insert(Favorite(remoteID: id, title: dto.title))
                }
            }
            try modelContext.save()
        } catch {
            modelContext.rollback()
            throw error
        }
    }
}
```

@ModelActor tạo modelContainer, modelExecutor và modelContext cho actor. Actor serialize access qua executor, không cam kết luôn chạy trên background thread. Khởi tạo importer ở isolation phù hợp, profile main thread; giữ một instance cho writer scope.

```swift
func importFromAPI(container: ModelContainer,
                   items: [FavoriteDTO]) async throws {
    let importer = FavoritesImporter(modelContainer: container)
    try await importer.importItems(items)
}
```

Ví dụ caller async; production giữ importer lâu dài và tránh nhiều writer song song. ModelActor giải quyết isolation, không tự giải quyết logical race giữa nhiều contexts ghi cùng record. Khi background save, test SwiftUI/UIKit refresh trên OS target; fetch lại nếu cần.

### Import dữ liệu lớn

Fetch existing IDs theo batch, dictionary lookup thay N+1 fetch; validate/dedup DTO, save theo batch vừa phải, handle cancellation giữa batches. Sync revision/cursor chỉ cập nhật sau commit. Không ghi đè local-only fields khi refresh API. Tách network fetch (DTO) khỏi persistence write, không giữ transaction logic qua await tùy ý.

## Migration: VersionedSchema và SchemaMigrationPlan

Thêm optional/default attribute có thể automatic/lightweight khi tương thích; rename dùng originalName. Type/constraint/relationship thay đổi phức tạp có thể cần custom migration.

Ví dụ độc lập Note V1 → V2 thêm isArchived có default:

```swift
import Foundation
import SwiftData

enum NotesV1: VersionedSchema {
    static var versionIdentifier: Schema.Version { .init(1, 0, 0) }
    static var models: [any PersistentModel.Type] { [Note.self] }

    @Model
    final class Note {
        var title: String
        init(title: String) { self.title = title }
    }
}

enum NotesV2: VersionedSchema {
    static var versionIdentifier: Schema.Version { .init(2, 0, 0) }
    static var models: [any PersistentModel.Type] { [Note.self] }

    @Model
    final class Note {
        var title: String
        var isArchived: Bool = false

        init(title: String, isArchived: Bool = false) {
            self.title = title
            self.isArchived = isArchived
        }
    }
}

enum NotesMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [NotesV1.self, NotesV2.self]
    }
    static var stages: [MigrationStage] {
        [.lightweight(fromVersion: NotesV1.self, toVersion: NotesV2.self)]
    }
}

func makeNotesContainer() throws -> ModelContainer {
    let schema = Schema(versionedSchema: NotesV2.self)
    return try ModelContainer(for: schema, migrationPlan: NotesMigrationPlan.self)
}
```

Giữ model definition từng version đã ship, không chỉnh V1 tùy ý sau release. App mới dùng NotesV2.Note. MigrationStage.custom có willMigrate/didMigrate để cleanup/transform theo schema available ở từng phase; không giả định cả model cũ và mới cùng fetch được trong một phase. Migration phức tạp có thể cần intermediate schema.

### Core Data → SwiftData

Không tự ý mở mọi SQLite store Core Data bằng SwiftData dù có chung nền công nghệ. Kiểm tra entity/attribute/relationship mapping, model name, store configuration, version compatibility. Có thể thiết kế compatible migration theo tài liệu Apple hoặc export DTO từ Core Data rồi import vào store SwiftData mới. Backup, test upgrade và rollback trước release; tránh hai stack cùng ghi store tùy ý. Với target dưới iOS 17, giữ Core Data hoặc abstraction phù hợp.

### Test migration

Tạo disk store V1, insert data và save; đóng container V1, mở cùng store URL với schema V2 + plan. Assert count/IDs/title/relationship/default mới. Test mọi version được hỗ trợ, data duplicate/large dataset và failure. In-memory test không thay disk migration test. Không xóa store production để chữa migration fail.

## CloudKit, offline và performance

### CloudKit sync

SwiftData hỗ trợ iCloud/CloudKit khi container, entitlement/capability và schema tương thích. Sync eventual consistency, không bảo đảm tức thì. CloudKit-backed schema không dùng unique constraint như Favorite local-only; cần attributes default/optional và relationship tương thích. Test account, development/production schema, conflict/delete propagation nhiều thiết bị. Không coi CloudKit là backend REST hoặc authorization nghiệp vụ.

### Offline-first repository

```text
UI -> Repository -> local fetch -> render cached content
                   -> remote fetch DTO -> validate -> upsert -> render fresh
```

Local store có lastUpdated/version/cursor. Offline show cached content + stale status. Online merge theo remoteID và field ownership (giữ isPinned local). Offline mutation cần outbox event/idempotency key, retry theo server contract, conflict policy/revision. Không để UI gọi API và ghi model tại nhiều nơi.

### Performance

* Predicate/sort/limit, fetchCount khi chỉ cần count; tránh materialize cả graph.
* Pagination theo stable sort; offset có thể không ổn định nếu data đổi.
* Index cho query thường dùng trên OS hỗ trợ, benchmark write/storage trade-off.
* Tránh N+1, ảnh lớn trong UI/model, cache file hợp lý; không giữ toàn bộ binary trong RAM.
* Không tạo container/context trong body/cell, batch mutations/save hợp lý.
* Profile Instruments và disk/device thật; không khẳng định SwiftData nhanh hơn Core Data mặc định.

## Unit test với in-memory container

```swift
import XCTest
import SwiftData

final class FavoritesStoreTests: XCTestCase {
    @MainActor
    func testUpsertKeepsPinnedState() throws {
        let container = try makeContainer(inMemory: true)
        let store = FavoritesStore(context: container.mainContext)
        try store.upsert(id: "1", title: "Old")
        try store.togglePinned(id: "1")
        try store.upsert(id: "1", title: "New")

        let items = try store.all()
        XCTAssertEqual(items.count, 1)
        XCTAssertEqual(items.first?.title, "New")
        XCTAssertEqual(items.first?.isPinned, true)
    }

    @MainActor
    func testDelete() throws {
        let container = try makeContainer(inMemory: true)
        let store = FavoritesStore(context: container.mainContext)
        try store.upsert(id: "1", title: "Coffee")
        try store.delete(id: "1")
        XCTAssertTrue(try store.all().isEmpty)
    }
}
```

Test target dùng @testable import app module thực tế. Mỗi test container riêng, không dùng production store. Test cascade/nullify, validation, duplicate, save failure, DTO import và migration disk. In-memory không đại diện mọi behavior/performance disk store/CloudKit.

## Lỗi thường gặp

| Lỗi | Nguyên nhân / giải pháp |
| --- | --- |
| Không có dữ liệu khi mở app | Thiếu container, in-memory hoặc store URL khác; kiểm tra configuration |
| UI không cập nhật | UIKit chưa refresh, context khác, stale snapshot; kiểm tra ownership/query |
| Dữ liệu mất khi restart | Chưa save/save fail/in-memory; explicit save và handle error |
| Crash hoặc sai dữ liệu khi đổi thread | Model/context qua isolation boundary; DTO/ID + ModelActor |
| Duplicate server item | Thiếu stable ID/upsert policy; dedup trước import |
| Cancel editor vẫn thay đổi | @Bindable live edit/autosave; dùng draft state |
| Migration fail | Schema không tương thích; versioned schema, disk test |
| Query chậm/fail | Predicate không translate, fetch quá nhiều; test OS/profile |
| Xóa parent mất children | Cascade sai ownership; chọn delete rule đúng |
| CloudKit không sync | Entitlement/schema/account/config sai; kiểm tra requirements |

### Bài tập thực hành

1. Favorites SwiftUI add/edit/delete/search/pinned, kiểm tra persistence qua restart.
2. Cùng store xây UIKit UITableView, so sánh @Query và snapshot.
3. Category relationship, cascade/nullify và draft Save/Cancel.
4. Import 1.000 DTO qua ModelActor, dedup và giữ pinned; đo main-thread time/memory.
5. Note V1→V2, assert dữ liệu cũ; viết in-memory CRUD test và disk migration test.
6. Offline-first repository có local edits, server revision, retry/idempotency.

## Tài liệu tham khảo

* [SwiftData - Apple](https://developer.apple.com/documentation/swiftdata)
* [ModelContainer](https://developer.apple.com/documentation/swiftdata/modelcontainer)
* [ModelContext](https://developer.apple.com/documentation/swiftdata/modelcontext)
* [ModelActor](https://developer.apple.com/documentation/swiftdata/modelactor)
* [SchemaMigrationPlan](https://developer.apple.com/documentation/swiftdata/schemamigrationplan)
* [Preserving your app’s model data across launches](https://developer.apple.com/documentation/swiftdata/preserving-your-apps-model-data-across-launches)
* [Core Data](core-data.md) · [Realm](realm.md) · [SwiftUI](../ui-+-autolayout/swiftui.md)

## Kiểm tra kiến thức

**SwiftData khác Core Data ở bản chất?**

SwiftData dùng Swift macros, container/context và Observation trên nền persistence Apple; Core Data dùng NSManagedObject/schema/context queue, tooling/API trưởng thành. Chọn theo target, schema, migration.

**@Model là struct được không?**

Không, persistent model dùng class. DTO/domain value dùng struct Sendable.

**ModelContainer vs ModelContext?**

Container quản lý schema/store/config/migration; context fetch, track unsaved changes và save.

**@Query vs FetchDescriptor?**

@Query tích hợp SwiftUI và phản ánh thay đổi; FetchDescriptor mô tả query để context.fetch, caller quản lý kết quả/refresh.

**Có cần save sau mọi mutation?**

Main context có autosave nhưng explicit save khi cần durability/error handling, batch hợp lý.

**ModelActor có phải background thread?**

Không; isolation/executor, không cam kết thread. Dùng actor-owned context và DTO/ID.

**SwiftData dùng UIKit được không?**

Có. Inject context/container, fetch và render table/diffable snapshot; không cần SwiftUI.

**Refresh server không mất pinned local?**

Upsert theo remoteID, merge field ownership/revision, giữ local-only fields.

**SwiftData vs UserDefaults?**

SwiftData cho records/query/relationship/migration, UserDefaults settings nhỏ, Keychain secret.

**App Core Data có nên chuyển ngay?**

Không mặc định, xem deployment target, migration risk, feature/tooling và cost.

**Lightweight vs custom migration?**

Lightweight thay đổi tương thích; custom transform/cleanup phức tạp, versioned schema và migration tests.

**Unique attribute có đủ tránh conflict cloud/context?**

Không, uniqueness không thay business policy, CloudKit có schema constraints.

**Save/Cancel editor dùng @Bindable trực tiếp có an toàn?**

Live edit thay model và autosave có thể commit trước Cancel; dùng @State draft, validate rồi apply/save, rollback đúng scope.

**PersistentIdentifier có dùng thay remoteID?**

Không, identifier theo store, business ID dùng sync/backend và stable domain identity; temporary ID chưa persisted cần cẩn thận.

**Background import làm @Query không refresh như kỳ vọng?**

Test OS/context behavior, save writer, refresh/reconcile qua repository/UI state; không truyền @Model instance giữa actor.

**Test migration in-memory đủ không?**

Không, cần disk store version cũ, mở bằng schema mới, assert records/relationships/defaults; test failure/rollback.

## Bài thực hành

Test migration store V1 → V2 và import DTO trong ModelActor; đo UI và kiểm tra xung đột sync.

**Bài trước:** [SwiftData: CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md)

**Bài tiếp theo:** [Realm: Object Database, Query và Migration](realm.md)
