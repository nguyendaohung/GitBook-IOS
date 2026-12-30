# CallKit và Call Directory Extension

CallKit giúp tích hợp chức năng gọi VoIP vào giao diện cuộc gọi hệ thống. Call Directory Extension cho phép cung cấp danh sách số điện thoại nhận diện hoặc chặn theo cơ chế iOS. Hai tính năng này có nhiệm vụ khác nhau; cần hiểu ứng dụng chính, Extension và hệ điều hành xử lý phần nào.

## Cách hoạt động

Luồng Call Directory: main app fetch → validate/sort/dedup số → ghi snapshot versioned → system gọi extension khi reload → extension nạp entries → báo kết quả. CallKit VoIP là luồng khác với provider và transaction của app gọi điện. Không dùng extension để đọc toàn bộ cuộc gọi hệ thống.

## Các khái niệm và cách sử dụng

CallKit tích hợp trải nghiệm cuộc gọi với hệ thống. CXProvider/CXCallController dành cho quản lý VoIP call của app; CXCallDirectoryProvider là extension để cung cấp số nhận diện/chặn cho cuộc gọi hệ thống. Không phải quyền đọc call log, ghi âm hay intercept toàn bộ cuộc gọi.

### Cách hoạt động

1. Main app tải danh sách spam, chuẩn hóa số quốc tế thành CXCallDirectoryPhoneNumber (Int64, gồm country code, không ký tự +/space), sort tăng dần và loại trùng.
2. Lưu snapshot cho extension (ví dụ App Groups), ghi atomically, giữ version.
3. Kiểm tra extension enabled bằng CXCallDirectoryManager.getEnabledStatusForExtension; người dùng bật trong Settings; app không tự bật.
4. reloadExtension(withIdentifier:) yêu cầu system load; extension beginRequest(with:) cung cấp entries theo thứ tự tăng dần, gọi completeRequest.
5. System lưu/index và thực hiện matching khi có cuộc gọi. Call Directory truyền thống không gọi REST (kiểu thiết kế API theo tài nguyên) API (giao diện giao tiếp giữa các thành phần/hệ thống) mỗi lần ring. Live Caller ID Lookup là cơ chế khác, có yêu cầu hệ thống/backend (máy chủ cung cấp dữ liệu và nghiệp vụ) riêng, không suy ra từ CV.

```swift
import CallKit

final class CallDirectoryHandler: CXCallDirectoryProvider {
    override func beginRequest(with context: CXCallDirectoryExtensionContext) {
        // Ví dụ dữ liệu giả, đã sort và deduplicate.
        let entries: [(CXCallDirectoryPhoneNumber, String)] = [
            (12025550101, "Spam"),
            (12025550102, "Unknown business")
        ]
        if context.isIncremental {
            // Minh họa full refresh trong incremental context.
            context.removeAllIdentificationEntries()
            context.removeAllBlockingEntries()
        }
        for (number, label) in entries {
            context.addIdentificationEntry(
                withNextSequentialPhoneNumber: number, label: label
            )
        }
        context.completeRequest()
    }
}
```

Để block dùng addBlockingEntry(withNextSequentialPhoneNumber:). Production incremental có thể thêm/xóa diff đúng snapshot mà system đã load; nếu không biết version, reset khi incremental được phép. Xử lý error từ reload, extension context failure, không đánh dấu snapshot đã apply khi reload thất bại.

### Những điểm cần lưu ý khi triển khai

Extension là process riêng, giới hạn memory/time; stream đọc file đã sort nếu dataset lớn, không tải toàn bộ JSON (định dạng dữ liệu văn bản có cấu trúc) nhiều lần. Không làm network chậm trong beginRequest, không đoán hard limit entries. Test trên iPhone thật, bật/tắt extension, số khác format, update lỗi, mất mạng và dữ liệu trùng.

**Liên hệ:** Call ID – caller identification, blocking, local spam data.

