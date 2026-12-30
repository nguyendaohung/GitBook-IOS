# Keychain, LocalAuthentication và vòng đời credential

Keychain (dịch vụ lưu credential an toàn của hệ thống) là dịch vụ của hệ điều hành dùng để lưu thông tin xác thực như token hoặc khóa phù hợp với chính sách bảo mật. LocalAuthentication (framework xác thực người dùng tại thiết bị) hỗ trợ Face ID, Touch ID và passcode theo quyền. Hai công cụ thường phối hợp để người dùng đăng nhập tiện hơn, nhưng Face ID không thay cho việc máy chủ kiểm tra tài khoản.

## Cách hoạt động

Luồng thường gặp: app nhận credential (thông tin chứng thực) sau backend (máy chủ cung cấp dữ liệu và nghiệp vụ) login, lưu credential cần thiết vào Keychain với access control (kiểm soát phạm vi truy cập) phù hợp khi feature yêu cầu, khi mở lại đọc credential rồi kiểm tra/refresh với hệ thống xác thực. Trạng thái biometric (xác thực sinh trắc học) không chứng minh người dùng có quyền nghiệp vụ; backend vẫn xác minh session. Logout xóa local credential và thực hiện revocation (thu hồi hiệu lực) theo quy ước.

## Các khái niệm và cách sử dụng

Keychain Services lưu credential/token dưới cơ chế bảo vệ hệ thống. UserDefaults (kho thiết lập nhỏ dạng key-value) không dùng cho password/access token (token gọi API được bảo vệ). Keychain access group cần entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh) để chia sẻ giữa app/extension; khác App Groups (container dùng chung giữa các target được cấp quyền) dùng shared container.

```swift
import Foundation
import Security

enum KeychainError: Error {
    case status(OSStatus)
}

func saveToken(_ token: Data, account: String) throws {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.auth",
        kSecAttrAccount as String: account
    ]
    let attributes = [kSecValueData as String: token]
    let status = SecItemUpdate(query as CFDictionary, attributes as CFDictionary)
    if status == errSecItemNotFound {
        var item = query
        item[kSecValueData as String] = token
        item[kSecAttrAccessible as String] = kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        let result = SecItemAdd(item as CFDictionary, nil)
        guard result == errSecSuccess else { throw KeychainError.status(result) }
    } else if status != errSecSuccess {
        throw KeychainError.status(status)
    }
}
```

Đọc bằng SecItemCopyMatching với kSecReturnData, xóa SecItemDelete khi logout. Xử lý errSecItemNotFound, errSecInteractionNotAllowed và duplicate do concurrent writes; serialize nếu cần. Chọn accessibility (khả năng tiếp cận của người dùng) theo yêu cầu background/locked device, không tự giảm bảo mật.

### Face ID

LocalAuthentication (LAContext) xác thực người dùng cục bộ, không gửi dữ liệu Face ID lên server. Có thể bảo vệ keychain item bằng SecAccessControl (userPresence/biometryCurrentSet tùy yêu cầu). Server vẫn kiểm tra token/session; không lưu mật khẩu chỉ để đăng nhập lại.

**Liên hệ:** DaPass social login, REST API authentication.

## Đọc, xóa token và chọn accessibility

```swift
import Foundation
import Security

func readToken(account: String) throws -> Data? {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.auth",
        kSecAttrAccount as String: account,
        kSecReturnData as String: true,
        kSecMatchLimit as String: kSecMatchLimitOne
    ]
    var result: CFTypeRef?
    let status = SecItemCopyMatching(query as CFDictionary, &result)
    if status == errSecItemNotFound { return nil }
    guard status == errSecSuccess else { throw KeychainError.status(status) }
    return result as? Data
}

func deleteToken(account: String) throws {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.auth",
        kSecAttrAccount as String: account
    ]
    let status = SecItemDelete(query as CFDictionary)
    guard status == errSecSuccess || status == errSecItemNotFound else {
        throw KeychainError.status(status)
    }
}
```

Service/account cùng định danh với saveToken ở trên. Không dùng query quá rộng khi delete. Khi logout, revoke session server, clear in-memory credential và keychain; hủy refresh đang chạy để token cũ không xuất hiện lại.

| Accessibility | Ý nghĩa |
| --- | --- |
| WhenUnlocked | Đọc khi thiết bị unlocked |
| AfterFirstUnlock | Sau lần unlock đầu tiên sau boot, phù hợp background khi cần |
| ThisDeviceOnly | Không migrate sang thiết bị khác qua backup |
| WhenPasscodeSetThisDeviceOnly | Yêu cầu passcode; item mất khả dụng khi passcode bị gỡ |

### Face ID vs Keychain

```swift
import LocalAuthentication

func authenticate() async throws -> Bool {
    let context = LAContext()
    var error: NSError?
    guard context.canEvaluatePolicy(.deviceOwnerAuthentication, error: &error) else {
        return false
    }
    return try await context.evaluatePolicy(
        .deviceOwnerAuthentication,
        localizedReason: "Unlock your account"
    )
}
```

