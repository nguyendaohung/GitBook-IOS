# Ôn tập tổng hợp và bài tập phỏng vấn iOS

Phần này dành cho lúc đã học các chương. Mỗi tình huống là một câu hỏi mở để vận dụng Swift, concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian), network, security hoặc framework; hãy tự trả lời trước rồi so với gợi ý và quay lại bài học nếu chưa hiểu cơ chế.

## Cách sử dụng bộ câu hỏi

Đây không phải một danh sách câu trả lời để thuộc lòng. Hãy dành khoảng một phút tự giải thích: vấn đề là gì, cơ chế nào giải quyết, trade-off và cách test. Những câu trả lời dưới đây là gợi ý, không phải kinh nghiệm dự án được xác nhận.

## Swift và thuật toán

**1. Khi nào sử dụng struct, khi nào class?**

Em ưu tiên chọn theo cách dữ liệu cần được sử dụng chứ không mặc định struct luôn nhanh hơn. Ví dụ màn hình Edit một Watch Face cần bản draft để Cancel bỏ thay đổi, struct giúp giữ ngữ nghĩa giá trị. Nếu đó là ViewModel (thành phần xử lý state và intent cho View) hoặc SessionManager nhiều nơi cần tham chiếu cùng một instance, class hoặc actor phù hợp hơn tùy isolation. Struct vẫn có thể chứa reference, vì thế phải xem ownership (quyền sở hữu và quản lý vòng đời); về tốc độ em đo allocation (cấp phát bộ nhớ), ARC (cơ chế đếm tham chiếu tự động), copy/mutation và cache (bộ nhớ đệm) locality bằng Instruments (bộ công cụ phân tích hiệu năng của Apple) trên Release. [Ôn lại Struct/Class](fundamentals/struct-vs-class.md).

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

Trước hết em xác định đó là I/O chờ server hay công việc tính toán như decode/downsample ảnh. URLSession (API Apple để thực hiện network transfer) async có thể suspend, nhưng một hàm synchronous (đồng bộ, caller phải chờ) decode chạy trên MainActor (actor dùng cho state và công việc UI) vẫn block UI. Em tách xử lý đắt sang dependency có isolation/execution phù hợp, giới hạn concurrency, trả kết quả value/ID rồi update UI ở MainActor. Nếu người dùng scroll/pop thì cancel và kiểm tra ID để kết quả cũ không ghi vào màn hình mới. Sau đó đo Time Profiler/hitches để xác nhận. [Concurrency](multi-thread/README.md).

**5. Nếu cần tải 1.000 ảnh thì xử lý thế nào?**

Em không tải đồng thời 1.000 ảnh. Với Gallery, chỉ ưu tiên ảnh đang ở viewport (vùng nội dung đang hiển thị) và prefetch (tải trước) giới hạn cho row sắp hiện. Image pipeline (chuỗi bước xử lý) dùng request compression phù hợp, downsample theo size pixel, memory/disk cache có giới hạn và dedup request cùng key. Khi cell reuse (tái sử dụng ô hiển thị) em hủy subscription/task đang giữ và so stable item ID trước gán ảnh. Nếu tải file offline thì dùng bounded TaskGroup (nhóm tác vụ con có phạm vi quản lý) hoặc background URLSession theo yêu cầu. Em đo scrolling hitches và peak RAM trên device. [Cell reuse](fundamentals/reuse-uitableviewcell.md) · [TaskGroup](multi-thread/structured-concurrency.md).

**6. Call API ở luồng nào? Làm sao gọi nhiều API?**

Em có thể gọi URLSession async từ MainActor vì lúc đợi I/O task suspend, không giữ main thread chờ. Nhưng parsing hoặc sort dữ liệu lớn phải đặt đúng isolation/executor, tránh công việc tính toán trên main. Với hai API độc lập em dùng async let; số lượng động dùng TaskGroup có giới hạn; nếu B cần ID từ A thì await A trước. Các request cần chuyển đổi lỗi, cancellation, timeout và chỉ cập nhật state trên owner. Với callback legacy DispatchGroup có thể chờ completion nhưng không tự quản lý error/cancel. [API Client](networking/api-client.md).

**7. Vì sao main queue là serial?**

Main queue chạy từng công việc theo môi trường main thread để UIKit cập nhật hierarchy, xử lý touch và rendering state nhất quán. Serial không có nghĩa mọi thao tác toàn app đều phải main; em chỉ đưa UI mutation lên MainActor, tách work nặng. Không gọi DispatchQueue.main.sync từ main vì bên gọi chờ block chạy mà main đang bận chờ bên gọi, gây deadlock. [GCD](multi-thread/gcd.md).

**8. @StateObject và @ObservedObject có gì khác?**

