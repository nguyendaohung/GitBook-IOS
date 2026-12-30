# Core Data: Object Graph, Context và Persistence

Core Data (framework quản lý object graph và persistence) là framework của Apple giúp quản lý các đối tượng, mối quan hệ và thay đổi của dữ liệu, đồng thời có thể lưu chúng bền vững. Ví dụ, ứng dụng lưu danh sách mặt đồng hồ yêu thích để mở lại khi không có mạng. Chúng ta sẽ xem Model, Context và Persistent Store (kho dữ liệu bền vững) phối hợp như thế nào.

## Cách hoạt động

Hãy hình dung Model → Container → Context → Persistent Store. Context là unit of work; insert/update chỉ thay object graph trong context cho đến khi save phù hợp. Fetch/query đọc qua context; sau background (đang ở hậu cảnh) save, UI context cần merge (gộp lịch sử nhánh) hoặc refresh theo policy. Không đưa managed object (đối tượng thuộc context quản lý) sang thread (luồng thực thi) khác tùy tiện.

## Các khái niệm và cách sử dụng

Core Data là framework quản lý object graph và persistence (lưu dữ liệu bền qua vòng đời tiến trình), không chỉ là SQLite wrapper. NSPersistentContainer dựng stack gồm managed object model, persistent store coordinator (đối tượng điều phối điều hướng) và context.

* NSManagedObject: object thuộc context, faulting (trì hoãn tải dữ liệu object đến khi truy cập) tải thuộc tính khi cần.
* NSManagedObjectContext: unit of work, track change, save/rollback (hoàn tác thay đổi chưa commit theo phạm vi).
* NSFetchRequest: predicate, sort descriptor, fetchBatchSize.
* NSFetchedResultsController: theo dõi thay đổi để cập nhật UITableView/UICollectionView.
* Migration (nâng cấp cấu trúc dữ liệu): lightweight nếu model thay đổi tương thích; mapping/custom migration cho thay đổi phức tạp. Test migration từ dữ liệu phiên bản cũ.

### Ví dụ concurrency

```swift
import CoreData

func importPlaces(container: NSPersistentContainer, names: [String]) {
    container.performBackgroundTask { context in
        do {
            for name in names {
                let place = NSEntityDescription.insertNewObject(
                    forEntityName: "Place", into: context
                )
                place.setValue(name, forKey: "name")
            }
            try context.save()
        } catch {
            context.rollback()
            // Báo lỗi cho caller / logging.
        }
    }
}
```

Ví dụ cần model Place và attribute name trong .xcdatamodeld. Sau loadPersistentStores, cấu hình viewContext.automaticallyMergesChangesFromParent = true nếu phù hợp; đặt mergePolicy theo nghiệp vụ.

### Những điểm cần lưu ý khi triển khai

* Main queue context chỉ trên queue của nó; private queue context dùng perform/performAndWait. Không truyền NSManagedObject giữa queue; truyền objectID (permanent ID nếu cần), DTO/value rồi fetch lại.
* Batch insert/delete nhanh nhưng thay đổi có thể không tự merge vào context đang giữ object; merge object IDs hoặc refresh.
* Fetch batch, predicate/index hợp lý, tránh N+1 relationship (quan hệ giữa các bản ghi) fault; đo bằng Instruments/SQL debug khi phát triển.
* Dữ liệu cache có version, TTL, migration và chính sách dọn dẹp. Save fail phải rollback/retry phù hợp; không xóa store production để chữa lỗi migration.

**Liên hệ:** Map4D cache địa chỉ/dữ liệu địa lý; ví dụ là kiến trúc tham khảo, không xác nhận schema dự án.

## Core Data chuyên sâu

### Khởi tạo stack và CRUD

```swift
import CoreData

final class Persistence {
    let container: NSPersistentContainer

    init(inMemory: Bool = false) {
        container = NSPersistentContainer(name: "AppModel")
        if inMemory {
            container.persistentStoreDescriptions.first?.type = NSInMemoryStoreType
        }
    }

    func load(completion: @escaping (Error?) -> Void) {
        container.loadPersistentStores { _, error in
            let context = self.container.viewContext
            context.perform {
                if error == nil {
                    context.automaticallyMergesChangesFromParent = true
                }
                completion(error)
            }
        }
    }
}
```

AppModel là .xcdatamodeld chứa entity Place với name/id. Chỉ dùng context sau khi loadPersistentStores thành công; lỗi load/migration phải báo recovery, không tự xóa DB. Ví dụ đọc trên queue context:

```swift
func placeNames(context: NSManagedObjectContext, search: String)
    async throws -> [String] {
    try await context.perform {
        let request = NSFetchRequest<NSManagedObject>(entityName: "Place")
        request.predicate = NSPredicate(format: "name CONTAINS[cd] %@", search)
        request.sortDescriptors = [NSSortDescriptor(key: "name", ascending: true)]
        request.fetchBatchSize = 50
        return try context.fetch(request).compactMap {
            $0.value(forKey: "name") as? String
        }
    }
}
```

Predicate parameterized tránh format injection; DTO String trả qua queue boundary an toàn hơn managed object. Với update/delete, fetch theo id, mutate context, save; rollback khi lỗi. Fetch batch size giảm materialization, không đồng nghĩa pagination; dùng fetchLimit/cursor phù hợp.

### Relationships, faulting và migration

