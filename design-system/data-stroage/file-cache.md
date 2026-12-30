# UserDefaults, FileManager, Cache và App Groups

Ví dụ ảnh preview có thể tái tải nên phù hợp cache; lựa chọn theme có thể lưu UserDefaults; dữ liệu extension cần chia sẻ qua App Groups. Shared container là nơi lưu dữ liệu, không phải bộ nhớ dùng chung giữa các process.

## Cơ chế hoạt động

Giả sử một preview ảnh cần dùng trong widget. Lưu ảnh/file metadata vào app group container nếu thực sự cần chia sẻ; widget đọc snapshot do app ghi atomically. Cache có thể bị xóa nên UI có fallback. UserDefaults phù hợp vài thiết lập nhỏ; không dùng để lưu token hay ảnh lớn.

## Các khái niệm cần nắm

* UserDefaults: setting nhỏ, không lưu secret hoặc file lớn.
* Documents: dữ liệu người dùng cần giữ; Application Support: dữ liệu app; Caches: dữ liệu tái tạo được, system có thể purge; temporaryDirectory: dữ liệu ngắn hạn.
* App Groups: shared container giữa targets có cùng entitlement; UserDefaults(suiteName:) cho setting nhỏ, FileManager.containerURL cho file.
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

Atomic write tránh đọc file đang ghi dở, nhưng không tự serialize nhiều writer/transaction nhiều file. Dùng một writer, versioned snapshot/checksum và coordination khi cần. Không hardcode group ID khác entitlement. Chọn file protection phù hợp lock screen và extension; hạn chế retention dữ liệu nhạy cảm.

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

App group ID phải đúng ở app và extension. Extension đọc snapshot đã hoàn tất; main app là single writer, atomic replace, validate schema/checksum. Không đồng bộ bằng UserDefaults.synchronize hoặc giả định notifications liên process luôn giao. File coordination/locking cần thiết nếu nhiều process write, không giữ lock qua network await.

Ví dụ ứng dụng App Group trong một Widget Extension có ở [WidgetKit, App Groups và App Intents](../ios-system-frameworks/widgetkit-app-intents.md).


## Kiểm tra kiến thức

**Cache mất khi nào?**

NSCache có thể evict khi pressure; Caches có thể bị system xóa; app phải tải lại được.

**App Groups và Keychain Access Groups khác nhau?**

File/settings chia sẻ qua App Groups; secret chia sẻ qua keychain entitlement riêng.

**UserDefaults có thread-safe không?**

Các API cơ bản thread-safe, nhưng read-modify-write nhiều bước không atomic; dùng actor/lock hoặc store phù hợp.

**Cache khác persistence?**

Cache có thể tái tạo, mất không làm mất dữ liệu nghiệp vụ; persistence phải có migration/backup/consistency.

**Atomic write có đảm bảo nhiều writers không conflict?**

Không, tránh partial file read; serialize writer/version/coordination cho multi-process/multi-file consistency.

**Documents vs Application Support vs Caches?**

Documents user data, Application Support app persistent data, Caches tái tạo có thể purge; chọn backup/protection theo purpose.

**Cache stampede là gì?**

Nhiều misses cùng key tạo duplicate network; single-flight/in-flight sharing và bounded cache, không giữ secret lâu.

## Bài thực hành

- Tạo image disk cache, TTL và size cap; test file mất/corrupt và concurrent read/write.
- Tạo file snapshot có version trong App Group, cập nhật atomically và kiểm tra khi file bị thiếu/corrupt; không đưa token vào container.

**Đề cương phần:** [Phần 5. Persistence và quản lý dữ liệu](README.md)

**Bài tiếp theo:** [Keychain, LocalAuthentication và vòng đời credential](keychain-access.md)
