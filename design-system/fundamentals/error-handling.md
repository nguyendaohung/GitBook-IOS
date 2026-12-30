# Error Handling: throws, do-catch, try, try? và try!

Khi gọi API danh sách Watch Faces, app có thể không có mạng, server trả status lỗi, hoặc JSON sai cấu trúc. Nếu hàm chỉ trả nil, caller (bên gọi hàm) không biết vì lý do nào để hiển thị thông báo, retry hay yêu cầu đăng nhập. Vì thế Swift cung cấp cơ chế Error Handling (xử lý lỗi có thể phục hồi).

## 1. Error, throw và throws

Giao thức Error đánh dấu kiểu có thể dùng làm lỗi. Thường dùng Enum vì mỗi loại lỗi có ý nghĩa nghiệp vụ khác nhau.

```swift
enum SaveFaceError: Error {
    case missingID
    case invalidTitle
}

func validateFace(id: String?, title: String) throws -> String {
    guard let id, !id.isEmpty else {
        throw SaveFaceError.missingID
    }
    guard !title.isEmpty else {
        throw SaveFaceError.invalidTitle
    }
    return id
}
```

* throws: khai báo rằng hàm có thể ném lỗi ra ngoài. Caller phải có cách xử lý lỗi.
* throw: phát sinh một lỗi tại điểm không thể tiếp tục. Các câu lệnh phía sau trong đường thực thi đó không chạy.
* Error: kiểu/giao thức của giá trị lỗi, không phải mọi lỗi lập trình đều là Error có thể bắt được. Force unwrap nil, index ngoài phạm vi, precondition/fatalError thường trap, do-catch không phục hồi các lỗi đó.

Hàm trên không có lỗi sẽ return id. Nếu id nil, throw missingID ngay lập tức. Nếu id hợp lệ nhưng title rỗng, throw invalidTitle.

## 2. do-catch và try

```swift
do {
    let id = try validateFace(id: nil, title: "Ocean")
    print("Sẽ lưu:", id)
} catch SaveFaceError.missingID {
    print("Thiếu mã mặt đồng hồ")
} catch SaveFaceError.invalidTitle {
    print("Tên không hợp lệ")
} catch {
    print("Lỗi khác:", error)
}
```

do chứa luồng thao tác có thể throw. try đặt trước biểu thức gọi hàm throws để compiler và người đọc biết lỗi có thể lan truyền. catch so khớp lỗi theo thứ tự từ trên xuống; catch cuối không có pattern nhận các lỗi còn lại. Biến error trong catch tổng quát chứa lỗi được throw. Không thực hiện catch nếu lời gọi thành công.

```text
try validateFace(...)
         |
   +-----+-----+
   |           |
 success     throw
   |           |
tiếp tục     catch phù hợp
   |           |
   +-----+-----+
         |
  tiếp tục sau do-catch
```

Nếu hàm hiện tại cũng throws, có thể dùng try mà không catch tại đây để chuyển lỗi lên tầng caller. Không phải đặt do-catch ở mọi lớp.

```swift
func prepareFavorite(id: String?, title: String) throws -> String {
    let validID = try validateFace(id: id, title: title)
    return "favorite:\(validID)"
}
```

Ở đây UseCase hoặc Repository có thể truyền lỗi lên ViewModel, nơi chọn thông báo và trạng thái màn hình. Nếu cần chuyển lỗi kỹ thuật thành lỗi nghiệp vụ, catch và throw lỗi phù hợp, giữ thông tin nguyên nhân để debug khi an toàn.

## 3. Sự khác nhau giữa try, try? và try!

Cả ba đều gọi cùng một hàm throwing. Khác nhau là lúc lỗi xảy ra.

```swift
// try: giữ thông tin lỗi
do {
    let id = try validateFace(id: "f1", title: "Ocean")
    print(id) // f1
} catch {
    print(error)
}

// try?: bỏ thông tin lỗi, nhận Optional
let cachedID = try? validateFace(id: nil, title: "Ocean")
print(cachedID as Any) // nil

// try!: chỉ minh họa giả định bất biến, không dùng với input động
let fixtureID = try! validateFace(id: "fixture", title: "Demo")
print(fixtureID) // fixture
```

