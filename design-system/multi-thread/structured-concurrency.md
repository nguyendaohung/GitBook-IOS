# Swift Concurrency: Task, TaskGroup, Actor và Sendable

Swift Concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) cung cấp Task, TaskGroup (nhóm tác vụ con có phạm vi quản lý), Actor và các công cụ giúp quản lý công việc bất đồng bộ. Ví dụ, tải hai API (giao diện giao tiếp giữa các thành phần/hệ thống) độc lập cùng lúc hoặc đảm bảo chỉ một yêu cầu refresh token (token yêu cầu access token mới) được gửi khi nhiều API hết hạn. Chúng ta cần hiểu vòng đời tác vụ, việc hủy và cách bảo vệ dữ liệu khi nhiều tác vụ cùng truy cập.

## Các khái niệm và cách sử dụng

async biểu diễn hàm có thể suspend; await là điểm có thể tạm dừng, không đồng nghĩa chạy background (đang ở hậu cảnh) thread (luồng thực thi). Executor (cơ chế lập lịch thực thi task) quyết định nơi chạy; @MainActor dùng cho state UI. Structured concurrency (quản lý lifetime tác vụ theo cấu trúc) giữ vòng đời của child task (tác vụ con) trong scope cha.

| API | Ý nghĩa |
| --- | --- |
| async let | Số tác vụ con cố định, chờ kết quả trong scope |
| TaskGroup | Số tác vụ con động, thu kết quả theo thứ tự hoàn thành |
| Task {} | Unstructured task, kế thừa actor context, priority/task-local khi phù hợp |
| Task.detached | Unstructured task không kế thừa actor context/task-local |
| Actor | Cô lập mutable state, serialize truy cập trong các đoạn không suspend |
| Sendable | Kiểu có thể truyền an toàn qua isolation boundary |

```swift
import Foundation

func checkedData(from url: URL) async throws -> Data {
    let (data, response) = try await URLSession.shared.data(from: url)
    guard let http = response as? HTTPURLResponse,
          (200..<300).contains(http.statusCode) else {
        throw URLError(.badServerResponse)
    }
    return data
}

func loadBoth(_ aURL: URL, _ bURL: URL) async throws -> (Data, Data) {
    async let a = checkedData(from: aURL)
    async let b = checkedData(from: bURL)
    return try await (a, b)
}
```

Ví dụ trên dùng URL cố định để minh họa; với input động phải validate URL. TaskGroup hữu ích tải nhiều trang/ảnh, giới hạn concurrency theo batch thay vì tạo hàng nghìn task một lần.

```swift
actor TokenCache {
    private var token: String?

    func update(_ value: String) {
        token = value
    }

    func current() -> String? {
        token
    }
}

@MainActor
final class SearchViewModel {
    private var task: Task<Void, Never>?
    private(set) var text = ""

    func search(_ operation: @escaping @Sendable () async throws -> String) {
        task?.cancel()
        task = Task { [weak self] in
            do {
                let result = try await operation()
                try Task.checkCancellation()
                self?.text = result
            } catch {
                // Phân biệt cancellation với lỗi hiển thị UI.
            }
        }
    }

    func cancel() { task?.cancel() }
}
```

### Cơ chế hoạt động và giới hạn

* Cancellation (yêu cầu hủy tác vụ) là cooperative: Task.cancel() đặt flag; checkCancellation/Task.isCancelled, API hỗ trợ cancellation hoặc hủy request tương ứng. Không đảm bảo dừng ngay.
* Actor reentrancy (actor có thể xử lý việc khác khi task suspend): qua await, actor có thể xử lý task khác. Không giả định state không đổi; kiểm tra lại invariant/version sau await.
* Swift 6 strict concurrency phát hiện nhiều data race (truy cập đồng thời không đồng bộ vào dữ liệu có ghi) tại compile time (thời điểm biên dịch). Dùng immutable value types, actor, @MainActor; @unchecked Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency) chỉ khi tự đảm bảo thread safety (tính an toàn khi truy cập đa luồng).
* Không block cooperative executor bằng semaphore.wait hay sleep đồng bộ. Dùng async API, Task.sleep, continuation (resume đúng một lần); CPU-heavy cần thiết kế isolation/executor phù hợp.
* MainActor không phải cơ chế tự động đẩy mọi công việc nặng sang background. Đặc biệt chú ý actor inheritance của Task.
* Swift 5.5 là thời điểm giới thiệu concurrency; kiểm tra deployment target của từng API (URLSession async iOS 15+).

