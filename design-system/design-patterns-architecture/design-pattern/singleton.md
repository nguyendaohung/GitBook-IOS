# SINGLETON

Có 2 cách chính để tạo Singleton:&#x20;

1. Sử dụng thuộc tính tĩnh (static property): Đây là cách đơn giản nhất để tạo một singleton bằng cách sử dụng một thuộc tính tĩnh trong lớp.
2. Sử dụng dispatch queue để tạo một đối tượng singleton (Singleton Dispatch Queue pattern): Đây là một phiên bản nâng cao của cách tạo singleton với mục đích tối ưu hóa tính toàn vẹn và tăng tính an toàn của đối tượng singleton.

Singleton: Tạo ra 1 instance duy nhất và có thể truy cập mọi nơi trong app. Mẫu này đảm bảo rằng một lớp chỉ có một đối tượng duy nhất và cung cấp một điểm truy cập duy nhất đến đối tượng đó.

Vấn đề:

* Có thể gặp vấn đề Read-Write problem. (Dữ liệu chưa write xong, đã có nơi khác read ⇒ sai xót dữ liệu): Vấn đề này có thể xảy ra khi nhiều luồng cùng truy cập vào đối tượng Singleton để đọc và ghi dữ liệu cùng lúc. Điều này có thể dẫn đến việc mất đi dữ liệu hoặc việc thực thi sai của ứng dụng.
* Cách khắc phục:
  * Dùng **thread sync**: đưa write và read vào 1 hàng đồng bộ. 1 lúc chỉ có làm được 1 việc: read hoặc write ⇒ Chậm
  * Dùng **barrier** trên custom concurrent queue để đồng bộ ghi và đọc; cần đo hiệu năng, không mặc định luôn nhanh

Nhược điểm: Singleton thường giữ instance trong suốt vòng đời process; cache hoặc tài nguyên lớn cần được giải phóng theo chính sách.

## Kiến thức bổ sung

### Singleton và thread safety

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

**Câu 1: Singleton thread-safe?**

Khởi tạo `static let shared = ...` được Swift đảm bảo một lần theo cơ chế static initialization; nó không bảo vệ mutable properties sau đó. Nếu nhiều task thay cache/count, dùng actor/lock/serial isolation đúng contract. Không dùng shared để né thiết kế ownership.

**Câu 2: Singleton vs shared dependency?**

Shared dependency có thể chỉ tạo một instance tại composition root rồi inject vào nhiều nơi, caller không biết cách tạo. Singleton cho global accessor như .shared và thường khó đổi implementation. Có thể dùng chung instance mà vẫn test bằng fake và quản lý lifetime theo session.