| Cách dùng | Khi thành công | Khi throw | Trong dự án |
| --- | --- | --- | --- |
| try | Nhận giá trị đúng kiểu | Chuyển lỗi đến catch hoặc caller throws | Phần lớn API/database/validation |
| try? | Nhận Optional | nil, mất nguyên nhân | Cache phụ, dữ liệu không bắt buộc, lỗi nào cũng có cùng fallback |
| try! | Nhận giá trị không Optional nếu hàm trả kiểu đó | Trap, app dừng | Chỉ khi invariant thực sự đảm bảo, chủ yếu fixture kiểm thử; thường vẫn nên dùng try |

Lưu ý: từ Swift 5, try? không tự làm lồng thêm Optional nếu biểu thức đã trả Optional. Điều này tiện nhưng cũng làm mất khả năng phân biệt hàm trả nil hợp lệ với việc hàm throw. Nếu sự khác biệt có ý nghĩa, dùng try.

Không dùng try? cho thao tác mua hàng, đăng nhập, lưu dữ liệu quan trọng hoặc API cần phân biệt lỗi. Không dùng try! vì nghĩ API luôn chạy tốt: mất mạng, dữ liệu bất ngờ vẫn có thể xảy ra. try! không thể được cứu bằng do-catch bên ngoài khi nó trap.

## 4. Error handling trong API thực tế

```swift
import Foundation

struct FaceDTO: Decodable {
    let id: String
    let title: String
}

enum CatalogError: Error {
    case nonHTTPResponse
    case unauthorized
    case httpStatus(Int)
}

func fetchFaces(from url: URL) async throws -> [FaceDTO] {
    let (data, response) = try await URLSession.shared.data(from: url)

    guard let http = response as? HTTPURLResponse else {
        throw CatalogError.nonHTTPResponse
    }

    if http.statusCode == 401 {
        throw CatalogError.unauthorized
    }
    guard (200..<300).contains(http.statusCode) else {
        throw CatalogError.httpStatus(http.statusCode)
    }

    // Nếu API contract cho phép 204 hoặc body rỗng, xử lý theo contract.
    return try JSONDecoder().decode([FaceDTO].self, from: data)
}

@MainActor
func load(url: URL) async -> String {
    do {
        let faces = try await fetchFaces(from: url)
        try Task.checkCancellation()
        return "Đã tải \(faces.count) mặt đồng hồ"
    } catch CatalogError.unauthorized {
        return "Cần xác thực lại"
    } catch let error as URLError where error.code == .notConnectedToInternet {
        return "Không có kết nối Internet"
    } catch is DecodingError {
        return "Dữ liệu máy chủ không hợp lệ"
    } catch {
        if Task.isCancelled ||
            (error as? URLError)?.code == .cancelled ||
            error is CancellationError {
            return "Đã hủy"
        }
        return "Không tải được dữ liệu. Vui lòng thử lại."
    }
}
```

Ví dụ yêu cầu iOS 15+ do URLSession async API. URLSession có thể trả response HTTP 401, 404 hoặc 500 mà không tự throw chỉ vì status code; phải tự kiểm tra status trước decode. URLError biểu thị nhóm lỗi transport (đường truyền), DecodingError biểu thị JSON không phù hợp model. Cancellation (hủy tác vụ) là trạng thái cần xử lý riêng, màn hình không nên hiện alert lỗi chỉ vì user rời đi.

Trong app thực tế, 401 cần qua quy trình refresh token theo chính sách phiên rồi mới quyết định yêu cầu login; 404/403 không tự retry; lỗi tạm thời mới cân nhắc retry có giới hạn và idempotency (thực hiện lại không tạo hậu quả ngoài ý muốn). Đọc thêm [Networking](../networking/api-client.md), [Authentication và Security](../ios-system-frameworks/authentication-security.md).

## 5. defer, Result, rethrows và typed throws

defer đảm bảo một đoạn cleanup được thực thi khi scope đã vào kết thúc, kể cả return hoặc throw thông thường. Ví dụ dùng FileHandle đọc file:

