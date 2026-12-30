# Phần 7. Reactive Programming với RxSwift và Combine

RxSwift là thư viện lập trình phản ứng (Reactive Programming) của Swift. Thay vì xử lý nhiều callback (hàm được gọi lại khi có sự kiện hoặc kết quả) rời rạc, chúng ta biểu diễn các thao tác, kết quả API (giao diện giao tiếp giữa các thành phần/hệ thống) và thay đổi trạng thái thành một luồng sự kiện (Observable). Bài học sẽ bắt đầu với cách đăng ký nhận dữ liệu, sau đó học Operator, Trait (kiểu stream với contract cụ thể) và cách xây dựng tính năng thật.

## Bắt đầu từ Observable và subscription

RxSwift biểu diễn dữ liệu/tương tác theo stream. Observable phát next, error hoặc completed; Observer (bên nhận sự kiện) nhận event; Disposable hủy subscription, DisposeBag (owner tập disposables, dọn khi deinit) dispose (hủy đăng ký tài nguyên Rx) các disposable khi deinit (hàm chạy khi đối tượng được giải phóng).

| Loại                         | Đặc điểm                                                             |
| ---------------------------- | -------------------------------------------------------------------- |
| Observable                   | 0...n event, có thể error/completed                                  |
| Single                       | 1 success hoặc error                                                 |
| Completable                  | completed hoặc error, không có value                                 |
| PublishSubject               | Subscriber mới chỉ nhận event sau subscribe                          |
| BehaviorSubject              | Có giá trị hiện tại, phát lại cho subscriber mới                     |
| ReplaySubject                | Replay số event cấu hình                                             |
| PublishRelay / BehaviorRelay | RxRelay, không phát error/completed                                  |
| Driver                       | RxCocoa, main scheduler, không error, share replay 1 while connected |

### Operator và Scheduler

* map chuyển đổi value; filter lọc; distinctUntilChanged bỏ giá trị liên tiếp giống nhau; debounce (chờ yên lặng trước khi phát) chờ người dùng ngừng nhập.
* flatMap subscribe các inner stream (luồng con) đồng thời; flatMapLatest chỉ giữ inner mới nhất (dispose cũ; network chỉ thật sự cancel nếu disposable hỗ trợ); concatMap chạy tuần tự.
* merge (gộp lịch sử nhánh) gộp stream, zip ghép theo cặp, combineLatest phát khi bất kỳ stream thay đổi sau khi mọi stream đã có giá trị.
* subscribe(on:) ảnh hưởng việc subscribe/unsubscribe upstream; observe(on:) đổi scheduler (cơ chế lập lịch thao tác hoặc delivery) nhận event downstream.
* catch/catchAndReturn xử lý lỗi; đặt catch trong inner stream để outer search vẫn sống. share(replay:scope:) tránh gọi API lặp cho nhiều subscriber (bên nhận giá trị từ Publisher); chú ý vòng đời và cache (bộ nhớ đệm).

### MVVM + Clean Architecture

Presentation = View + ViewModel (thành phần xử lý state và intent cho View), Domain = Entity + UseCase (đơn vị nghiệp vụ hoặc ca sử dụng) + Repository protocol, Data = Repository phần triển khai + API/CoreData/SDK. ViewModel không trực tiếp phụ thuộc concrete network SDK; composition root inject UseCase. MVVM không bắt buộc two-way binding: một chiều input → state giúp dễ test.

```swift
import RxSwift
import RxCocoa

protocol SearchPlaces {
    func execute(_ query: String) -> Single<[String]>
}

final class SearchViewModel {
    let results: Driver<[String]>

    init(query: Observable<String>, useCase: any SearchPlaces) {
        results = query
            .debounce(.milliseconds(300), scheduler: MainScheduler.instance)
            .distinctUntilChanged()
            .flatMapLatest { text -> Observable<[String]> in
                guard !text.isEmpty else { return .just([]) }
                return useCase.execute(text).asObservable()
                    .catchAndReturn([])
            }
            .asDriver(onErrorJustReturn: [])
    }
}
```

Ví dụ đơn giản hóa error thành empty result; production nên có state idle/loading/content/empty/error, không đánh đồng lỗi với kết quả rỗng. Dùng RxTest TestScheduler để test debounce, cancellation và latest result; inject scheduler thay vì ghi cố định trong testable ViewModel. Giữ DisposeBag theo vòng đời view, tạo bag mới khi reuse cell, tránh retain cycle trong subscribe closure.

**Liên hệ:** Map4D có RxSwift + MVVM + Clean Architecture; sơ đồ trên là cách triển khai tham khảo, không khẳng định source dự án.

## Thực hành subscription và state

### Observable cold/hot và disposal

```swift
import RxSwift

let cold = Observable<Int>.create { observer in
    print("Start work")
    observer.onNext(1)
    observer.onNext(2)
    observer.onCompleted()
    return Disposables.create { print("Disposed") }
}
let bag = DisposeBag()
cold.subscribe(onNext: { print("A", $0) }).disposed(by: bag)
cold.subscribe(onNext: { print("B", $0) }).disposed(by: bag)
```

