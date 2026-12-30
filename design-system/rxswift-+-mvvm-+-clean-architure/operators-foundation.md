# RxSwift: Creation, Transformation, Filtering và Time

Operator trong RxSwift là phương thức giúp tạo, biến đổi, lọc hoặc điều chỉnh thời điểm phát dữ liệu của Observable (luồng sự kiện có thể subscribe). Hãy tưởng tượng một luồng ký tự người dùng đang nhập: chúng ta có thể bỏ ký tự trùng liên tiếp, đợi người dùng ngừng nhập và chỉ gửi chuỗi hợp lệ tới API (giao diện giao tiếp giữa các thành phần/hệ thống).

## Cách hoạt động

Đọc pipeline (chuỗi bước xử lý) từ trên xuống: nguồn tạo event, transform/filter chọn data, time operator quyết định thời điểm phát, subscribe nhận kết quả; disposal cleanup được định nghĩa bởi nguồn. Không operator nào tự làm API thành hot hay tự chuyển thread (luồng thực thi) chỉ vì tên.

## 1. Cách đọc một Rx pipeline

Observable phát 0...n next, sau đó có thể completed hoặc error. Một stream có thể không bao giờ terminate. Operator nhận stream và trả stream mới, thường không thực hiện work cho tới khi subscribe. Mỗi subscription có vòng đời riêng; dispose (hủy đăng ký tài nguyên Rx) ngừng quan sát, không tự đảm bảo hủy side effect ở producer nếu producer không hỗ trợ.

```swift
import RxSwift

let bag = DisposeBag()
Observable.from([1, 2, 3, 4, 5])
    .filter { $0.isMultiple(of: 2) }
    .map { $0 * 10 }
    .subscribe(onNext: { print($0) },
               onCompleted: { print("Done") })
    .disposed(by: bag)
// 20, 40, Done
```

Timeline dùng dấu - biểu diễn thời gian, | là completed, X là error. Ví dụ minh họa độc lập, dùng RxSwift 6.x; RxCocoa/RxRelay/RxTest chỉ import khi cần. Code học tập không phụ thuộc source dự án.

## 2. Creation operators – tạo nguồn

| Toán tử | Ý nghĩa | Ví dụ ứng dụng |
| --- | --- | --- |
| just(value) | Một value rồi completed | Default state, cache hit |
| of(a,b,c) | Các value riêng rồi completed | Fixture nhỏ |
| from(array) | Phát từng element | Xử lý list từng item |
| empty() | Completed không value | Bỏ một event/nhánh |
| never() | Không event/terminal | Test pending, không dùng làm fallback tùy tiện |
| error(error) | Error ngay | Mock failure, propagate |
| deferred | Factory chạy khi subscribe | Đọc token/cache mới, retry |
| create | Tự quản lý observer và disposable | Bridge callback, URLSession |
| timer | Delay, một event hoặc periodic tùy overload | Timeout/retry delay |
| interval | Counter theo thời gian | Polling, countdown (không dùng làm wall clock) |

```swift
Observable.just([1, 2, 3]) // 1 event kiểu [Int]
Observable.from([1, 2, 3]) // 3 events kiểu Int
Observable<Int>.empty()    // |
Observable<Int>.never()    // không phát gì
```

### deferred: tại sao cần?

```swift
var attempts = 0
let source = Observable<Int>.deferred {
    attempts += 1
    return .just(attempts)
}
source.subscribe(onNext: { print($0) }).disposed(by: bag) // 1
source.subscribe(onNext: { print($0) }).disposed(by: bag) // 2
```

Ví dụ chạy trên một thread; production shared mutable state cần isolation. deferred không tự chuyển background (đang ở hậu cảnh), chỉ trì hoãn tạo source tới subscription. just(expensiveWork()) thực hiện expensiveWork khi tạo biểu thức, không đợi subscribe. Cold network source phải tạo/resume request mỗi subscribe để retry đúng.

### create và cleanup

