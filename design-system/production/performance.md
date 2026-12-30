# Instruments và Production Debugging

Khi người dùng phản ánh scroll lag hoặc memory tăng, ta không sửa code theo cảm giác. Bắt đầu reproduce, đo baseline, tìm bottleneck bằng trace, thay đổi một nguyên nhân và đo lại. Leak, spike, cache và hang cần công cụ khác nhau.

## Cách các thành phần phối hợp

Workflow: reproduce trên cùng device/build → ghi chỉ số baseline → chọn instrument (Time Profiler, Allocations, Memory Graph, Hitches) → khoanh vùng root cause → sửa đúng nguyên nhân → đo lại cùng điều kiện. Ưu tiên số đo đáng tin cậy thay vì chỉ nhìn RAM tức thời.

## Khái niệm và vai trò

Performance optimization dựa trên đo lường, không chỉ cảm giác. Main thread xử lý UI; long synchronous task, decode ảnh lớn, layout liên tục và I/O gây hitch/hang. Memory leak khác memory spike và cache hợp lệ.

| Công cụ | Mục đích |
| --- | --- |
| Time Profiler | CPU hotspot, call stack |
| Allocations / Leaks | Allocation growth, leak |
| Memory Graph | Retain cycle, object graph |
| Core Animation / Animation Hitches | Frame hitch, rendering |
| Network / URLSessionTaskMetrics | Request timing, transfer |
| Thread Sanitizer | Data race trong môi trường hỗ trợ |
| Main Thread Checker | Vi phạm UIKit main thread |

### Quy trình

1. Reproduce trên build/device tương tự production, ghi OS/version, network, steps.
2. Đo baseline (launch time, scrolling hitch, memory peak, API p95, crash rate).
3. Xác định bottleneck bằng trace; sửa một nguyên nhân và đo lại.
4. Regression test, rollout có kiểm soát, theo dõi metrics. Không đưa số liệu cải thiện vào CV khi chưa đo.

```swift
import os

let logger = Logger(subsystem: "com.example.app", category: "network")

func logRequest(status: Int) {
    logger.info("HTTP status: \(status, privacy: .public)")
}
```

Không log access token, SMS, số điện thoại hay dữ liệu thanh toán. Crash report cần symbolication bằng dSYM đúng build UUID; xem exception type, crashed thread, stack và breadcrumbs đã redact. MetricKit có diagnostic/metric payload tùy OS. Dùng breakpoint symbolic, LLDB po, view debugger, network inspection với dữ liệu test.

**Liên hệ:** BIDU scrolling/Texture, Watch Faces ảnh lớn, Map4D rendering, Call ID extension memory, FastVPN test transfer.

## Performance và debugging chuyên sâu

### Quy trình đo lường

1. Reproduce trên device thật/release build phù hợp; ghi iOS version, data size, steps.
2. Chọn metric: cold/warm launch, frame hitch, peak memory, CPU, network elapsed/p95, energy, crash rate.
3. Capture baseline bằng Instruments/Xcode Organizer; tìm bottleneck bằng call stack/allocations/metrics.
4. Sửa một nguyên nhân, đo lại cùng workload, kiểm tra regression và trade-off.

Không kết luận tối ưu chỉ từ cảm giác hoặc simulator; không tự gán số liệu cải thiện khi chưa đo.

### Main thread, scrolling và layout

60Hz có khoảng 16.7ms mỗi frame, 120Hz khoảng 8.3ms; đây là tổng frame budget, app không sở hữu toàn bộ thời gian. Main thread bận sync I/O, JSON decode, image decode, layout repeated, expensive cell configuration gây hitch. Time Profiler tìm hot stack; Animation Hitches/Core Animation phân tích frame; System Trace xem thread scheduling. Giảm data work trên main, downsample ảnh, stable cell IDs, pagination và prefetch bounded.

### Memory: leak vs growth vs spike

Leak: object không giải phóng vì retain cycle; growth: cache/store tăng dần; spike: decode ảnh/file lớn tạm thời. Memory Graph xem retain path; Allocations mark generation và compare persistent bytes; Leaks hỗ trợ tìm memory leak nhưng không phát hiện mọi logical retain.

