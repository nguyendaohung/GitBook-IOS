# Combine: Publisher, Subscriber và Demand

Combine là reactive framework của Apple, tương tự ý tưởng stream nhưng có contract Output/Failure và demand. Khi binding search hay session state, hãy xem lifetime AnyCancellable, scheduler và sharing thay vì chuyển từng Rx operator một cách máy móc.

## Cơ chế hoạt động

Một subscription bắt đầu khi subscriber gắn vào publisher. Publisher nhận demand, có thể phát value, sau đó completion finished hoặc failure. Operator như map tạo publisher mới, receive(on:) đổi nơi nhận downstream; cancel kết thúc subscription. Với UI, tách state (giá trị hiện tại) khỏi event một lần.

## Các khái niệm cần nắm

Combine là reactive framework của Apple (iOS 13+). Publisher phát Output/Failure; Subscriber nhận subscription/value/completion và thể hiện demand; Cancellable hủy luồng. AnyCancellable tự cancel khi deinit.

* PassthroughSubject không lưu giá trị trước đó.
* CurrentValueSubject lưu giá trị hiện tại.
* @Published phát thay đổi property; publisher phát trong willSet nên đọc value từ closure thay vì đọc property cũ.
* map/filter/debounce/removeDuplicates/flatMap/switchToLatest; receive(on:) đổi scheduler downstream, subscribe(on:) tác động upstream subscribe/request/cancel.
* Failure là typed Error; Never nếu không lỗi. catch/replaceError xử lý lỗi; eraseToAnyPublisher che implementation.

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

sink thường yêu cầu unlimited demand; custom Subscriber có thể request .max(n) và trả additional demand từ receive. Demand không tự giới hạn memory nếu operator/source buffer; chọn strategy phù hợp. Just phát một value, Future phát một kết quả (Future bắt đầu work khi khởi tạo), Deferred tạo publisher lúc subscribe.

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

dataTaskPublisher là publisher của một request; nhiều subscription có thể tạo nhiều request. share() chia sẻ upstream giữa subscriber đang kết nối, không replay giá trị cũ. .retry(n) retry failure không phân biệt status; không dùng mù quáng cho payment.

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

Model giữ cancellable trong vòng đời của nó. Mỗi giá trị query tạo inner publisher mới; switchToLatest hủy inner đang chờ delay hoặc đang chạy request ngay khi nhận query mới. Nếu debounce đặt trước switchToLatest, request cũ vẫn có thể trả kết quả trong khoảng 300 ms chờ query mới; mẫu trên tránh cửa sổ đó. Error được xử lý trong inner để không kết thúc luồng nhập liệu, và failed khác kết quả rỗng. Đổi example.com thành endpoint thật trả JSON array các String. receive(on:) scheduler main không thay compiler actor isolation; khi gọi @MainActor API từ closure, thiết kế bridge phù hợp Swift concurrency.

### Lỗi thường gặp

* Future eager: dùng Deferred { Future { ... } } nếu cần mỗi subscription tạo work.
* assign(to:on:) có thể retain object; self giữ cancellable gây cycle. sink weak hoặc ownership khác.
* @Published phát willSet: closure nhận newValue, đọc object.property trong callback có thể là oldValue.
* Sử dụng combineLatest cho submit gây call mỗi lần input đổi; dùng button event với latest state.


## Kiểm tra kiến thức

**RxSwift vs Combine?**

RxSwift hỗ trợ nhiều deployment target, operator/traits RxCocoa; Combine native, typed failure và demand. Chọn theo codebase và OS support.

**Vì sao không giữ AnyCancellable?**

Subscription bị cancel sớm; nếu giữ trong self và closure capture self mạnh có thể tạo cycle.

**Combine vs async/await?**

Combine compose nhiều event, typed failure/demand; async/await biểu diễn flow tuần tự hoặc structured concurrency. AsyncSequence phù hợp stream, publisher.values là bridge nhưng cần hiểu buffering/lifetime.

**Future vs Deferred?**

Future thực hiện closure lúc tạo, lưu kết quả; Deferred tạo publisher khi subscribe. Dùng deferred cho cold retry work.

**switchToLatest vs flatMap?**

Switch hủy inner cũ, latest only; flatMap merge inner, có maxPublishers để giới hạn active subscriptions.

**Combine share() replay latest không?**

Không, share live upstream; CurrentValueSubject giữ latest, thiết kế cache/state owner riêng.

**receive(on:) có thay MainActor?**

Runtime scheduler delivery khác compiler actor isolation; UI mutation phải tuân actor contract.

## Bài thực hành

- Tạo search publisher và validation form, test nhiều subscriber, cancellation và error recovery.
- Tạo publisher phát query, debounce rồi switchToLatest; thử cancel và kiểm tra lỗi không terminate toàn pipeline khi không mong muốn.

**Bài trước:** [RxSwift thực hành: Search, Login, Pagination và RxTest](rxswift-+-mvvm-+-clean-architure/practical-patterns.md)

**Phần tiếp theo:** [Phần 8. Tính năng hệ thống iOS](ios-system-frameworks/README.md)
