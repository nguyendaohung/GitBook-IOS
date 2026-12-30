# SnapKit, Kingfisher và Image Pipeline

SnapKit giúp viết ràng buộc Auto Layout bằng code ngắn gọn hơn. Kingfisher hỗ trợ tải và lưu ảnh vào bộ nhớ đệm. Hai thư viện giải quyết hai vấn đề khác nhau nhưng thường được sử dụng cùng nhau trong màn hình danh sách có ảnh. Bài học cũng giải thích tại sao ảnh lớn hoặc tải sai cách có thể gây giật khi cuộn.

## SnapKit

DSL cho Auto Layout. makeConstraints tạo constraint (ràng buộc bố cục); updateConstraints thay constant constraint phù hợp; remakeConstraints gỡ constraint do SnapKit quản lý trên view và tạo lại.

```swift
import UIKit
import SnapKit

final class ProductView: UIView {
    private let titleLabel = UILabel()

    override init(frame: CGRect) {
        super.init(frame: frame)
        addSubview(titleLabel)
        titleLabel.numberOfLines = 0
        titleLabel.snp.makeConstraints { make in
            make.edges.equalToSuperview().inset(16)
        }
    }

    required init?(coder: NSCoder) { nil }
}
```

Auto Layout: intrinsicContentSize, content hugging (chống giãn), compression resistance (chống co), priority 1000 required; debug unsatisfiable constraints với symbolic breakpoint UIViewAlertForUnsatisfiableConstraints. contentInset (khoảng chèn quanh nội dung cuộn) là vùng đệm scroll, contentOffset (độ dịch nội dung cuộn) là vị trí scroll, adjustedContentInset tính cả safe area (vùng bố trí tránh phần bị che của hệ thống). CGAffineTransform thay đổi transform (phép biến đổi hình học); frame không đáng tin khi transform không identity (định danh để nhận biết cùng một thực thể), bounds/center dùng layout.

### Kingfisher và Image Cache

```swift
import UIKit
import Kingfisher

final class ProductCell: UICollectionViewCell {
    private let photoView = UIImageView()

    func configure(url: URL, size: CGSize) {
        photoView.kf.cancelDownloadTask()
        photoView.kf.setImage(
            with: url,
            placeholder: UIImage(systemName: "photo"),
            options: [.processor(DownsamplingImageProcessor(size: size)),
                      .scaleFactor(UIScreen.main.scale)]
        )
    }

    override func prepareForReuse() {
        super.prepareForReuse()
        photoView.kf.cancelDownloadTask()
        photoView.image = nil
    }
}
```

Ví dụ tập trung vào lifecycle (vòng đời) tải ảnh, chưa có layout photoView. Memory cache (bộ nhớ đệm) giảm decode/I/O; disk cache giảm download. Downsample theo pixel size màn hình; ảnh 4000x3000 RGBA có thể chiếm khoảng 48 MB sau decode dù JPEG nhỏ. Key cache cần gồm URL/processor và version nội dung. Prefetch (tải trước) có giới hạn, cancel khi item không còn cần; không tải toàn bộ gallery.

### Texture (AsyncDisplayKit)

ASDisplayNode, ASCellNode, ASTableNode/ASCollectionNode; layoutSpecThatFits xây ASLayoutSpec, node block có thể được gọi background (đang ở hậu cảnh), chỉ thao tác UIKit/view/layer trên main thread (luồng thực thi). Range controller chuẩn bị display/preload trước khi cell xuất hiện. Tránh capture indexPath biến đổi; snapshot model theo ID. So với UICollectionView + prefetch/diffable, Texture thêm dependency và learning curve; chỉ chọn khi profiling (đo và phân tích việc dùng tài nguyên) cho thấy cần.

**Liên hệ:** BIDU Texture/Kingfisher; Map4D SnapKit; Watch Faces cache bộ sưu tập ảnh.

## Layout và image pipeline chuyên sâu

### UIKit Auto Layout thuần vs SnapKit

```swift
// UIKit native
label.translatesAutoresizingMaskIntoConstraints = false
NSLayoutConstraint.activate([
    label.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16),
    label.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -16),
    label.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor,
                               constant: 12)
])
// SnapKit tương đương (sau addSubview)
label.snp.makeConstraints { make in
    make.leading.trailing.equalToSuperview().inset(16)
    make.top.equalTo(view.safeAreaLayoutGuide.snp.top).offset(12)
}
```

Không chạy cả hai block cho cùng constraint. SnapKit giảm boilerplate, vẫn là NSLayoutConstraint, không nhanh hơn mặc định. Auto Layout giải hệ phương trình, required priority 1000; conflicting required constraints bị break, ambiguous layout thiếu ràng buộc. UIStackView giảm constraint tay, intrinsic content size của UILabel theo text/font. Hugging giữ không giãn, compression resistance giữ không co.

```swift
import SnapKit

private var heightConstraint: Constraint?
// Khi tạo layout:
panel.snp.makeConstraints { make in
    heightConstraint = make.height.equalTo(120).constraint
}
// Khi state đổi:
heightConstraint?.update(offset: 240)
UIView.animate(withDuration: 0.25) {
    view.layoutIfNeeded()
}
```

Đoạn minh họa nằm trong UIViewController với panel đã add vào hierarchy. Không gọi makeConstraints lặp trong layoutSubviews. remake khi đổi anchor quan hệ, update khi đổi constant. Animate layoutIfNeeded trên ancestor phù hợp.

### Image pipeline

