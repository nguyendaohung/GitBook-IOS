# Async/Await: suspension, error và cancellation

Callback lồng nhau làm khó theo dõi thứ tự. async/await cho phép diễn tả quá trình chờ bằng code tuần tự mà không phải block caller. Một dòng await chỉ là điểm có thể suspend; CPU-heavy code vẫn cần thiết kế isolation và executor phù hợp.

## Đọc code async như một flow

Một hàm được đánh dấu async (Swift 5.5+) có thể suspend để đợi kết quả. Caller trong async context dùng await. Nếu thao tác có thể fail, dùng async throws và try await. Thay vì nested callbacks, code xử lý kết quả và lỗi theo cấu trúc dễ đọc.

```swift
import Foundation

func load(_ url: URL) async throws -> Data {
    let (data, response) = try await URLSession.shared.data(from: url)
    guard let http = response as? HTTPURLResponse,
          (200..<300).contains(http.statusCode) else {
        throw URLError(.badServerResponse)
    }
    return data
}
```

URLSession quản lý I/O bất đồng bộ; await không chặn thread trong lúc tác vụ suspend. Không cần tự DispatchQueue.global chỉ để gọi async API. Tuy nhiên, nếu sau khi nhận response ta decode ảnh lớn hoặc xử lý CPU-heavy trên main actor thì UI vẫn có thể lag. Hãy kiểm tra isolation/executor thực tế.

Các hàm gọi await lần lượt vẫn tuần tự. Muốn hai request độc lập tiến triển đồng thời, dùng async let hoặc TaskGroup. Cancellation cần hợp tác: kiểm tra Task.checkCancellation() hoặc hủy underlying resource thích hợp.

## Async/Await chuyên sâu: hiểu đúng suspension và concurrency

async biểu diễn hàm có thể suspend; await đánh dấu điểm có thể tạm dừng. Không có nghĩa tạo thread mới hoặc luôn background. Executor/actor isolation quyết định nơi chạy. Một async function CPU-bound vẫn có thể block actor hiện tại. URLSession async API suspend trong khi chờ network; khi có kết quả, task resume theo isolation.

### Sequential vs parallel

```swift
import Foundation

func sequential(a: URL, b: URL) async throws -> (Data, Data) {
    let first = try await URLSession.shared.data(from: a).0
    let second = try await URLSession.shared.data(from: b).0
    return (first, second)
}

func parallel(a: URL, b: URL) async throws -> (Data, Data) {
    async let first = URLSession.shared.data(from: a).0
    async let second = URLSession.shared.data(from: b).0
    return try await (first, second)
}
```

Sequential cần kết quả A trước B hoặc dependency. async let tạo child tasks có structured lifetime, cho phép hai request đồng thời. Không bảo đảm thời gian bằng đúng max(A,B), còn scheduling/network limits. Ví dụ chỉ lấy Data; production validate HTTP status/decode. URLSession async API iOS 15+.

### Error, cancellation và main actor

```swift
@MainActor
final class ScreenModel {
    private(set) var title = ""
    private var task: Task<Void, Never>?

    func load(fetch: @escaping @Sendable () async throws -> String) {
        task?.cancel()
        task = Task { [weak self] in
            do {
                let value = try await fetch()
                try Task.checkCancellation()
                self?.title = value
            } catch is CancellationError {
                // Expected when screen/query changes.
            } catch {
                guard !Task.isCancelled else { return }
                self?.title = "Failed"
            }
        }
    }

    func stop() {
        task?.cancel()
        task = nil
    }
}
```

Task {} kế thừa actor context khi tạo trong MainActor; fetch nonisolated async/actor service theo isolation rules, không giả định Task tự chạy CPU-heavy background. Cancellation cooperative, check trước side effect/update UI; Task.sleep/URLSession thường hỗ trợ cancellation. Task.detached không kế thừa actor context/lifetime, không dùng chỉ để "đẩy background" tùy ý.

### Callback → async

```swift
func legacyBridge<T>(
    _ start: (@escaping (Result<T, Error>) -> Void) -> Void
) async throws -> T {
    try await withCheckedThrowingContinuation { continuation in
        start { continuation.resume(with: $0) }
    }
}
```

Callback phải hoàn tất đúng một lần; continuation không tự cancel/timeout legacy API. Dùng withTaskCancellationHandler và synchronized cancellation handle nếu cần. Xem [Swift Concurrency](structured-concurrency.md) về TaskGroup, Actor, Sendable và reentrancy.

## Bài tập trong bài

- So sánh sequential/parallel fetch, cancel khi query thay đổi, test stale result và error.

## Kiểm tra kiến thức

**await có block thread không?**

Suspension có thể nhường executor/thread; synchronous work bên trong vẫn block.

**async let và Task {} khác?**

async let child task có structured scope; Task {} unstructured, owner phải quản lý handle/lifetime.

**Task cancellation có tự hủy callback legacy?**

Không. Cần cancellation handler và underlying handle, resume continuation đúng một lần.

**MainActor.run khác DispatchQueue.main.async?**

MainActor.run execute synchronous closure trên main actor và await completion; GCD enqueue closure, không biểu diễn compiler isolation.

**async function gọi sync expensive work có block?**

Có, async không tự offload CPU. Chọn executor/isolation, đo main thread.

## Bài thực hành

Fetch hai nguồn lần lượt và bằng async let, so sánh thời gian; cancel task trước khi cập nhật state.

**Bài trước:** [Operation và OperationQueue](operation-queue.md)

**Bài tiếp theo:** [Swift Concurrency: Task, TaskGroup, Actor và Sendable](structured-concurrency.md)
