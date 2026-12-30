# Instruments và Production Debugging

Khi người dùng phản ánh ứng dụng chậm, giật hoặc tốn RAM, chúng ta cần tìm nguyên nhân trước khi sửa. Instruments (bộ công cụ phân tích hiệu năng của Apple) cung cấp các công cụ đo CPU, bộ nhớ và quá trình hiển thị. Bài học giúp phân biệt các loại vấn đề, cách đo và cách kiểm tra thay đổi có thật sự cải thiện hiệu năng hay không.

## Cách hoạt động

Workflow: reproduce trên cùng device/build → ghi chỉ số baseline → chọn instrument (Time Profiler, Allocations, Memory Graph, Hitches) → khoanh vùng root cause → sửa đúng nguyên nhân → đo lại cùng điều kiện. Ưu tiên số đo đáng tin cậy thay vì chỉ nhìn RAM tức thời.

## Các khái niệm và cách sử dụng

Performance optimization dựa trên đo lường, không chỉ cảm giác. Main thread (luồng thực thi) xử lý UI; long synchronous (đồng bộ, caller phải chờ) task, decode ảnh lớn, layout liên tục và I/O gây hitch/hang. Memory leak (rò rỉ bộ nhớ) khác memory spike (bộ nhớ tăng đột biến) và cache (bộ nhớ đệm) hợp lệ.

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
4. Regression (lỗi tái xuất hiện sau thay đổi) test, rollout có kiểm soát, theo dõi metrics. Không đưa số liệu cải thiện vào CV khi chưa đo.

```swift
import os

let logger = Logger(subsystem: "com.example.app", category: "network")

func logRequest(status: Int) {
    logger.info("HTTP status: \(status, privacy: .public)")
}
```

Không log access token (token gọi API được bảo vệ), SMS, số điện thoại hay dữ liệu thanh toán. Crash report (báo cáo ứng dụng bị dừng bất thường) cần symbolication (chuyển địa chỉ stack thành tên hàm/dòng mã) bằng dSYM (thông tin ký hiệu debug của binary) đúng build UUID; xem exception type, crashed thread, stack và breadcrumbs đã redact. MetricKit có diagnostic/metric payload tùy OS. Dùng breakpoint symbolic, LLDB po, view debugger, network inspection với dữ liệu test.

**Liên hệ:** BIDU scrolling/Texture, Watch Faces ảnh lớn, Map4D rendering, Call ID extension memory, FastVPN test transfer.

## Performance và debugging chuyên sâu

### Quy trình đo lường

1. Reproduce trên device thật/release build phù hợp; ghi iOS version, data size, steps.
2. Chọn metric: cold/warm launch, frame hitch, peak memory, CPU, network elapsed/p95, energy, crash rate.
3. Capture baseline bằng Instruments/Xcode Organizer; tìm bottleneck bằng call stack/allocations/metrics.
4. Sửa một nguyên nhân, đo lại cùng khối lượng công việc, kiểm tra regression và trade-off.

Không kết luận tối ưu chỉ từ cảm giác hoặc simulator; không tự gán số liệu cải thiện khi chưa đo.

### Main thread, scrolling và layout

60Hz có khoảng 16.7ms mỗi frame, 120Hz khoảng 8.3ms; đây là tổng frame budget (khoảng thời gian dành cho mỗi khung hình), app không sở hữu toàn bộ thời gian. Main thread bận sync I/O, JSON decode, image decode, layout repeated, expensive cell configuration gây hitch. Time Profiler tìm hot stack; Animation Hitches/Core Animation phân tích frame; System Trace xem thread scheduling. Giảm data work trên main, downsample ảnh, stable cell IDs, pagination và prefetch bounded.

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

Dùng iOS 15+ và Instruments Points of Interest/OS signpost để đo interval, không log PII/token. Logger structured privacy, correlation ID không chứa dữ liệu người dùng. URLSessionTaskMetrics phân tích network phases; cache/connection reuse ảnh hưởng metrics.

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

## Đi từ triệu chứng đến phép đo

User báo gallery cuộn giật: ghi reproduce steps, device/OS/build/data, đo animation hitches và Time Profiler. Nếu main block vì decode thumbnail, giảm decode size và concurrency; nếu constraint/layout lặp, tách nguyên nhân; nếu RAM tăng qua mỗi pop, trace retained objects. Đo trước-sau cùng khối lượng công việc, không quyết định tối ưu bằng cảm giác.

## Kiểm tra kiến thức

### 1. Memory Graph không thấy leak nhưng RAM tăng?

Có thể retention hợp lệ hoặc bloat: cache không giới hạn, decoded images, retained snapshot, buffer hoặc resource ngoài object graph; Memory Graph không thể tự chứng minh mọi allocation là leak. Dùng Allocations generations, VM tracker phù hợp và quan sát lần lặp. Thu nhỏ cache/payload hoặc release resource đúng vòng đời.

### 2. App lag nhưng CPU thấp?

Có thể main thread bị block chờ lock/semaphore/I/O, GPU/compositing bottleneck, scheduling hoặc network latency. CPU trung bình thấp không bảo đảm frame không hitch. Dùng Time Profiler/System Trace/animation hitches và signpost để phân biệt công việc tính toán, blocking và time-to-content.

### 3. dSYM dùng sai build có symbolicate được?

Cần dSYM UUID khớp binary/build architecture tương ứng. Sai dSYM có thể không symbolicate hoặc cho kết quả không đáng tin. Lưu artifact/dSYM theo build, verify UUID và dùng symbolication phù hợp, đối chiếu OS/version và crash context.

### Câu hỏi ôn tập bổ sung

**Leak vs memory spike?**

Leak là resource không còn cần mà vẫn bị giữ, ví dụ VC sau pop. Spike là RAM tăng tạm do decode ảnh, import nhiều records hoặc batch payload, rồi có thể giảm. Dùng Allocations/Memory Graph qua nhiều lần lặp để phân biệt retention và peak; giải pháp tương ứng ownership hoặc giới hạn memory/concurrency.

**News feed lag?**

Reproduce scroll trên thiết bị thật và đo hitches/Time Profiler. Kiểm tra image decode full-size, cache miss, main-thread mapping, constraint/layout lặp và cell reuse. Tối ưu bottleneck, giới hạn prefetch và apply snapshot theo batch; đo lại cùng dữ liệu, không mặc định đổi framework.

**Crash production không reproduce?**

Symbolicate, phân nhóm OS/version/device, tìm pattern, thêm log an toàn, tạo regression test.

**ARC có tự xử lý retain cycle?**

Không. Nếu A và B giữ strong nhau và không còn owner bên ngoài, retain count vẫn khác 0, ARC không tự phá vòng. Dùng weak/unowned theo vòng đời phù hợp, hủy callbacks/subscriptions/task dài và kiểm tra Memory Graph. Không dùng weak tất cả vì có thể làm owner mất quá sớm.

**60Hz vs 120Hz frame budget?**

Khoảng 16.7ms vs 8.3ms tổng frame; app chỉ một phần, main/GPU/layout cần đo, không assume FPS luôn cố định.

## Bài thực hành

- Gallery ảnh lớn đo peak memory trước/sau downsample; tạo retain cycle và sửa bằng Memory Graph; profile một API + JSON decode.
- Profile Gallery với Time Profiler/Allocations/Memory Graph, ghi baseline và số đo sau downsampling ảnh.

**Bài trước:** [Unit Test, Integration Test, UI Test và Swift Testing](testing.md)

**Bài tiếp theo:** [Dependencies, Signing, CI/CD và App Store Release](release.md)