[CallKit - Apple](https://developer.apple.com/documentation/callkit)

## Call Directory thực hành chi tiết

### Chuẩn hóa dữ liệu và kiểm tra thứ tự

Phone number cho Call Directory là Int64 digits gồm country code. Không chỉ xóa ký tự '+' rồi chặn mọi số: local number cần region và quy tắc numbering plan, dùng parser đáng tin cậy hoặc backend normalized E.164. Từ chối extension, malformed, overflow và country code không hợp lệ. Ví dụ input đã chuẩn hóa:

```swift
import CallKit

struct SpamEntry {
    let number: CXCallDirectoryPhoneNumber
    let label: String
}

func prepareEntries(_ entries: [SpamEntry]) -> [SpamEntry] {
    var unique: [CXCallDirectoryPhoneNumber: SpamEntry] = [:]
    for entry in entries where entry.number > 0 {
        unique[entry.number] = entry // policy: latest entry wins
    }
    return unique.values.sorted { $0.number < $1.number }
}
```

Dữ liệu cần validate trước khi extension load; duplicate label conflict (xung đột thay đổi) có policy rõ, danh sách block và identification có thể độc lập. Nếu full dataset rất lớn, sort/dedup tại backend/main app hoặc external merge (gộp lịch sử nhánh), extension đọc sequential record thay vì JSON decode toàn bộ. Snapshot manifest version/count/checksum, atomic replace, last-known-good.

### Main app reload flow

```swift
import CallKit

func reloadDirectory(identifier: String) {
    let manager = CXCallDirectoryManager.sharedInstance
    manager.getEnabledStatusForExtension(withIdentifier: identifier) { status, error in
        if let error {
            // Update UI/log sanitized error.
            print(error.localizedDescription)
            return
        }
        guard status == .enabled else {
            // Guide user to enable extension in Settings.
            return
        }
        manager.reloadExtension(withIdentifier: identifier) { error in
            // Handle error; only mark applied version after success.
            if let error { print(error.localizedDescription) }
        }
    }
}
```

Callback (hàm được gọi lại khi có sự kiện hoặc kết quả) UI chuyển main actor. Identifier là bundle identifier của extension, không phải main app. Reload có thể fail khi extension disabled, loading interrupted, entries sai thứ tự/trùng, resource limit. Không reload liên tục cho mỗi số; batch update, backoff (khoảng trì hoãn tăng có kiểm soát giữa các lần thử). Khi isIncremental false, system yêu cầu full list; true có thể remove/add diff, hoặc removeAll và rebuild. Không ghi applied version trước complete/reload success.

### So sánh CallKit, Call Directory, Live Caller ID

| API | Use case | Giới hạn |
| --- | --- | --- |
| CXProvider/CXCallController | VoIP call của app | Không đọc mọi cellular call |
| Call Directory | Offline/system lookup danh sách | Không callback app mỗi incoming call |
| Live Caller ID Lookup | Lookup caller identity theo cơ chế riêng | OS/backend/extension requirements, không giống REST tự do |
| IdentityLookup | SMS filtering | Không đọc toàn bộ Messages |

### Test và edge cases

Test device thật, enable/disable, country code, same number different format, empty list, duplicate/sort, reload khi app background (đang ở hậu cảnh), corrupt snapshot, low memory. Log version/count/error code, không log toàn bộ số người dùng. Test pure normalization/sort/diff bằng unit test (kiểm thử đơn vị logic). App extension (thành phần mở rộng của ứng dụng) có process/lifetime (khoảng thời gian tồn tại) riêng; không dùng shared singleton in-memory.

## Phân biệt chức năng cuộc gọi và danh sách lọc

CallKit cung cấp integration cuộc gọi VoIP với system UI; Call Directory extension cung cấp dữ liệu phone number để nhận diện/chặn theo API hệ thống. Main app tải và chuẩn hóa danh sách, lưu shared snapshot/version và yêu cầu reload, không nhận callback tùy ý mỗi cuộc gọi để query backend. iOS quản lý extension và người dùng bật quyền phù hợp.

## Kiểm tra kiến thức

### 1. Tại sao phải sort tăng dần?

Call Directory yêu cầu entries theo thứ tự số tăng dần và quy ước duy nhất/thích hợp. Nếu server trả unsorted hoặc duplicate, extension load có thể fail. Normalize số theo quy tắc nghiệp vụ, validate Int64 và sort/dedup trước khi ghi shared snapshot; kiểm tra lỗi reload thay vì báo đã block ngay.

### 2. Call Directory extension có thể nhận incoming phone number từng call để gọi API?

Không theo mô hình Call Directory truyền thống: extension cung cấp danh sách recognition/blocking cho hệ thống, không được xem mỗi cuộc gọi như callback realtime tùy ý. Phân biệt các API Live Caller ID có điều kiện OS/entitlement riêng. Main app quản lý danh sách, system thực thi theo cơ chế cho phép.

### 3. Vì sao incremental update nguy hiểm khi version lệch?

Incremental chỉ đúng nếu system đang giữ phiên bản base mà diff được tính từ đó. Nếu load trước fail hoặc dữ liệu thay đổi, add/remove có thể sai hoặc trùng. Lưu revision, kiểm tra isIncremental và quy ước, có đường full reload/snapshot khi cần; không giả định mọi reload thành công.

### Câu hỏi ôn tập bổ sung

**App có chặn mọi cuộc gọi theo logic tự định nghĩa real-time?**

Call Directory cung cấp list cho hệ thống; không nhận callback mọi incoming cellular call.

**Khi reload fail?**

Giữ snapshot last-known-good, ghi log đã redact, kiểm tra enabled status, sort/duplicate/resource, retry có giới hạn.

**Chặn số mới có hiệu lực ngay?**

Sau khi system load/reload list thành công, không bảo đảm tức thì khi app chỉ tải API.

**Số local 090... chuyển thành Int64 thế nào?**

Cần region/numbering plan normalize E.164, bỏ prefix quốc tế theo parser đáng tin, sort/dedup; không chỉ strip ký tự.

**Main app process còn sống mới extension chạy?**

Không, extension process/lifetime riêng do system quản lý; shared container snapshot, không singleton in-memory.

## Bài thực hành

- Tạo app + Call Directory target, App Group, fixture 3 số giả; reload và test lỗi duplicate. Không dùng số điện thoại cá nhân trong test fixture.
- Xây snapshot số đã sort/dedup, kiểm tra extension enabled/reload error; phân biệt CallKit với directory.

**Bài trước:** [Core Location, Permission và Map SDK](core-location.md)

**Bài tiếp theo:** [Message Filter Extension và App Groups](message-filter.md)
