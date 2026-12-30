# Singleton: một instance và vấn đề Global State

Một cache có thể được chia sẻ toàn app; nhưng việc mọi màn hình lấy global object khiến dependency ẩn và khó reset giữa test. Singleton quản lý cách truy cập một instance, không tự làm state thread-safe. Có thể inject shared instance thay cho global accessor.

## Một instance không đồng nghĩa thread-safe

Trong Swift, static let cho phép khởi tạo lazy một instance theo cơ chế thread-safe của type. Tuy nhiên, việc khởi tạo instance an toàn không bảo vệ mutable property khỏi data race.

Nếu hai consumer cùng mutate một dictionary của singleton, có thể xảy ra read/write race. Dùng actor, lock hoặc private queue phù hợp với contract. Với GCD private concurrent queue, barrier có thể serialize write; mọi access phải đi qua cùng cơ chế. Không suy ra barrier lúc nào cũng nhanh hơn serial queue.

Singleton thường sống suốt process lifetime, có thể giữ tài nguyên lâu. Nếu nó giữ ViewController, subscription hoặc credential cũ, cần thiết kế ownership và reset đúng session. Có thể tạo một shared instance tại composition root rồi inject cho các caller để test dễ hơn.

## Singleton và thread safety

```swift
actor SessionStore {
    static let shared = SessionStore()
    private var token: String?
    private init() {}

    func update(_ value: String?) { token = value }
    func current() -> String? { token }
}
```

static let khởi tạo lazy một lần thread-safe; không có nghĩa mutable state của instance thread-safe. Actor bảo vệ state, nhưng qua await vẫn có logical race. GCD concurrent custom queue + barrier cho writes, sync reads phải tránh reentrant deadlock; barrier không có ý nghĩa exclusive trên global concurrent queue. Singleton không tự giải phóng khi screen đóng; logout clear credentials/state và cancel work. Prefer DI protocol, composition root giữ app-scoped instance thay global accessor.

## Kiểm tra kiến thức

**Singleton thread-safe?**

Initialization static let thread-safe, mutable state cần isolation/lock/queue.

**Singleton vs shared dependency?**

Shared instance inject được, caller không cần global; singleton pattern giới hạn instance/access.

**Khi nào không dùng?**

Screen/session state, cần nhiều instance/test isolation; global mutable state làm coupling.

**Actor singleton có tránh mọi race?**

Data race isolated state, logical race qua await vẫn cần invariant/generation.

## Bài thực hành

Thử test một service đang gọi shared cache; chuyển cache vào initializer và dùng fake, xác định lifecycle reset.

**Bài trước:** [Design Pattern: phân loại và cách lựa chọn](README.md)

**Bài tiếp theo:** [Observer Pattern: đăng ký và nhận sự kiện](observer-pattern.md)
