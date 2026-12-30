# Ôn tập tổng hợp và bài tập phỏng vấn iOS

Phần này dành cho lúc đã học các chương. Mỗi tình huống là một câu hỏi mở để vận dụng Swift, concurrency, network, security hoặc framework; hãy tự trả lời trước rồi so với gợi ý và quay lại bài học nếu chưa hiểu cơ chế.

## Cách sử dụng bộ câu hỏi

Đây không phải một danh sách câu trả lời để thuộc lòng. Hãy dành khoảng một phút tự giải thích: vấn đề là gì, cơ chế nào giải quyết, trade-off và cách test. Những câu trả lời dưới đây là gợi ý, không phải kinh nghiệm dự án được xác nhận.

## Swift và thuật toán

**1. Khi nào sử dụng struct, khi nào class?**

Chọn theo semantics. Model Face hoặc UI state cần bản sao độc lập phù hợp struct. Controller, service hoặc object cần chia sẻ identity phù hợp class. COW có thể trì hoãn sao chép backing storage, nhưng không đảm bảo deep copy/thread safety. Đo allocation/copy/ARC khi cần. [Ôn lại Struct/Class](fundamentals/struct-vs-class.md).

**2. Loại bỏ phần tử trùng mà vẫn giữ thứ tự?**

Dùng Set để theo dõi phần tử đã thấy, sau đó filter Array theo thứ tự ban đầu. Array(Set(array)) có thể thay đổi thứ tự. Cách một vòng duyệt và Set có độ phức tạp thời gian kỳ vọng O(n), bộ nhớ O(n).

```swift
func stableUnique<T: Hashable>(_ values: [T]) -> [T] {
    var seen = Set<T>()
    return values.filter { seen.insert($0).inserted }
}
```

**3. Tìm phần tử lớn thứ hai phân biệt giá trị?**

Xác định yêu cầu: second distinct maximum, không phải phần tử ở vị trí thứ hai sau khi sort. Duyệt một lần, giữ largest và second; cập nhật khi thấy giá trị mới, bỏ duplicate largest. Nếu không có hai giá trị khác nhau, trả nil.

```swift
func secondLargest(_ values: [Int]) -> Int? {
    var largest: Int?
    var second: Int?
    for value in values {
        if let max = largest {
            if value > max {
                second = max
                largest = value
            } else if value < max && (second.map { value > $0 } ?? true) {
                second = value
            }
        } else {
            largest = value
        }
    }
    return second
}
```

Test [] → nil, [3, 3] → nil, [3, 3, 2, 1] → 2 và [-2, -5] → -5. Thời gian O(n), bộ nhớ bổ sung O(1). Sắp xếp giảm dần tập distinct là phương án dễ hiểu hơn nhưng tốn chi phí sort.

## UI, lifecycle và concurrency

**4. Khi xử lý một task CPU nặng, làm sao tránh block main?**

Tôi tách phần tính toán khỏi UI, chọn executor/queue phù hợp và chỉ update state/UI trên main actor. GCD, OperationQueue hoặc Swift Concurrency tùy kiến trúc. async không tự làm mọi tính toán chạy background. Kiểm tra bằng Time Profiler, cancellation và ownership. [Concurrency](multi-thread/README.md).

**5. Nếu cần tải 1.000 ảnh thì xử lý thế nào?**

Không khởi tạo đồng thời 1.000 request/decode. Tôi ưu tiên ảnh trong viewport, prefetch giới hạn, dùng cache/downsampling, bounded TaskGroup hoặc async Operation có lifecycle đúng để giới hạn request. Khi cell reuse thì cancel và check stable ID. Không dùng 1.000 blocking semaphore waits. Nếu cần download trong background app lifecycle, xem background URLSession riêng. [Cell reuse](fundamentals/reuse-uitableviewcell.md) · [TaskGroup](multi-thread/structured-concurrency.md).

**6. Call API ở luồng nào? Làm sao gọi nhiều API?**

URLSession async không block thread lúc chờ network; gọi từ main actor được. Mapping CPU nặng cần isolation phù hợp. Hai API độc lập dùng async let hoặc TaskGroup; với callback legacy dùng DispatchGroup, quản lý error và cancellation. Nếu API phụ thuộc response trước, chạy tuần tự. [API Client](networking/api-client.md).