Với ObservableObject, em dùng @StateObject khi view là owner muốn model sống theo identity; @ObservedObject khi parent/coordinator inject model để child quan sát. SwiftUI tạo lại View struct nhiều lần, nếu tạo model mới tùy ý ở child có thể reset state hoặc gọi API lặp. Từ iOS 17 Observation, model @Observable có thể được owner giữ bằng @State, child dùng @Bindable nếu cần binding. Em kiểm tra lifecycle pop/push, identity và cancellation. [State và Layout](ui-+-autolayout/swiftui-state-layout.md).

## Networking, authentication và dữ liệu

**9. Face ID có phải login server không?**

Không. Face ID kiểm tra policy xác thực tại thiết bị; app nhận success/failure, không đọc biometric template và không biết đó là account nào của ứng dụng. Em map account ID được lựa chọn với credential bảo vệ trong Keychain; sau local authentication, backend xác minh credential để tạo/refresh session. Nếu logout revoke refresh token thì token đó không thể dùng Quick Login. Muốn logout rồi vẫn login nhanh phải có credential riêng do backend cấp theo consent/revocation; nếu không yêu cầu full login. [Authentication và Security](ios-system-frameworks/authentication-security.md) · [Keychain](data-stroage/keychain-access.md).

**10. Nhiều request bị 401 cùng lúc thì làm sao?**

Em phân loại 401 theo quy ước trước. Nếu access token hết hạn, SessionManager giữ một in-flight refresh task; ba request cùng chờ, token mới được lưu an toàn rồi retry có giới hạn. Refresh endpoint không qua interceptor tạo vòng lặp. Nếu server xác nhận refresh invalid/revoked, kết thúc phiên; timeout hoặc 5xx thì cho retry theo policy chứ không mặc định logout. Khi logout/chuyển account, tăng generation và bỏ response phiên cũ. Test ba 401 đồng thời và logout trong lúc refresh. [Actor và single-flight](multi-thread/structured-concurrency.md).

**11. SwiftData khác Core Data?**

Cả hai hỗ trợ persistent object graph/context theo quy ước Apple. SwiftData dùng @Model, ModelContainer, ModelContext, @Query và Observation; thuận tiện Swift-first/SwiftUI, yêu cầu OS tương ứng. Core Data có API/store/migration/tooling lâu đời và hỗ trợ dự án cũ. Em chọn theo deployment target, schema, migration risk và khối lượng công việc, không chuyển chỉ vì SwiftData mới. Dùng context isolation và DTO/ID khi qua actor; test mở store phiên bản cũ. [Persistence](data-stroage/README.md).

## Reactive Programming

**12. flatMapLatest khác flatMapFirst?**

Em nhìn vào business semantics. Search chỉ quan tâm chữ mới nhất nên flatMapLatest chuyển subscription sang request mới, hủy inner cũ theo quy ước và kiểm tra kết quả cũ không còn phù hợp. Login submit một lần khi loading nên flatMapFirst bỏ tap trong khi inner đang chạy. Dữ liệu phải ghi đủ có thể cần concatMap; cancel local không đảm bảo server chưa xử lý POST. Payment order cần idempotency riêng. [Operators](rxswift-+-mvvm-+-clean-architure/operators-composition.md).

**13. retry(2) trong RxSwift có bao nhiêu attempt?**

Tối đa hai lần subscribe: lần đầu và một retry nếu lỗi. Em chỉ retry lỗi transient thích hợp, có giới hạn và backoff; lỗi 401 đi qua refresh policy riêng, lỗi decode/validation không tự retry. Với POST tạo order, kiểm tra idempotency quy ước trước replay; nếu timeout và server có thể đã tạo, query trạng thái trước.

## Câu hỏi tình huống nâng cao

**14. Widget cập nhật thế nào khi main app bị kill?**

Em tách lifecycle của main app khỏi Widget Extension. Main app ghi snapshot vào App Group rồi yêu cầu WidgetCenter reload kind; iOS quyết định khi gọi TimelineProvider và render entries, không đảm bảo refresh ngay. Khi main app bị kill, widget có thể hiển thị dữ liệu đã lưu hoặc system gọi extension theo policy. Interactive widget dùng AppIntent thực hiện hành động nhỏ và ghi shared data; không phụ thuộc ViewModel in-memory. [WidgetKit](ios-system-frameworks/widgetkit-app-intents.md).

**15. User mua premium nhưng app bị crash trước khi cấp quyền?**

Em verify transaction rồi xử lý delivery idempotent theo transaction ID; nếu backend là nguồn entitlement, đợi backend xác nhận trước finish. Khi app mở lại, listener/reconcile currentEntitlements và giao dịch chưa finish giúp xử lý trạng thái. Nếu đã cấp quyền nhưng chưa finish, không cấp lần hai. Không tự xác định entitlement bởi một boolean trong UserDefaults. [StoreKit](monetization/storekit.md).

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
