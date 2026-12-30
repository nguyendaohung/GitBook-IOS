# Tra cứu thuật ngữ iOS và Swift

Mỗi thuật ngữ được giữ nguyên tiếng Anh để chúng ta dễ đọc tài liệu chính thức và trao đổi kỹ thuật. Khi gặp một thuật ngữ khó trong bài, hãy đọc chú thích trong ngoặc ngay sau từ đó. Trang này là nơi tra cứu thêm khi cần; không cần học thuộc toàn bộ bảng. Một số từ có nhiều nghĩa tùy ngữ cảnh, chẳng hạn extension của Swift khác App Extension, subscription trong RxSwift khác gói thuê bao StoreKit.

## B

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@Bindable` | tạo binding tới thuộc tính observable |
| `@Binding` | liên kết tới state của owner khác |
| backend | máy chủ cung cấp dữ liệu và nghiệp vụ |
| background | đang ở hậu cảnh |
| backing storage | vùng lưu trữ thực |
| backoff | khoảng trì hoãn tăng có kiểm soát giữa các lần thử |
| backpressure | điều tiết lượng dữ liệu nguồn phát theo khả năng xử lý |
| bandwidth | năng lực truyền dữ liệu |
| barrier | công việc độc quyền trên queue thích hợp |
| benchmark | phép đo hiệu năng có kiểm soát |
| binding | liên kết tới một nguồn giá trị |
| biometric | xác thực sinh trắc học |
| bitmap | ảnh đã biểu diễn theo pixel |
| bootstrap | khởi tạo và khôi phục trạng thái ban đầu |
| bounds | hệ tọa độ và kích thước nội bộ của view |
| branch | nhánh tham chiếu tới lịch sử commit |
| build number | số định danh bản build |
| bundle ID | định danh app/target |
| business rule | quy tắc nghiệp vụ |

## E

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@Environment` | truy cập giá trị/dependency từ môi trường view |
| `@EnvironmentObject` | đối tượng ObservableObject được inject theo cây view |
| emission | lần phát giá trị |
| encapsulation | đóng gói |
| Encodable | giao thức mã hóa model thành dữ liệu |
| encoding | mã hóa thành định dạng trao đổi |
| endpoint | địa chỉ hoặc thao tác API |
| entitlement | quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh |
| escaping closure | closure có thể tồn tại sau khi hàm trả về |
| event | sự kiện |
| executor | cơ chế lập lịch thực thi task |
| existential | kiểu bao gói một giá trị tuân protocol |
| extension | thành phần mở rộng chạy theo lifecycle hệ thống |

