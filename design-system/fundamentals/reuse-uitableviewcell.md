# UITableView và UICollectionView: Cell Reuse

TableView và CollectionView có thể hiển thị danh sách rất dài mà không nhất thiết tạo tất cả các ô cùng lúc. Chúng sử dụng lại các Cell đã rời khỏi vùng nhìn thấy. Cơ chế này tiết kiệm bộ nhớ nhưng cũng có thể làm ô hiển thị ảnh hoặc dữ liệu cũ nếu chúng ta không cấu hình lại đúng cách.

## Cơ chế tái sử dụng cell

```text
Data source:   1  2  3  4 ... 200
Viewport:      [Cell A: 1] [Cell B: 2] [Cell C: 3]
Cuộn:
               [Cell B: 2] [Cell C: 3] [Cell A: 4]
```

Table view yêu cầu cell cho item cần hiển thị. Khi cell không còn cần, nó có thể đưa lại vào reuse pool; dequeue theo identifier trả cell có sẵn hoặc tạo mới. Số cell phụ thuộc viewport/prefetch (tải trước), không phải một con số cố định. Collection view cũng có cơ chế reuse tương tự.

Vì Cell A từng phục vụ item 1 nhưng hiện là item 4, một request ảnh của item 1 trả muộn sẽ sai nếu gán vô điều kiện. Configure phải reset placeholder (nội dung tạm/mẫu trước khi có dữ liệu) và state, cancel task cũ, sau đó kiểm tra stable ID (định danh ổn định) trước khi render kết quả mới. Không giả định indexPath luôn ổn định sau khi danh sách thay đổi.

## Cell reuse thực tế: async image và stable ID

```swift
import UIKit

final class ProductCell: UITableViewCell {
    private var representedID: String?
    private var imageTask: Task<Void, Never>?

    func configure(id: String, title: String, imageURL: URL) {
        representedID = id
        imageTask?.cancel()
        var content = defaultContentConfiguration()
        content.text = title
        content.image = UIImage(systemName: "photo")
        contentConfiguration = content

        imageTask = Task { [weak self] in
            guard let (data, response) = try? await URLSession.shared.data(from: imageURL),
                  let http = response as? HTTPURLResponse,
                  (200..<300).contains(http.statusCode),
                  !Task.isCancelled, self?.representedID == id else { return }
            // Demo nhỏ; production downsample/cache off main.
            guard let image = UIImage(data: data), let self else { return }
            var content = self.defaultContentConfiguration()
            content.text = title
            content.image = image
            self.contentConfiguration = content
        }
    }

    override func prepareForReuse() {
        super.prepareForReuse()
        representedID = nil
        imageTask?.cancel()
        imageTask = nil
        contentConfiguration = nil
    }
}
```

Register/dequeue theo reuseIdentifier, configure đầy đủ mọi state (text, image, selected, hidden). Cell không tương đương record; async callback (hàm được gọi lại khi có sự kiện hoặc kết quả) phải verify stable ID, cancel cũ. prepareForReuse không gọi khi reconfigureItems của diffable data source (nguồn dữ liệu cập nhật dựa trên định danh), nên configure tự reset. Prefetch có thể chạy trước visible; không giả định số cells cố định. Giới hạn concurrent transfer bằng TaskGroup/OperationQueue (hàng đợi Operation có trạng thái và dependency) đúng async operation lifecycle (vòng đời), không block main bằng semaphore (cơ chế đếm quyền truy cập).

## Điều xảy ra khi ảnh về sau khi cuộn

Cell không đại diện cố định cho một index path. Khi cuộn, cell cũ được dùng lại cho item mới; request ảnh cũ có thể hoàn tất sau configure mới. Cell cần reset nội dung trong prepareForReuse, cancel request và lưu representedID để kiểm tra kết quả. Cancellation (yêu cầu hủy tác vụ) giảm work, kiểm tra identity bảo vệ correctness ngay cả khi cancellation không kịp.

## Kiểm tra kiến thức

### 1. Tại sao cell hiện ảnh sai?

Ví dụ cell được configure cho mặt đồng hồ A, request chậm. Khi cuộn, cell dùng cho B; response của A ghi vào cell đang hiển thị B. Sửa bằng cancellation và so sánh stable item ID với ID đang render trước khi gán ảnh. IndexPath có thể đổi khi insert/reorder; dùng domain ID. Đặt placeholder khi configure, không chỉ reset ảnh lúc reuse.

### 2. reloadData vs diffable snapshot?

reloadData yêu cầu table lấy lại dữ liệu hiển thị rộng hơn, đơn giản nhưng không diễn đạt thay đổi chi tiết. Diffable snapshot dùng item/section identifier ổn định để mô tả state mới, framework tính khác biệt và update. Không dùng ID thay đổi mỗi lần hoặc indexPath như ID nếu dữ liệu có reorder; performance vẫn cần đo.

### Câu hỏi ôn tập bổ sung

**Prefetch có cần cancel?**

Có khi item không còn cần; shared request cần ownership/ref count để không hủy của cell khác.

**prepareForReuse nên reset gì?**

Transient state/callback/request; configure đầy đủ content mỗi lần.

## Bài thực hành

- List 200 ảnh, scroll nhanh, test reorder và async response cũ; profile memory/downsample.
- Cuộn nhanh danh sách ảnh có delay, xác nhận placeholder, cancellation và stable ID tránh hiển thị ảnh từ item cũ.

**Bài trước:** [Auto Layout: Constraint Priority, Hugging và Compression Resistance](../ui-+-autolayout/autolayout-priority.md)

**Bài tiếp theo:** [Navigation và truyền dữ liệu giữa màn hình](pass-data.md)
