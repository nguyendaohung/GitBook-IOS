# Unit Test, Integration Test, UI Test và Swift Testing

Testing giúp kiểm tra một chức năng hoạt động đúng không chỉ ở trường hợp thành công mà cả khi có lỗi. Unit Test (kiểm thử đơn vị logic) kiểm tra logic nhỏ, Integration Test (kiểm thử phối hợp giữa các thành phần) kiểm tra nhiều thành phần phối hợp, UI Test (kiểm thử thao tác và luồng giao diện) kiểm tra thao tác thực tế của người dùng. Hãy chọn loại kiểm thử phù hợp với điều cần xác nhận.

## Cách hoạt động

Bắt đầu với behavior: khi repository (ranh giới truy xuất dữ liệu) trả lỗi, ViewModel (thành phần xử lý state và intent cho View) phát state failure. Unit test fake repository xác nhận state; integration test kiểm tra DTO/DB boundary; UI test mở màn hình bằng thao tác người dùng. Nếu mọi test đều cần network/real UI, suite chậm và không ổn định.

## Các khái niệm và cách sử dụng

Unit test kiểm tra logic nhỏ độc lập; integration test kiểm tra boundary/service/database; UI test kiểm tra người dùng flow qua XCUITest. XCTest hỗ trợ unit/UI/performance; Swift Testing (Xcode 16+, Swift 6 toolchain) cung cấp @Test, #expect, parameterized test, không thay thế XCUITest.

### Ví dụ XCTest

```swift
import XCTest
@testable import WatchFaces // Thay bằng tên module app của bạn.

final class SpeedTests: XCTestCase {
    func testMegabitsPerSecond() throws {
        let actual = try XCTUnwrap(
            megabitsPerSecond(bytes: 10_000_000, elapsed: 2)
        )
        XCTAssertEqual(actual, 40, accuracy: 0.001)
    }

    func testInvalidDuration() {
        XCTAssertNil(megabitsPerSecond(bytes: 100, elapsed: 0))
        XCTAssertNil(megabitsPerSecond(bytes: 100, elapsed: -1))
    }
}
```

Đưa hàm `megabitsPerSecond` trong [bài Speed Test](../networking/speed-test.md) vào app target (đơn vị sản phẩm build) và test target import module đó. Test phải gọi chính hàm production; nếu viết lại phép tính ngay trong assertion (điều kiện cần xác nhận trong test), lỗi trong app vẫn có thể lọt qua. Arrange–Act–Assert; test boundary, error, cancellation (yêu cầu hủy tác vụ), timeout và chuyển đổi trạng thái.

### Testability

* DI (cơ chế cấp dependency từ bên ngoài) inject protocol; stub trả kết quả, mock verify interaction, fake có phần triển khai đơn giản. Test behavior thay vì private method.
* Async XCTest dùng async throws, expectation cho callback (hàm được gọi lại khi có sự kiện hoặc kết quả), tránh sleep cố định; fake clock/scheduler (cơ chế lập lịch thao tác hoặc delivery) để test debounce (chờ yên lặng trước khi phát) và retry.
* URLProtocol stub HTTP (giao thức trao đổi request và response), fixture JSON (định dạng dữ liệu văn bản có cấu trúc) success/malformed/401/500; không phụ thuộc server thật trong unit test.
* Core Data (framework quản lý object graph và persistence) in-memory store cho logic, SQLite temp store cho migration; StoreKit configuration/sandbox cho purchase.
* UI test launch arguments, accessibilityIdentifier ổn định, waitForExistence, mock backend nếu phù hợp. Test purchase/permissions/extension/VPN/watch trên device thật; simulator không đủ.
* CI chạy test, coverage là tín hiệu chứ không phải chất lượng; ưu tiên critical flow và regression.

**Liên hệ:** Map4D search, FastVPN speed math/state, StoreKit entitlement, Call ID spam normalization, Watch Faces sync dedup.