```swift
final class Loader {
    var onFinish: (() -> Void)?
    func start() {
        onFinish = { [weak self] in
            self?.render()
        }
    }
    func render() {}
    deinit { print("Loader deinit") }
}
```

self giữ closure, closure capture self mạnh tạo cycle. weak tránh cycle nhưng không dùng weak tùy tiện nếu task cần owner sống. Timer, NotificationCenter block observer, CADisplayLink, Combine/Rx subscriptions và Task lâu dài cần lifetime/cleanup rõ. Task cancellation cooperative; view biến mất không tự cancel mọi Task.

### Signpost và logging

```swift
import os

let signposter = OSSignposter(subsystem: "com.example.app", category: "loading")

func measureLoad<T>(_ work: () throws -> T) rethrows -> T {
    let state = signposter.beginInterval("LoadCatalog")
    defer { signposter.endInterval("LoadCatalog", state) }
    return try work()
}
```

Dùng iOS 15+ và Instruments Points of Interest/OS signpost để đo interval, không log PII/token. Logger structured privacy, correlation ID không chứa user data. URLSessionTaskMetrics phân tích network phases; cache/connection reuse ảnh hưởng metrics.

### Production crash investigation

Crash report cần đúng build/architecture/dSYM UUID để symbolicate. Xem exception type, crashed thread, stack, OS/device, release version; nhóm crash theo signature. EXC_BAD_ACCESS có thể dangling pointer/unsafe memory; SIGABRT có thể assertion/uncaught exception; watchdog có thể app unresponsive; jetsam do memory pressure không luôn có crash stack. Dùng Xcode Organizer/Crashlytics nếu SDK thật, không khẳng định SDK đã dùng. MetricKit cung cấp diagnostics/metrics tùy OS; không guarantee real-time.

| Công cụ | Khi dùng |
| --- | --- |
| Time Profiler | CPU/hot functions |
| Allocations/Leaks | Memory growth/leak |
| Memory Graph | Retain paths |
| Main Thread Checker | UIKit API sai thread |
| Thread Sanitizer | Data race trong môi trường hỗ trợ |
| Address Sanitizer | Memory corruption/use-after-free |
| LLDB | Breakpoint, inspect variables, symbolic breakpoint |

## Bài tập trong bài

- Gallery ảnh lớn đo peak memory trước/sau downsample; tạo retain cycle và sửa bằng Memory Graph; profile một API + JSON decode.

## Kiểm tra kiến thức

**Leak vs memory spike?**

Leak object không giải phóng dù không cần; spike do tải/decode/tạm thời; đo lifecycle và allocations.

**News feed lag?**

Profile main thread, image downsample/cache, reuse, batch updates; không tối ưu vô căn cứ.

**Crash production không reproduce?**

Symbolicate, phân nhóm OS/version/device, tìm pattern, thêm log an toàn, tạo regression test.

**ARC có tự xử lý retain cycle?**

Không, strong cycle giữ count khác 0; sửa ownership/capture.

**App lag nhưng CPU thấp?**

Có thể main blocked I/O/lock, GPU rendering hoặc scheduling; dùng trace/frame metrics.

**dSYM dùng sai build có symbolicate được?**

Không đáng tin; match UUID/build/architecture, giữ archive/dSYM theo release, xem crashed thread.

**Memory Graph không thấy leak nhưng RAM tăng?**

Cache/growth/spike hoặc retain không phải cycle; Allocations generation, VM tracking, profile workload và purge.

**60Hz vs 120Hz frame budget?**

Khoảng 16.7ms vs 8.3ms tổng frame; app chỉ một phần, main/GPU/layout cần đo, không assume FPS luôn cố định.

## Bài thực hành

Profile Gallery với Time Profiler/Allocations/Memory Graph, ghi baseline và số đo sau downsampling ảnh.

**Bài trước:** [Unit Test, Integration Test, UI Test và Swift Testing](testing.md)

**Bài tiếp theo:** [Git: Branch, Commit, Merge, Rebase và Pull Request](../git.md)
