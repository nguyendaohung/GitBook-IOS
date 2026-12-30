# UserDefaults, FileManager, Cache và App Groups

Một ứng dụng có nhiều loại dữ liệu cần lưu: cài đặt người dùng, hình ảnh đã tải, danh sách yêu thích và thông tin đăng nhập. Không phải tất cả đều phù hợp với UserDefaults (kho thiết lập nhỏ dạng key-value) hoặc cùng một thư mục. Bài này giúp chọn nơi lưu theo mục đích, độ nhạy và thời gian cần giữ dữ liệu.

## Cách hoạt động

Giả sử một preview ảnh cần dùng trong widget. Lưu ảnh/file metadata vào app group container nếu thực sự cần chia sẻ; widget đọc snapshot do app ghi atomically. Cache (bộ nhớ đệm) có thể bị xóa nên UI có fallback (phương án dự phòng). UserDefaults phù hợp vài thiết lập nhỏ; không dùng để lưu token hay ảnh lớn.

## Các khái niệm và cách sử dụng

* UserDefaults: setting nhỏ, không lưu secret hoặc file lớn.
* Documents: dữ liệu người dùng cần giữ; Application Support: dữ liệu app; Caches: dữ liệu tái tạo được, system có thể purge; temporaryDirectory: dữ liệu ngắn hạn.
* App Groups (container dùng chung giữa các target được cấp quyền): shared container giữa targets có cùng entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh); UserDefaults(suiteName:) cho setting nhỏ, FileManager.containerURL cho file.
* NSCache: memory cache có thể tự evict; disk cache cần TTL, size limit, invalidation và xử lý I/O ngoài main actor.

```swift
import Foundation

func writeSnapshot(_ data: Data, group: String) throws {
    guard let directory = FileManager.default.containerURL(
        forSecurityApplicationGroupIdentifier: group
    ) else {
        throw CocoaError(.fileNoSuchFile)
    }
    try data.write(to: directory.appendingPathComponent("snapshot.json"),
                   options: .atomic)
}
```

### Những điểm cần lưu ý khi triển khai

Atomic write (ghi thay thế file theo cách tránh đọc file dở dang) tránh đọc file đang ghi dở, nhưng không tự serialize nhiều writer/transaction nhiều file. Dùng một writer, versioned snapshot/checksum và coordination khi cần. Không ghi cố định group ID khác entitlement. Chọn file protection (cơ chế bảo vệ file theo trạng thái thiết bị) phù hợp lock (khóa đồng bộ) screen và extension; hạn chế retention dữ liệu nhạy cảm.

**Liên hệ:** Call ID chia sẻ spam snapshot, Watch Faces cache ảnh; cơ chế thực tế cần xác nhận với source dự án.

## File storage và cache thực tế

### Cache-aside

```swift
import Foundation

actor DataCache {
    private var entries: [String: (data: Data, expiry: Date)] = [:]

    func value(for key: String) -> Data? {
        guard let entry = entries[key], entry.expiry > Date() else {
            entries.removeValue(forKey: key)
            return nil
        }
        return entry.data
    }

    func insert(_ data: Data, for key: String, ttl: TimeInterval) {
        entries[key] = (data, Date().addingTimeInterval(ttl))
    }

    func removeAll() { entries.removeAll() }
}
```

Minh họa cache TTL, production cần count/size bound, LRU/NSCache, disk cache và dedup in-flight requests. Cache miss → fetch remote → validate → write cache → return; stale-while-revalidate có thể show dữ liệu cũ có label rồi refresh. Không cache token/PII vô thời hạn.

### FileManager: tạo thư mục, đọc và dọn dẹp

```swift
func cacheDirectory() throws -> URL {
    let fm = FileManager.default
    let root = try fm.url(for: .cachesDirectory, in: .userDomainMask,
                          appropriateFor: nil, create: true)
    let directory = root.appendingPathComponent("Thumbnails", isDirectory: true)
    try fm.createDirectory(at: directory, withIntermediateDirectories: true)
    return directory
}
```

Dùng hashed key/validated filename, không nối path từ input tùy ý (path traversal). Data.write(.atomic) ghi file tạm rồi replace; nếu ghi nhiều file cần manifest/version để consistency. Tính disk usage và xóa theo TTL/limit; Caches có thể bị purge bất kỳ lúc nào.

### Shared container và extension

