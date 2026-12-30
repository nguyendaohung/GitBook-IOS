# RxSwift: Flattening, Combining, Error và Sharing

Trong RxSwift, nhiều thao tác không chỉ tạo một giá trị mà còn tạo một Observable (luồng sự kiện có thể subscribe) khác. Ví dụ, mỗi từ khóa tìm kiếm khởi động một yêu cầu API (giao diện giao tiếp giữa các thành phần/hệ thống). Các Operator như flatMap, flatMapLatest, concatMap và combineLatest cho phép chọn cách xử lý hoặc kết hợp những luồng này.

## Cách hoạt động

Hãy đặt lựa chọn theo ba câu hỏi: inner request có được chạy song song không, event mới có hủy/bỏ/đợi request hiện tại không, và hai nguồn được kết hợp từ event mới nhất hay theo cặp. Sau đó đặt xử lý lỗi đúng tầng và share nơi cần dùng chung execution.

## 1. Flattening: map, flatMap, flatMapLatest, concatMap, flatMapFirst

map chuyển T sang R; nếu R là Observable<T>, kết quả là stream lồng nhau. Flattening (chuyển luồng lồng thành luồng kết quả) quản lý subscription của inner observable. Chọn theo yêu cầu nghiệp vụ, không theo sở thích.

| Toán tử | Khi outer phát event mới | Use case |
| --- | --- | --- |
| flatMap | Subscribe inner mới, giữ inner cũ | Độc lập, upload nhiều item |
| flatMapLatest | Dispose inner trước, lấy inner mới | Search, filter, map camera |
| concatMap | Xếp hàng, subscribe inner lần lượt | Ordered writes/uploads |
| flatMapFirst | Bỏ event mới nếu inner đang chạy | Login, submit, purchase UI gate |
| switchLatest | Chuyển sang inner mới nhất của stream lồng | Dynamic source |
| merge(maxConcurrent:) | Giới hạn số inner active, queue còn lại | Bounded parallel transfer |

Timeline minh họa cold request: A đến t=0, B t=10, C t=20; mỗi request mất 50 time units. Outer vẫn mở.

```text
outer:         A---B---C------------------------>
flatMap:                     a---b---c-------->
flatMapLatest:                       c-------->
concatMap:                   a----------b----------c
flatMapFirst:                a---------------->
```

flatMap result không bảo đảm thứ tự A,B,C nếu response latency khác. concatMap chờ inner hoàn thành, nếu inner không complete thì queue bị kẹt. flatMapLatest dispose (hủy đăng ký tài nguyên Rx) inner cũ; không bảo đảm server rollback (hoàn tác thay đổi chưa commit theo phạm vi) side effect. flatMapFirst bỏ event chứ không queue.

```swift
import RxSwift

protocol ProductAPI {
    func search(_ query: String) -> Single<[String]>
    func upload(_ id: String) -> Completable
}

func latestSearch(query: Observable<String>, api: any ProductAPI)
    -> Observable<[String]> {
    query.flatMapLatest { api.search($0).asObservable() }
}

func orderedUploads(ids: Observable<String>, api: any ProductAPI)
    -> Observable<String> {
    ids.concatMap { id in
        api.upload(id).andThen(Observable.just(id))
    }
}

func parallelUploads(ids: [String], api: any ProductAPI)
    -> Observable<String> {
    Observable.from(ids)
        .map { id in api.upload(id).andThen(Observable.just(id)) }
        .merge(maxConcurrent: 3)
}
```

Các inner phải cold hoặc deferred để subscription mới bắt đầu work; tạo eager Future-like work trước merge/concat sẽ phá giới hạn thực tế. merge (gộp lịch sử nhánh) maxConcurrent giới hạn subscriptions, không giới hạn queue memory nếu outer phát vô hạn. Cần bounded input/backpressure (điều tiết lượng dữ liệu nguồn phát theo khả năng xử lý) policy. RxSwift Observable không có demand-based backpressure như Combine.

### Thực tế: chọn toán tử