Mỗi subscription cold chạy producer riêng; terminal event kết thúc stream. Hot subject nhận event bên ngoài, subscriber đến sau không nhất thiết nhận dữ liệu cũ. Disposable hủy việc quan sát; nguồn tự viết phải trả cleanup phù hợp để hủy URLSessionTask/observer.

### Operator: phân biệt bằng timeline

```
Search:      A-----AB------ABC
flatMap:     request A, AB, ABC có thể cùng tồn tại
flatMapLatest: dispose A khi AB đến, dispose AB khi ABC đến
concatMap:   chạy A xong mới AB, rồi ABC
```

* combineLatest: sau khi mỗi nguồn phát ít nhất một lần, bất kỳ nguồn thay đổi đều phát tuple mới. Phù hợp form validation.
* zip: ghép event thứ n của từng nguồn, có thể chờ lâu nếu tốc độ khác nhau.
* withLatestFrom: event submit lấy giá trị form mới nhất, thay đổi form không tự submit.
* throttle khác debounce: throttle giới hạn tần suất, debounce đợi khoảng yên lặng.
* share(replay: 1, scope: .whileConnected) chia sẻ side effect trong vòng đời subscriber; .forever có thể giữ event/terminal lâu hơn, cân nhắc cache.
* Single cho API một kết quả; Driver cho UI, Signal cho event không replay (navigation/toast); Relay không phát error/completed.

```swift
import RxSwift
import RxRelay

let email = BehaviorRelay<String>(value: "")
let password = BehaviorRelay<String>(value: "")
let valid = Observable.combineLatest(email.asObservable(),
                                     password.asObservable()) {
    $0.contains("@") && $1.count >= 8
}
.distinctUntilChanged()
```

Form validation trên chỉ minh họa UI, backend vẫn xác thực. Để submit, button tap.withLatestFrom(combineLatest(...)), dùng flatMapFirst nếu muốn bỏ lần tap khi request đang chạy.

### MVVM Input/Output và state

```swift
import RxSwift
import RxCocoa

enum SearchState {
    case idle, loading, results([String]), failure(String)
}

protocol PlaceSearch {
    func search(_ term: String) -> Single<[String]>
}

final class PlaceViewModel {
    struct Input {
        let query: Observable<String>
    }

    struct Output {
        let state: Driver<SearchState>
    }

    private let repository: any PlaceSearch

    init(repository: any PlaceSearch) { self.repository = repository }

    func transform(_ input: Input) -> Output {
        let state = input.query
            .debounce(.milliseconds(300), scheduler: MainScheduler.instance)
            .distinctUntilChanged()
            .flatMapLatest { [repository] query -> Observable<SearchState> in
                guard !query.isEmpty else { return .just(.idle) }
                return repository.search(query)
                    .asObservable()
                    .map { SearchState.results($0) }
                    .catchAndReturn(.failure("Search failed"))
                    .startWith(.loading)
            }
            .asDriver(onErrorJustReturn: .failure("Search failed"))
        return Output(state: state)
    }
}
```

ViewController bind searchBar.rx.text.orEmpty → Input; output.state.drive(onNext:) để render. Không subscribe API riêng từ nhiều binding; Driver chia sẻ. Error được catch trong inner để outer query không terminate. UseCase có thể thay repository nếu quy tắc nghiệp vụ phức tạp.

### Scheduler và memory

subscribe(on:) đổi nơi subscribe/upstream tác động bên ngoài, không buộc mọi callback chạy ở scheduler đó; observe(on:) chuyển event downstream. UIKit render MainScheduler.instance. Nếu CPU mapping nặng, observe(on: background scheduler) trước map rồi về main trước render; không nhầm network callback thread. DisposeBag gắn vòng đời VC; cell reuse reset bag. self → bag → subscription → closure → self có thể cycle, dùng weak capture khi cần.

### Test bằng RxTest

Dùng TestScheduler tạo hot query events và cold fake response, inject scheduler/debounce duration. Assert timeline loading/results, chỉ latest response, error rồi query mới vẫn hoạt động. Test dispose hủy fake request. Không dùng sleep thực trong unit test.

## Lộ trình học tiếp

1. [Higher-order Functions: từ Swift Collection đến RxSwift](higher-order-functions.md) — map trên Array xử lý collection, map trên Observable xử lý từng event theo thời gian.
2. [RxSwift: Creation, Transformation, Filtering và Time](operators-foundation.md) — Một pipeline bắt đầu bằng nguồn event, biến đổi dữ liệu, lọc khi không cần và có thể áp dụng quy tắc theo thời gian.
3. [RxSwift: Flattening, Combining, Error và Sharing](operators-composition.md) — Khi mỗi query tạo một API stream, ta phải chọn chạy song song, tuần tự, giữ latest hay bỏ trigger mới.
4. [RxSwift Traits, Subjects, Relays và RxCocoa](traits-subjects-relays.md) — Kiểu stream là một phần quy ước: API một kết quả khác state UI liên tục, event toast khác một giá trị phải replay.
5. [RxSwift nâng cao: Batching, Resource Lifetime và Testing](operators-advanced.md) — Một pipeline thực tế còn phải xử lý completion rỗng, nguồn lỗi, nhiều producer, cleanup và giới hạn công việc.
6. [RxSwift thực hành: Search, Login, Pagination và RxTest](practical-patterns.md) — Một ViewModel không chỉ phát list, nó cần diễn đạt loading, empty, lỗi và event điều hướng rõ ràng.
7. [Combine: Publisher, Subscriber và Demand](../combine.md) — Combine là reactive framework của Apple, tương tự ý tưởng stream nhưng có quy ước Output/Failure và demand.

