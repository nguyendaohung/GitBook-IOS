# Realm: Object Database, Query và Migration

Realm (cơ sở dữ liệu đối tượng) là cơ sở dữ liệu đối tượng bên thứ ba cho phép lưu và truy vấn các model của ứng dụng. Nó hỗ trợ các giao dịch ghi và truy vấn có thể phản ánh thay đổi. Tuy nhiên, cách quản lý object và Thread (luồng thực thi) khác SwiftData/Core Data (framework quản lý object graph và persistence); hãy hiểu cách đọc, ghi và truyền dữ liệu trước khi chọn thư viện.

## Cách hoạt động

Object là schema (cấu trúc và quy tắc dữ liệu) model; Realm instance mở store; write transaction thay đổi dữ liệu; Results là truy vấn có thể cập nhật. Thao tác đọc/ghi cần tuân thủ lifecycle (vòng đời) và confinement của phiên bản SDK (bộ công cụ và thư viện phát triển). Khi truyền sang service khác, ưu tiên DTO (đối tượng truyền dữ liệu) hoặc primary key và query tại nơi đích.

## Các khái niệm và cách sử dụng

Realm là object database bên thứ ba, hỗ trợ query, relationship (quan hệ giữa các bản ghi) và reactive change notification. Khác Core Data, dùng model Object và transaction write của Realm.

```swift
import RealmSwift

final class Favorite: Object {
    @Persisted(primaryKey: true) var id: String
    @Persisted var title: String
}

func saveFavorite(id: String, title: String) throws {
    let realm = try Realm()
    try realm.write {
        let item = Favorite()
        item.id = id
        item.title = title
        realm.add(item, update: .modified)
    }
}
```

### Những điểm cần lưu ý khi triển khai

* Managed object (đối tượng thuộc context quản lý) và Realm instance có thread/actor confinement; truyền primary key, unmanaged value, frozen object hoặc ThreadSafeReference phù hợp version SDK.
* Write transaction có thể block nếu nhiều writer; batch hợp lý. Live Results tự cập nhật, giữ notification token và invalidate khi không cần.
* Schema version và migrationBlock; test upgrade với store cũ. Encryption key lưu Keychain (dịch vụ lưu credential an toàn của hệ thống), không ghi cố định.
* Realm local database không đồng nghĩa cloud sync; chọn giải pháp sync riêng và kiểm tra phiên bản SDK.

Realm là kiến thức nền trong GitBook; CV không ghi dự án nào dùng Realm.

## Realm CRUD và reactive query

```swift
import RealmSwift

func favoriteTitles(search: String) throws -> [String] {
    let realm = try Realm()
    let results = realm.objects(Favorite.self)
        .filter("title CONTAINS[c] %@", search)
        .sorted(byKeyPath: "title")
    return results.map(\.title)
}

func removeFavorite(id: String) throws {
    let realm = try Realm()
    guard let item = realm.object(ofType: Favorite.self, forPrimaryKey: id) else {
        return
    }
    try realm.write { realm.delete(item) }
}
```

Results là live collection, không phải array snapshot. Observe collection notification để nhận initial/update/error, giữ NotificationToken; invalidate khi màn hình không còn quan sát. Không giữ object đã bị delete; check isInvalidated khi cần. Transaction write atomic trong Realm, không mutate managed object ngoài write transaction.

### Migration và thread safety

```swift
var configuration = Realm.Configuration.defaultConfiguration
configuration.schemaVersion = 2
configuration.migrationBlock = { migration, oldVersion in
    if oldVersion < 2 {
        // Minh họa rename một field khi schema v2 đã đổi tên.
        migration.renameProperty(onType: "Favorite", from: "name", to: "title")
    }
}
Realm.Configuration.defaultConfiguration = configuration
```

Chỉ dùng rename nếu schema v1 thật sự có name và v2 có title; test file cũ trước release. ThreadSafeReference resolve một lần tại Realm đích; frozen object đọc snapshot, không mutate; thaw nếu phù hợp. Prefer chuyển primary key/value DTO qua concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) boundary.

## Đọc managed object theo phiên bản và thread

Realm object được quản lý có liên hệ với Realm instance và phiên bản đọc. Nó không giống value DTO tự do truyền qua queue. Write transaction bảo vệ mutation bền vững; live Results có thể phản ánh update. Khi UI cần giữ snapshot của danh sách, dùng frozen object/value mapping phù hợp, nhưng lưu ý vòng đời và retained version.

## Kiểm tra kiến thức

### 1. Có truyền object Realm qua background thread không?

Không truyền managed live object trực tiếp trái thread/actor quy ước. Dùng primary key rồi fetch Realm trên nơi nhận; hoặc ThreadSafeReference resolve theo hướng dẫn Realm, frozen object có quy tắc riêng. Với Swift concurrency, DTO Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency) giúp tách boundary. Không mặc định frozen object là mutable.

### 2. Realm Results là snapshot?

Results là collection query thường live và có thể tự update theo Realm version/thread phù hợp, không phải mảng value độc lập. Nếu cần kết quả cố định thời điểm, freeze hoặc map sang value DTO. Việc giữ frozen version lâu có thể giữ storage/version, quản lý vòng đời và đo memory.

### Câu hỏi ôn tập bổ sung

**Realm vs CoreData?**

Realm API object database trực tiếp; Core Data tích hợp hệ sinh thái Apple, context, object graph. Chọn theo migration, dependency, team và profiling.

**Realm nhanh hơn Core Data?**

Không mặc định. Benchmark khối lượng công việc, query/index, object graph, writes, migration, memory và dependency maintenance.

**Write transaction có mutate ngoài transaction?**

Managed object cần write transaction, atomic commit; batch và xử lý lỗi, tránh blocking main.

**Frozen object vs ThreadSafeReference?**

Frozen read-only snapshot, ThreadSafeReference resolve một lần tại Realm đích; cân nhắc primary key/DTO đơn giản hơn.

## Bài thực hành

- CRUD favorites, observe thay đổi, migration v1→v2, test duplicate primary key và background query.
- Tạo Favorite Object, chạy write/query rồi nâng schema; dùng stable ID tìm lại object ở boundary phù hợp.

**Bài trước:** [SwiftData nâng cao: Concurrency, Migration, CloudKit và Testing](swift-data-production.md)

**Phần tiếp theo:** [Phần 6. Thiết kế phần mềm và Architecture](../design-patterns-architecture/README.md)