```swift
import Foundation
import RxSwift

func requestData(_ url: URL) -> Observable<Data> {
    Observable.create { observer in
        let task = URLSession.shared.dataTask(with: url) { data, response, error in
            if let error {
                observer.onError(error)
                return
            }
            guard let http = response as? HTTPURLResponse,
                  (200..<300).contains(http.statusCode),
                  let data else {
                observer.onError(URLError(.badServerResponse))
                return
            }
            observer.onNext(data)
            observer.onCompleted()
        }
        task.resume()
        return Disposables.create { task.cancel() }
    }
}
```

Mỗi subscription tạo task riêng; dispose cancel task. Server có thể vẫn hoàn tất operation đã nhận; không dùng cancellation (yêu cầu hủy tác vụ) như bảo đảm rollback (hoàn tác thay đổi chưa commit theo phạm vi). Producer callback (hàm được gọi lại khi có sự kiện hoặc kết quả) phải serialize event và không phát sau terminal; Rx disposal ngừng nhận event theo quy ước. Với một HTTP (giao thức trao đổi request và response) response, Single (trait một success hoặc failure khi kết thúc) phù hợp hơn; ví dụ Observable giúp thấy onNext/onCompleted. Swift 6 strict concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) cần kiểm tra annotations/bridge isolation của RxSwift và URLSession (API Apple để thực hiện network transfer) theo phiên bản SDK (bộ công cụ và thư viện phát triển).

### timer / interval

```swift
Observable<Int>.timer(.seconds(1), scheduler: MainScheduler.instance)
    .subscribe(onNext: { _ in print("One second later") })
    .disposed(by: bag)

Observable<Int>.interval(.seconds(1), scheduler: MainScheduler.instance)
    .take(3)
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
// 0,1,2 rồi completed
```

Timer scheduler (cơ chế lập lịch thao tác hoặc delivery) không đảm bảo đúng giờ khi app suspend. Countdown production tính remaining từ deadline/monotonic time, không chỉ trừ 1 mỗi tick.

## 3. Transform operators – biến đổi giá trị

| Operator | Input → Output | Khi dùng |
| --- | --- | --- |
| map | T → R | DTO → domain, format giá |
| compactMap | T → R? rồi bỏ nil | parse Int, optional input |
| scan | accumulator mỗi event | Running total, state reducer |
| reduce | accumulator cuối khi completed | Tổng file đã xử lý |
| toArray | gom toàn bộ khi completed (Single) | Batch hữu hạn |
| startWith | thêm value trước source | Loading/initial state |
| defaultIfEmpty | default khi source complete rỗng | Empty fallback, không xử lý error |
| enumerated | index + value | Debug sequence/order |

```swift
Observable.from(["1", "bad", "3"])
    .compactMap { Int($0) }
    .map { $0 * 2 }
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
// 2, 6
```

map không flatten Observable trả về từ closure; map { api($0) } tạo Observable<Observable<Result>>. Cần flatMap/flatMapLatest/concatMap tùy semantics (bài tiếp theo). compactMap loại nil, không phải catch error; parse lỗi quan trọng cần state/error thay vì âm thầm bỏ.

### scan vs reduce

```swift
Observable.from([1, 2, 3])
    .scan(0, accumulator: +)
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
// 1, 3, 6

Observable.from([1, 2, 3])
    .reduce(0, accumulator: +)
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
// 6 sau completed
```

scan không tự phát seed; startWith(seed) nếu cần initial UI state. reduce/toArray chỉ emit khi complete thành công; với button/search stream dài vô hạn sẽ không emit cuối, toArray có thể tăng RAM vô hạn.

### Thực tế: state reducer giỏ hàng

```swift
enum CartAction { case add(Int), remove(Int), reset }

let actions = PublishSubject<CartAction>()
let count = actions.scan(0) { current, action in
    switch action {
    case .add(let n): return current + n
    case .remove(let n): return max(0, current - n)
    case .reset: return 0
    }
}
.startWith(0)
.distinctUntilChanged()
```

State reducer pure dễ test. Serialize action source, không đọc, sửa rồi ghi BehaviorRelay.value từ nhiều threads. UI subscribe count trên main; business state phải có owner rõ ràng.

