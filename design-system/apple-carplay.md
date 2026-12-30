# Apple CarPlay: Entitlement, Scene và Template

CarPlay dùng giao diện do iOS kiểm soát theo category nhằm phù hợp ngữ cảnh lái xe. Không thể mirror app iPhone tùy ý; cần quyền phù hợp và scene lifecycle riêng. Học cấu trúc trước khi thử thiết bị hoặc simulator.

## Chuẩn bị

CarPlay phụ thuộc category, entitlement và API được hệ điều hành hỗ trợ. Không phải mọi app có thể publish một CarPlay scene. Kiểm tra tài liệu và quy trình xin entitlement trước khi cấu hình target.

[Apple – CarPlay](https://developer.apple.com/documentation/carplay/)

## CarPlay: kiến thức nền tảng

CarPlay đưa một số loại ứng dụng được Apple hỗ trợ lên màn hình xe qua template hệ thống; không phải mirror tùy ý mọi UIView. Cần entitlement phù hợp category và tuân thủ driver safety. Dùng CPTemplateApplicationScene/CPTemplateApplicationSceneDelegate, CPInterfaceController, các template như CPListTemplate/CPMapTemplate tùy category/entitlement.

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

## Kiểm tra kiến thức

**CarPlay có render UIView tùy ý?**

Không, chủ yếu system templates và category-specific APIs.

**Entitlement để làm gì?**

Cấp quyền category/feature được Apple duyệt; signing và provisioning phải khớp.

**CarPlay lifecycle khác app lifecycle?**

CarPlay là scene riêng, connect/disconnect và interface controller riêng; share domain/service, không share VC.

## Bài thực hành

Vẽ quan hệ giữa app, CarPlay scene delegate, interface controller và template; kiểm tra category/capability trước demo.

**Bài trước:** [PhotoKit, PhotosUI và Watch Faces](apple-watch/photo-watch-faces.md)

**Phần tiếp theo:** [Phần 10. Monetization, In-App Purchase và Analytics](monetization/README.md)
