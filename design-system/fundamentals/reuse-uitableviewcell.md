# UITableView và UICollectionView: Cell Reuse

Gallery có hàng trăm ảnh nhưng chỉ vài ảnh hiện trong viewport. UIKit tái sử dụng view thay vì tạo một instance cho từng record; vì vậy, một cell có thể hiển thị nhiều ID khác nhau trong suốt lifetime. Đây là nguyên nhân thường gặp của ảnh sai khi scroll.

## Cơ chế tái sử dụng cell

```text
Data source:   1  2  3  4 ... 200
Viewport:      [Cell A: 1] [Cell B: 2] [Cell C: 3]
Cuộn:
               [Cell B: 2] [Cell C: 3] [Cell A: 4]
```

Table view yêu cầu cell cho item cần hiển thị. Khi cell không còn cần, nó có thể đưa lại vào reuse pool; dequeue theo identifier trả cell có sẵn hoặc tạo mới. Số cell phụ thuộc viewport/prefetch, không phải một con số cố định. Collection view cũng có cơ chế reuse tương tự.

Vì Cell A từng phục vụ item 1 nhưng hiện là item 4, một request ảnh của item 1 trả muộn sẽ sai nếu gán vô điều kiện. Configure phải reset placeholder và state, cancel task cũ, sau đó kiểm tra stable ID trước khi render kết quả mới. Không giả định indexPath luôn ổn định sau khi danh sách thay đổi.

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

Register/dequeue theo reuseIdentifier, configure đầy đủ mọi state (text, image, selected, hidden). Cell không tương đương record; async callback phải verify stable ID, cancel cũ. prepareForReuse không gọi khi reconfigureItems của diffable data source, nên configure tự reset. Prefetch có thể chạy trước visible; không giả định số cells cố định. Giới hạn concurrent transfer bằng TaskGroup/OperationQueue đúng async operation lifecycle, không block main bằng semaphore.

## Bài tập trong bài

- List 200 ảnh, scroll nhanh, test reorder và async response cũ; profile memory/downsample.

## Kiểm tra kiến thức

**Tại sao cell hiện ảnh sai?**

Callback request cũ sau reuse; cancel, reset placeholder, verify representedID.

**reloadData vs diffable snapshot?**

reloadData refresh rộng; diffable dựa stable unique IDs, apply/reconfigure phù hợp, không tự sửa model.

**Prefetch có cần cancel?**

Có khi item không còn cần; shared request cần ownership/ref count để không hủy của cell khác.

**prepareForReuse nên reset gì?**

Transient state/callback/request; configure đầy đủ content mỗi lần.

## Bài thực hành

Cuộn nhanh danh sách ảnh có delay, xác nhận placeholder, cancellation và stable ID tránh hiển thị ảnh từ item cũ.

**Bài trước:** [Auto Layout: Constraint Priority, Hugging và Compression Resistance](../ui-+-autolayout/autolayout-priority.md)

**Bài tiếp theo:** [Navigation và truyền dữ liệu giữa màn hình](pass-data.md)