* Gõ search/camera viewport (vùng nội dung đang hiển thị): flatMapLatest, debounce (chờ yên lặng trước khi phát) và state error inner.
* Tap login khi request chạy: flatMapFirst, disable button; backend (máy chủ cung cấp dữ liệu và nghiệp vụ) vẫn idempotent (không phát sinh hiệu ứng lặp ngoài ý muốn) nếu cần.
* Sync event cần đúng thứ tự: concatMap; handle error per item để queue không chết nếu policy cho phép.
* Download nhiều thumbnail: bounded merge, cache (bộ nhớ đệm), cancel theo screen vòng đời.
* Mutation như charge/redeem: không dùng flatMapLatest để "hủy giao dịch"; server idempotency (tính lặp yêu cầu mà không gây thêm hiệu ứng nghiệp vụ) và query status.
* Switch user/session: switchLatest vào session stream mới, invalidate old credentials/cache và guard generation.

## 2. Combining: merge, concat, zip, combineLatest, withLatestFrom

Giả sử A phát a1 t10, a2 t30; B phát b1 t20, b2 t40. Hai stream complete sau event cuối.

```text
A:             --a1------a2--------|
B:             -----b1------b2----|
merge:         --a1--b1--a2--b2---|
zip:           ----- (a1,b1) -- (a2,b2) --|
combineLatest: ----- (a1,b1) (a2,b1) (a2,b2) --|
A.withLatestFrom(B): -----------b1--------|
```

Timeline tượng trưng, chú ý complete/error của nguồn. merge hợp nhất events cùng element type theo thứ tự tới; zip ghép event thứ n từng stream, buffer khi lệch tốc độ; combineLatest cần mỗi nguồn emit ít nhất một lần, rồi phát khi bất kỳ nguồn đổi; withLatestFrom chỉ trigger bởi primary stream, bỏ trigger trước secondary có value.

### combineLatest – form validation

```swift
import RxSwift
import RxRelay

let email = BehaviorRelay(value: "")
let password = BehaviorRelay(value: "")
let valid = Observable.combineLatest(email.asObservable(),
                                     password.asObservable()) { email, password in
    email.contains("@") && password.count >= 8
}
.distinctUntilChanged()
```

Ví dụ UI validation đơn giản, backend vẫn kiểm tra. BehaviorRelay initial values giúp emit ngay. Nếu PublishSubject chưa emit, combineLatest chưa có đủ tuple. Không dùng combineLatest để tự submit mỗi lần người dùng gõ.

### withLatestFrom – submit form

```swift
struct Credentials {
    let email: String
    let password: String
}

let submit = PublishSubject<Void>()
let credentials = Observable.combineLatest(email.asObservable(),
                                           password.asObservable()) {
    Credentials(email: $0, password: $1)
}
let submitCredentials = submit.withLatestFrom(credentials)
```

Chỉ tap trigger request; dùng filter/validation và flatMapFirst tiếp theo. Không log password trong debug/operator. withLatestFrom khác combineLatest: thay password không tự submit. Secondary latest state không nhất thiết phải Relay (nguồn Rx không phát terminal error/completed) nếu đã có value phù hợp.

### zip – ghép kết quả API

```swift
struct Profile { let name: String }
struct Dashboard { let profile: Profile; let balance: Int }

func dashboard(profile: Single<Profile>, balance: Single<Int>)
    -> Single<Dashboard> {
    Single.zip(profile, balance) { Dashboard(profile: $0, balance: $1) }
}
```

Hai Single (trait một success hoặc failure khi kết thúc) được subscribe, có thể chạy concurrent nếu sources async; zip chỉ trả khi cả hai success, một error làm kết quả error. Không dùng zip cho hai event stream lệch tốc độ vô hạn nếu buffer có thể lớn. Nếu cần profile trước để biết account ID, dùng flatMap chứ không zip.

### merge vs concat

```swift
let local = Observable.of("Cached")
let remote = Observable.of("Fresh")
Observable.concat([local, remote])
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
```

