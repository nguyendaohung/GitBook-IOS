# Combine: Publisher, Subscriber và Demand

Combine là framework Reactive Programming của Apple, giúp xử lý các giá trị thay đổi theo thời gian. Ví dụ, người dùng gõ từ khóa tìm kiếm, ứng dụng đợi nhập xong rồi gọi API (giao diện giao tiếp giữa các thành phần/hệ thống) và cập nhật kết quả. Publisher (nguồn phát giá trị trong Combine) phát dữ liệu, Subscriber (bên nhận giá trị từ Publisher) nhận dữ liệu; chúng ta dùng các Operator để biến đổi, kết hợp hoặc hủy luồng.

## Cách hoạt động

Một subscription bắt đầu khi subscriber gắn vào publisher. Publisher nhận demand (số lượng giá trị subscriber yêu cầu), có thể phát value, sau đó completion finished hoặc failure. Operator như map tạo publisher mới, receive(on:) đổi nơi nhận downstream; cancel kết thúc subscription. Với UI, tách state (giá trị hiện tại) khỏi event một lần.

## Các khái niệm và cách sử dụng

Combine là reactive framework của Apple (iOS 13+). Publisher phát Output/Failure; Subscriber nhận subscription/value/completion và thể hiện demand; Cancellable hủy luồng. AnyCancellable (đối tượng quản lý việc hủy subscription Combine) tự cancel khi deinit (hàm chạy khi đối tượng được giải phóng).

* PassthroughSubject không lưu giá trị trước đó.
* CurrentValueSubject lưu giá trị hiện tại.
* @Published phát thay đổi property; publisher phát trong willSet nên đọc value từ closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) thay vì đọc property cũ.
* map/filter/debounce/removeDuplicates/flatMap/switchToLatest; receive(on:) đổi scheduler (cơ chế lập lịch thao tác hoặc delivery) downstream, subscribe(on:) tác động upstream subscribe/request/cancel.
* Failure là typed Error; Never nếu không lỗi. catch/replaceError xử lý lỗi; eraseToAnyPublisher che phần triển khai.

```swift
import Combine
import Foundation

enum SearchState {
    case idle, loading, loaded([String]), failed
}

// Ví dụ dùng trên main thread: query được cập nhật từ UI.
final class SearchModel: ObservableObject {
    @Published var query = ""
    @Published private(set) var state: SearchState = .idle
    private var cancellables = Set<AnyCancellable>()

    init(search: @escaping (String) -> AnyPublisher<[String], Error>) {
        $query
            .removeDuplicates()
            .map { text -> AnyPublisher<SearchState, Never> in
                guard !text.isEmpty else {
                    return Just(.idle).eraseToAnyPublisher()
                }
                // Delay bên trong inner publisher: hủy query cũ ngay khi input đổi.
                return Just(text)
                    .delay(for: .milliseconds(300), scheduler: RunLoop.main)
                    .flatMap { term in
                        search(term)
                            .map(SearchState.loaded)
                            .catch { _ in Just(SearchState.failed) }
                            .prepend(.loading)
                    }
                    .eraseToAnyPublisher()
            }
            .switchToLatest()
            .receive(on: RunLoop.main)
            .sink { [weak self] in self?.state = $0 }
            .store(in: &cancellables)
    }
}
```

Combine là kiến thức bổ sung, CV ghi RxSwift tại Map4D.

## Tài liệu tham khảo

