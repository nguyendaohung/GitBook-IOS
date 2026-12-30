# Error Handling: throws, do-catch, try, try? và try!

Error Handling (xử lý lỗi) là cơ chế giúp chương trình báo cho nơi gọi biết một thao tác không thể hoàn thành. Ví dụ phép chia không thể thực hiện nếu số chia bằng 0. Thay vì trả kết quả sai hoặc để chương trình crash, ta có thể trả về một lỗi có ý nghĩa.

## 1. Error, throw và throws

```swift
enum DivisionError: Error {
    case divisionByZero
}

func divide(_ a: Double, by b: Double) throws -> Double {
    guard b != 0 else {
        throw DivisionError.divisionByZero
    }
    return a / b
}
```

Đọc hàm divide theo thứ tự:

1. DivisionError là enum tuân protocol Error, dùng để định nghĩa loại lỗi.
2. throws nằm trong khai báo hàm, thông báo rằng hàm có thể ném lỗi.
3. throw là lệnh thực sự ném lỗi tại vị trí số chia bằng 0. Khi chạy đến đây, hàm dừng, không thực hiện return a / b.
4. Nếu b khác 0, hàm trả Double như bình thường.

throws chỉ nói rằng lỗi có thể xảy ra. Không có nghĩa mỗi lần gọi hàm đều lỗi.

## 2. do-catch và try

Dùng tiếp hàm divide đã định nghĩa ở phần trên:

```swift
do {
    let result = try divide(8, by: 2)
    print(result)
} catch {
    print("Có lỗi:", error)
}
// 4.0
```

do chứa các lệnh có thể lỗi. try đặt trước lời gọi hàm throws. Nếu thành công, nhận giá trị và tiếp tục những lệnh còn lại trong do.

Thử thay số chia bằng 0:

```swift
do {
    let result = try divide(8, by: 0)
    print(result) // Không chạy
} catch DivisionError.divisionByZero {
    print("Không thể chia cho 0")
} catch {
    print("Lỗi khác:", error)
}

print("Tiếp tục chương trình")
// Không thể chia cho 0
// Tiếp tục chương trình
```

catch nhận lỗi được ném ra. Ta có thể viết nhiều catch để xử lý từng loại Error, đặt trường hợp cụ thể trước và catch tổng quát cuối.

```text
       try divide(...)
              |
         Có lỗi không?
          /        \
        Không       Có
          |          |
      Nhận kết quả  Nhảy đến catch
          |          |
          +----------+
               |
       Tiếp tục sau do-catch
```

Nếu hàm bên ngoài cũng throws, nó có thể dùng try để truyền lỗi cho caller (nơi gọi), không bắt buộc phải do-catch ngay chỗ đó:

```swift
func halfOf(_ a: Double, dividedBy b: Double) throws -> Double {
    try divide(a, by: b) / 2
}
```

Nên bắt lỗi ở nơi có đủ thông tin để quyết định cách xử lý. Nếu hàm chỉ thực hiện phép tính, việc chuyển lỗi lên cho bên gọi có thể phù hợp hơn tự in thông báo.

## 3. try, try? và try! giống và khác nhau

Cả ba dùng để gọi một biểu thức có thể throw. Các ví dụ dưới đây dùng lại hàm divide ở phần 1; khác nhau là cách xử lý khi có lỗi.

### try – giữ nguyên lỗi

```swift
do {
    let value = try divide(10, by: 0)
    print(value)
} catch {
    print(error) // divisionByZero
}
```

Dùng khi muốn biết nguyên nhân của thất bại hoặc chuyển lỗi lên hàm throws bên ngoài. Đây thường là lựa chọn mặc định.

### try? – chuyển lỗi thành nil

```swift
let a = try? divide(10, by: 2)
let b = try? divide(10, by: 0)

print(a as Any) // Optional(5.0)
print(b as Any) // nil
```

try? biến kết quả thành Optional. Nếu throw, Swift trả nil và không giữ thông tin nguyên nhân. Có thể dùng với if let hoặc ?? để xử lý nil. Chỉ dùng khi mọi lỗi đều được xử lý cùng một cách.