**Liên hệ:** FastVPN hủy speed test, Watch Faces tải ảnh, Call ID cập nhật dữ liệu spam.

## Structured concurrency thực hành

### Chạy song song và giới hạn concurrency

```swift
import Foundation

func fetchAll(_ urls: [URL]) async throws -> [Data] {
    try await withThrowingTaskGroup(of: (Int, Data).self) { group in
        let limit = 4
        var results = Array<Data?>(repeating: nil, count: urls.count)

        for index in 0..<min(limit, urls.count) {
            group.addTask {
                let (data, response) = try await URLSession.shared.data(from: urls[index])
                guard let http = response as? HTTPURLResponse,
                      (200..<300).contains(http.statusCode) else {
                    throw URLError(.badServerResponse)
                }
                return (index, data)
            }
        }

        var next = min(limit, urls.count)
        while let (index, data) = try await group.next() {
            results[index] = data
            if next < urls.count {
                let index = next
                next += 1
                group.addTask {
                    let (data, response) = try await URLSession.shared.data(from: urls[index])
                    guard let http = response as? HTTPURLResponse,
                          (200..<300).contains(http.statusCode) else {
                        throw URLError(.badServerResponse)
                    }
                    return (index, data)
                }
            }
        }
        return results.compactMap { $0 }
    }
}
```

TaskGroup tối đa bốn request đang thực thi, giữ kết quả theo index gốc. Throw thoát scope sẽ yêu cầu cancel child task và đợi child kết thúc; không dùng cho toàn bộ ảnh lớn nếu cần streaming/file cache. TaskGroup không tự giới hạn concurrency khi addTask hàng loạt.

### Actor reentrancy và single-flight refresh

Actor serialize các đoạn không suspend, nhưng qua await task khác có thể vào actor. Ví dụ token hết hạn: hai request cùng gọi refresh, nếu chỉ kiểm tra token trước await có thể tạo hai network calls.

```swift
actor RefreshGate {
    private var inFlight: Task<String, Error>?

    func refresh(using work: @escaping @Sendable () async throws -> String)
        async throws -> String {
        if let existing = inFlight { return try await existing.value }
        let task = Task { try await work() }
        inFlight = task
        defer { inFlight = nil }
        return try await task.value
    }
}
```

Shared refresh task có vòng đời do gate sở hữu; một bên gọi cancel không nên hủy refresh cho tất cả các bên gọi. Logout cần thiết kế session generation, hủy in-flight và chặn token cũ ghi vào session mới. Actor không đảm bảo fairness hay tránh mọi logical race.

### Continuation và callback cũ

```swift
func bridge(_ start: (@escaping (Result<Data, Error>) -> Void) -> Void)
    async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        start { result in continuation.resume(with: result) }
    }
}
```

Callback phải gọi đúng một lần. Checked continuation hỗ trợ phát hiện misuse, không tự timeout/cancel callback API; khi cần cancellation dùng withTaskCancellationHandler và đồng bộ handle/token để tránh race giữa start và cancel. Không resume hai lần từ timeout và callback.

### GCD vs OperationQueue vs Swift Concurrency

| Công cụ | Phù hợp | Cancellation |
| --- | --- | --- |
| GCD | Queue thấp tầng, callback legacy | DispatchWorkItem cooperative |
| OperationQueue | Dependency, maxConcurrentOperationCount | Operation.cancel, tự check flag |
| async/await | Async API, flow dễ đọc | Task cancellation |
| Actor | Shared mutable state | Không thay task cancellation |
| TaskGroup | Child tasks có scope/lifetime | Propagate cooperative |

Không gọi DispatchQueue.main.sync từ main queue (deadlock). Không dùng semaphore để chờ async network trên main/cooperative executor. CPU-bound lớn cần chia nhỏ hoặc executor phù hợp, đo UI responsiveness.

## Actor bảo vệ state, không đóng băng thời gian