[Combine - Apple](https://developer.apple.com/documentation/combine)

[Combine trong Swift](https://viblo.asia/p/combine-trong-swift-WAyK86nmlxX)

## Combine chuyên sâu

### Pipeline và demand

```text
Publisher -> Subscription -> Subscriber
Subscriber request demand -> Publisher emit values -> completion/cancel
```

sink thường yêu cầu unlimited demand; custom Subscriber có thể request .max(n) và trả additional demand từ receive. Demand không tự giới hạn memory nếu operator/source buffer; chọn strategy (mẫu thay đổi thuật toán qua contract) phù hợp. Just phát một value, Future phát một kết quả (Future bắt đầu work khi khởi tạo), Deferred tạo publisher lúc subscribe.

```swift
import Combine
import Foundation

func fetchNames(url: URL) -> AnyPublisher<[String], Error> {
    URLSession.shared.dataTaskPublisher(for: url)
        .tryMap { data, response in
            guard let http = response as? HTTPURLResponse,
                  (200..<300).contains(http.statusCode) else {
                throw URLError(.badServerResponse)
            }
            return data
        }
        .decode(type: [String].self, decoder: JSONDecoder())
        .eraseToAnyPublisher()
}
```

dataTaskPublisher là publisher của một request; nhiều subscription có thể tạo nhiều request. share() chia sẻ upstream giữa subscriber đang kết nối, không replay (phát lại giá trị trước đó cho subscriber mới) giá trị cũ. .retry(n) retry failure không phân biệt status; không dùng mù quáng cho payment.

### Operator và RxSwift đối chiếu

| RxSwift | Combine | Mục đích |
| --- | --- | --- |
| Observable | AnyPublisher | Stream |
| PublishSubject | PassthroughSubject | Event không lưu |
| BehaviorSubject | CurrentValueSubject | Latest value |
| flatMapLatest | map + switchToLatest | Search latest |
| observe(on:) | receive(on:) | Scheduler downstream |
| DisposeBag | Set<AnyCancellable> | Lifetime |
| combineLatest | combineLatest | Form state |

```swift
// Dùng SearchModel phía trên với publisher HTTP từ fetchNames.
let model = SearchModel { term in
    guard var components = URLComponents(string: "https://example.com/search")
    else { return Fail<[String], Error>(error: URLError(.badURL)).eraseToAnyPublisher() }
    components.queryItems = [URLQueryItem(name: "q", value: term)]
    guard let url = components.url else {
        return Fail<[String], Error>(error: URLError(.badURL)).eraseToAnyPublisher()
    }
    return fetchNames(url: url)
}
```

Model giữ cancellable trong vòng đời của nó. Mỗi giá trị query tạo inner publisher mới; switchToLatest hủy inner đang chờ delay hoặc đang chạy request ngay khi nhận query mới. Nếu debounce (chờ yên lặng trước khi phát) đặt trước switchToLatest, request cũ vẫn có thể trả kết quả trong khoảng 300 ms chờ query mới; mẫu trên tránh cửa sổ đó. Error được xử lý trong inner để không kết thúc luồng nhập liệu, và failed khác kết quả rỗng. Đổi example.com thành endpoint (địa chỉ hoặc thao tác API) thật trả JSON array các String. receive(on:) scheduler main không thay compiler actor isolation; khi gọi @MainActor API từ closure, thiết kế bridge phù hợp Swift concurrency.

### Lỗi thường gặp

* Future eager: dùng Deferred { Future { ... } } nếu cần mỗi subscription tạo work.
* assign(to:on:) có thể retain object; self giữ cancellable gây cycle. sink weak hoặc ownership khác.
* @Published phát willSet: closure nhận newValue, đọc object.property trong callback có thể là oldValue.
* Sử dụng combineLatest cho submit gây call mỗi lần input đổi; dùng button event với latest state.

## Một pipeline search có lifetime và lỗi riêng

Query là stream nhiều giá trị, mỗi giá trị tạo publisher request. SwitchToLatest chỉ theo inner mới nhất; nếu delay/debounce đặt trước switch, request cũ có thể emit trong lúc chờ. Đặt delay bên trong inner để bỏ query cũ ngay khi input đổi; catch lỗi ở inner để query tiếp theo vẫn hoạt động. ViewModel giữ AnyCancellable theo vòng đời của owner, state phân biệt empty, error, loading.

## Kiểm tra kiến thức

### 1. Combine vs async/await?

Combine phù hợp pipeline nhiều event liên tục cần composition, typed Output/Failure, demand, sharing và cancellation; async/await mô tả một flow có suspension/error tự nhiên, Structured Concurrency quản lý child vòng đời. AsyncSequence cũng biểu diễn stream. Chọn theo input và codebase, không rewrite một request đơn giản sang publisher chỉ vì UI dùng reactive.

### 2. Vì sao không giữ AnyCancellable?

AnyCancellable cancel khi deinit. Nếu subscription được tạo trong init/action rồi không lưu, work có thể bị hủy ngay sau scope. Lưu trong owner có vòng đời đúng; self giữ cancellable và sink closure giữ self mạnh có thể cycle, dùng capture phù hợp hoặc tách owner. Cancel khi không còn cần.

### 3. switchToLatest vs flatMap?

flatMap merge nhiều inner publishers đang hoạt động, phù hợp công việc độc lập nhưng có thể ra kết quả không đúng thứ tự. switchToLatest chuyển sang inner mới và cancel subscription cũ, phù hợp latest search. Underlying publisher cần implement cancellation; kiểm soát stale application nếu có async boundary riêng.

### Câu hỏi ôn tập bổ sung

**RxSwift vs Combine?**

RxSwift hỗ trợ nhiều deployment target, operator/traits RxCocoa; Combine native, typed failure và demand. Chọn theo codebase và OS support.

**Future vs Deferred?**

Future thực hiện closure khi được tạo, memoize kết quả để subscriber nhận; không mặc định cold. Deferred tạo publisher lúc subscribe, vì vậy phù hợp wrapper tạo Future/network work cho từng subscription. Nếu retry cần thực hiện công việc mới, kiểm tra factory được gọi lại thay vì chỉ replay kết quả cũ.

**Combine share() replay latest không?**

Không. share() chia sẻ một upstream đang kết nối để tránh duplicate execution, không tự cung cấp latest value cho subscriber tới muộn. Nếu UI mới cần state, giữ source of truth bằng CurrentValueSubject/ObservableObject hoặc repository cache; không nhầm sharing với persistence.

**receive(on:) có thay MainActor?**

Không. receive(on:) điều khiển scheduler nhận event downstream ở runtime. @MainActor là quy ước isolation compiler cho state; việc closure được gọi trên main scheduler không tự thỏa mọi actor annotation. Đặt owner state đúng actor và thiết kế bridge phù hợp với SDK/Swift mode.

## Bài thực hành

- Tạo search publisher và validation form, test nhiều subscriber, cancellation và error recovery.
- Tạo publisher phát query, debounce rồi switchToLatest; thử cancel và kiểm tra lỗi không terminate toàn pipeline khi không mong muốn.

**Bài trước:** [RxSwift thực hành: Search, Login, Pagination và RxTest](rxswift-+-mvvm-+-clean-architure/practical-patterns.md)

**Phần tiếp theo:** [Phần 8. Tính năng hệ thống iOS](ios-system-frameworks/README.md)
