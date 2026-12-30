# 🚘 APPLE CARPLAY

## Requesting CarPlay Entitlements: [https://developer.apple.com/documentation/carplay/](https://developer.apple.com/documentation/carplay/)

## CARPLAY DOSC: [https://developer.apple.com/documentation/carplay](https://developer.apple.com/documentation/carplay)

CarPlay giúp người dùng sử dụng một số tính năng được hỗ trợ của iPhone trên màn hình xe. Apple kiểm soát dạng giao diện và điều kiện truy cập để phù hợp với ngữ cảnh lái xe. Lập trình viên cần hiểu loại ứng dụng được hỗ trợ, quyền Entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh), Template và vòng đời phiên CarPlay.

## Chuẩn bị

CarPlay phụ thuộc category, entitlement và API (giao diện giao tiếp giữa các thành phần/hệ thống) được hệ điều hành hỗ trợ. Không phải mọi app có thể publish một CarPlay scene (phiên giao diện ứng dụng). Kiểm tra tài liệu và quy trình xin entitlement trước khi cấu hình target (đơn vị sản phẩm build).

[Apple – CarPlay](https://developer.apple.com/documentation/carplay/)

## CarPlay: kiến thức nền tảng

CarPlay đưa một số loại ứng dụng được Apple hỗ trợ lên màn hình xe qua template hệ thống; không phải mirror tùy ý mọi UIView. Cần entitlement phù hợp category và tuân thủ driver (trait RxCocoa cho UI state) safety. Dùng CPTemplateApplicationScene/CPTemplateApplicationSceneDelegate, CPInterfaceController, các template như CPListTemplate/CPMapTemplate tùy category/entitlement.

```swift
import UIKit
import CarPlay

final class CarSceneDelegate: UIResponder, CPTemplateApplicationSceneDelegate {
    func templateApplicationScene(_ templateApplicationScene: CPTemplateApplicationScene,
                                  didConnect interfaceController: CPInterfaceController) {
        let item = CPListItem(text: "Favorites", detailText: nil)
        let section = CPListSection(items: [item])
        let template = CPListTemplate(title: "Catalog", sections: [section])
        interfaceController.setRootTemplate(template, animated: false, completion: nil)
    }
}
```

Ví dụ skeleton cần scene manifest, entitlement và category hỗ trợ list template; không phải mọi app có quyền dùng CarPlay. Khi disconnect cleanup scene resources, không giữ interfaceController cũ. Test CarPlay simulator/device phù hợp, không thiết kế tương tác phức tạp gây mất tập trung.

## CarPlay là giao diện do hệ thống kiểm soát

CarPlay có category và entitlement phù hợp, app cung cấp template/data theo quy ước để hệ thống hiển thị an toàn cho lái xe. Không bê nguyên UIViewController iPhone lên CarPlay tùy ý. Thiết kế navigation/interaction dựa trên template supported và lifecycle (vòng đời) CarPlay scene riêng, test simulator/device theo yêu cầu.

## Kiểm tra kiến thức

### 1. CarPlay có render UIView tùy ý?

Thông thường app dùng framework template cho category được hỗ trợ, hệ thống quản lý nhiều phần UI để phù hợp an toàn. Không tự dựng toàn bộ dashboard bằng arbitrary UIView như trên iPhone. Kiểm tra entitlement, category và API/version, không suy luận mọi app đều dùng được CarPlay.

### 2. CarPlay lifecycle khác app lifecycle?

CarPlay scene/interface controller có lifecycle kết nối, disconnect và template stack riêng. Main app có thể còn chạy hoặc có scene khác; khi disconnect dọn observers/resource của CarPlay và giữ state nghiệp vụ phù hợp. Không dựa duy nhất vào viewDidAppear của iPhone để cập nhật CarPlay.

### Câu hỏi ôn tập bổ sung

**Entitlement để làm gì?**

Cấp quyền category/feature được Apple duyệt; signing (ký mã hoặc dữ liệu) và provisioning phải khớp.

## Bài thực hành

Vẽ quan hệ giữa app, CarPlay scene delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác), interface controller và template; kiểm tra category/capability trước demo.

**Phần tiếp theo:** [Phần 10. Monetization, In-App Purchase và Analytics](monetization/README.md)
