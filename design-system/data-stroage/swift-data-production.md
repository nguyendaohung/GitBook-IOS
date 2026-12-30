# SwiftData nâng cao: Concurrency, Migration, CloudKit và Testing

Khi ứng dụng đã phát hành, dữ liệu thật của người dùng phải tiếp tục hoạt động qua các bản cập nhật. Ví dụ, thêm một thuộc tính vào Favorite hoặc đồng bộ hàng nghìn bản ghi từ server không được làm mất các lựa chọn cũ hay khiến giao diện đứng lại. Bài này tập trung vào Migration (nâng cấp cấu trúc dữ liệu), Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian), CloudKit và kiểm thử.

## Concurrency và ModelActor

ModelContext (vùng làm việc theo dõi CRUD của SwiftData) có isolation; mainContext thuộc MainActor (actor dùng cho state và công việc UI). Không truyền trực tiếp @Model (macro khai báo model lưu trữ SwiftData) instance qua actor/context rồi mutate background (đang ở hậu cảnh). Truyền Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency) DTO (đối tượng truyền dữ liệu), định danh nghiệp vụ hoặc PersistentIdentifier hợp lệ, fetch lại record ở context đích.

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

@ModelActor tạo modelContainer (thành phần quản lý schema và store SwiftData), modelExecutor và modelContext cho actor. Actor serialize access qua executor (cơ chế lập lịch thực thi task), không cam kết luôn chạy trên background thread (luồng thực thi). Khởi tạo importer ở isolation phù hợp, profile main thread; giữ một instance cho writer scope.

```swift
func importFromAPI(container: ModelContainer,
                   items: [FavoriteDTO]) async throws {
    let importer = FavoritesImporter(modelContainer: container)
    try await importer.importItems(items)
}
```

Ví dụ bên gọi async; production giữ importer lâu dài và tránh nhiều writer song song. ModelActor (actor có context SwiftData được cô lập) giải quyết isolation, không tự giải quyết logical race giữa nhiều contexts ghi cùng record. Khi background save, test SwiftUI/UIKit (framework giao diện truyền thống của iOS) refresh trên OS target (đơn vị sản phẩm build); fetch lại nếu cần.

### Import dữ liệu lớn

Fetch existing IDs theo batch, dictionary lookup thay N+1 fetch; validate/dedup DTO, save theo batch vừa phải, handle cancellation (yêu cầu hủy tác vụ) giữa batches. Sync revision/cursor chỉ cập nhật sau commit. Không ghi đè local-only fields khi refresh API. Tách network fetch (DTO) khỏi persistence write, không giữ transaction logic qua await tùy ý.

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

Local store có lastUpdated/version/cursor. Offline show cached content + stale status. Online merge theo remoteID và field ownership (giữ isPinned local). Offline mutation cần outbox event/idempotency key, retry theo server quy ước, conflict policy/revision. Không để UI gọi API và ghi model tại nhiều nơi.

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


## Tài liệu tham khảo

* [SwiftData - Apple](https://developer.apple.com/documentation/swiftdata)
* [ModelContainer](https://developer.apple.com/documentation/swiftdata/modelcontainer)
* [ModelContext](https://developer.apple.com/documentation/swiftdata/modelcontext)
* [ModelActor](https://developer.apple.com/documentation/swiftdata/modelactor)
* [SchemaMigrationPlan](https://developer.apple.com/documentation/swiftdata/schemamigrationplan)
* [Preserving your app’s model data across launches](https://developer.apple.com/documentation/swiftdata/preserving-your-apps-model-data-across-launches)
* [Core Data](core-data.md) · [Realm](realm.md) · [SwiftUI](../ui-+-autolayout/swiftui.md)

Các khái niệm ModelContainer/ModelContext, @Model, @Query và CRUD được giải thích tại [SwiftData nhập môn](swift-data.md) và [SwiftData CRUD](swift-data-crud.md). Phần này tập trung vào concurrency, sync, migration và production.

## Đưa database vào production mà không mất dữ liệu

ModelActor bảo vệ context của nó theo isolation; operation lớn nên trả value DTO/ID, không trả managed reference cho UI qua actor boundary. Migration mở store bằng schema mới; nếu test chỉ tạo in-memory container với schema mới thì chưa kiểm tra mở store cũ. Sync server cần phân loại field local-owned (pinned) và server-owned (title/catalog) thay vì overwrite toàn bộ record.

## Kiểm tra kiến thức

### 1. ModelActor có phải background thread?

Không cam kết thread cụ thể. ModelActor cung cấp actor isolation và model executor/context; nơi tạo executor và API sử dụng ảnh hưởng scheduling. Không truyền @Model giữa actor và UI; dùng Sendable DTO hoặc persistent ID phù hợp, refetch trong context đích. Profile import để xác nhận main không bị block.

### 2. Refresh server không mất pinned local?

Match record bằng stable remote ID; xác định title/catalog do server quản lý, pinned do user/local quản lý hoặc sync policy riêng. Upsert chỉ thay field server-owned, giữ local edit/pending action và revision. Nếu conflict đa thiết bị, backend cần version/merge quy ước. Không delete-all rồi insert lại tùy ý.

### 3. Test migration in-memory đủ không?

Không. In-memory test tốt cho logic CRUD/sort, nhưng cần tạo fixture file store bằng schema V1, đóng rồi mở bằng schema V2, chạy migration và kiểm tra ID, relationships/defaults. Thêm test dữ liệu lớn và failure path. Không xóa store production khi migration fail nếu dữ liệu người dùng còn giá trị.

### Câu hỏi ôn tập bổ sung

**App Core Data có nên chuyển ngay?**

Không mặc định, xem deployment target, migration risk, feature/tooling và cost.

**Lightweight vs custom migration?**

Lightweight thay đổi tương thích; custom transform/cleanup phức tạp, versioned schema và migration tests.

**Unique attribute có đủ tránh conflict cloud/context?**

Không, uniqueness không thay business policy, CloudKit có schema constraints.

**Save/Cancel editor dùng @Bindable trực tiếp có an toàn?**

Live edit thay model và autosave có thể commit trước Cancel; dùng @State draft, validate rồi apply/save, rollback đúng scope.

**PersistentIdentifier có dùng thay remoteID?**

Không, identifier theo store, định danh nghiệp vụ dùng sync/backend và stable domain identity; temporary ID chưa persisted cần cẩn thận.

**Background import làm @Query không refresh như kỳ vọng?**

Test OS/context behavior, save writer, refresh/reconcile qua repository/UI state; không truyền @Model instance giữa actor.

## Bài thực hành

1. Favorites SwiftUI add/edit/delete/search/pinned, kiểm tra persistence qua restart.
2. Cùng store xây UIKit UITableView, so sánh @Query và snapshot.
3. Category relationship, cascade/nullify và draft Save/Cancel.
4. Import 1.000 DTO qua ModelActor, dedup và giữ pinned; đo main-thread time/memory.
5. Note V1→V2, assert dữ liệu cũ; viết in-memory CRUD test và disk migration test.
6. Offline-first repository có local edits, server revision, retry/idempotency.

Test migration store V1 → V2 và import DTO trong ModelActor; đo UI và kiểm tra xung đột sync.

**Bài trước:** [SwiftData: CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md)

**Bài tiếp theo:** [😄 RxSwift + MVVM + Clean Architure](../rxswift-+-mvvm-+-clean-architure.md)