Concat subscribe remote sau local complete, phù hợp cache-then-network khi local source hữu hạn. Nếu local live query không complete, remote không chạy; trigger remote riêng và merge state theo policy. merge không đảm bảo cached trước fresh, cần timestamp/version.

## 3. Error handling và retry

Error là terminal event của source. catch chuyển sang fallback observable; không tiếp tục source cũ sau error. retry resubscribe source; nếu source có side effect, nó có thể chạy lại.

```swift
enum APIError: Error { case offline, unauthorized }

func load(_ api: @escaping () -> Single<[String]>) -> Observable<[String]> {
    Observable.deferred { api().asObservable() }
        .retry(2) // tối đa 2 attempts, tức 1 lần retry
        .catch { _ in .just([]) }
}
```

Ví dụ minh họa retry rồi fallback, không dùng empty thay error state trong production. retry(2) gồm lần đầu + một lần retry; retry() vô hạn nguy hiểm. retry trên eager source không tạo request mới nếu factory không cold. Với HTTP chỉ retry transient error, request idempotent/Idempotency-Key được backend hỗ trợ, bounded delay/backoff/jitter, tôn trọng Retry-After. 401 refresh single-flight, replay tối đa một lần, không retry invalid credential vô hạn.

### catch ở outer vs inner

```swift
enum SearchResult {
    case loading, content([String]), failure
}

func resilientSearch(_ query: Observable<String>, api: any ProductAPI)
    -> Observable<SearchResult> {
    query.flatMapLatest { term in
        api.search(term).asObservable()
            .map { SearchResult.content($0) }
            .catchAndReturn(.failure)
            .startWith(.loading)
    }
}
```

Nếu catchAndReturn ở ngoài flatMapLatest, inner error terminate outer subscription, fallback phát một value rồi complete; search sau không còn chạy. Catch bên trong giúp query stream tiếp tục. Error của outer query vẫn cần xử lý tại boundary. Không nuốt lỗi auth/payment; phân loại domain error.

### retry(when:) bounded backoff

```swift
func retryTransient<T>(_ source: Observable<T>,
                       scheduler: SchedulerType,
                       canRetry: @escaping (Error) -> Bool) -> Observable<T> {
    source.retry(when: { errors in
        errors.enumerated().flatMap { index, error -> Observable<Int> in
            guard index < 2, canRetry(error) else {
                return .error(error)
            }
            return Observable<Int>.timer(.seconds(1 << index),
                                         scheduler: scheduler)
        }
    })
}
```

Tối đa 3 attempts, delay 1s/2s, propagate error cuối. Production thêm jitter/Retry-After, cancellation và classification. Không dùng retryWhen tên cũ khi API hiện tại có retry(when:). Source phải cold; dispose hủy timer/subscription.

### materialize / dematerialize

materialize chuyển next/error/completed thành Event values, stream bên ngoài complete khi source terminal. Dùng inspect event/branch success-error khi cần nhiều output, không làm nguồn cũ sống lại. dematerialize chuyển Event stream về semantics terminal.

```swift
Observable<Int>.error(APIError.offline)
    .materialize()
    .subscribe(onNext: { event in
        if case .error(let error) = event { print(error) }
    })
    .disposed(by: bag)
```

do(onNext:onError:onCompleted:onDispose:) dùng side effects/debug/metrics, không transform. Không gọi nghiệp vụ write trong do nhiều nơi nếu stream có nhiều subscriptions; không log token/password.

## 4. Sharing, replay và connectable

Cold API: mỗi subscribe có thể tạo request. share chia sẻ một upstream subscription giữa subscribers overlap; replay N giữ N values theo scope. Không phải permanent disk cache.

```swift
let shared = requestData(url)
    .share(replay: 1, scope: .whileConnected)

shared.subscribe(onNext: { data in
    print("UI", data.count)
}).disposed(by: bag)

shared.subscribe(onNext: { data in
    print("Metrics", data.count)
}).disposed(by: bag)
```

requestData là cold URLSession wrapper ở bài Foundation; url và bag do bên gọi cung cấp. Nếu hai subscribers overlap, một upstream request. Nếu source synchronous/complete trước subscriber thứ hai, .whileConnected có thể tạo connection mới. Không hứa "chỉ gọi API một lần mãi mãi".