### try! – khẳng định rằng không có lỗi

```swift
let value = try! divide(10, by: 2)
print(value) // 5.0

// let invalid = try! divide(10, by: 0)
// Nếu chạy dòng trên, chương trình sẽ trap.
```

try! không trả Optional nếu hàm trả kiểu non-optional. Nếu thực sự có lỗi, chương trình trap (dừng do lỗi runtime), không chuyển lỗi sang catch. Chỉ cân nhắc khi điều kiện không thể lỗi đã được đảm bảo, chẳng hạn dữ liệu mẫu cố định trong bài học. Không dùng với dữ liệu động chưa kiểm tra.

| | Thành công | Thất bại |
| --- | --- | --- |
| try | Giá trị đúng kiểu trả về | Ném lỗi cho catch hoặc caller |
| try? | Optional chứa giá trị | nil |
| try! | Giá trị đúng kiểu trả về | Crash/trap |

Nếu hàm trả Optional sẵn, từ Swift 5 try? không tự tạo thêm lớp Optional tương ứng. Điều này khiến nil hợp lệ và lỗi đều có thể trở thành nil; nếu cần phân biệt, dùng try.

## 4. Result là gì? Khác throws như thế nào?

Result là enum trong Swift chứa một trong hai trường hợp: .success(value) hoặc .failure(error). Nó đóng gói thành công và thất bại thành một giá trị.

```swift
enum DivisionError: Error {
    case divisionByZero
}

func divideResult(_ a: Double, by b: Double)
    -> Result<Double, DivisionError> {
    guard b != 0 else {
        return .failure(.divisionByZero)
    }
    return .success(a / b)
}

let result = divideResult(10, by: 2)

switch result {
case .success(let value):
    print(value) // 5.0
case .failure(let error):
    print(error)
}
```

Hàm divideResult không khai báo throws, do đó không cần try khi gọi. Cả thành công lẫn thất bại đều là return của hàm. Bên nhận dùng switch để tách giá trị hoặc lỗi.

So sánh với hàm ở phần 1:

| throws | Result |
| --- | --- |
| Thành công return Double, lỗi throw Error | Luôn return một Result<Double, DivisionError> |
| Lỗi đi theo luồng thực thi khác | Lỗi là một giá trị trong enum |
| try, do-catch hoặc chuyển lỗi lên | switch, lưu/truyền Result hoặc get() |
| Thường phù hợp khi gọi hàm trực tiếp, kể cả async throws | Phù hợp khi cần giữ kết quả, truyền qua callback hoặc xử lý sau |

Ví dụ truyền Result qua callback (hàm nhận kết quả):

```swift
func calculate(completion: (Result<Int, DivisionError>) -> Void) {
    completion(.success(5))
}

calculate { result in
    switch result {
    case .success(let number): print(number)
    case .failure(let error): print(error)
    }
}
```

Đoạn code minh họa sử dụng tiếp DivisionError ở trên. Callback không tự có nghĩa là chạy bất đồng bộ; nếu implementation giữ callback để gọi sau thì tham số cần @escaping.

Hai cách có thể chuyển qua nhau. Dùng get() để lấy giá trị success theo cú pháp throwing:

```swift
do {
    let number = try divideResult(10, by: 0).get()
    print(number)
} catch {
    print(error) // divisionByZero
}
```

Hoặc đặt lời gọi throwing trong `Result { try ... }` để nhận một Result. Với hàm `divide` ở phần 1:

```swift
let captured: Result<Double, Error> = Result {
    try divide(10, by: 0)
}
switch captured {
case .success(let value): print(value)
case .failure(let error): print(error) // divisionByZero
}
```

Đây là chuyển từ throws sang Result. Không cần dùng cả throws lẫn Result trong cùng hàm nếu một cách đã mô tả đầy đủ kết quả.

## 5. Optional khác Error

```swift
let number = Int("abc")
print(number as Any) // nil
```

Int("abc") trả nil vì không chuyển chuỗi đó thành Int. Optional nói rằng dữ liệu có thể không tồn tại. Nếu cần biết lý do cụ thể, chẳng hạn rỗng hay sai định dạng, ta có thể viết hàm throws. Không phải mọi trường hợp nil đều là lỗi; một danh sách không có phần tử là tình huống bình thường.