## Thực hành cuối phần

Thực hành search debounce/cancellation và state loading/content/error. Tiếp đó là submit/pagination và test timeline với RxTest; thử lại bằng Combine nếu dự án sử dụng Combine.

## Bài tập trong bài

- Search có debounce, retry, empty/loading/error; đổi flatMapLatest thành flatMap và quan sát kết quả cũ không còn phù hợp.

## Học reactive bằng timeline thay vì thuộc operator

Một Observable là luồng event được subscribe theo quy ước. Hãy vẽ t0 người dùng gõ A, t1 AB, t2 API A về, t3 API AB về. Từ yêu cầu UI chỉ render query mới nhất, chọn flatMapLatest và quản lý cancellation. Với state, cần latest value; event như toast không nhất thiết replay. Scheduler quyết định nơi work/delivery chạy, DisposeBag quyết định vòng đời subscription. Không cần reactive hóa mọi hàm đồng bộ.

## Kiểm tra kiến thức

### 1. RxSwift khác callback hoặc async/await như thế nào?

Callback thể hiện một hoặc nhiều kết quả tùy API; async/await phù hợp thao tác một lần có suspension. RxSwift mô hình hóa stream nhiều event theo thời gian và operator compose/cancel/share. Các async API có thể bridge nhưng phải quản lý cancellation/failure và vòng đời. Chọn reactive khi giá trị nằm ở composition của nhiều nguồn UI/state, không chỉ thay syntax.

### 2. DisposeBag có đảm bảo không có retain cycle?

Không. DisposeBag dispose khi owner deinit; nếu owner giữ bag, subscription giữ closure và closure giữ owner, owner có thể không deinit. Phải thiết kế capture và subscription vòng đời; dispose bag per cell reuse khi cần, không nhầm dispose với completion thành công.

### Câu hỏi ôn tập bổ sung

**Khi nào dùng flatMapLatest?**

Search địa chỉ/di chuyển camera, chỉ hiển thị kết quả query mới nhất.

**Cold vs hot Observable?**

Cold source thường tạo execution riêng khi mỗi subscriber subscribe, ví dụ wrapper một URLSession request. Hot source chia sẻ event theo thời gian và subscriber tới sau có thể bỏ lỡ giá trị trước. Sharing/replay và connection vòng đời quyết định behavior thực tế; đừng coi cold/hot là property chỉ dựa vào tên type.

**Tại sao Driver dùng cho UI?**

RxCocoa Driver bảo đảm không error downstream, delivery trên main scheduler theo quy ước và share tác động bên ngoài với replay latest khi connected. Phù hợp state UI, nhưng không thay việc map error thành state có ý nghĩa, và không bảo đảm cache durable. Event toast/navigation có thể dùng Signal để tránh replay.

**Driver vs Observable?**

Driver không error, main scheduler, share replay 1 while connected; Observable đa dụng, scheduler tùy cấu hình.

**Subscribe nhiều lần tại sao gọi API nhiều lần?**

Cold stream tạo work mỗi subscription; share khi cần chung execution.

**Observable vs Single vs Maybe vs Completable?**

Observable 0..n values; Single đúng một success/error; Maybe một success hoặc complete rỗng/error; Completable chỉ completed/error. Infallible không phát error. Chọn trait theo quy ước, không ép mọi stream thành Single.

**Subject vs Relay?**

Subject có terminal error/completed; Relay không terminal, phù hợp UI state/events. BehaviorRelay giữ latest value, PublishRelay không replay; Relay không tự thread-safe cho compound mutation.

**Driver vs Signal?**

Cả hai UI traits không error, main scheduler và share; Driver replay latest 1 while connected, Signal không replay, phù hợp event navigation/toast. Không xem Signal là durable event queue.

**Vì sao cần phân biệt state và event?**

State mô tả dữ liệu hiện tại, ví dụ loading/content; subscriber mới thường cần render ngay latest. Event một lần như navigate/show toast không nên replay vô điều kiện vì sẽ xảy ra lần nữa khi màn hình resubscribe. Route durable có thể dùng state với consumption/dedup rõ ràng.

**RxSwift có backpressure không?**

Observable không có demand protocol như Combine; giới hạn concurrency, buffer/window, throttle/sample và bounded queue theo nghiệp vụ.
