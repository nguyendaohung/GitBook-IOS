# Texture (AsyncDisplayKit) và rendering bất đồng bộ

Texture (trước đây là AsyncDisplayKit) là thư viện hỗ trợ xây dựng giao diện, đặc biệt với danh sách có nhiều nội dung phức tạp. Nó có thể chuẩn bị một số công việc bố trí và hiển thị ngoài luồng chính. Tuy nhiên, điều này không có nghĩa chúng ta có thể gọi mọi API (giao diện giao tiếp giữa các thành phần/hệ thống) UIKit (framework giao diện truyền thống của iOS) từ luồng nền. Hãy hiểu nguyên lý trước khi chọn sử dụng.

## Texture giải quyết vấn đề gì?

Texture (trước đây AsyncDisplayKit) tổ chức UI qua ASDisplayNode và layout specs. Một số công việc đo text, layout hoặc chuẩn bị rendering được thực hiện ngoài main thread (luồng thực thi) theo quy ước framework; việc tương tác backing UIView/CALayer vẫn phải đúng thread.

Nó có thể giúp màn hình nhiều media, nhưng tăng dependency, giao diện API và chi phí maintain. Trước khi đưa Texture vào app, hãy đo scrolling, image decode, layout và xem UIKit list/prefetch (tải trước) hiện tại có giải quyết được không.

## Texture chuyên sâu

### Node vs UIView

Texture là abstraction (trừu tượng hóa) trên UIKit. ASDisplayNode có thể chuẩn bị nhiều phần layout/render ngoài main thread, view/layer backing được load khi cần; UIKit object vẫn tuân thủ main thread. Không phải mọi code trong node tự chạy background (đang ở hậu cảnh). ASCellNode quản lý cell content; ASTableNode/ASCollectionNode bọc table/collection, data source dùng node block.

| UIKit | Texture |
| --- | --- |
| UIView, UILabel, UIImageView | ASDisplayNode, ASTextNode, ASImageNode |
| UITableViewCell | ASCellNode |
| UITableView/UICollectionView | ASTableNode/ASCollectionNode |
| Auto Layout | ASLayoutSpec (flexbox-like) |
| Cell reuse/prefetch | Node block, range controller |

```swift
import AsyncDisplayKit
import UIKit

final class ArticleNode: ASCellNode {
    private let titleNode = ASTextNode()
    private let imageNode = ASNetworkImageNode()

    init(title: String, imageURL: URL) {
        super.init()
        automaticallyManagesSubnodes = true
        titleNode.attributedText = NSAttributedString(
            string: title, attributes: [.font: UIFont.systemFont(ofSize: 17)]
        )
        imageNode.url = imageURL
        imageNode.style.preferredSize = CGSize(width: 80, height: 80)
    }

    override func layoutSpecThatFits(_ constrainedSize: ASSizeRange) -> ASLayoutSpec {
        titleNode.style.flexShrink = 1
        let stack = ASStackLayoutSpec(
            direction: .horizontal, spacing: 12,
            justifyContent: .start, alignItems: .center,
            children: [imageNode, titleNode]
        )
        return ASInsetLayoutSpec(
            insets: UIEdgeInsets(top: 12, left: 16, bottom: 12, right: 16),
            child: stack
        )
    }
}
```

Ví dụ cần dependency Texture. automaticallyManagesSubnodes tự thêm/bỏ subnode theo layout spec; không trộn manual addSubnode tùy ý. ASNetworkImageNode dùng pipeline (chuỗi bước xử lý) riêng; không mặc định Kingfisher nếu chưa tích hợp adapter (mẫu chuyển đổi giao diện tương thích). Node block nên capture model value, không capture indexPath rồi đọc data source mutable ở background.

```swift
// Trong ASTableDataSource:
func tableNode(_ tableNode: ASTableNode,
               nodeBlockForRowAt indexPath: IndexPath) -> ASCellNodeBlock {
    let article = articles[indexPath.row] // snapshot trên callback
    return {
        ArticleNode(title: article.title, imageURL: article.imageURL)
    }
}
```

Đoạn minh họa nằm trong controller/data source có articles là value models. Range controller điều chỉnh preload/display/visible ranges; dùng interface state để bắt đầu/dừng work. didLoad truy cập backing view trên main, tránh giữ UI object ngoài main.

### Trade-off và profiling

Texture phù hợp feed cell phức tạp, layout/text/image preparation nặng. UIKit hiện đại có diffable data source (nguồn dữ liệu cập nhật dựa trên định danh), UICollectionViewCompositionalLayout, prefetch, async image decode; SwiftUI (framework mô tả giao diện theo state) LazyVStack/List có declarative (mô tả giao diện theo trạng thái) state. Không chọn Texture chỉ vì benchmark (phép đo hiệu năng có kiểm soát) chung; đo frame hitches, CPU, peak memory và chi phí maintain.

## Điều kiện để đưa rendering work ra khỏi main thread

Texture sử dụng ASDisplayNode abstraction để thực hiện một số layout/display work bất đồng bộ mà không thao tác UIView tùy ý từ background. Node có thể lazy tạo backing view/layer, và API có thread quy ước riêng. Đây là công cụ hữu ích với feed phức tạp, nhưng dependency, debugging và integration có cost; chỉ đưa vào sau khi profile UIKit/SwiftUI cơ bản.

## Kiểm tra kiến thức

### 1. Tại sao không dùng UIView trong node block background?

UIKit view mutation phần lớn yêu cầu main thread. Texture node block có thể được thực thi ngoài main theo API quy ước; tạo/cấu hình UIView hoặc đọc state UI từ đó có rủi ro. Capture value data immutable trước, tạo node bằng API thread-safe được Texture hỗ trợ; chuyển phần UI thực sự về main.

### 2. Texture có luôn tốt hơn UICollectionView?

Không. Với list đơn giản cùng cached thumbnail, UICollectionView có thể đủ mượt và ít complexity. Texture có lợi khi layout/display được profile là bottleneck phù hợp xử lý async. So sánh khối lượng công việc, latency, peak memory, maintenance và compatibility trước quyết định.

### Câu hỏi ôn tập bổ sung

**Node block capture indexPath có rủi ro gì?**

Data snapshot đổi trước khi block chạy; capture immutable model/stable ID.

**ASTableNode node block được gọi thread nào?**

Có thể được thực thi ngoài main; capture immutable model, không truy cập UIKit/view/layer hoặc mutable indexPath state.

**ASLayoutSpec khác Auto Layout?**

Layout spec composition theo size range/flexbox-like, hỗ trợ async measurement; Auto Layout constraint solver UIKit.

**ASNetworkImageNode dùng Kingfisher mặc định?**

Không, có pipeline riêng; cần adapter/configuration nếu muốn dùng cache/downloader khác.

## Bài thực hành

- Feed article bằng Texture và UICollectionView, đo scrolling/peak memory với cùng ảnh, ghi trade-off.
- So sánh một feed UIKit và Texture cùng nội dung, ghi lại hitch, memory, độ phức tạp code và chi phí học.

**Bài trước:** [SnapKit, Kingfisher và Image Pipeline](snapkit-image-performance.md)

**Phần tiếp theo:** [Phần 3. Concurrency và quản lý tác vụ](../multi-thread/README.md)