## M

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@Model` | macro khai báo model lưu trữ SwiftData |
| macro | cơ chế sinh hoặc biến đổi mã nguồn lúc biên dịch |
| MainActor | actor dùng cho state và công việc UI |
| managed object | đối tượng thuộc context quản lý |
| Maybe | trait có thể có một giá trị hoặc complete rỗng |
| memberwise initializer | hàm khởi tạo theo các thuộc tính |
| memory footprint | dung lượng bộ nhớ sử dụng |
| Memory Graph | đồ thị quan hệ giữ đối tượng trong bộ nhớ |
| memory leak | rò rỉ bộ nhớ |
| memory pressure | áp lực bộ nhớ |
| memory spike | bộ nhớ tăng đột biến |
| merge | gộp lịch sử nhánh |
| migration | nâng cấp cấu trúc dữ liệu |
| mock | đối tượng kiểm thử tương tác theo kỳ vọng |
| ModelActor | actor có context SwiftData được cô lập |
| ModelContainer | thành phần quản lý schema và store SwiftData |
| ModelContext | vùng làm việc theo dõi CRUD của SwiftData |
| monotonic clock | đồng hồ không lùi do đổi giờ hệ thống |
| Moya | lớp trừu tượng API endpoint trên Alamofire |
| mutable | có thể thay đổi |
| mutating | từ khóa cho phép phương thức sửa giá trị của kiểu giá trị |
| mutation | thao tác thay đổi dữ liệu |
| MVC | Model–View–Controller, kiến trúc lớp trình bày |
| MVP | Model–View–Presenter, kiến trúc lớp trình bày |
| MVVM | Model–View–ViewModel, kiến trúc lớp trình bày |

## O

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@Observable` | macro tổng hợp cơ chế quan sát |
| `@ObservedObject` | wrapper quan sát model được cung cấp |
| OAuth 2.0 | giao thức cấp quyền truy cập |
| object | đối tượng |
| object identity | định danh của đối tượng |
| Observable | luồng sự kiện có thể subscribe |
| ObservableObject | giao thức đối tượng phát thay đổi |
| observation | cơ chế quan sát thay đổi |
| Observer | bên nhận sự kiện |
| OCP | nguyên tắc mở rộng mà hạn chế sửa code có sẵn |
| offline-first | thiết kế ưu tiên khả năng làm việc không có mạng |
| offset | vị trí bắt đầu lấy trang |
| OIDC | OpenID Connect, lớp xác thực trên OAuth |
| OOP | lập trình hướng đối tượng |
| opaque type | kiểu cụ thể được ẩn với caller |
| OperationQueue | hàng đợi Operation có trạng thái và dependency |
| Optional | kiểu có thể chứa giá trị hoặc nil |
| outer stream | luồng bên ngoài |
| overload | nạp chồng hàm theo signature |
| override | ghi đè phương thức kế thừa |
| owner | thành phần quản lý dữ liệu hoặc vòng đời |
| ownership | quyền sở hữu và quản lý vòng đời |