## 6. defer và kiến thức đọc thêm

defer (thực hiện khi rời phạm vi) dùng cho công việc cần chạy trước khi hàm kết thúc, kể cả return hay throw thông thường. Ví dụ sau dùng lại DivisionError.

```swift
func example() throws {
    print("Bắt đầu")
    defer {
        print("Dọn dẹp")
    }
    throw DivisionError.divisionByZero
}

do {
    try example()
} catch {
    print("Xử lý lỗi")
}
// Bắt đầu
// Dọn dẹp
// Xử lý lỗi
```

Nhiều defer cùng scope chạy theo thứ tự ngược lúc đăng ký. Nếu throw trước khi đến defer thì block defer đó chưa được đăng ký. Không dựa vào defer khi process bị kill hoặc fatal trap.

Đọc thêm sau khi đã nắm throws:

* rethrows: hàm chỉ có thể throw theo quy tắc lỗi từ tham số hàm throwing của nó, chẳng hạn nhiều higher-order functions của Collection.
* typed throws (Swift 6): khai báo cụ thể kiểu Error có thể xuất hiện, ví dụ throws(DivisionError). Swift cũ hơn dùng throws thông thường.
* async throws: hàm bất đồng bộ có thể throw; dùng try await rồi catch hoặc truyền lỗi lên. Đọc [Async/Await](../multi-thread/async-await.md). Một API mạng như URLSession có thể nhận HTTP status lỗi mà không tự throw; caller cần kiểm tra status theo contract. Cancellation cần xử lý phù hợp với vòng đời task; khác lỗi nghiệp vụ bình thường.

Lưu ý: catch xử lý Error được throw, không bắt được các lỗi runtime như ép mở Optional nil, truy cập array ngoài phạm vi hoặc fatalError.

## Kiểm tra kiến thức

**throw khác throws như thế nào?**

throws nằm ở chữ ký hàm, thông báo khả năng ném lỗi. throw nằm trong thân hàm và thực sự ném ra Error, kết thúc luồng chạy bình thường ở vị trí đó.

**try có tự động xử lý lỗi không?**

Không. try chỉ đánh dấu lời gọi có thể throw. do-catch bắt lỗi nếu cần; hàm throws có thể dùng try để chuyển lỗi lên nơi gọi.

**try? có khác Optional bình thường không?**

Optional thể hiện có hoặc không có dữ liệu. try? là cách biến lỗi của một biểu thức throwing thành nil, làm mất thông tin nguyên nhân. Chỉ dùng khi không cần phân biệt các nguyên nhân.

**Khi nào dùng try! và khi nào tránh?**

Chỉ khi đã đảm bảo biểu thức không throw. Với input người dùng, dữ liệu file, network hoặc các thao tác có thể thất bại, ưu tiên try và xử lý Error. try! khi lỗi sẽ trap.

**Result và throws nên chọn cái nào?**

Dùng throws khi muốn lời gọi trực tiếp trả giá trị hoặc chuyển lỗi cho do-catch (kể cả async/await). Dùng Result khi muốn giữ kết quả thành một giá trị, truyền nó qua callback hoặc lưu để xử lý sau. Result thất bại không tự throw trừ khi gọi get() hoặc chủ động throw. Hai cơ chế đều biểu diễn lỗi nhưng khác cách luồng thực thi nhận lỗi.

**Bài tập:** Viết enum ValidationError có case emptyName và invalidAge, viết hàm validate có throws. Gọi với dữ liệu hợp lệ và không hợp lệ bằng try/do-catch, try?, rồi viết phiên bản Result. Không cố chạy try! với dữ liệu lỗi ngoài môi trường thử nghiệm riêng.

[Tài liệu Swift – Error Handling](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/), [Swift Result](https://developer.apple.com/documentation/swift/result)

**Bài trước:** [Optional và Type Casting](optionals-type-casting.md)

**Bài tiếp theo:** [Style convention](style-convention.md)