## 4. Filtering operators – chọn hoặc bỏ event

| Operator | Ý nghĩa | Use case |
| --- | --- | --- |
| filter | Giữ event thỏa predicate | Input hợp lệ |
| distinctUntilChanged | Bỏ value giống value liền trước | Search, render state |
| take(n) | Lấy n event đầu rồi completed | Một snapshot |
| skip(n) | Bỏ n event đầu | Bỏ initial relay nếu thật sự cần |
| take(while:) | Giữ tới khi predicate false | Dừng stream theo điều kiện |
| skip(while:) | Bỏ tới khi predicate false | Chờ bắt đầu |
| take(until:) | Dừng khi notifier phát next | Lifetime/cancel event |
| first() | Single<Element?> đầu hoặc nil khi empty | Optional first snapshot |
| single() | Yêu cầu đúng một element | Contract một result |
| ignoreElements() | Bỏ next, giữ terminal | Completion của operation |

```swift
Observable.from([1, 1, 2, 2, 1, 3])
    .distinctUntilChanged()
    .subscribe(onNext: { print($0) })
    .disposed(by: bag)
// 1, 2, 1, 3 (không phải distinct toàn lịch sử)
```

take(1) trả Observable và completed sau event đầu; first() trả Single optional, empty -> nil; single() lỗi nếu empty hoặc >1. take(until:) dừng khi notifier emit, không nhất thiết khi notifier chỉ completed. skip(1) với BehaviorRelay có thể bỏ initial state đúng chủ ý, nhưng không dùng mù quáng cho cold API vì bỏ response đầu.

### Thực tế: chỉ submit input hợp lệ

```swift
let names = PublishSubject<String>()
let validNames = names
    .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
    .filter { !$0.isEmpty }
    .distinctUntilChanged()
```

Nếu search text rỗng phải clear list, không filter empty trước flatMapLatest: sẽ không cancel request cũ/clear UI. Thay bằng branch trả .just(.idle) bên trong flattening.

## 5. Time operators – debounce, throttle, delay, timeout, sample

Ví dụ event A tại 0ms, B tại 100ms, C tại 220ms, D tại 600ms; stream vẫn mở; khoảng 300ms.

```text
source:         A--B---C-------D--------->
debounce(300):           C--------D----->
                    t=520       t=900
throttle(latest:false): A----------D---->
                         t=0      t=600
throttle(latest:true):  A------C----D--->
                         t=0  t=300 t=600 (ranh giới phụ thuộc scheduling)
```

debounce chờ khoảng im lặng; nếu source completed có pending value, RxSwift có thể flush pending ngay. throttle đảm bảo khoảng thời gian tối thiểu giữa emissions; latest:true mặc định giữ latest trong cửa sổ, latest:false chỉ emit first khi được phép. Timeline không dùng để cam kết thứ tự event trùng timestamp.

```swift
let search = PublishSubject<String>()
let queries = search
    .debounce(.milliseconds(300), scheduler: MainScheduler.instance)
    .distinctUntilChanged()

let taps = PublishSubject<Void>()
let limited = taps.throttle(.milliseconds(500), latest: false,
                            scheduler: MainScheduler.instance)
```

Search dùng debounce để giảm request. Button throttle chỉ giới hạn thời gian, không chống request đang chạy lâu hơn cửa sổ; dùng flatMapFirst hoặc state gate. Với payment cần server idempotency, không dựa throttle.

* delay: trì hoãn emissions, không phải trì hoãn tạo subscription; delaySubscription trì hoãn subscribe. Error có semantics riêng, không dùng delay làm retry policy.
* timeout: nếu không nhận event trong thời gian quy định, error hoặc chuyển fallback source theo overload; với Single HTTP có thể giới hạn response wait, vẫn cấu hình URLSession timeout.
* sample: lấy latest value khi sampler phát event (nếu có value mới theo semantics), không tự gọi API; phù hợp render metrics theo tick.
* buffer(timeSpan:count:scheduler:): gom array theo time/count, giới hạn memory, xử lý batch rỗng nếu cần.
* window(timeSpan:count:scheduler:): tạo Observable con theo window; cần flatten/subscribe phù hợp.

