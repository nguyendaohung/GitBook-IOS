# SwiftData: Model, Container và Context

Nếu deployment target hỗ trợ iOS 17+, SwiftData mô tả model bằng Swift macro và quản lý persistence qua container/context. Trước khi áp dụng @Query, hãy hiểu lifecycle dữ liệu, save và giới hạn giữa model persistent với DTO.

## Các khái niệm cần nắm

SwiftData là framework persistence của Apple, giới thiệu tại WWDC 2023 (iOS 17+, macOS 14+, watchOS 10+). SwiftData xây dựng trên nền tảng công nghệ Core Data, kết hợp Swift macro và Observation để mô tả model bằng Swift code. Một app SwiftData mới không cần tạo file .xcdatamodeld như cách dùng Core Data truyền thống.

SwiftData quản lý object graph, persistent storage, query, relationships và migration. Framework dùng được với SwiftUI, UIKit hoặc repository không phụ thuộc UI. Không phải database server, không thay REST API, không dùng thay Keychain để lưu secret.

### Khi nào sử dụng?

* App mới iOS 17+, local notes, favorites, offline catalog, dữ liệu nghiệp vụ có relationship.
* SwiftUI cần query tự cập nhật giao diện với ít boilerplate.
* UIKit iOS 17+ có thể dùng ModelContext trực tiếp, không cần chuyển UI sang SwiftUI.
* App Core Data production hoặc hỗ trợ iOS dưới 17: cân nhắc compatibility, migration, tooling và tính năng trước khi chuyển. Không migrate chỉ vì framework mới.
* Settings nhỏ: UserDefaults; token/password: Keychain; file/ảnh lớn: FileManager/cache, lưu metadata trong SwiftData khi phù hợp.

## So sánh SwiftData, Core Data và Realm

| Tiêu chí | SwiftData | Core Data | Realm |
| --- | --- | --- | --- |
| Model | Swift class + @Model | NSManagedObject | Object + @Persisted |
| Schema | Swift code, VersionedSchema | .xcdatamodeld hoặc programmatic model | Swift model, schemaVersion |
| Stack | ModelContainer | NSPersistentContainer | Realm configuration/instance |
| Unit of work | ModelContext | NSManagedObjectContext | Realm write transaction |
| Query | FetchDescriptor, #Predicate, @Query | NSFetchRequest, NSPredicate | Results, filter/query |
| Observation | @Query, Observation | NSFetchedResultsController, @FetchRequest | Live Results, notification token |
| Write | insert/delete/mutate + save/autosave | insert/delete/mutate + save | write transaction |
| Concurrency | ModelActor, context isolation | Context queue, perform | Thread/actor confinement tùy SDK |
| Migration | VersionedSchema, SchemaMigrationPlan | Versioned model, lightweight/custom | migrationBlock |
| Dependency | Apple framework | Apple framework | SDK bên thứ ba |
| iOS | 17+ | Hỗ trợ OS cũ hơn | Tùy phiên bản SDK |

Core Data có tooling, batch/merge/history APIs trưởng thành. SwiftData giảm boilerplate và tích hợp SwiftUI tốt nhưng không có đầy đủ mọi API tương đương Core Data trên iOS 17. Realm dùng object DB với live query/write transaction riêng. Không khẳng định framework nào luôn nhanh hơn: benchmark workload, dataset, memory và migration.

## Cơ chế hoạt động

```text
@Model class -> Schema -> ModelContainer -> persistent store
                              |
                         ModelContext
                   insert / fetch / delete / save
                              |
                   @Query / DTO / repository
                              |
                         SwiftUI / UIKit
```

* @Model: macro biến Swift class thành persistent model, tích hợp Observation; model là reference type, không phải struct.
* Schema: mô tả model, attributes, relationships.
* ModelContainer: quản lý schema, storage configuration và migration; thường giữ theo app/store scope, không tạo lại mỗi màn hình.
* ModelConfiguration: in-memory/on-disk, store URL, app group/CloudKit phù hợp. In-memory mất dữ liệu khi container kết thúc.
* ModelContext: fetch, insert, theo dõi mutation, delete, save, rollback. mainContext thuộc MainActor.
* FetchDescriptor<T>: predicate, sort, fetchLimit/fetchOffset. context.fetch trả kết quả để caller quản lý.
* @Query: property wrapper SwiftUI, fetch và phản ánh thay đổi của model; cần container/context trong environment.
* PersistentIdentifier: identity record trong store, khác business ID/remote ID.

Main context SwiftUI thường bật autosave. Autosave không cam kết mutation đã ghi disk ngay khi gán property; gọi try context.save() khi cần biết commit thành công. Context tạo thủ công phải quản lý save theo nhu cầu. Save local không đồng nghĩa server sync thành công.

## Học tiếp theo thứ tự

1. [CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md) – làm màn hình Favorites.
2. [Concurrency, Migration, CloudKit và Testing](swift-data-production.md) – phát triển an toàn sau release.

## Bài thực hành

Viết @Model Favorite, tạo ModelContainer/in-memory và thử insert/fetch/save rồi đọc bài CRUD.

**Bài trước:** [Core Data: Object Graph, Context và Persistence](core-data.md)

**Bài tiếp theo:** [SwiftData: CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md)
