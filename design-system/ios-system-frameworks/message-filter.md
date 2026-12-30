# Message Filter Extension và App Groups

Message Filter Extension cho phép ứng dụng cung cấp quy tắc phân loại tin nhắn đủ điều kiện theo cơ chế của iOS. Điều đó không nghĩa ứng dụng chính có quyền đọc toàn bộ hộp thư SMS. Bài học giải thích cách chia sẻ dữ liệu quy tắc, xử lý kết quả và bảo vệ quyền riêng tư của người dùng.

## Cách hoạt động

Hệ điều hành gửi ILMessageFilterQueryRequest tới extension, classifier sử dụng rule local (hoặc network deferral được hệ thống hỗ trợ), trả action phù hợp. Main app chỉ quản lý rule và UI cấu hình; có thể dùng App Group theo capability. Không giả định luôn được gọi với mọi message.

## Các khái niệm và cách sử dụng

IdentityLookup Message Filter Extension (ILMessageFilterExtension) phân loại tin nhắn từ unknown sender trong phạm vi hệ thống hỗ trợ. Không được đọc toàn bộ Messages database hay mọi iMessage; system quyết định query nào gửi đến extension. User phải bật filter trong Settings.

```swift
import IdentityLookup

final class MessageFilterExtension: ILMessageFilterExtension,
                                    ILMessageFilterQueryHandling {
    func handle(_ queryRequest: ILMessageFilterQueryRequest,
                context: ILMessageFilterExtensionContext,
                completion: @escaping (ILMessageFilterQueryResponse) -> Void) {
        let response = ILMessageFilterQueryResponse()
        let text = queryRequest.messageBody?.lowercased() ?? ""
        // Rule minh họa, không đủ cho spam classifier thực tế.
        response.action = text.contains("claim your prize") ? .junk : .none
        completion(response)
    }
}
```

### Cơ chế và bảo mật

* Query có sender/body (optional); action có none/allow/junk và category/subaction theo OS/API (giao diện giao tiếp giữa các thành phần/hệ thống). .none là không phân loại; hạn chế false positive, không tự xóa SMS.
* Nếu cần network classification, dùng deferQueryRequestToNetwork theo cơ chế hệ thống và cấu hình associated domain/server phù hợp; không giả định extension có network tự do.
* Main app và extension có sandbox (phạm vi dữ liệu/quyền riêng của app) riêng; App Groups (container dùng chung giữa các target được cấp quyền) shared container (xem [FileManager và App Groups](../data-stroage/file-cache.md)). Đọc versioned snapshot, atomic write (ghi thay thế file theo cách tránh đọc file dở dang), dữ liệu last-known-good; không chia sẻ object in-memory.
* Không gửi nội dung SMS hoặc số điện thoại vào analytics/log. Giảm dữ liệu gửi backend (máy chủ cung cấp dữ liệu và nghiệp vụ), giải thích privacy, xử lý fail-open/none khi không chắc.
* Test unknown sender/contact, SMS rỗng, nhiều ngôn ngữ, false positive, extension disabled, offline, snapshot corrupt. Completion đúng một lần.

**Liên hệ:** Call ID – SMS filtering và spam data.