## Tài liệu tham khảo

[RxSwift ObservableType API](https://docs.rxswift.org/protocols/observabletype) · [ReactiveX operators](https://reactivex.io/documentation/operators.html) · [Flattening, Combining và Error Handling](operators-composition.md)

### Đọc tiếp

* [Higher-order Functions trong Swift và RxSwift](higher-order-functions.md): đối chiếu Array/Optional/Observable, map/flatMap/compactMap, reduce/scan.
* [Advanced Operators](operators-advanced.md): groupBy, amb, takeLast, custom operators, resource vòng đời.
* [Traits](traits-subjects-relays.md): first(), take(1), single() và asSingle() khác kiểu kết quả/contract.

## Đọc operator theo output và thời điểm emit

Đừng chỉ nhớ tên. Với scan, accumulator phát giá trị từng mốc; reduce đợi stream complete để trả kết quả cuối. Với debounce, chờ khoảng yên lặng; throttle giới hạn event theo cửa sổ và tùy latest quy ước. Khi nguồn là NotificationCenter/Relay luôn sống, operator cần complete như toArray/reduce có thể không trả kết quả khi bạn mong đợi.

## Kiểm tra kiến thức

### 1. scan vs reduce?

scan tạo state tích lũy sau từng event, hợp counter hoặc reducer UI. reduce chỉ phát kết quả cuối khi source complete. Nếu source là PublishRelay không complete, reduce không có final event tự nhiên. Với Swift Collection, reduce xử lý tập hữu hạn ngay; Rx xử lý timeline và completion.

### 2. Debounce hay throttle cho search?

Debounce thường phù hợp text search vì chờ người dùng ngừng gõ một khoảng; throttle giới hạn tốc độ event, có thể phát theo cửa sổ phù hợp tap/scroll tùy cấu hình. Debounce không tự hủy request trước khi query mới được emit. Dùng flatMapLatest đúng vị trí và xử lý empty/error để search tiếp tục.

### 3. distinctUntilChanged có bỏ mọi duplicate?

Không. Nó bỏ giá trị trùng liền kề theo comparator; A, A, B, A vẫn emit A, B, A. Nếu muốn dedup toàn bộ ID event trong phiên, cần set/ledger với vòng đời và memory policy khác. Không dùng distinctUntilChanged thay idempotency backend.

### Câu hỏi ôn tập bổ sung

**just và from khác gì?**

just(x) phát đúng một value x rồi complete, kể cả x là Array (một value Array). from([a,b]) phát từng phần tử a rồi b rồi complete. Nếu cần list nguyên khối cho UI, just(array); nếu cần xử lý từng item, from(array). Khác output type và timeline.

**map vs compactMap?**

map giữ mỗi input thành output; compactMap bỏ kết quả nil. Không tự catch error.

**take(1) có nghĩa timeout không?**

Không. take(1) phát tối đa value đầu rồi complete/dispose upstream. Nếu source không emit và không terminal, nó có thể đợi vô hạn. timeout là operator khác đặt giới hạn chờ theo scheduler; chọn phù hợp API và xử lý lỗi.

**toArray trên NotificationCenter stream?**

toArray thu thập đến lúc source complete rồi trả collection. NotificationCenter stream thường sống tới khi dispose và không tự complete, nên không có mảng cuối; buffer cũng có thể tăng. Dùng take(n) hoặc window/buffer có giới hạn nếu muốn thu một đợt hữu hạn.

## Bài thực hành

- Dùng RxTest mô phỏng search "a", "ab", "abc"; so sánh debounce/throttle; viết reducer count với scan và test duplicate/empty.
- Tạo stream search, trim, bỏ giá trị rỗng/trùng, debounce; dùng timeline xác định event nào đi qua.

**Bài trước:** [Higher-order Functions: từ Swift Collection đến RxSwift](higher-order-functions.md)

**Bài tiếp theo:** [RxSwift: Flattening, Combining, Error và Sharing](operators-composition.md)
