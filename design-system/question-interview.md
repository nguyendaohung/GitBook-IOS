# 😚 QUESTION INTERVIEW

**Link Question tham khảo:** [**https://fxstudio.dev/ios-swift-tuyen-tap-cac-cau-hoi-cho-phong-van/**](https://fxstudio.dev/ios-swift-tuyen-tap-cac-cau-hoi-cho-phong-van/)



Q: Xử lý đăng nhập FaceID với IOS?\
\- S1: Không khuyến khích lưu tài khoản/mật khẩu để tự đăng nhập lại. Face ID là xác thực cục bộ, không gửi dữ liệu khuôn mặt tới backend.\
\- S2: Sau khi đăng nhập thành công, backend cấp refresh token hoặc credential đăng nhập nhanh theo chính sách. App lưu credential trong Keychain với access control phù hợp; Face ID cho phép sử dụng credential, backend kiểm tra phiên và cấp access token mới. Xem [Authentication và Security](ios-system-frameworks/authentication-security.md) để phân biệt logout và app lock.

**Q1: Xử lý khi thực hiện 1 task nặng dưới background thread Swift ?**

\=>  Trong lập trình iOS, việc thực hiện các task nặng trong background thread là rất quan trọng để tránh gây tràn bộ nhớ hoặc gián đoạn các task khác trong app. Để thực hiện điều này, bạn có thể sử dụng Grand Central Dispatch (GCD) hoặc Operation Queue trong Swift.

1. Sử dụng Grand Central Dispatch (GCD) :

* Tạo một queue background với DispatchQueue.global().async
* Thực hiện task trong closure của async
* Sử dụng DispatchQueue.main.async để trả kết quả về main thread.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-10 at 09.55.05.png" alt=""><figcaption><p>USE GCD</p></figcaption></figure>

2. Sử dụng Operation Queue :

* Tạo một OperationQueue với qualityOfService cài đặt là .background
* Tạo một Operation với task cần thực hiện
* Thêm Operation vào OperationQueue; queue tự gọi start(), không gọi thủ công lần nữa.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-10 at 09.56.04.png" alt=""><figcaption><p>USE OPERATION </p></figcaption></figure>

**Q2: Nếu muốn download 1000 ảnh dưới background thread trong swift ios thì xử lý như thế nào ?**

* Để download 1000 ảnh dưới background thread trong Swift iOS, bạn có thể sử dụng Operation Queue để quản lý việc download. Bạn có thể tạo một Operation cho mỗi hình ảnh cần tải xuống và thêm chúng vào Operation Queue. Bạn có thể xác định số lượng Operation có thể chạy song song và số lượng Operation đang chờ trong hàng đợi để đảm bảo tốc độ tải xuống hợp lý và tránh quá tải cho máy.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-10 at 09.58.10.png" alt=""><figcaption></figcaption></figure>

Trong ví dụ trên, chúng ta tạo một OperationQueue và xác định số lượng operation có thể chạy song song là 10. Sau đó, chúng ta tạo một BlockOperation cho mỗi hình ảnh cần tải xuống và thêm chúng vào OperationQueue. Tối đa 10 operation chạy cùng lúc. Lưu ý: BlockOperation chỉ giới hạn thời gian thực thi block, không giới hạn download URLSession bất đồng bộ nếu block kết thúc trước callback. Dùng asynchronous Operation quản lý trạng thái finished, hoặc bounded TaskGroup.

* Cũng có thể sử dụng [Dispatch Semaphore ](multi-thread/dispatchsemaphore.md)để giới hạn số lượng tải xuống đồng thời trong trường hợp này. Dispatch Semaphore là một công cụ để giới hạn số lượng tài nguyên đang được sử dụng đồng thời.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-10 at 10.04.57.png" alt=""><figcaption></figcaption></figure>

Trong ví dụ trên, chúng ta tạo một Dispatch Semaphore với giá trị ban đầu là 5. Điều này có nghĩa là chỉ có tối đa 5 hình ảnh được tải xuống đồng thời. Khi block code gọi semaphore.wait(), nó sẽ đợi cho đến khi một tài nguyên trở lại và gọi semaphore.signal(). Block code sẽ tiếp tục thực hiện khi semaphore.wait() trả về. Điều này giúp giới hạn số lượng tải xuống đồng thời và tránh việc tải quá nhiều dữ liệu tại một thời điểm dẫn đến việc giảm tốc độ hoặc gặp vấn đề bộ nhớ.

**Q3: Call Api ở luồng nào? Cách call nhiều API?**

* Thông thường, gọi **API** dùng API bất đồng bộ như URLSession.dataTask hoặc async/await, có thể bắt đầu từ main thread mà không block UI. Xử lý dữ liệu nặng ngoài main thread khi phù hợp. Cập nhật UI thì thực hiện trong main thread.
* Khi gọi nhiều API cùng lúc, có thể sử dụng các kỹ thuật như **Dispatch Group**, **OperationQueue** hoặc **Promise**. Chọn phương pháp phù hợp với yêu cầu và mục tiêu của bạn.

**Q4: Cách tương tác API ?**&#x20;

Để gọi **API** trong Swift, có nhiều cách như sử dụng thư viện third-party như **Alamofire**, **AFNetworking** hoặc dùng các **API** của **Foundation** như **URLSession**.

Các bước call API:  Xem tại [call API](networking/)

**Q5: Vì sao main thread là serial queue ?**&#x20;

* **Main queue** trong iOS là serial queue (hàng đợi tuần tự) thực thi trên main thread, bởi vì nó cần phải tuần tự xử lý các tác vụ liên quan đến UI. Việc tuần tự hóa này đảm bảo rằng tác vụ nào được thực hiện trước và sau đó sẽ được xử lý một cách chính xác, giúp tránh xảy ra những vấn đề về đồng bộ hoá và tràn đầy bộ nhớ.

\=> Vì vậy, tất cả các tác vụ liên quan đến cập nhật UI như vẽ đồ họa, cập nhật giao diện, tương tác với người dùng, v.v. đều phải được thực hiện trên main thread. Các tác vụ khác như gọi API, xử lý dữ liệu, v.v. thì có thể được thực hiện trên **background thread.**

**Q4: Loại bỏ phần tử trùng lặp trong mảng dùng swift ?**

Ví dụ, giả sử bạn có một mảng chứa các phần tử có thể trùng lặp như sau:

<figure><img src=".gitbook/assets/Screen Shot 2023-02-23 at 15.05.15.png" alt=""><figcaption></figcaption></figure>

* Để loại bỏ các phần tử trùng lặp, bạn có thể sử dụng hàm `removeDuplicates()` tự định nghĩa (không phải API chuẩn của Array) như sau:

<figure><img src=".gitbook/assets/Screen Shot 2023-02-23 at 15.08.50.png" alt=""><figcaption></figcaption></figure>

Trong đó, `Set(numbers)` sẽ tạo ra một tập hợp chứa các phần tử duy nhất của mảng `numbers`, sau đó `Array(...)` sẽ chuyển đổi tập hợp này thành một mảng mới.

Sau khi thực hiện, mảng `numbers` sẽ chỉ chứa các phần tử duy nhất:

<figure><img src=".gitbook/assets/Screen Shot 2023-02-23 at 15.09.35.png" alt=""><figcaption></figcaption></figure>

Lưu ý rằng, khi sử dụng cách này để loại bỏ các phần tử trùng lặp, thứ tự của các phần tử trong mảng có thể bị thay đổi.

* Ngoài cách sử dụng `Set` và `Array` như đã giới thiệu ở trên, bạn có thể sử dụng một phương pháp khác để loại bỏ các phần tử trùng lặp trong một mảng bằng cách sử dụng vòng lặp `for` và kiểm tra xem một phần tử đã xuất hiện trong mảng chưa.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-23 at 15.10.44.png" alt=""><figcaption></figcaption></figure>

Trong đoạn mã này, một mảng mới được khởi tạo với tên là `uniqueNumbers` để chứa các phần tử duy nhất. Trong vòng lặp `for`, mỗi phần tử trong mảng `numbers` được kiểm tra để xem nó đã xuất hiện trong mảng `uniqueNumbers` chưa. Nếu chưa xuất hiện, phần tử đó sẽ được thêm vào mảng `uniqueNumbers`.

Lưu ý rằng cách này có thể hiệu quả hơn khi xử lý các mảng nhỏ hoặc khi bạn cần duy trì thứ tự của các phần tử. Tuy nhiên, với các mảng lớn, cách sử dụng `Set` có thể nhanh hơn.

**Q6:  Tìm phần tử lớn thứ 2 trong mảng**

Để tìm phần tử lớn thứ hai trong một mảng Swift, có thể làm theo các bước sau:

1. Sắp xếp mảng theo thứ tự giảm dần sử dụng hàm `sorted()`.
2. Lấy phần tử ở vị trí thứ hai của mảng sử dụng toán tử subscript `[]`.

<figure><img src=".gitbook/assets/Screen Shot 2023-02-27 at 16.04.17.png" alt=""><figcaption></figcaption></figure>

Nếu tìm giá trị lớn thứ hai phân biệt, hãy loại trùng trước. Kiểm tra mảng còn ít nhất hai giá trị; nếu không thì trả nil. Nếu chỉ lấy phần tử ở thứ hạng thứ hai thì có thể bằng phần tử lớn nhất.

## Câu hỏi phỏng vấn bổ sung

### Reactive Programming

**flatMapLatest khác flatMapFirst?**

Em nhìn vào business semantics. Search chỉ quan tâm chữ mới nhất nên flatMapLatest chuyển subscription sang request mới, hủy inner cũ theo quy ước và kiểm tra kết quả cũ không còn phù hợp. Login submit một lần khi loading nên flatMapFirst bỏ tap trong khi inner đang chạy. Dữ liệu phải ghi đủ có thể cần concatMap; cancel local không đảm bảo server chưa xử lý POST. Payment order cần idempotency riêng. [Operators](rxswift-+-mvvm-+-clean-architure/operators-composition.md).

**retry(2) trong RxSwift có bao nhiêu attempt?**

Tối đa hai lần subscribe: lần đầu và một retry nếu lỗi. Em chỉ retry lỗi transient thích hợp, có giới hạn và backoff; lỗi 401 đi qua refresh policy riêng, lỗi decode/validation không tự retry. Với POST tạo order, kiểm tra idempotency quy ước trước replay; nếu timeout và server có thể đã tạo, query trạng thái trước.

### Câu hỏi tình huống nâng cao

**Widget cập nhật thế nào khi main app bị kill?**

Em tách lifecycle của main app khỏi Widget Extension. Main app ghi snapshot vào App Group rồi yêu cầu WidgetCenter reload kind; iOS quyết định khi gọi TimelineProvider và render entries, không đảm bảo refresh ngay. Khi main app bị kill, widget có thể hiển thị dữ liệu đã lưu hoặc system gọi extension theo policy. Interactive widget dùng AppIntent thực hiện hành động nhỏ và ghi shared data; không phụ thuộc ViewModel in-memory. [WidgetKit](ios-system-frameworks/widgetkit-app-intents.md).

**User mua premium nhưng app bị crash trước khi cấp quyền?**

Em verify transaction rồi xử lý delivery idempotent theo transaction ID; nếu backend là nguồn entitlement, đợi backend xác nhận trước finish. Khi app mở lại, listener/reconcile currentEntitlements và giao dịch chưa finish giúp xử lý trạng thái. Nếu đã cấp quyền nhưng chưa finish, không cấp lần hai. Không tự xác định entitlement bởi một boolean trong UserDefaults. [StoreKit](monetization/storekit.md).

### Tính năng iOS và vận hành

| Tình huống | Điều cần giải thích | Học lại |
| --- | --- | --- |
| StoreKit transaction success | Verify, deliver idempotent, cập nhật entitlement, finish sau delivery; pending/unverified không grant | [StoreKit](monetization/storekit.md) |
| VPN start không có kết nối | Quan sát NEVPNStatus; permission, configuration, provider readiness và timeout | [NetworkExtension](networking/network-vpn.md) |
| Call Directory reload fail | Enabled, sort tăng/dedup, snapshot version, tài nguyên và lỗi system | [CallKit](ios-system-frameworks/callkit.md) |
| Watch gửi dữ liệu khi không reachable | sendMessage interactive; transferFile queued, copy temporary URL ở receiver | [WatchConnectivity](apple-watch/watch-connectivity.md) |
| UI lag sau release | Reproduce, đo baseline, tìm bottleneck, fix nhỏ và đo lại | [Instruments](production/performance.md) |

**Tìm giá trị lớn thứ hai phân biệt và giữ thứ tự khi loại trùng:**

```swift
let numbers = [7, 3, 7, 2, 3]
var seen = Set<Int>()
let unique = numbers.filter { seen.insert($0).inserted }
print(unique) // [7, 3, 2]
let sorted = Set(numbers).sorted(by: >)
let secondLargest = sorted.count >= 2 ? sorted[1] : nil
print(secondLargest as Any) // Optional(3)
```

Các câu hỏi về từng chủ đề đã được đặt ngay trong bài gốc, giúp học theo bài thay vì lặp lại toàn bộ lý thuyết ở đây.

## Ôn tập Swift Fundamentals

Câu hỏi đã được đặt trong từng bài để không lặp lời giải nhiều nơi. Hãy thử tự trả lời trước rồi xem phần Kiểm tra kiến thức:

* [Enum](fundamentals/enums.md): raw value, associated value, case trạng thái, exhaustive switch.
* [Protocol](fundamentals/protocols.md): requirement, default implementation, AnyObject, DI và test.
* [Extension](fundamentals/extensions.md): stored/computed property, protocol conformance và phân biệt kế thừa.
* [Properties, Methods và Subscript](fundamentals/properties-methods-subscripts.md): lazy, willSet/didSet, static, mutating.
* [Initialization](fundamentals/initialization-inheritance.md): convenience/designated/required init, deinit.
* [Optional và Type Casting](fundamentals/optionals-type-casting.md): optional chaining, force unwrap, as?/as!.
* [Error Handling](fundamentals/error-handling.md): phân biệt throw/throws và try/try?/try!, lỗi API, cancellation.
* [Collections và thuật toán](fundamentals/collections-algorithms.md): map/flatMap/compactMap, Hashable, Big-O và loại trùng.
* [Swift nâng cao](fundamentals/advanced-swift.md): exclusivity, #available, typealias và macro.
