# SwiftUI: MVVM, REST API và Navigation

Bây giờ ghép kiến thức state và lifecycle thành một feature danh sách thật: View nhận state, ViewModel điều phối loading và repository trả dữ liệu. Navigation biểu diễn bằng route ổn định, không truyền object UI xuyên module.

## MVVM + REST API thực tế: danh sách sản phẩm

Ví dụ dùng API từ iOS 15+, cần target/toolchain phù hợp; endpoint minh họa; truyền URL backend thật khi tích hợp. Repository độc lập UI, ViewModel chịu trách nhiệm state, View chỉ render.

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

Generation chống stale response khi refresh và retry overlap. Cancellation không đảm bảo server dừng xử lý, chỉ không dùng kết quả cũ. Production có thể giữ content khi refresh, thêm pagination và offline cache. Unit test inject fake repository trả success/failure, không cần render UI.

## Navigation

UIKit pushViewController/popViewController, present/dismiss; Coordinator giữ navigation. SwiftUI NavigationStack (iOS 16+) quản lý stack dựa trên value/path.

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

## Bài thực hành

Dùng fake repository trả content/empty/error; thử retry và navigation đến detail bằng stable ID.

**Bài trước:** [SwiftUI: View Lifecycle, Identity và Task](swiftui-lifecycle.md)

**Bài tiếp theo:** [UIKit và SwiftUI: Interoperability và Performance](swiftui-uikit-performance.md)
