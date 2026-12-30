# Singleton: một instance và vấn đề Global State

Singleton (mẫu quản lý một instance dùng chung) là mẫu thiết kế cho phép một kiểu cung cấp một instance được dùng chung. Ví dụ, nhiều màn hình có thể dùng cùng bộ quản lý cache (bộ nhớ đệm). Tuy nhiên, việc dùng chung một instance không bảo đảm các thao tác trên dữ liệu của nó an toàn khi nhiều tác vụ cùng truy cập.

## Một instance không đồng nghĩa thread-safe

Trong Swift, static let cho phép khởi tạo lazy một instance theo cơ chế thread-safe của type. Tuy nhiên, việc khởi tạo instance an toàn không bảo vệ mutable property khỏi data race (truy cập đồng thời không đồng bộ vào dữ liệu có ghi).

Nếu hai consumer cùng mutate một dictionary của singleton, có thể xảy ra read/write race. Dùng actor, lock (khóa đồng bộ) hoặc private queue phù hợp với quy ước. Với GCD (Grand Central Dispatch, cơ chế lập lịch công việc) private concurrent queue (hàng đợi cho phép nhiều việc tiến triển), barrier (công việc độc quyền trên queue thích hợp) có thể serialize write; mọi access phải đi qua cùng cơ chế. Không suy ra barrier lúc nào cũng nhanh hơn serial queue (hàng đợi thực thi từng việc).

Singleton thường sống suốt process vòng đời, có thể giữ tài nguyên lâu. Nếu nó giữ ViewController, subscription hoặc credential (thông tin chứng thực) cũ, cần thiết kế ownership và reset đúng session. Có thể tạo một shared instance tại composition root rồi inject cho các bên gọi để test dễ hơn.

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

## Một instance, nhiều nguồn truy cập

Singleton cung cấp shared instance nhưng global access làm dependency khó nhận diện và khó thay khi test. Swift static let khởi tạo an toàn theo cơ chế language, nhưng mutable property bên trong không tự thread-safe. Session A/B cũng không nên dùng chung mutable credentials không kiểm soát; injection session-scoped thích hợp hơn.

## Kiểm tra kiến thức

### 1. Singleton thread-safe?

Khởi tạo `static let shared = ...` được Swift đảm bảo một lần theo cơ chế static initialization; nó không bảo vệ mutable properties sau đó. Nếu nhiều task thay cache/count, dùng actor/lock/serial isolation đúng quy ước. Không dùng shared để né thiết kế ownership.

### 2. Singleton vs shared dependency?

Shared dependency có thể chỉ tạo một instance tại composition root rồi inject vào nhiều nơi, bên gọi không biết cách tạo. Singleton cho global accessor như .shared và thường khó đổi phần triển khai. Có thể dùng chung instance mà vẫn test bằng fake và quản lý vòng đời theo session.

### Câu hỏi ôn tập bổ sung

**Khi nào không dùng?**

Screen/session state, cần nhiều instance/test isolation; global mutable state làm coupling.

**Actor singleton có tránh mọi race?**

Data race isolated state, logical race qua await vẫn cần invariant/generation.

## Bài thực hành

Thử test một service đang gọi shared cache; chuyển cache vào initializer và dùng fake, xác định lifecycle reset.

**Bài trước:** [Design Pattern: phân loại và cách lựa chọn](README.md)

**Bài tiếp theo:** [Observer Pattern: đăng ký và nhận sự kiện](observer-pattern.md)