## Q

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@Query` | wrapper truy vấn SwiftData tích hợp SwiftUI |
| QoS | mức ưu tiên chất lượng dịch vụ |
| queue | hàng đợi công việc |

## S

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| `@State` | nguồn state cục bộ do SwiftUI quản lý |
| `@StateObject` | wrapper sở hữu ObservableObject theo identity |
| safe area | vùng bố trí tránh phần bị che của hệ thống |
| sandbox | phạm vi dữ liệu/quyền riêng của app |
| scene | phiên giao diện ứng dụng |
| scheduler | cơ chế lập lịch thao tác hoặc delivery |
| schema | cấu trúc và quy tắc dữ liệu |
| scheme | cấu hình hành động build/run/test của Xcode |
| SDK | bộ công cụ và thư viện phát triển |
| Secure Enclave | thành phần phần cứng bảo vệ một số khóa và dữ liệu |
| semaphore | cơ chế đếm quyền truy cập |
| Sendable | contract kiểu dữ liệu truyền an toàn qua miền concurrency |
| separation of concerns | phân tách trách nhiệm |
| serial queue | hàng đợi thực thi từng việc |
| server-side | xử lý ở phía backend |
| session | phiên đăng nhập hoặc kết nối |
| session generation | phiên bản phiên dùng để loại kết quả cũ |
| shallow copy | sao chép giá trị/tham chiếu bề mặt |
| sharing | chia sẻ execution/nguồn đang chạy |
| side effect | tác động bên ngoài giá trị trả về |
| Signal | trait RxCocoa cho event không replay |
| signing | ký mã hoặc dữ liệu |
| silent push | push hỗ trợ đánh thức/cập nhật dữ liệu theo điều kiện |
| Single | trait một success hoặc failure khi kết thúc |
| single-flight | nhiều caller cùng chờ một tác vụ |
| Singleton | mẫu quản lý một instance dùng chung |
| snapshot | bản chụp trạng thái tại một thời điểm |
| SOLID | năm nguyên tắc thiết kế phần mềm |
| source of truth | nguồn dữ liệu chuẩn |
| spy | đối tượng ghi lại các lời gọi |
| SRP | nguyên tắc một lý do thay đổi |
| SSL pinning | ràng buộc bổ sung danh tính/chứng chỉ server |
| stable ID | định danh ổn định |
| stack | vùng bộ nhớ ngăn xếp |
| standard library | thư viện chuẩn Swift |
| state | trạng thái hiện tại |
| state machine | mô hình trạng thái và chuyển tiếp |
| static dispatch | lựa chọn lời gọi dựa trên thông tin kiểu |
| stored property | thuộc tính lưu trữ giá trị |
| StoreKit | framework cung cấp giao dịch In-App Purchase |
| Strategy | mẫu thay đổi thuật toán qua contract |
| stream | luồng giá trị theo thời gian |
| strong reference | tham chiếu mạnh |
| struct | kiểu cấu trúc |
| structured concurrency | quản lý lifetime tác vụ theo cấu trúc |
| stub | dependency trả dữ liệu được định sẵn |
| Subject | đối tượng vừa nhận vừa phát sự kiện |
| Subscriber | bên nhận giá trị từ Publisher |
| subscription | lượt đăng ký nhận luồng hoặc gói thuê bao theo ngữ cảnh |
| suspended | bị tạm ngừng thực thi |
| suspension | tạm dừng task mà không giữ thread chờ |
| Swift extension | phần mở rộng một kiểu Swift |
| SwiftData | framework lưu trữ dùng model Swift |
| SwiftUI | framework mô tả giao diện theo state |
| symbolication | chuyển địa chỉ stack thành tên hàm/dòng mã |
| synchronization | đồng bộ truy cập tài nguyên |
| synchronous | đồng bộ, caller phải chờ |

## A

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| abstraction | trừu tượng hóa |
| access control | kiểm soát phạm vi truy cập |
| access token | token gọi API được bảo vệ |
| accessibility | khả năng tiếp cận của người dùng |
| actor | kiểu bảo vệ truy cập state |
| actor isolation | cô lập truy cập state theo actor |
| actor reentrancy | actor có thể xử lý việc khác khi task suspend |
| Adapter | mẫu chuyển đổi giao diện tương thích |
| Alamofire | thư viện HTTP xây trên URLSession |
| allocation | cấp phát bộ nhớ |
| Allocations | công cụ theo dõi cấp phát bộ nhớ |
| analytics | thu thập và phân tích sự kiện sử dụng |
| AnyCancellable | đối tượng quản lý việc hủy subscription Combine |
| API | giao diện giao tiếp giữa các thành phần/hệ thống |
| APNs | Apple Push Notification service |
| App Extension | thành phần mở rộng của ứng dụng |
| App Groups | container dùng chung giữa các target được cấp quyền |
| App Intent | hành động app khai báo cho hệ thống |
| ARC | cơ chế đếm tham chiếu tự động |
| archive | gói build phục vụ phân phối |
| assertion | điều kiện cần xác nhận trong test |
| associatedtype | kiểu liên quan do implementation xác định |
| asynchronous | bất đồng bộ |
| atomic write | ghi thay thế file theo cách tránh đọc file dở dang |
| ATS | App Transport Security, chính sách an toàn kết nối |
| ATT | App Tracking Transparency, quyền liên quan tracking |
| attribution | gắn kết quả với nguồn acquisition/campaign |
| audience | đối tượng mà token được cấp cho |
| authentication | xác thực danh tính |
| authorization | kiểm tra quyền truy cập |
| Authorization Code | mã cấp quyền ngắn hạn |
| auto-renewable subscription | gói đăng ký tự động gia hạn |
| autosave | cơ chế tự lưu theo framework |

## C

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| cache | bộ nhớ đệm |
| cache key | khóa định danh dữ liệu cache |
| callback | hàm được gọi lại khi có sự kiện hoặc kết quả |
| cancellation | yêu cầu hủy tác vụ |
| capture | giữ biến từ phạm vi bên ngoài |
| capture list | danh sách quy định cách closure giữ biến |
| cell reuse | tái sử dụng ô hiển thị |
| certificate | chứng thư xác minh danh tính ký |
| certificate pinning | ràng buộc bổ sung theo chứng chỉ hoặc khóa server |
| child task | tác vụ con |
| CI/CD | tích hợp và chuyển giao/phát hành tự động |
| class | kiểu lớp |
| clean architecture | tổ chức lớp với quy tắc phụ thuộc hướng vào nghiệp vụ |
| client-side | xử lý ở phía ứng dụng |
| closure | hàm có thể giữ dữ liệu của phạm vi bên ngoài |
| Codable | giao thức hỗ trợ mã hóa và giải mã dữ liệu |
| cold stream | luồng tạo execution riêng khi subscribe theo contract |
| commit | bản ghi thay đổi mã nguồn |
| compile time | thời điểm biên dịch |
| Completable | trait chỉ báo completed hoặc error |
| completion handler | hàm nhận kết quả khi công việc kết thúc |
| complication | thông tin nhỏ trên mặt đồng hồ |
| component | thành phần giao diện tái sử dụng |
| compositing | ghép các lớp nội dung hiển thị |
| composition | ghép các thành phần để tạo hành vi |
| composition root | nơi tạo và lắp ghép dependency |
| compression resistance | ưu tiên chống ép nhỏ nội dung |
| computed property | thuộc tính được tính khi truy cập |
| concurrency | nhiều công việc tiến triển trong cùng khoảng thời gian |
| concurrent queue | hàng đợi cho phép nhiều việc tiến triển |
| configuration | tập tham số cấu hình |
| conflict | xung đột thay đổi |
| conflict policy | quy tắc xử lý xung đột |
| conformance | sự tuân thủ giao thức |
| constraint | ràng buộc bố cục |
| consumable | sản phẩm tiêu hao |
| content hugging | ưu tiên chống kéo giãn nội dung |
| contentInset | khoảng chèn quanh nội dung cuộn |
| contentOffset | độ dịch nội dung cuộn |
| continuation | cầu nối kết quả callback sang async |
| control flow | luồng điều khiển |
| Coordinator | đối tượng điều phối điều hướng |
| copy-on-write | sao chép khi ghi |
| Core Data | framework quản lý object graph và persistence |
| coupling | mức độ phụ thuộc giữa các thành phần |
| coverage | mức bao phủ code khi kiểm thử |
| COW | sao chép khi ghi |
| CPU cache locality | mức độ gần nhau của dữ liệu trong cache CPU |
| crash report | báo cáo ứng dụng bị dừng bất thường |
| credential | thông tin chứng thực |
| CRUD | tạo, đọc, cập nhật, xóa dữ liệu |
| CSRF | giả mạo yêu cầu từ ngữ cảnh khác |
| cursor | mốc tiếp tục lấy trang |

## D

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| data flow | luồng dữ liệu |
| data race | truy cập đồng thời không đồng bộ vào dữ liệu có ghi |
| deadlock | các công việc chờ nhau không thể tiến triển |
| deallocation | giải phóng bộ nhớ |
| debounce | chờ yên lặng trước khi phát |
| declarative | mô tả giao diện theo trạng thái |
| Decodable | giao thức giải mã dữ liệu thành model |
| decoding | giải mã thành dữ liệu có kiểu |
| deep copy | sao chép cả đối tượng con |
| deep link | liên kết mở một đích trong app |
| deinit | hàm chạy khi đối tượng được giải phóng |
| Delegate | giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác |
| delegation | đẩy xử lý truy vấn về data source |
| delivery | việc chuyển kết quả hoặc cấp quyền theo ngữ cảnh |
| demand | số lượng giá trị subscriber yêu cầu |
| dependency | thành phần mà code cần để hoạt động |
| dependency injection | cấp dependency từ bên ngoài |
| dependency inversion | đảo ngược hướng phụ thuộc vào abstraction |
| dependency tracking | theo dõi dữ liệu mà view phụ thuộc |
| deployment target | phiên bản hệ điều hành tối thiểu |
| design pattern | mẫu giải quyết vấn đề thiết kế lặp lại |
| device token | định danh đăng ký gửi push |
| DI | cơ chế cấp dependency từ bên ngoài |
| diffable data source | nguồn dữ liệu cập nhật dựa trên định danh |
| diffing | xác định phần khác biệt |
| DIP | nguyên tắc đảo ngược phụ thuộc |
| dispatch | cơ chế lựa chọn hoặc lên lịch thực thi |
| DispatchGroup | nhóm đếm các công việc chưa hoàn thành |
| DispatchSemaphore | semaphore của GCD |
| dispose | hủy đăng ký tài nguyên Rx |
| DisposeBag | owner tập disposables, dọn khi deinit |
| DNS | hệ thống phân giải tên miền |
| domain model | mô hình nghiệp vụ |
| downsampling | giảm kích thước pixel khi giải mã ảnh |
| draft | bản dữ liệu chỉnh sửa tạm |
| drawing | vẽ nội dung |
| Driver | trait RxCocoa cho UI state |
| dSYM | thông tin ký hiệu debug của binary |
| DTO | đối tượng truyền dữ liệu |
| dynamic dispatch | lựa chọn triển khai hàm lúc chạy |
| Dynamic Type | cơ chế chữ theo cỡ người dùng chọn |

## F

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| Facade | mẫu giao diện đơn giản cho hệ thống con |
| Factory | mẫu tạo đối tượng |
| fake | implementation đơn giản để kiểm thử |
| fallback | phương án dự phòng |
| faulting | trì hoãn tải dữ liệu object đến khi truy cập |
| feature flag | cờ điều khiển tính năng |
| FetchDescriptor | mô tả điều kiện fetch SwiftData |
| file protection | cơ chế bảo vệ file theo trạng thái thiết bị |
| flattening | chuyển luồng lồng thành luồng kết quả |
| force unwrap | ép mở Optional, có thể crash nếu nil |
| foreground | đang ở tiền cảnh |
| Foundation | framework cung cấp dịch vụ hệ thống cơ bản |
| frame | khung hình hoặc vùng bao của View, tùy ngữ cảnh |
| frame budget | khoảng thời gian dành cho mỗi khung hình |
| funnel | chuỗi bước chuyển đổi của người dùng |

## G

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| GCD | Grand Central Dispatch, cơ chế lập lịch công việc |
| generic | tham số hóa kiểu dữ liệu |
| generic constraint | ràng buộc kiểu generic |
| geocoding | chuyển địa chỉ thành tọa độ |
| geofence | vùng địa lý để theo dõi ra/vào |
| grace period | thời gian ân hạn theo chính sách |

## H

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| header | siêu dữ liệu đi cùng request/response |
| heap | vùng cấp phát động |
| hitch | khung hình bị trễ gây giật |
| hot stream | luồng chia sẻ nguồn theo thời gian |
| HTTP | giao thức trao đổi request và response |
| HTTP status code | mã trạng thái phản hồi HTTP |
| HTTPS | HTTP qua TLS |

## I

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| IAP | mua hàng trong ứng dụng |
| idempotency | tính lặp yêu cầu mà không gây thêm hiệu ứng nghiệp vụ |
| idempotent | không phát sinh hiệu ứng lặp ngoài ý muốn |
| identity | định danh để nhận biết cùng một thực thể |
| immutable | không thay đổi được |
| imperative | điều khiển từng thao tác cập nhật |
| Infallible | stream không phát error |
| inheritance | kế thừa từ lớp cha |
| initializer | hàm khởi tạo |
| inlining | tối ưu chèn thân hàm tại nơi gọi |
| inner stream | luồng con |
| instance | thể hiện cụ thể của một kiểu |
| Instruments | bộ công cụ phân tích hiệu năng của Apple |
| integration test | kiểm thử phối hợp giữa các thành phần |
| Interactor | thành phần thực thi nghiệp vụ |
| interceptor | thành phần can thiệp đường đi request/response |
| interstitial | quảng cáo toàn màn hình xen giữa nội dung |
| intrinsic content size | kích thước nội dung tự nhiên |
| invariant | điều kiện phải luôn được bảo toàn |
| ISP | nguyên tắc chia giao diện theo nhu cầu |
| issuer | bên phát hành token |

## J

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| jitter | độ biến thiên độ trễ |
| JSON | định dạng dữ liệu văn bản có cấu trúc |
| JWS | JSON Web Signature, dữ liệu được ký |
| JWT | JSON Web Token, định dạng token có claim |

## K

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| Keychain | dịch vụ lưu credential an toàn của hệ thống |

## L

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| latency | độ trễ |
| layout | tính kích thước và vị trí |
| layout pass | một lượt tính toán bố cục |
| lazy loading | chỉ tải khi cần |
| ledger | sổ ghi giao dịch/balance |
| lifecycle | vòng đời |
| lifetime | khoảng thời gian tồn tại |
| Live Activities | hiển thị tiến trình đang diễn ra qua hệ thống |
| LocalAuthentication | framework xác thực người dùng tại thiết bị |
| localization | bản địa hóa ngôn ngữ/vùng |
| lock | khóa đồng bộ |
| lockfile | tệp khóa phiên bản dependency |
| LSP | nguyên tắc thay thế kiểu con |

## N

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| navigation stack | ngăn xếp màn hình điều hướng |
| NetworkExtension | framework Apple cho tính năng mạng mở rộng |
| non-consumable | sản phẩm mua một lần |
| non-escaping closure | closure chỉ được dùng trong phạm vi lời gọi |
| non-renewing subscription | gói có hạn nhưng không tự gia hạn |
| nonce | giá trị liên kết token với yêu cầu xác thực |
| notification | thông báo |

## P

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| packet loss | tỷ lệ gói tin bị mất |
| Packet Tunnel | extension xử lý tunnel IP dạng packet |
| pagination | phân trang dữ liệu |
| parallelism | thực thi thật sự song song |
| payload | phần dữ liệu được truyền |
| paywall | màn hình giới thiệu gói trả phí |
| pending | đang chờ xử lý/xác nhận |
| permission | quyền truy cập do người dùng hoặc hệ thống cấp |
| permit | quyền truy cập tài nguyên |
| persistence | lưu dữ liệu bền qua vòng đời tiến trình |
| persistent store | kho dữ liệu bền vững |
| pipeline | chuỗi bước xử lý |
| PKCE | cơ chế ràng buộc authorization code bằng verifier |
| placeholder | nội dung tạm/mẫu trước khi có dữ liệu |
| polymorphism | đa hình |
| POP | lập trình hướng giao thức |
| prefetch | tải trước |
| Presenter | thành phần chuyển dữ liệu thành nội dung hiển thị |
| priority | mức ưu tiên |
| privacy manifest | tệp khai báo quyền riêng tư theo yêu cầu |
| process | tiến trình của hệ điều hành |
| profiling | đo và phân tích việc dùng tài nguyên |
| property | thuộc tính |
| property wrapper | cơ chế bọc cách đọc và ghi thuộc tính |
| props | dữ liệu input của component React |
| protocol | giao thức định nghĩa yêu cầu |
| protocol extension | phần mở rộng giao thức |
| provider | bên cung cấp dịch vụ hoặc triển khai |
| provisioning profile | hồ sơ cấp quyền ký và phân phối app |
| Publisher | nguồn phát giá trị trong Combine |
| publisher.values | cầu nối Publisher thành AsyncSequence |
| pull request | đề xuất thay đổi để review |
| purchase | mua hàng |

## R

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| race condition | lỗi phụ thuộc thứ tự hoặc thời điểm thực thi |
| reachability | khả năng liên lạc tại thời điểm hiện tại |
| Realm | cơ sở dữ liệu đối tượng |
| rebase | phát lại commit trên base mới |
| reconciliation | đối chiếu mô tả cũ và mới để cập nhật |
| reduced accuracy | độ chính xác vị trí giảm |
| reference count | số tham chiếu mạnh |
| reference semantics | ngữ nghĩa tham chiếu |
| Reference Type | kiểu tham chiếu |
| refresh token | token yêu cầu access token mới |
| refund | hoàn tiền |
| regression | lỗi tái xuất hiện sau thay đổi |
| relationship | quan hệ giữa các bản ghi |
| Relay | nguồn Rx không phát terminal error/completed |
| release | bản phát hành |
| reload policy | chính sách yêu cầu timeline mới |
| rendering | quá trình tạo nội dung hiển thị |
| renewal | gia hạn |
| replay | phát lại giá trị trước đó cho subscriber mới |
| Repository | ranh giới truy xuất dữ liệu |
| representation | biểu diễn dữ liệu hoặc view |
| request | yêu cầu gửi đi |
| response | phản hồi nhận về |
| REST | kiểu thiết kế API theo tài nguyên |
| restore | khôi phục quyền mua |
| retain cycle | vòng tham chiếu mạnh |
| retry | thử lại |
| reverse geocoding | chuyển tọa độ thành địa chỉ |
| revision | phiên bản dữ liệu |
| revocation | thu hồi hiệu lực |
| rewarded ad | quảng cáo cấp phần thưởng khi đủ điều kiện |
| rollback | hoàn tác thay đổi chưa commit theo phạm vi |
| rotation | thay token/khóa theo vòng đời |
| route | định danh đích điều hướng |
| runtime | thời điểm chương trình thực thi |

## T

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| target | đơn vị sản phẩm build |
| task | tác vụ |
| TaskGroup | nhóm tác vụ con có phạm vi quản lý |
| TCP | giao thức truyền byte stream tin cậy |
| termination | kết thúc tiến trình |
| test fixture | dữ liệu hoặc thiết lập mẫu phục vụ test |
| testability | khả năng kiểm thử |
| TestFlight | kênh kiểm thử bản build của Apple |
| thread | luồng thực thi |
| thread safety | tính an toàn khi truy cập đa luồng |
| throttle | giới hạn tốc độ phát sự kiện |
| throughput | lượng dữ liệu thực truyền mỗi đơn vị thời gian |
| Time Profiler | công cụ tìm đoạn code tiêu tốn CPU/thời gian |
| TimelineEntry | mục dữ liệu widget có thời điểm hiển thị |
| TimelineProvider | thành phần tạo dữ liệu và timeline widget |
| timeout | hết thời gian chờ |
| TLS | giao thức bảo vệ dữ liệu khi truyền |
| trait | kiểu stream với contract cụ thể |
| transaction | đơn vị thao tác cần nhất quán |
| transform | phép biến đổi hình học |
| transport | tầng vận chuyển dữ liệu |
| tunnel | đường hầm truyền lưu lượng qua kết nối VPN |
| type erasure | ẩn kiểu triển khai cụ thể |
| type-safe | được kiểm tra kiểu dữ liệu |

## U

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| UDP | giao thức datagram |
| UI state | trạng thái dùng để hiển thị giao diện |
| UI test | kiểm thử thao tác và luồng giao diện |
| UIHostingController | controller dùng để nhúng SwiftUI trong UIKit |
| UIKit | framework giao diện truyền thống của iOS |
| unit test | kiểm thử đơn vị logic |
| unstructured task | tác vụ không thuộc scope child có cấu trúc |
| upsert | thêm mới hoặc cập nhật theo ID |
| URLSession | API Apple để thực hiện network transfer |
| UseCase | đơn vị nghiệp vụ hoặc ca sử dụng |
| UserDefaults | kho thiết lập nhỏ dạng key-value |

## V

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| validation | kiểm tra tính hợp lệ |
| value semantics | ngữ nghĩa giá trị |
| Value Type | kiểu giá trị |
| Verifier | chuỗi bí mật dùng để chứng minh bên tạo yêu cầu PKCE |
| ViewModel | thành phần xử lý state và intent cho View |
| viewport | vùng nội dung đang hiển thị |
| VIP | View–Interactor–Presenter, luồng Clean Swift |
| VIPER | View–Interactor–Presenter–Entity–Router |
| virtual time | thời gian giả lập trong kiểm thử |
| VoiceOver | trình đọc màn hình Apple |
| VPN | mạng riêng ảo |

## W

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| wall-clock | thời gian thực trôi qua |
| WatchConnectivity | framework trao đổi dữ liệu iPhone và Watch |
| weak reference | tham chiếu yếu |
| webhook | lời gọi server-to-server thông báo sự kiện |
| WebSocket | kết nối hai chiều duy trì |
| WidgetKit | framework quản lý widget |
| witness table | bảng triển khai requirement của protocol |

[Quay về mục lục giáo trình](SUMMARY.md)

## Thuật ngữ Swift cần nắm thêm

| Thuật ngữ | Cách hiểu bằng tiếng Việt |
| --- | --- |
| Enum (Enumeration) | kiểu gồm các trường hợp được xác định |
| case | một trường hợp trong enum hoặc switch |
| associated value | dữ liệu đi kèm một case enum |
| raw value | giá trị cố định gắn với một case enum |
| exhaustive switch | switch xử lý đủ các trường hợp cần có |
| pattern matching | so khớp mẫu và tách dữ liệu |
| requirement | yêu cầu mà kiểu tuân protocol phải đáp ứng |
| default implementation | phần triển khai mặc định của requirement |
| class-bound protocol | giao thức giới hạn kiểu conform là class/reference theo ràng buộc AnyObject |
| protocol composition | kết hợp nhiều giao thức |
| getter / setter | phần đọc / ghi thuộc tính tính toán |
| lazy property | thuộc tính được khởi tạo trì hoãn khi truy cập |
| willSet / didSet | callback trước / sau khi gán thuộc tính |
| subscript | cơ chế truy cập giá trị bằng ngoặc vuông |
| designated initializer | hàm khởi tạo chính của class |
| convenience initializer | hàm khởi tạo tiện ích của class |
| failable initializer | hàm khởi tạo có thể thất bại và trả Optional |
| optional chaining | truy cập qua Optional bằng ?. |
| conditional cast | kiểm tra và ép kiểu an toàn bằng as? |
| throwing function | hàm khai báo có thể throw lỗi |
| throw / throws | phát sinh lỗi / khai báo khả năng phát sinh lỗi |
| do-catch | phạm vi thực thi và bắt Error |
| defer | đoạn cleanup chạy khi thoát scope đã vào |
| Result | enum biểu diễn kết quả thành công hoặc thất bại |
| rethrows | hàm chỉ có thể throw theo quy tắc lỗi của tham số hàm throwing |
| typed throws | chỉ rõ kiểu lỗi có thể throw, từ Swift 6 |
| argument label | nhãn tham số tại nơi gọi hàm |
| variadic parameter | tham số nhận số lượng đối số linh hoạt |
| inout | tham số cho phép sửa giá trị caller truyền vào |
| exclusive access | quyền truy cập độc quyền trong thời gian sửa |
| Equatable | protocol hỗ trợ so sánh bằng nhau |
| Hashable | protocol hỗ trợ hash nhất quán với equality |
| Comparable | protocol mô tả thứ tự so sánh |
| OptionSet | kiểu biểu diễn tập tùy chọn có thể cùng bật |
| Big-O | tốc độ tăng chi phí khi kích thước input tăng |
| typealias | bí danh của một kiểu, không tạo một kiểu mới |
| nested type | kiểu lồng trong kiểu khác |
| availability | tính khả dụng của API theo phiên bản OS |
| conditional compilation | lựa chọn mã nguồn biên dịch dựa trên condition |