```text
URL + size/version -> memory cache -> disk cache -> network
-> downsample/decode -> cache processed -> display nếu ID còn đúng
```

Ảnh 4000 x 3000 x 4 byte ~ 48 MB decoded; JPEG 2 MB không nói lên RAM. Downsample bằng ImageIO/Kingfisher processor trước display, size tính theo point x scale. Cache original và processed là trade-off disk/reprocessing; hạn mức memory/disk, TTL, clear khi logout nếu ảnh riêng tư. Dedup in-flight theo cache key. Placeholder/failure image, request cancel khi reuse/offscreen.

### Collection view pagination và prefetch

```swift
import UIKit

final class GalleryPrefetch: NSObject, UICollectionViewDataSourcePrefetching {
    let start: (IndexPath) -> Void
    let cancel: (IndexPath) -> Void

    init(start: @escaping (IndexPath) -> Void,
         cancel: @escaping (IndexPath) -> Void) {
        self.start = start
        self.cancel = cancel
    }

    func collectionView(_ collectionView: UICollectionView,
                        prefetchItemsAt indexPaths: [IndexPath]) {
        indexPaths.forEach(start)
    }

    func collectionView(_ collectionView: UICollectionView,
                        cancelPrefetchingForItemsAt indexPaths: [IndexPath]) {
        indexPaths.forEach(cancel)
    }
}
```

Controller map indexPath -> stable item ID từ snapshot hiện tại, giữ request theo ID, không assume indexPath ổn định khi insert/delete. Không cancel shared download nếu cell khác còn cần; reference count hoặc library quản lý. Diffable data source snapshot dùng ID unique, reconfigureItems để update content khi phù hợp. Pagination guard isLoading/hasMore, cursor và generation.

## Từ URL ảnh đến pixel hiển thị

Ảnh JPEG có file nén 2 MB nhưng decoded bitmap 4.000×3.000 pixel RGBA có thể cần khoảng 48 MB, chưa tính buffer. Khi gallery chỉ cần 200×200 pixel, downsample theo pixel size và screen scale trước display; cache có giới hạn, cancel khi cell reuse. SnapKit đơn giản hóa cách khai báo constraint, không thay cơ chế Auto Layout.

## Kiểm tra kiến thức

### 1. updateConstraints vs remakeConstraints?

updateConstraints dùng khi những constraint tương ứng đã tồn tại và chỉ cần update constant; không dùng để tùy ý đổi item/relation. remakeConstraints xóa constraint SnapKit tạo trên view rồi tạo lại theo khai báo. Với state thay đổi nhẹ, giữ constraint handle và update; không remake mỗi frame khi không cần.

### 2. Cache key ảnh gồm gì?

URL có thể chưa đủ nếu cùng ảnh được resize hoặc transform nhiều kích cỡ. Key cần đại diện nội dung/version và processing variant phù hợp; dùng processor identifier của library hoặc key theo kích thước/crop. Không đưa token nhạy cảm vào log hoặc cache key lưu trữ tùy ý. Có TTL/invalidation khi ảnh backend thay đổi.

### Câu hỏi ôn tập bổ sung

**Cell hiện sai ảnh?**

Cancel download khi reuse, reset placeholder, kiểm tra ID/URL trước apply callback.

**News feed lag?**

Reproduce scroll trên thiết bị thật và đo hitches/Time Profiler. Kiểm tra image decode full-size, cache miss, main-thread mapping, constraint/layout lặp và cell reuse. Tối ưu bottleneck, giới hạn prefetch và apply snapshot theo batch; đo lại cùng dữ liệu, không mặc định đổi framework.

**Auto Layout priority 999 để làm gì?**

Cho constraint gần required nhưng có đường thoát khi xung đột, ví dụ layout text Dynamic Type; không dùng để che lỗi layout.

**Prefetch và lazy loading khác nhau?**

Lazy loading chỉ bắt đầu khi dữ liệu thật sự cần. Prefetch bắt đầu sớm cho item gần viewport để giảm thời gian chờ khi cuộn. Prefetch có chi phí network/memory; giới hạn số task và cancel khi item không còn ưu tiên. Không tải hết 1.000 ảnh với lý do prefetch.

**Tại sao ảnh JPEG 2MB decode tốn 48MB?**

JPEG là file nén. Sau khi giải mã thành bitmap RGBA 4.000×3.000 pixel với 4 byte/pixel, cần khoảng 48 triệu byte chưa tính buffers. Nếu row hiển thị nhỏ, downsample từ source về target pixel size trước display để giảm peak RAM và chi phí decode.

**Diffable snapshot dùng indexPath làm ID?**

Không thích hợp nếu item có thể reorder/insert/delete. IndexPath là vị trí hiện tại, không nhận diện item nghiệp vụ. Dùng stable ID như remoteID, snapshot biểu diễn thay đổi theo ID; update cell theo model mới và tránh UUID tạo lại mỗi pass.

## Bài thực hành

- Gallery 200 ảnh, đo memory trước/sau downsample; tạo layout dynamic text bằng native và SnapKit, test landscape/Dynamic Type.
- Chạy danh sách ảnh ở hai kích thước decode, đo peak memory và scrolling hitch; sử dụng placeholder và hủy request cũ.

**Bài trước:** [UIKit và SwiftUI: Interoperability và Performance](swiftui-uikit-performance.md)

**Bài tiếp theo:** [Texture (AsyncDisplayKit) và rendering bất đồng bộ](texture-asyncdisplaykit.md)
