# Async/Await: suspension, error và cancellation

Async/Await là cú pháp trong Swift giúp chúng ta viết công việc bất đồng bộ theo trình tự dễ đọc, thay vì nhiều callback (hàm được gọi lại khi có sự kiện hoặc kết quả) lồng nhau. Ví dụ, tải dữ liệu API (giao diện giao tiếp giữa các thành phần/hệ thống), giải mã kết quả rồi cập nhật giao diện. Hãy phân biệt đợi kết quả không chặn luồng với thực hiện công việc nặng trên luồng nền, vì hai điều này không giống nhau.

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

URLSession (API Apple để thực hiện network transfer) quản lý I/O bất đồng bộ; await không chặn thread (luồng thực thi) trong lúc tác vụ suspend. Không cần tự DispatchQueue.global chỉ để gọi async API. Tuy nhiên, nếu sau khi nhận response ta decode ảnh lớn hoặc xử lý CPU-heavy trên main actor thì UI vẫn có thể lag. Hãy kiểm tra isolation/executor (cơ chế lập lịch thực thi task) thực tế.

Các hàm gọi await lần lượt vẫn tuần tự. Muốn hai request độc lập tiến triển đồng thời, dùng async let hoặc TaskGroup (nhóm tác vụ con có phạm vi quản lý). Cancellation (yêu cầu hủy tác vụ) cần hợp tác: kiểm tra Task.checkCancellation() hoặc hủy underlying resource thích hợp.

## Async/Await chuyên sâu: hiểu đúng suspension và concurrency

async biểu diễn hàm có thể suspend; await đánh dấu điểm có thể tạm dừng. Không có nghĩa tạo thread mới hoặc luôn background (đang ở hậu cảnh). Executor/actor isolation (cô lập truy cập state theo actor) quyết định nơi chạy. Một async function CPU-bound vẫn có thể block actor hiện tại. URLSession async API suspend trong khi chờ network; khi có kết quả, task resume theo isolation.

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

Sequential cần kết quả A trước B hoặc dependency. async let tạo child tasks có structured vòng đời, cho phép hai request đồng thời. Không bảo đảm thời gian bằng đúng max(A,B), còn scheduling/network limits. Ví dụ chỉ lấy Data; production validate HTTP (giao thức trao đổi request và response) status/decode. URLSession async API iOS 15+.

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

Task {} kế thừa actor context khi tạo trong MainActor (actor dùng cho state và công việc UI); fetch nonisolated async/actor service theo isolation rules, không giả định Task tự chạy CPU-heavy background. Cancellation cooperative, check trước side effect/update UI; Task.sleep/URLSession thường hỗ trợ cancellation. Task.detached không kế thừa actor context/lifetime (khoảng thời gian tồn tại), không dùng chỉ để "đẩy background" tùy ý.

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

## await, cancellation và kết quả từ request cũ

Khi task gọi URLSession.data(for:), nó có thể suspend trong thời gian chờ I/O. Trong thời gian đó actor có thể xử lý event khác, người dùng có thể đổi màn hình. Sau await, kiểm tra task bị cancel và state hiện tại trước update. MainActor bảo vệ UI state, không làm request tự chạy trên thread nền; tránh CPU-heavy synchronous work ở MainActor.

## Kiểm tra kiến thức

### 1. await có block thread không?

await cho phép task suspend thay vì giữ thread chờ; nếu kết quả có ngay, có thể không suspend. nó không tự chuyển execution sang background. Nếu async func gọi hàm CPU đồng bộ dài trên MainActor, UI vẫn lag. Tách work thích hợp executor và chỉ cập nhật UI trên MainActor.

### 2. Task cancellation có tự hủy callback legacy?

Không phải mọi callback API tự hỗ trợ Swift cancellation. Continuation chỉ chuyển callback sang async, không mặc định cancel underlying operation. Dùng withTaskCancellationHandler kết hợp handle cancellation của API, đảm bảo resume continuation đúng một lần và xử lý race giữa cancel/completion. Nếu API không hỗ trợ hủy, bỏ qua kết quả stale.

### 3. MainActor.run khác DispatchQueue.main.async?

MainActor.run là async boundary có thể chờ block update và compiler kiểm tra actor isolation; DispatchQueue.main.async enqueue closure rồi bên gọi tiếp tục. Chọn based on bên gọi cần chờ kết quả hay chỉ schedule UI. Với Swift Concurrency hãy biểu diễn owner bằng @MainActor thay vì dispatch main rải rác.

### Câu hỏi ôn tập bổ sung

**async let và Task {} khác?**

async let tạo child task thuộc scope hiện tại, kết quả được await và scope quản lý lifetime/error/cancellation. Task {} tạo unstructured task có handle, có thể sống lâu hơn nơi tạo; thường kế thừa context theo quy ước nhưng không giống child structured. Dùng async let cho hai API độc lập trong cùng operation, Task cho adapter/action có owner quản lý cancel.

**async function gọi sync expensive work có block?**

Có. async chỉ cho phép suspend, không tự offload code đồng bộ nặng. Nếu CPU loop, image decode hoặc sort chạy trên MainActor, vẫn có thể làm UI lag. Tách phép tính sang executor/isolation phù hợp, đầu vào và đầu ra value an toàn, update UI ở MainActor và đo.

## Bài thực hành

- So sánh sequential/parallel fetch, cancel khi query thay đổi, test kết quả cũ không còn phù hợp và error.
- Fetch hai nguồn lần lượt và bằng async let, so sánh thời gian; cancel task trước khi cập nhật state.

**Bài trước:** [Operation và OperationQueue](operation-queue.md)

**Bài tiếp theo:** [Swift Concurrency: Task, TaskGroup, Actor và Sendable](structured-concurrency.md)