**7. Vì sao main queue là serial?**

Main queue lập lịch block tuần tự trên main thread, đảm bảo UIKit nhận các thao tác UI theo môi trường thực thi phù hợp. Thread và queue khác nhau; dùng main actor cho compiler isolation của UI state. Không gọi sync lên main từ main. [GCD](multi-thread/gcd.md).

**8. @StateObject và @ObservedObject có gì khác?**

StateObject quản lý identity/lifetime của ObservableObject do view sở hữu; ObservedObject quan sát instance do owner khác inject. iOS 17+ Observation có cách dùng @Observable. View có thể bị tái tạo nhiều lần, nên tránh phụ thuộc init như lifecycle một lần. [State và Layout](ui-+-autolayout/swiftui-state-layout.md).

## Networking, authentication và dữ liệu

**9. Face ID có phải login server không?**

Không. LocalAuthentication xác minh user với hệ điều hành hoặc giúp mở Keychain item được bảo vệ. App dùng session credential còn hiệu lực hoặc refresh với backend. Không lưu password chỉ để login lại, không gửi biometric data cho backend. Backend quyết định session/revocation và authorization. [Keychain](data-stroage/keychain-access.md).

**10. Nhiều request bị 401 cùng lúc thì làm sao?**

Gom các request cần refresh theo cơ chế single-flight, đợi một kết quả rồi retry request hợp lệ tối đa một lần theo policy. Nếu refresh fail thì invalidate session và yêu cầu đăng nhập lại. Không refresh đệ quy. [Actor và single-flight](multi-thread/structured-concurrency.md).

**11. SwiftData khác Core Data?**

SwiftData dùng @Model, ModelContainer, ModelContext và @Query (iOS 17+). Core Data dùng NSManagedObjectModel/Context và có tooling lâu đời hơn. Chọn theo target, migration, workload và test khả năng tương thích. Managed models không tự an toàn qua thread/actor; truyền DTO hoặc ID rồi resolve ở context đích. [Persistence](data-stroage/README.md).

## Reactive Programming

**12. flatMapLatest khác flatMapFirst?**

Search thường chỉ quan tâm request mới nhất: flatMapLatest dispose inner cũ. Submit button thường không muốn gửi thêm request lúc đang xử lý: flatMapFirst bỏ trigger mới khi inner active. Cancel local không đảm bảo đảo ngược side effect trên backend, vì vậy order/payment cần idempotency. [Operators](rxswift-+-mvvm-+-clean-architure/operators-composition.md).

**13. retry(2) trong RxSwift có bao nhiêu attempt?**

Tối đa hai lần subscribe (lần đầu và một retry). Xác định retryable error, giới hạn số lần và backoff. Không retry mọi request vô điều kiện.

## Tính năng iOS và vận hành

| Tình huống | Điều cần giải thích | Học lại |
| --- | --- | --- |
| StoreKit transaction success | Verify, deliver idempotent, cập nhật entitlement, finish sau delivery; pending/unverified không grant | [StoreKit](monetization/storekit.md) |
| VPN start không có kết nối | Quan sát NEVPNStatus; permission, configuration, provider readiness và timeout | [NetworkExtension](networking/network-vpn.md) |
| Call Directory reload fail | Enabled, sort tăng/dedup, snapshot version, tài nguyên và lỗi system | [CallKit](ios-system-frameworks/callkit.md) |
| Watch gửi dữ liệu khi không reachable | sendMessage interactive; transferFile queued, copy temporary URL ở receiver | [WatchConnectivity](apple-watch/watch-connectivity.md) |
| UI lag sau release | Reproduce, đo baseline, tìm bottleneck, fix nhỏ và đo lại | [Instruments](production/performance.md) |

## Tự ôn bằng cách thực hành

Tạo một màn hình Gallery load list, hiển thị ảnh, chọn favorite, mở detail rồi pop. Sau đó giải thích cách giữ state, cancellation, release object, persistence và test. Khi trả lời phỏng vấn, chỉ nêu số liệu hoặc công nghệ đã có bằng chứng/kinh nghiệm thực sự.

[Tham khảo câu hỏi iOS – FxStudio](https://fxstudio.dev/ios-swift-tuyen-tap-cac-cau-hoi-cho-phong-van/)