## Testing chuyên sâu: từ unit test đến integration và UI test

### Test Pyramid và phạm vi

Unit test kiểm tra một đơn vị logic nhanh, isolated; integration test kiểm tra phối hợp nhiều thành phần thật (DB/API client với stub transport); UI test chạy app và thao tác qua accessibility. Không dùng UI test cho mọi trường hợp ngoại lệ vì chậm và flaky. Test behavior, không test private phần triển khai. Coverage là tín hiệu thiếu test, không bảo đảm test chất lượng.

### Fake Repository và async XCTest

```swift
import XCTest

struct Product: Equatable, Sendable {
    let id: Int
    let name: String
}

protocol ProductRepository: Sendable {
    func fetch() async throws -> [Product]
}

struct FakeRepository: ProductRepository {
    let result: Result<[Product], TestError>
    func fetch() async throws -> [Product] { try result.get() }
}

enum TestError: Error { case offline }

@MainActor
final class ProductViewModel {
    enum State: Equatable {
        case idle, loading, loaded([Product]), failed
    }
    private(set) var state: State = .idle
    private let repository: any ProductRepository

    init(repository: any ProductRepository) {
        self.repository = repository
    }

    func load() async {
        state = .loading
        do {
            let items = try await repository.fetch()
            try Task.checkCancellation()
            state = .loaded(items)
        } catch is CancellationError {
            state = .idle
        } catch {
            state = .failed
        }
    }
}

final class ProductViewModelTests: XCTestCase {
    @MainActor
    func testLoadSuccess() async {
        let products = [Product(id: 1, name: "Coffee")]
        let sut = ProductViewModel(repository: FakeRepository(
            result: .success(products)
        ))
        await sut.load()
        XCTAssertEqual(sut.state, .loaded(products))
    }

    @MainActor
    func testLoadFailure() async {
        let sut = ProductViewModel(repository: FakeRepository(
            result: .failure(.offline)
        ))
        await sut.load()
        XCTAssertEqual(sut.state, .failed)
    }
}
```

Ví dụ standalone để học; production đưa Product/ViewModel vào app module, test target dùng @testable import. Arrange/Act/Assert rõ ràng. Fake trả data/error deterministic; mock verify interaction (ví dụ repository gọi đúng một lần); spy ghi lại calls. Stub cung cấp response cố định. Không mock mọi type: domain logic thuần test trực tiếp.

### XCTest vs Swift Testing

| Tiêu chí | XCTest | Swift Testing |
| --- | --- | --- |
| Khai báo | XCTestCase/test method | @Suite, @Test |
| Assert | XCTAssertEqual | #expect |
| Async | async test/expectation | async test, confirmation |
| Parameterized | Loop/helper | @Test(arguments:) |
| UI test | XCUITest | Tiếp tục dùng XCUITest |

```swift
import Testing
@testable import WatchFaces

@Test(arguments: [0, -1])
func invalidDuration(seconds: Int) {
    #expect(megabitsPerSecond(bytes: 100, elapsed: Double(seconds)) == nil)
}
```

Swift Testing từ Xcode 16/Swift 6 toolchain; kiểm tra target support. Không dùng sleep ngẫu nhiên để chờ event. Inject clock/scheduler; XCTest expectation.fulfillment(of:timeout:) cho callback async. Test cancellation bằng task và controllable fake, assert state cuối.

### Integration test API và persistence

URLProtocol subclass có thể intercept URLSessionConfiguration.ephemeral.protocolClasses để trả HTTPURLResponse/data/error fixture. Test 200/204/401/429/500, malformed JSON, retry cap, cancellation. Không global stub mutable không đồng bộ khi test parallel; dùng per-test session/handler có isolation. Core Data dùng in-memory store cho CRUD, temporary SQLite để test migration thật. StoreKit Configuration/StoreKitTest cho purchase/renewal; simulator không thay device test extension/VPN/watch.

### XCUITest