* To-one/to-many relationship, inverse giúp graph nhất quán; delete rule nullify/cascade/deny/no action. Cascade dùng cẩn thận nếu object được share.
* Fault lazy load thuộc tính/relationship; truy cập hàng nghìn relationship có thể N+1. Prefetch relationshipKeyPaths khi phù hợp.
* Unique constraint + merge policy để dedup import; merge policy không thay nghiệp vụ conflict resolution.
* Lightweight migration cho thay đổi model tương thích (thêm optional/default, rename với renamingIdentifier); test store từ version cũ. Thay data type/relationship phức tạp có thể cần mapping/custom.
* Parent-child context save child chỉ đẩy thay đổi lên parent; parent phải save tới persistent store. Background context từ container thường save tới store; viewContext merge.

### So sánh Core Data, Realm, SQLite, UserDefaults

| Công nghệ | Dữ liệu | Chọn khi |
| --- | --- | --- |
| Core Data | Object graph, relations | Native iOS, persistence phức tạp, context |
| Realm | Object DB, live query | Đội dùng Realm, transaction API |
| SQLite | SQL rows/query | Cần kiểm soát SQL/index trực tiếp |
| UserDefaults | Key/value nhỏ | Settings, không phải database |

### SwiftData và Core Data

SwiftData (iOS 17+) là lựa chọn Swift-native persistence với @Model, ModelContainer, ModelContext và @Query. Core Data vẫn phù hợp app hỗ trợ OS cũ hoặc cần API/tooling hiện có. Xem [SwiftData](swift-data.md) để so sánh CRUD, UIKit/SwiftUI, ModelActor và migration; không migrate production store khi chưa kiểm tra schema/dữ liệu thực tế.

## Context là vùng làm việc, store là nơi dữ liệu bền vững

Core Data là object graph management và persistence framework, không chỉ một lớp SQL wrapper. Context theo dõi object, pending mutation và relationships. Save context ghi tới parent/store theo cấu hình; view context cần merge thay đổi từ background writer. Không chia sẻ NSManagedObject qua queue khác; dùng objectID đã permanent hoặc DTO rồi fetch trên context đích.

## Kiểm tra kiến thức

### 1. Vì sao crash khi dùng NSManagedObject qua thread khác?

Managed object thuộc context có queue confinement. Property có thể kích hoạt fault hoặc truy cập state context; đọc/ghi ngoài queue phá quy ước. Làm việc qua context.perform/performBackgroundTask; truyền NSManagedObjectID phù hợp hoặc value DTO, fetch trong context nhận. Không chỉ thêm DispatchQueue.main.async ở cuối nếu đã truy cập object sai queue ở trước.

### 2. NSManagedObjectContext save child có ghi disk ngay?

Không nếu child context có parent. Save child đẩy pending changes sang parent; parent cần save tiếp tới persistent store để dữ liệu bền vững. Với context kết nối trực tiếp coordinator/store, save ghi theo quy ước store. Thiết kế Save/Cancel và xử lý lỗi theo chuỗi thực tế, không báo thành công trước durability cần thiết.

### 3. Faulting và fetchBatchSize khác pagination?

Faulting trì hoãn tải field/relationship đến lúc cần; fetchBatchSize hỗ trợ materialize kết quả theo batch trong fetch. Pagination nghiệp vụ giới hạn tập item lấy theo cursor/offset và yêu cầu load thêm. Batch fetch không thay thế cache policy hoặc server paging; đo query, relationship traversal và memory.

### Câu hỏi ôn tập bổ sung

**CoreData vs SQLite?**

SQLite là engine quan hệ/query và lưu file database. Core Data quản lý object graph, change tracking, relationship, context và migration, có thể dùng SQLite làm persistent store. Nếu cần SQL trực tiếp/schema đặc thù chọn SQLite wrapper; nếu nhiều model quan hệ và Apple integration chọn theo bài toán, không coi chúng cùng một tầng.

**Tại sao objectID temporary?**

Managed object mới insert chưa có ID ổn định được cấp từ persistent store. Save hoặc obtainPermanentIDs(for:) trong context phù hợp trước khi dùng ID làm reference cross-context. Không nhầm NSManagedObjectID với remote định danh nghiệp vụ; đồng bộ server cần ID theo quy ước backend.

**Batch delete không cập nhật UI?**

Batch delete thao tác trực tiếp store, bỏ qua vòng đời object trong context, nên object đã fetch trong view context có thể còn stale. Yêu cầu object IDs nếu phù hợp rồi merge changes hoặc refresh/reset context đúng phạm vi. Test relationship và UI, không reset context có pending change cần giữ.

**Merge policy có giải quyết business conflict?**

Merge policy xử lý conflict ở mức context/store theo object/property. Nhưng nó không biết pinned là local-owned hay title do server quyết định, cũng không thực thi idempotency. Repository/backend cần field ownership, revision và chính sách giải quyết xung đột rõ.

**Khi migration fail có nên xóa store?**

Không nếu store có dữ liệu người dùng hoặc local edits chưa sync. Lưu/khôi phục backup theo policy, báo lỗi có context đã redact và cung cấp recovery phù hợp. Test migration từ bản store cũ. Chỉ cân nhắc xóa cache tái tạo được khi có chính sách xác định và không mất dữ liệu nghiệp vụ.

## Bài thực hành

- Tạo Place model, import background 100 records, fetch sorted/search, test in-memory và migration từ model v1.
- Tạo model Favorite có ID, insert/fetch/update/delete trong context; truyền objectID giữa hai context, test save và migration.

**Bài trước:** [Keychain, LocalAuthentication và vòng đời credential](keychain-access.md)

**Bài tiếp theo:** [SwiftData: Model, Container và Context](swift-data.md)