[IdentityLookup - Apple](https://developer.apple.com/documentation/identitylookup)

## Message Filter: classifier và privacy

### Flow

```text
System nhận message đủ điều kiện -> Extension query sender/body
-> rule/model local -> allow/junk/none
-> nếu cần: system-mediated network deferral -> response -> completion
```

Không phải Notification Service Extension. SMS filter nhận message query do hệ thống cung cấp, không sửa/xóa tin nhắn hay xem lịch sử. Action .none khi không đủ bằng chứng. Hệ thống/OS quyết định supported category, kiểm tra API availability trước dùng.

```swift
enum MessageDecision {
    case allow, junk, unknown
}

struct MessageClassifier {
    let trustedSenders: Set<String>
    let blockedSenders: Set<String>

    func classify(sender: String?, body: String?) -> MessageDecision {
        guard let sender, !sender.isEmpty else { return .unknown }
        if trustedSenders.contains(sender) { return .allow }
        if blockedSenders.contains(sender) { return .junk }
        // Không block chỉ vì một từ chung như "payment".
        guard let body, !body.isEmpty else { return .unknown }
        return .unknown
    }
}
```

Pure classifier dễ unit test (kiểm thử đơn vị logic). Production normalize sender (có thể alpha sender ID), language/Unicode, rule precedence, version, false-positive cost. Không tự thu thập nội dung nhạy cảm; shared snapshot chỉ chứa rule cần thiết.

### App Group và network deferral

Bật App Groups ở hai target (đơn vị sản phẩm build), cùng group identifier; data file atomically ghi, extension validate schema/version và fallback (phương án dự phòng) nếu thiếu/corrupt. Extension không có quyền đọc UserDefaults (kho thiết lập nhỏ dạng key-value).standard của app. Nếu local chưa quyết định, ILMessageFilterExtensionContext.deferQueryRequestToNetwork cho system gửi query tới endpoint (địa chỉ hoặc thao tác API) đã cấu hình theo Apple, completion parse response/error, fallback .none. Không tự gọi URLSession (API Apple để thực hiện network transfer) gửi SMS tùy ý. Kiểm tra privacy disclosure và domain association theo OS.

## Classifier chạy trong extension được hệ thống cấp quyền

App không đọc toàn bộ SMS inbox. Message Filter Extension nhận query đủ điều kiện từ iOS; classifier có thể dùng rule local hoặc network deferral theo API. Kết quả là classification/action theo quy ước, không tùy ý gửi SMS ra ngoài. Shared App Group chỉ chứa dữ liệu rule cần thiết; test unknown, offline, false positive và người dùng consent/privacy.

## Kiểm tra kiến thức

### 1. App có thể tự bật SMS filter không?

Không tùy ý. User bật extension trong Settings theo cơ chế hệ thống. Main app có thể hướng dẫn trạng thái setup nhưng không tự cấp quyền hoặc đọc inbox. Extension chỉ nhận query thuộc phạm vi OS cho phép, không phải service chạy thường trực.

### 2. Network deferral có gửi SMS trực tiếp URLSession?

Message Filter có cơ chế deferral tới server được cấu hình theo quy ước IdentityLookup. Không coi extension như background (đang ở hậu cảnh) networking tự do và không gửi nội dung tin nhắn tùy ý. Thiết kế rule tối thiểu, timeout/fallback và quyền riêng tư theo tài liệu platform.

### 3. Rule spam false positive xử lý?

Classification sai có thể khiến tin hợp lệ bị đưa vào nhóm không mong muốn. Cần rule conservative, version, test sender/message các trường hợp ngoại lệ, fallback khi confidence thấp, hướng dẫn người dùng kiểm soát. Không lưu/log toàn bộ message để debug; dùng fixture ẩn danh hoặc synthetic.

### Câu hỏi ôn tập bổ sung

**Call Directory vs Message Filter?**

Một extension cung cấp số nhận diện/chặn call; extension kia phân loại từng message query.

**Có dùng UserDefaults.standard để chia sẻ giữa targets?**

Không; dùng suiteName với App Groups hoặc shared file.

**Filter spam và chặn sender có giống nhau?**

Filter phân loại message, không tự chặn mọi message hay xóa lịch sử.

**Offline khi rule không đủ?**

Fallback .none, không block nhầm; giữ snapshot last-known-good.

**Completion bị gọi hai lần?**

Vi phạm quy ước; thiết kế một đường hoàn tất duy nhất kể cả network error/timeout.

**Message Filter vs Notification Service Extension?**

IdentityLookup phân loại message đủ điều kiện; Notification Service sửa remote notification mutable-content, không đọc SMS.

## Bài thực hành

- Test classifier trusted/blocked/unknown, sender nil, Unicode, rule conflict; test extension disabled và snapshot corrupt trên device.
- Tạo fixture benign/spam/unknown, chạy classifier song song, kiểm tra không log nội dung nhạy cảm.

**Bài trước:** [CallKit và Call Directory Extension](callkit.md)

**Bài tiếp theo:** [Authentication và Security: từ Sign In tới phiên đăng nhập](authentication-security.md)