```swift
import XCTest

final class LoginUITests: XCTestCase {
    func testLoginForm() {
        let app = XCUIApplication()
        app.launchArguments = ["-uiTesting", "-useFakeBackend"]
        app.launch()
        let email = app.textFields["login.email"]
        XCTAssertTrue(email.waitForExistence(timeout: 5))
        email.tap()
        email.typeText("test@example.com")
        XCTAssertTrue(app.buttons["login.submit"].exists)
    }
}
```

App test build phải hỗ trợ launch arguments và accessibilityIdentifier; fake backend chỉ test configuration, không vô hiệu security production. waitForExistence thay sleep, test accessibility IDs thay text localization. Reset state giữa tests. Test matrix iOS/device/language/permission/offline.

## Test hành vi bằng đầu vào có kiểm soát

Unit test nên gọi production logic với dependency fake và assert kết quả, không viết lại cùng công thức ngay trong test. Tách nhiều tầng: unit test invalid token / throughput math; integration test HTTP decoding/store/migration; UI test hành trình login hoặc purchase với test environment. Với async, dùng controlled fake, virtual clock hoặc signal thay sleep để sequence deterministic.

## Kiểm tra kiến thức

### 1. Mock vs Stub?

Stub cung cấp kết quả đã cấu hình (API success/error). Fake có phần triển khai đơn giản hoạt động được (in-memory repository). Mock/spy kiểm tra interaction, ví dụ refresh được gọi đúng một lần. Dùng theo behavior cần xác minh, không mock từng private method khiến refactor nhỏ phá test.

### 2. Test async cancellation không sleep?

Fake repository có điểm suspend do test điều khiển; test chờ xác nhận request bắt đầu, cancel task, giải phóng fake và assert state/cancel outcome. Với RxTest dùng virtual time/test subscriptions. Test phản hồi cũ không còn phù hợp khi query mới, logout trong refresh và không update UI cũ. Không sleep 1s và mong timing ổn định.

### 3. Coverage 100% có đủ?

Không. Line coverage chỉ nói dòng đã chạy, không chứng minh assert kiểm tra correct behavior hay race/edge cases. Ưu tiên critical path, success/error/empty/cancel/permission, integration quy ước và device testing. Coverage thấp giúp tìm vùng bỏ sót, không dùng % làm mục tiêu duy nhất.

### Câu hỏi ôn tập bổ sung

**Test race condition?**

Controlled scheduler/clock, nhiều task, assertion invariant; chạy Thread Sanitizer khi phù hợp.

**Test async API không chờ mạng thật?**

Inject repository/transport; URLProtocol fixture, fake clock.

**Unit test vs UI test?**

Unit test xác nhận logic nhỏ và chuyển đổi trạng thái độc lập với UI, chạy nhanh với fake. UI test mở app qua XCUIApplication để thao tác như người dùng, kiểm tra navigation/rendering qua accessibility. Integration test kiểm tra boundary thật như persistent store hoặc API client stub transport. Kết hợp các tầng để critical flow được kiểm tra mà suite không quá chậm.

**Test migration SwiftData/Core Data dùng in-memory đủ?**

Không. In-memory test kiểm tra schema mới và logic CRUD, nhưng migration cần fixture disk store được tạo bằng version cũ. Mở bằng schema mới, verify ID, relationship/defaults và failure recovery; test không mất dữ liệu người dùng.

**UI test flaky xử lý?**

Stable accessibilityIdentifier, deterministic backend/fixtures, waitForExistence/conditions, reset state; không tăng sleep tùy ý.

## Bài thực hành

- Viết test success/empty/failure/cancel cho ViewModel, test pagination duplicate và 401 refresh single-flight.
- Viết test ViewModel loading/content/error với fake repository, integration decode JSON và UI test mở detail.

**Đề cương phần:** [Phần 11. Testing, Performance và Release](README.md)

**Bài trước:** [Testing, Performance và Release](README.md)

**Bài tiếp theo:** [Instruments và Production Debugging](performance.md)