Giả sử SessionManager nhận ba lỗi 401. Actor serialize truy cập mutable state, nhưng khi refresh await server, actor có thể nhận request khác; nếu chưa lưu in-flight task trước await, mỗi request có thể khởi động refresh. Lưu task dùng chung và generation trước suspend, recheck khi resume. Khi logout, kết quả phiên cũ không được phép ghi token mới dù refresh vừa thành công.

## Kiểm tra kiến thức

### 1. TaskGroup khác DispatchGroup?

TaskGroup quản lý child task theo lexical scope, có cơ chế propagate cancellation/error theo API throwing và chờ children kết thúc trước rời scope; trả kết quả typed. DispatchGroup chỉ đếm callback pending; không quản lý child vòng đời hoặc error. TaskGroup cũng không tự giới hạn request nếu add hàng nghìn task cùng lúc; giới hạn số task active.

### 2. Actor có tránh mọi race?

Actor ngăn truy cập mutable actor-isolated state đồng thời trái quy ước. Nhưng logical race vẫn có khi logic kéo dài qua await: sau kiểm tra token hết hạn và suspend, một bên gọi khác có thể refresh/logout. Cần invariant qua await bằng single-flight task, version/generation và revalidation. Actor isolation không thay business transaction trên backend.

### 3. Sendable class được không?

Có nếu class đáp ứng quy ước an toàn truyền giữa concurrency domains, ví dụ final class immutable chứa các property Sendable phù hợp hoặc phần triển khai tự đồng bộ. @unchecked Sendable là cam kết lập trình viên phải tự chứng minh, không nên thêm chỉ để hết compiler warning. Managed object/context, UIView hoặc mutable object không được truyền bừa giữa actors.

### Câu hỏi ôn tập bổ sung

**Search API trả kết quả cũ sau query mới?**

Cancellation giảm work nhưng request cũ có thể đã hoàn tất hoặc underlying API không dừng kịp. Tạo generation cho mỗi query, hủy task cũ rồi chỉ apply result nếu generation hiện tại vẫn khớp; check cancellation trước cập nhật. Khi empty query, invalidate generation và chuyển state idle/empty.

**async let tạo task lúc nào?**

Child task bắt đầu khi khai báo async let được thực thi, không đợi tới dòng await mới tạo. Ví dụ async let a = loadA(); async let b = loadB() cho hai request tiến triển concurrent. Scope phải await/cancel và chờ children theo structured quy ước; nếu B phụ thuộc A, đừng khởi tạo song song vô điều kiện.

**Task.detached có kế thừa MainActor?**

Không theo cách Task {} tạo từ actor context. Detached task không kế thừa actor context/task-local theo quy ước; closure và giá trị qua boundary cần Sendable phù hợp. Không dùng detached đơn thuần để né lỗi actor isolation; lựa chọn executor và vòng đời rõ, hủy handle nếu cần.

**Actor reentrancy khi await refresh token?**

Trong actor, khi await, công việc khác có thể vào actor. Nếu check token expired rồi await network trước lưu in-flight handle, bên gọi khác có thể tạo refresh thứ hai. Lưu shared task trước await; mỗi bên gọi đợi cùng kết quả. Recheck session generation sau await và invalidate khi logout.

**TaskGroup kết thúc khi child còn chạy?**

Structured task group không rời scope trước children kết thúc. Nếu cancelAll hay throw, cancellation là cooperative: children phải kiểm tra cancellation hoặc API hỗ trợ, group vẫn đợi chúng kết thúc. Không dùng child có tác vụ treo không timeout; giới hạn concurrency và thiết kế error policy.

**Swift 6 Sendable error với NSManagedObject?**

Không truyền managed reference qua isolation; DTO/objectID và resolve ở context đúng. Không thêm @unchecked Sendable chỉ để hết warning.

## Bài thực hành

- Viết search cancel cũ, task group tối đa 4 request, actor token refresh. Test cancellation và concurrent các bên gọi.
- Mô phỏng nhiều request cần refresh token, test chỉ có một lần refresh đang chạy và không dùng chung object mutable tùy tiện.

**Phần tiếp theo:** [Phần 4. Networking và giao tiếp backend](../networking/README.md)

**Bài trước:** [Async/Await](async-await.md)

**Bài tiếp theo:** [😝 NETWORKING](../networking/README.md)