deviceOwnerAuthentication cho phép passcode fallback; deviceOwnerAuthenticationWithBiometrics chỉ biometric. Cần NSFaceIDUsageDescription khi dùng Face ID. Để bảo vệ secret thật sự, dùng SecAccessControl với flags userPresence/biometryCurrentSet khi tạo item, không chỉ set boolean sau evaluatePolicy. Keychain item có access control có thể prompt khi đọc. BiometryCurrentSet thay đổi enrollment có thể làm item không còn truy cập, thiết kế fallback login.

Để hiểu credential được cấp, refresh và revoke ra sao, đọc [Authentication và Security](../ios-system-frameworks/authentication-security.md).

## Tách đăng nhập bằng sinh trắc học khỏi danh tính tài khoản

Keychain giữ credential với access control/accessibility phù hợp. Face ID xác minh người đang sử dụng thiết bị theo policy, không trả về gương mặt, ID sinh trắc hay tài khoản server. Để hỗ trợ nhiều account, app cần map một account identifier ổn định với credential quick-login được tạo có consent. Khi người dùng chọn A, LocalAuthentication hoặc Keychain access control mở credential của A theo policy, backend xác minh credential đó. Nếu B cũng đăng ký, Face ID vẫn là sinh trắc học của thiết bị, app không suy ra A/B từ Face ID.

## Kiểm tra kiến thức

### 1. Keychain vs UserDefaults?

UserDefaults lưu preference kiểu property list, thuận tiện nhưng không dành cho bí mật. Keychain là dịch vụ bảo mật hệ thống, có accessibility và access control, phù hợp token/credential. Không ghi token vào console, analytics hay deep link kể cả khi đã lưu Keychain. UserDefaults lưu account ID hoặc flag UI không phải proof login.

### 2. Face ID evaluatePolicy true có chứng minh backend login?

Không. evaluatePolicy chỉ báo policy local thành công, không biết người dùng ứng dụng là account A hay B. App dùng account ID do người dùng chọn/current account và lấy credential bảo vệ riêng, rồi gọi backend xác minh phiên hoặc cấp token. Backend authorize request; không gửi boolean biometricSuccess để cấp quyền.

### 3. Logout tài khoản A có cần xóa credential Face ID của A không?

Tùy quy ước: full logout/revoke xóa session và credential dùng đăng nhập nhanh nếu credential này chính là refresh token bị revoke. Nếu sản phẩm hỗ trợ quick-login sau logout, thiết kế credential đăng nhập nhanh riêng có thời hạn, revocation, consent và bảo vệ Keychain; logout chấm dứt phiên thường, không đồng nghĩa forget account. Cho phép 'quên tài khoản' xóa credential riêng. Không giữ lại refresh token đã revoke để giả lập quick-login; nếu backend không hỗ trợ credential riêng, phải đăng nhập lại đầy đủ.

### Câu hỏi ôn tập bổ sung

**Keychain có bị xóa khi uninstall?**

Không dựa vào cơ chế giữ/xóa item sau uninstall/reinstall như một bảo đảm của business. Reinstall có thể gặp credential cũ hoặc không còn credential; backend phải xác minh expiry/revocation, app có bootstrap và recovery policy. Logout/forget account phải chủ động xóa đúng item và thu hồi server khi cần.

**App Groups có thay thế Keychain?**

Không. App Groups cho phép app/extension chia sẻ file/preferences trong container được cấp entitlement. Keychain quản lý credential với access control/accessibility riêng. Widget chỉ cần snapshot số favorite; không vì tiện mà đặt refresh token trong App Group. Nếu nhiều target cần Keychain item phải cấu hình access group và threat model thích hợp.

**Có nên lưu password để Face ID login?**

Không dùng mật khẩu gốc làm credential tiện lợi nếu backend có cơ chế session/quick-login token revocable. Face ID chỉ mở dữ liệu local theo policy; server vẫn xác minh credential. Nếu full logout làm refresh token bị revoke, để login nhanh cần một credential riêng đã được backend thiết kế; không lưu password hoặc dùng token đã revoke.

**AfterFirstUnlock vs WhenUnlocked?**

AfterFirstUnlock khả dụng sau unlock đầu tiên, phù hợp background cần secret; WhenUnlocked chỉ khi unlocked. Chọn least privilege.

**Logout và refresh race xử lý?**

Khi logout, tăng session generation và cancel task refresh hiện hành; xóa token và cache private đúng phạm vi. Nếu response refresh cũ về sau logout, chỉ ghi token khi generation/account vẫn khớp. Server thu hồi refresh/session theo quy ước, offline logout vẫn xóa local data. Test logout A và login B trước khi response A trả về.

## Bài thực hành

- Tạo token store protocol, in-memory fake, test login/read/logout và refresh race. Test device locked/Face ID denied trên thiết bị thật.
- Mô tả luồng login, lưu refresh credential, mở lại app, refresh và logout. Kiểm tra lỗi không có credential và biometric bị từ chối.

**Bài trước:** [UserDefaults, FileManager, Cache và App Groups](file-cache.md)

**Bài tiếp theo:** [Core Data: Object Graph, Context và Persistence](core-data.md)
