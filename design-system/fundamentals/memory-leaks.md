---
description: >-
  Link tham khảo:
  https://ali-akhtar.medium.com/all-about-memory-leaks-in-ios-cdd450d0cc34
---

# Memory leaks



> Swift sử dụng Automatic Reference Counting(ARC) để theo dõi và quản lý bộ nhớ ứng dụng. Trong đa số trường hợp, điều này nghĩa là sự quản lý chỉ làm việc trong Swift framework 1 cách tự động, và bạn không cần phải hiểu về quản lý bộ nhớ như nào. ARC tự động giải phóng bộ nhớ bởi việc khi 1 instances của class sẽ giải phóng khi không cần thiết nữa
>
> ARC (Automatic Reference Counting) là kỹ thuật quản lý bộ nhớ tự động được sử dụng trong Swift để quản lý việc giải phóng bộ nhớ của các đối tượng. Cơ chế hoạt động của ARC có thể được mô tả như sau:
>
> * Mỗi khi một đối tượng được khởi tạo, một tham chiếu đến đối tượng đó được tạo ra.
> * Khi một strong reference (tham chiếu mạnh) mới được tạo đến đối tượng, số tham chiếu mạnh tăng lên.
> * Khi một tham chiếu không còn được sử dụng đến đối tượng, số lượng tham chiếu đến đối tượng đó giảm đi.
> * Khi số lượng tham chiếu đến một đối tượng đạt đến 0, đối tượng đó sẽ được giải phóng và trả lại bộ nhớ.
>
> ARC tự động quản lý số lượng tham chiếu đến mỗi đối tượng trong quá trình thực thi ứng dụng. Khi không còn strong reference nào giữ đối tượng, ARC có thể giải phóng đối tượng.

### Định nghĩa

Memory leak là hiện tượng bộ nhớ không được giải phóng bởi ARC bởi khi không thể biết được cái không gian bộ nhớ này có đang còn được sử dụng hay không.

### Các rule để tránh memory leak

* Tại sao lại bị memory leak:
  * Khi 2 đối tượng giữ strong reference đến nhau. Gây ra hiện tượng không bên nào có thể được giải phóng cả. ⇒ Rule 1: Khi hai đối tượng có vòng strong reference, cần phá ít nhất một cạnh theo quan hệ ownership (quyền sở hữu) bằng weak, unowned hoặc chủ động ngắt liên kết
  * Memory leak ở closure. Closure là 1 khối lệnh, nếu khối lệnh này giữ strong reference đến lớp khác thì có thể dẫn đến không bên nào được giải phóng ⇒ Dùng weak hoặc unowned nếu closure không nên giữ đối tượng sống; không phải mọi closure đều cần weak.
  * Sử dụng các công cụ debug memory: Bạn có thể sử dụng các công cụ như Instruments để debug memory và tìm ra các memory leaks.
  * &#x20;Sử dụng singleton trong iOS có thể dẫn đến memory leak nếu bạn không chú ý đến việc hủy nó. => Xác định rõ thời điểm hủy observer, task, callback và cache. Lazy initialization chỉ trì hoãn việc khởi tạo, không tự phá retain cycle.
  * Sử dụng bộ nhớ một cách có hiệu quả: Để tránh memory leak trong trường hợp này, bạn nên sử dụng các kỹ thuật tối ưu để xử lý và tải dữ liệu. Ví dụ, bạn nên sử dụng các thư viện xử lý ảnh để giảm dung lượng của ảnh, hoặc sử dụng các kỹ thuật phân trang để tải dữ liệu từng phần
* Khác nhau giữa weak và unowned:
  * weak: không phải là 1 strong reference, có thể bằng nil. Sử dụng weak khi không chắc khi closure thực hiện thì reference có tồn tại hay không
  * unowned: không phải là 1 strong reference, không thể bằng nil. Sử dụng unowned khi chắc chắn đối tượng còn sống mỗi lần truy cập; nếu đối tượng đã giải phóng thì truy cập có thể crash

⇒ Rule 2: Khi bạn có 1 lớp và có 1 closure trong lớp đó. Nếu lớp giữ closure và closure giữ lại lớp thì cần phá vòng tham chiếu; nếu không có vòng, strong capture có thể là chủ ý hợp lệ

## Kiến thức bổ sung

### ARC và retain cycle giữa nhiều object

Retain cycle tồn tại khi có đường đi khép kín gồm các strong reference. A strong B, B weak C, C strong A không tạo strong cycle.

```swift
final class A {
    var b: B?
    deinit { print("A deinit") }
}
final class B {
    weak var c: C?
    deinit { print("B deinit") }
}
final class C {
    var a: A?
    deinit { print("C deinit") }
}

var a: A? = A()
var b: B? = B()
var c: C? = C()
a?.b = b
b?.c = c
c?.a = a

a = nil
b = nil
c = nil
// C deinit, A deinit, B deinit (lifetime minh họa)
```

B weak C không giữ C sống. Khi external owners được giải phóng, C có thể deinit, giải phóng A, rồi B. Nếu B giữ strong C thì tạo cycle. Weak tự nil; unowned không giữ object sống nhưng có thể crash khi truy cập sau deallocation.

Struct cũng có thể tham gia retain cycle gián tiếp:

```swift
struct Handler {
    var action: (() -> Void)?
}

final class Owner {
    var handler = Handler()

    func setup() {
        handler.action = { [weak self] in
            self?.load()
        }
    }

    func load() {}
}
```

Nếu bỏ weak self, Owner -> Handler -> closure -> Owner tạo strong cycle.

## Kiểm tra kiến thức

**Câu 1: A giữ strong B, B giữ weak C, C giữ strong A có retain cycle không?**

Không có vòng strong khép kín theo đúng ba cạnh đề bài. Từ B đến C là weak nên B không giữ C sống; nếu C mất owner khác, C deinit và bỏ strong A. Tuy nhiên cần xem còn đường strong nào khác nối B với C không. Hãy vẽ từng cạnh và chỉ lần theo cạnh strong; không kết luận chỉ vì ba object tạo thành vòng trên hình.

**Câu 2: Task [weak self] có luôn tránh giữ self?**

Không. Nếu task bắt weak rồi `guard let self else { return }`, biến self strong có thể sống tới hết công việc, kể cả qua nhiều await. Với stream dài sống cùng owner, cần hủy task phù hợp lifetime và không giữ self xuyên suốt vòng lặp nếu không cần. Cancellation là cooperative; kiểm tra task đã cancel và không cập nhật state cũ.

**Câu 3: Memory leak vs memory spike?**

Leak là tài nguyên lẽ ra không còn dùng nhưng vẫn bị giữ. Spike là tăng RAM tạm thời, ví dụ decode nhiều ảnh cùng lúc; khi kết thúc có thể hạ. Hai hiện tượng đều gây memory pressure, nhưng cách sửa khác: leak tìm đường ownership/cycle, spike giới hạn kích thước ảnh, đồng thời và cache. Quan sát nhiều lần mở/đóng màn hình bằng Allocations và Memory Graph.