| API / scope | Ý nghĩa |
| --- | --- |
| share(replay:0) | Không replay, share connection |
| .whileConnected | Subject mới theo connection; release buffer khi disconnect/terminal |
| .forever | Subject/replay buffer dùng qua connections, có thể giữ terminal event |
| publish() | ConnectableObservable không replay; connect thủ công |
| replay(n) | ConnectableObservable replay n values |
| refCount() | Connect khi subscriber đầu, disconnect khi subscriber cuối rời |

```swift
let connectable = Observable<Int>.interval(.seconds(1),
                                          scheduler: MainScheduler.instance)
    .publish()
connectable.subscribe(onNext: { print("A", $0) }).disposed(by: bag)
connectable.subscribe(onNext: { print("B", $0) }).disposed(by: bag)
let connection = connectable.connect()
connection.disposed(by: bag)
```

connect() là disposable riêng; cần giữ vòng đời. replay có thể giữ object lớn hoặc self trong buffer, chú ý memory. withUnretained trước replay/share buffer có thể giữ tuple chứa owner; đặt weak capture ở subscriber hoặc thiết kế ownership phù hợp.

## 5. Scheduler và lifetime operators

subscribe(on:) điều khiển subscription/unsubscription tác động bên ngoài, không cam kết callback producer chạy ở scheduler đó. observe(on:) điều khiển downstream event delivery. URLSession tự quản lý network, parse CPU-heavy có thể chuyển scheduler trước map.

```swift
let worker = ConcurrentDispatchQueueScheduler(qos: .userInitiated)
requestData(url)
    .observe(on: worker)
    .map { try JSONDecoder().decode([String].self, from: $0) }
    .observe(on: MainScheduler.instance)
    .subscribe(onNext: { print($0) },
               onError: { print("Request failed") })
    .disposed(by: bag)
```

observe(on: MainScheduler.instance) không tự làm mọi @MainActor compiler checks biến mất; bridge UIKit/Swift Concurrency theo SDK annotations. MainScheduler.instance có thể thực thi ngay trên main; asyncInstance luôn enqueue async. SerialDispatchQueueScheduler cho serialized work; ConcurrentDispatchQueueScheduler có thể concurrent source work nhưng Observable event quy ước phải serialize. CurrentThreadScheduler/trampoline hữu ích nội bộ; không block scheduler với semaphore đợi network.

* DisposeBag: dispose khi deinit; replace bag cho cell/screen binding mới.
* CompositeDisposable: thêm/xóa disposable động, dispose toàn bộ.
* SerialDisposable: thay disposable sẽ dispose cái cũ; nếu đã disposed, cái mới cũng dispose.
* take(until: lifetime): kết thúc theo notifier; không thay producer cleanup.
* debug: log event khi dev, tuyệt đối redact secret.

## Tài liệu tham khảo