App group ID phải đúng ở app và extension. Extension đọc snapshot đã hoàn tất; main app là single (trait một success hoặc failure khi kết thúc) writer, atomic replace, validate schema/checksum. Không đồng bộ bằng UserDefaults.synchronize hoặc giả định notifications liên process luôn giao. File coordination/locking cần thiết nếu nhiều process write, không giữ lock qua network await.

Ví dụ ứng dụng App Group trong một Widget Extension có ở [WidgetKit, App Groups và App Intents](../ios-system-frameworks/widgetkit-app-intents.md).

## Chọn nơi lưu theo vòng đời và độ nhạy

Hãy hỏi dữ liệu có thể tải lại được không, có phải bí mật không, cần chia sẻ target (đơn vị sản phẩm build) hay backup không. Favorite ID là dữ liệu nghiệp vụ phải persist/reconcile; thumbnail tải lại được nên cache; setting theme nhỏ phù hợp UserDefaults; access/refresh token (token yêu cầu access token mới) là credential (thông tin chứng thực) cần Keychain. App Group cung cấp container chung cho app/extension, nhưng không tự mã hóa và không thay thế transaction.

## Kiểm tra kiến thức

### 1. Cache khác persistence?

Cache là bản sao có thể tái tạo nhằm giảm latency/network; hệ điều hành hoặc app có thể dọn, cần fallback source. Persistence lưu dữ liệu cần tồn tại qua restart theo yêu cầu nghiệp vụ. Ví dụ thumbnail cache bị xóa có thể tải lại, nhưng local favorite chưa sync mất sẽ làm mất thao tác người dùng. Không lưu dữ liệu sole source ở Caches.

### 2. Atomic write có đảm bảo nhiều writers không conflict?

Không. Atomic write thường ghi file tạm rồi swap để reader không thấy file nửa chừng. Hai writer cùng đọc revision 1, sửa khác nhau rồi ghi atomic vẫn có thể mất update do last-writer-wins. Với app/extension chia sẻ state, chọn single writer, coordination/locking hoặc database transaction và conflict policy.

### 3. App Groups và Keychain Access Groups khác nhau?

App Groups là shared container cho file/defaults giữa targets được cấp entitlement. Keychain Access Groups cho targets phù hợp truy cập item Keychain theo access group; chúng có security quy ước riêng. Không lưu token ở shared defaults vì thuận tiện. Chỉ chia sẻ dữ liệu thật sự cần và cấu hình entitlement cho từng target.

### Câu hỏi ôn tập bổ sung

**Cache mất khi nào?**

Cache không phải dữ liệu được bảo đảm tồn tại. NSCache có thể evict khi memory pressure; thư mục Caches có thể bị hệ thống hoặc app dọn. Với Gallery, nếu thumbnail mất thì tải lại từ nguồn remote hoặc file gốc, không báo mất favorite. Nếu dữ liệu không tái tạo được, lưu persistent store theo policy.

**UserDefaults có thread-safe không?**

Các API đọc/ghi cơ bản có quy ước an toàn phù hợp, nhưng chuỗi đọc, sửa rồi ghi không atomic. Ví dụ hai task cùng đọc count bằng 5 rồi ghi 6 sẽ mất một increment. Dùng actor/lock hoặc datastore transaction bảo vệ toàn bộ thao tác; đừng lưu nghiệp vụ phức tạp trong preferences.

**Documents vs Application Support vs Caches?**

Documents dữ liệu người dùng, Application Support app persistent data, Caches tái tạo có thể purge; chọn backup/protection theo purpose.

**Cache stampede là gì?**

Nhiều bên gọi cùng miss một cache key rồi tạo nhiều request giống nhau, ví dụ 10 cell đồng thời download cùng URL. Share một in-flight task theo key, cho bên gọi chờ kết quả rồi cache theo TTL/size. Xử lý failure/cancellation và giới hạn concurrency, không giữ task hoàn tất vô thời hạn.

## Bài thực hành

- Tạo image disk cache, TTL và size cap; test file mất/corrupt và concurrent read/write.
- Tạo file snapshot có version trong App Group, cập nhật atomically và kiểm tra khi file bị thiếu/corrupt; không đưa token vào container.

**Đề cương phần:** [Phần 5. Persistence và quản lý dữ liệu](README.md)

**Bài trước:** [Keychain Access](keychain-access.md)

**Bài tiếp theo:** [SwiftData: Model, Container và Context](swift-data.md)