```swift
import Foundation

func readFile(at url: URL) throws -> Data {
    let handle = try FileHandle(forReadingFrom: url)
    defer {
        try? handle.close() // cleanup; lỗi đóng không đổi kết quả trong ví dụ đọc
    }
    return try handle.readToEnd() ?? Data()
}
```

Nếu mở file thất bại trước khi đến defer thì không có handle cần đóng. Nhiều defer cùng scope chạy theo thứ tự ngược lúc đăng ký. Không dựa vào defer khi process bị kill hoặc fatal trap. Với ghi file quan trọng, không bỏ qua lỗi flush/close nếu chúng ảnh hưởng durability.

Result<Success, Failure> là enum biểu diễn .success hoặc .failure, hữu ích khi lưu kết quả hoặc callback. Ví dụ chuyển thao tác đồng bộ có throws thành Result:

```swift
let result: Result<String, Error> = Result {
    try validateFace(id: nil, title: "Ocean")
}

switch result {
case .success(let id): print(id)
case .failure(let error): print(error)
}
```

Hàm rethrows chỉ có thể throw do tham số hàm throwing mà nó gọi, theo quy tắc Swift. Ví dụ nhiều collection operators tự throw nếu transform throw. Còn typed throws (Swift 6) cho phép khai báo một kiểu lỗi cụ thể:

```swift
enum IDValidationError: Error {
    case empty
}

func checkedID(_ id: String) throws(IDValidationError) -> String {
    guard !id.isEmpty else { throw .empty }
    return id
}
```

Nếu project dùng toolchain Swift cũ hơn, dùng throws thông thường. typed throws không phải lý do để ép tất cả service vào một enum lỗi duy nhất; lựa chọn theo contract.

## Kiểm tra kiến thức

**Câu 1: throw khác throws thế nào?**

throws nằm ở khai báo hàm và cho biết caller phải xử lý khả năng lỗi. throw nằm trong thân hàm, thực sự kết thúc đường chạy bình thường và ném giá trị Error. try đánh dấu nơi một biểu thức có thể throw; catch nhận lỗi, hoặc hàm throws bên ngoài tiếp tục chuyển nó lên.

**Câu 2: Khi nào dùng do-catch, khi nào chỉ dùng try?**

do-catch khi tầng hiện tại có đủ thông tin để quyết định cách phục hồi/chuyển lỗi, ví dụ ViewModel chuyển network error thành UI state. Nếu Repository chỉ chuyển data, không biết màn hình cần thông báo gì, try trong hàm throws có thể truyền lỗi cho caller. Không catch rồi im lặng nếu caller cần kết quả đáng tin.

**Câu 3: Khi nào try? hợp lý?**

Khi mọi nguyên nhân lỗi đều có cùng cách xử lý và không cần báo lỗi chi tiết. Ví dụ đọc ảnh preview cache phụ thất bại thì dùng placeholder và tải lại. Nếu cần xác nhận giao dịch đã ghi hay token đã lưu, try? che mất lỗi quan trọng.

**Câu 4: try! có nhanh hơn try không và có bắt crash bằng catch được không?**

Không chọn theo giả định performance. try! thể hiện cam kết rằng hàm sẽ không throw; nếu sai, chương trình trap chứ không chuyển Error đến catch. Cần dùng try/catch cho thao tác có thể lỗi trong thực tế.

**Câu 5: API trả HTTP 500 có phải URLSession tự throw?**

Không nhất thiết. Transport có thể thành công, server vẫn trả status 500. Kiểm tra HTTPURLResponse.statusCode rồi mới decode hoặc chuyển lỗi. Nếu không kiểm tra, app có thể cố decode error body thành model success gây lỗi khó hiểu.

**Bài thực hành:** Viết enum lỗi đăng nhập, hàm throws validate input, thêm case server unauthorized và network. Chạy ba trường hợp success, thiếu input, error; thử try? và ghi nhận thông tin lỗi nào bị mất. Không chạy thử try! với input lỗi ngoài môi trường demo riêng.

[Tài liệu Swift – Error Handling](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/)

**Bài trước:** [Optional và Type Casting](optionals-type-casting.md)

**Bài tiếp theo:** [Style convention](style-convention.md)
