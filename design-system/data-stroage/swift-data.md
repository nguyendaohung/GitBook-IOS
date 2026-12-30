# SwiftData: Model, Container và Context

SwiftData (framework lưu trữ dùng model Swift) là framework quản lý và lưu trữ dữ liệu của Apple sử dụng model khai báo bằng Swift, từ iOS 17. Ví dụ, chúng ta định nghĩa Favorite bằng @Model (macro khai báo model lưu trữ SwiftData) rồi dùng ModelContainer (thành phần quản lý schema và store SwiftData) và ModelContext (vùng làm việc theo dõi CRUD của SwiftData) để truy vấn, thêm hoặc sửa dữ liệu. Trước khi viết giao diện, cần hiểu nhiệm vụ của từng thành phần.

## Các khái niệm và cách sử dụng

SwiftData là framework persistence (lưu dữ liệu bền qua vòng đời tiến trình) của Apple, giới thiệu tại WWDC 2023 (iOS 17+, macOS 14+, watchOS 10+). SwiftData xây dựng trên nền tảng công nghệ Core Data (framework quản lý object graph và persistence), kết hợp Swift macro (cơ chế sinh hoặc biến đổi mã nguồn lúc biên dịch) và Observation (cơ chế quan sát thay đổi) để mô tả model bằng Swift code. Một app SwiftData mới không cần tạo file .xcdatamodeld như cách dùng Core Data truyền thống.

SwiftData quản lý object graph, persistent storage, query, relationships và migration (nâng cấp cấu trúc dữ liệu). Framework dùng được với SwiftUI (framework mô tả giao diện theo state), UIKit (framework giao diện truyền thống của iOS) hoặc repository (ranh giới truy xuất dữ liệu) không phụ thuộc UI. Không phải database server, không thay REST API, không dùng thay Keychain để lưu secret.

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

Core Data có tooling, batch/merge/history APIs trưởng thành. SwiftData giảm boilerplate và tích hợp SwiftUI tốt nhưng không có đầy đủ mọi API tương đương Core Data trên iOS 17. Realm dùng object DB với live query/write transaction riêng. Không khẳng định framework nào luôn nhanh hơn: benchmark khối lượng công việc, dataset, memory và migration.

## Cách hoạt động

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
* FetchDescriptor<T>: predicate, sort, fetchLimit/fetchOffset. context.fetch trả kết quả để bên gọi quản lý.
* @Query: property wrapper SwiftUI, fetch và phản ánh thay đổi của model; cần container/context trong environment.
* PersistentIdentifier: identity record trong store, khác business ID/remote ID.

Main context SwiftUI thường bật autosave. Autosave không cam kết mutation đã ghi disk ngay khi gán property; gọi try context.save() khi cần biết commit thành công. Context tạo thủ công phải quản lý save theo nhu cầu. Save local không đồng nghĩa server sync thành công.

## Học tiếp theo thứ tự

1. [CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md) – làm màn hình Favorites.
2. [Concurrency, Migration, CloudKit và Testing](swift-data-production.md) – phát triển an toàn sau release.

## Model, container và context phối hợp ra sao

SwiftData dùng @Model khai báo persistent reference model; ModelContainer xác định schema và storage configuration; ModelContext fetch, insert, delete, theo dõi thay đổi và save. Nếu UI giữ model đã fetch, mutation xảy ra trên context đó; observer có thể phản ánh ngay trước khi dữ liệu đã ghi bền. Hãy tách DTO server và persistent entity để mapping, migration và offline ownership rõ ràng.

## Kiểm tra kiến thức

### 1. ModelContainer và ModelContext khác nhau thế nào?

Container quản lý schema, persistent store và configuration chung. Context là đơn vị công việc dùng container để fetch và track mutation; nhiều context có thể cùng container nhưng pending state khác nhau. Đối với SwiftUI, .modelContainer cấp environment context; không tạo container mới mỗi lần body chạy.

### 2. @Model có dùng struct được không?

Persistent model khai báo @Model là class theo quy ước SwiftData. Dữ liệu domain/DTO không bắt buộc persistent nên struct là lựa chọn tốt nếu muốn value semantics và Sendable phù hợp. Không biến mọi model API thành @Model; map để giữ persistence schema độc lập.

### 3. Khi nào dùng SwiftData thay UserDefaults hoặc Core Data?

SwiftData phù hợp records/relationships/query trên deployment target hỗ trợ; UserDefaults chỉ preference nhỏ; Keychain dành credential. Core Data có tooling, deployment compatibility và migration trưởng thành; nếu dự án đã có store lớn, đánh giá chi phí chuyển và test dữ liệu cũ. Chọn theo yêu cầu, không vì framework mới hơn.

## Bài thực hành

Viết @Model Favorite, tạo ModelContainer/in-memory và thử insert/fetch/save rồi đọc bài CRUD.

**Bài trước:** [UserDefaults, FileManager, Cache và App Groups](file-cache.md)

**Bài tiếp theo:** [SwiftData: CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md)