[RxSwift ObservableType](https://docs.rxswift.org/protocols/observabletype) · [RxSwift SubjectLifetimeScope](https://docs.rxswift.org/enums/subjectlifetimescope) · [Ví dụ thực tế và RxTest](practical-patterns.md)

### Đọc tiếp

* [Advanced Operators](operators-advanced.md): các trường hợp ngoại lệ, batching, groupBy, amb, custom operators, async/await bridge.
* [Traits và Subjects](traits-subjects-relays.md): chọn Single/Maybe/Completable/Driver/Signal, conversion và binding.

## Chọn flattening theo business semantics

Search chỉ cần response query hiện hành (latest); submit login khi đang gửi thì bỏ tap mới (first), event ghi cần giữ thứ tự (concat), upload độc lập có thể merge với giới hạn concurrency. Với form, combineLatest phát khi bất kỳ field đổi; withLatestFrom chỉ lấy latest state khi submit phát. Hãy quyết định trước error có terminate outer stream không.

## Kiểm tra kiến thức

### 1. flatMapLatest có cancel HTTP thật không?

Operator dispose subscription inner cũ khi outer emit mới. Nếu underlying Observable nối disposal với URLSessionTask.cancel, HTTP task có thể được hủy phía client; server vẫn có thể đã xử lý. Nếu phần triển khai không hỗ trợ, chỉ ngừng nhận event theo subscription quy ước. Không dùng latest cancellation cho charge POST như cơ chế undo.

### 2. zip vs combineLatest?

zip ghép phần tử theo index, đợi mỗi source có phần tử tương ứng. combineLatest phát khi cả hai có ít nhất một value, rồi mỗi update gửi cặp latest. Form validate dùng combineLatest; ghép results từng cặp có ý nghĩa dùng zip. Nếu một nguồn không emit, cả hai có thể chờ; set initial state khi phù hợp.

### 3. catch ngoài flatMapLatest vì sao search chết?

Inner request lỗi có thể làm outer chain error; catch ngoài thay toàn bộ chain bằng fallback Observable rồi complete, những query sau không được xử lý. Catch bên trong mỗi request thành error UI state hoặc retry theo policy, outer input stream vẫn sống. Phân biệt error state với danh sách rỗng.

### Câu hỏi ôn tập bổ sung

**flatMapFirst vs throttle?**

flatMapFirst bỏ outer event trong khi inner hiện tại chưa hoàn thành, phù hợp login submit đang loading. throttle giới hạn event theo thời gian cố định; nếu request mất 5 giây còn window 1 giây thì vẫn có thể khởi động thêm. Không dùng throttle thay cơ chế chống double-submit theo vòng đời.

**concatMap và merge(maxConcurrent:1) khác gì?**

Cả hai có thể serialize inner subscription, nhưng cách tạo inner, thời điểm map/subscribe và phần triển khai quy ước cần xem operator cụ thể. concatMap diễn đạt rõ xử lý từng outer event theo thứ tự. Phải xử lý error/cancel và backlog; serial client không bảo đảm server exactly-once.

**withLatestFrom khi secondary chưa emit?**

Trigger không có latest value từ secondary thì không tạo output phù hợp quy ước. Ví dụ submit tap trước khi form stream có initial state, chưa có credential để gửi. Cung cấp initial value nếu nghiệp vụ cho phép hoặc disable submit cho đến khi dữ liệu sẵn sàng.

**retry(3) bao nhiêu lần?**

Trong RxSwift retry(3) tối đa ba lần subscribe kể cả lần đầu, nếu lỗi thì có hai lần thử lại. Chỉ áp dụng khi lỗi retryable; dùng policy backoff, rate limit và idempotency. Source eager/cached có thể không tạo request mới như mong muốn, nên để ý deferred factory.

**share replay 1 có là cache vĩnh viễn?**

Không. `share(replay: 1, scope: .whileConnected)` chia sẻ execution và replay latest cho subscriber trong connection; khi không còn subscriber, connection có thể kết thúc và cache reset theo scope. .forever có semantics khác nhưng không phải persisted cache. Dùng owner/repository cho state cần tồn tại.

**observe(on:) vs subscribe(on:)?**

observe(on:) quy định scheduler delivery của event downstream. subscribe(on:) ảnh hưởng việc subscribe/unsubscribe upstream theo quy ước, không chuyển toàn bộ event của mọi source sang scheduler đó. Với UI, observe trên main scheduler; với Swift actors kiểm tra isolation riêng. Đo xử lý CPU và đừng thêm scheduler rải rác.

## Bài thực hành

- Search có lỗi rồi query tiếp, upload 10 file max 3 concurrent, login double tap, hai subscribers cùng API và test share reconnect.
- Gõ A, AB, ABC với response delay khác nhau, đối chiếu flatMapLatest và concatMap; mô phỏng lỗi rồi tiếp tục search.

**Bài trước:** [RxSwift: Creation, Transformation, Filtering và Time](operators-foundation.md)

**Bài tiếp theo:** [RxSwift Traits, Subjects, Relays và RxCocoa](traits-subjects-relays.md)
