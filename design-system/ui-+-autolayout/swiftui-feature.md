# SwiftUI: MVVM, REST API và Navigation

Sau khi học State, Binding và vòng đời View, chúng ta có thể kết hợp chúng để xây dựng màn hình danh sách lấy dữ liệu từ API (giao diện giao tiếp giữa các thành phần/hệ thống). View hiển thị dữ liệu, ViewModel (thành phần xử lý state và intent cho View) điều phối trạng thái và Repository (ranh giới truy xuất dữ liệu) cung cấp dữ liệu. Khi người dùng chọn một mặt đồng hồ, NavigationStack đưa họ đến màn hình chi tiết.

## MVVM + REST API thực tế: danh sách sản phẩm

Ví dụ dùng API từ iOS 15+, cần target/toolchain phù hợp; endpoint (địa chỉ hoặc thao tác API) minh họa; truyền URL backend (máy chủ cung cấp dữ liệu và nghiệp vụ) thật khi tích hợp. Repository độc lập UI, ViewModel chịu trách nhiệm state, View chỉ render.

```swift
import Foundation

struct Product: Decodable, Identifiable, Hashable, Sendable {
    let id: Int
    let title: String
}

protocol ProductRepository: Sendable {
    func fetchProducts() async throws -> [Product]
}

struct RemoteProductRepository: ProductRepository {
    let url: URL

    func fetchProducts() async throws -> [Product] {
        let (data, response) = try await URLSession.shared.data(from: url)
        guard let response = response as? HTTPURLResponse,
              (200..<300).contains(response.statusCode) else {
            throw URLError(.badServerResponse)
        }
        return try JSONDecoder().decode([Product].self, from: data)
    }
}
```

```swift
import SwiftUI

@MainActor
final class ProductsModel: ObservableObject {
    enum State {
        case idle, loading, loaded([Product]), failed(String)
    }

    @Published private(set) var state: State = .idle
    private let repository: any ProductRepository
    private var generation = 0

    init(repository: any ProductRepository) {
        self.repository = repository
    }

    func load() async {
        generation += 1
        let requestID = generation
        state = .loading
        do {
            let products = try await repository.fetchProducts()
            try Task.checkCancellation()
            guard requestID == generation else { return }
            state = .loaded(products)
        } catch is CancellationError {
            guard requestID == generation else { return }
            state = .idle
        } catch {
            guard requestID == generation else { return }
            state = Task.isCancelled ? .idle : .failed("Could not load products")
        }
    }
}

struct ProductsView: View {
    @StateObject private var model: ProductsModel

    init(repository: any ProductRepository) {
        _model = StateObject(wrappedValue: ProductsModel(repository: repository))
    }

    var body: some View {
        Group {
            switch model.state {
            case .idle, .loading:
                ProgressView()
            case .loaded(let products):
                if products.isEmpty {
                    Text("No products")
                } else {
                    List(products) { product in
                        Text(product.title)
                    }
                }
            case .failed(let message):
                VStack {
                    Text(message)
                    Button("Retry") { Task { await model.load() } }
                }
            }
        }
        .task { await model.load() }
        .refreshable { await model.load() }
    }
}
```

Generation chống phản hồi cũ không còn phù hợp khi refresh và retry overlap. Cancellation (yêu cầu hủy tác vụ) không đảm bảo server dừng xử lý, chỉ không dùng kết quả cũ. Production có thể giữ content khi refresh, thêm pagination (phân trang dữ liệu) và offline cache (bộ nhớ đệm). Unit test (kiểm thử đơn vị logic) inject fake repository trả success/failure, không cần render UI.

## Navigation

UIKit (framework giao diện truyền thống của iOS) pushViewController/popViewController, present/dismiss; Coordinator (đối tượng điều phối điều hướng) giữ navigation. SwiftUI (framework mô tả giao diện theo state) NavigationStack (iOS 16+) quản lý stack dựa trên value/path.

```swift
import SwiftUI

struct CatalogView: View {
    @State private var path: [Int] = []

    var body: some View {
        NavigationStack(path: $path) {
            List([1, 2, 3], id: \.self) { id in
                NavigationLink("Product \(id)", value: id)
            }
            .navigationTitle("Catalog")
            .navigationDestination(for: Int.self) { id in
                Text("Detail \(id)")
            }
        }
    }
}
```

path.append(id) push bằng code; path.removeAll() pop root. Với app lớn dùng enum Route: Hashable, Coordinator/router quản lý deep link và auth guard. sheet(item:) cho optional identifiable item, tránh hai boolean bất đồng bộ. NavigationView cho OS cũ; kiểm tra availability.

## Một lần request đi qua các lớp thế nào

View gửi intent refresh cho ViewModel, ViewModel chuyển state loading, gọi repository, nhận DTO đã map hoặc lỗi, cập nhật UI trên main actor. Route giữ stable ID của đối tượng để destination tự đọc dữ liệu; không đưa toàn bộ mutable model hoặc ViewController vào path nếu không cần. Mọi thao tác async cần cân nhắc nếu người dùng đổi query, pop hoặc logout trước response.

## Kiểm tra kiến thức

### 1. ViewModel có nên gọi API trong body không?

Không. body có thể đánh giá nhiều lần, nên việc gọi API ở đó tạo request lặp, khó test. Dùng .task(id:) hoặc action explicit, ViewModel/repository kiểm tra state và cancellation. View chỉ render loading, content, empty, error cho mỗi state.

### 2. NavigationStack truyền dữ liệu thế nào?

Dùng kiểu Route Hashable chứa ID cần thiết và navigationDestination map route thành view. Ví dụ case detail(id: String). Khi deep link đến, validate ID, chờ session/navigation sẵn sàng và kiểm tra quyền backend trước khi hiển thị. Tránh lưu View hay managed object trong path để giảm coupling và lỗi vòng đời.

### 3. Response cũ về sau response mới thì làm sao?

Hủy request trước khi bắt đầu request mới và dùng request generation hoặc query ID. Khi response về, chỉ apply nếu generation còn hiện hành. Cancellation có thể không dừng server hoặc publisher ngay; điều kiện apply kết quả là hàng rào cuối bảo vệ state.

## Bài thực hành

Dùng fake repository trả content/empty/error; thử retry và navigation đến detail bằng stable ID.

**Bài trước:** [SwiftUI: View Lifecycle, Identity và Task](swiftui-lifecycle.md)

**Bài tiếp theo:** [UIKit và SwiftUI: Interoperability và Performance](swiftui-uikit-performance.md)
