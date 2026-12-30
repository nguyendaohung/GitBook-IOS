# PhotoKit, PhotosUI và Watch Faces

Khi xây dựng ứng dụng Watch Faces, người dùng có thể chọn ảnh, xem ảnh trước và sử dụng những khả năng cài hoặc chia sẻ mặt đồng hồ mà hệ thống hỗ trợ. PhotosUI giúp chọn ảnh, PhotoKit hỗ trợ quản lý thư viện ảnh và các API (giao diện giao tiếp giữa các thành phần/hệ thống) watchOS có giới hạn riêng. Không nên đánh đồng ảnh mặt đồng hồ với giao diện mặt đồng hồ native của hệ thống.

## Cách hoạt động

Có ba bước riêng: người dùng chọn ảnh qua picker hoặc cấp quyền truy cập thư viện; app downsample/crop phù hợp và lưu preview; nếu cần chuyển sang Watch, sử dụng API hệ thống hoặc WatchConnectivity (framework trao đổi dữ liệu iPhone và Watch) đúng khả năng. Không có quyền tạo/mirror tùy ý mặt đồng hồ hệ thống chỉ vì có ảnh.

## PhotoKit / PhotosUI

PhotoKit truy cập PHAsset/PHPhotoLibrary, PHImageManager lấy ảnh theo targetSize; quyền readWrite/limited/denied, addOnly nếu chỉ ghi. PhotosUI PHPickerViewController (iOS 14+) hoặc PhotosPicker (SwiftUI iOS 16+) cho chọn ảnh không cấp quyền toàn bộ library. iCloud asset có thể cần network/progress.

```swift
import PhotosUI

func makePicker(delegate: PHPickerViewControllerDelegate) -> PHPickerViewController {
    var configuration = PHPickerConfiguration()
    configuration.filter = .images
    configuration.selectionLimit = 1
    let picker = PHPickerViewController(configuration: configuration)
    picker.delegate = delegate
    return picker
}
```

Delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) nhận PHPickerResult.itemProvider, loadObject/loadFileRepresentation; copy temporary file trong callback (hàm được gọi lại khi có sự kiện hoặc kết quả), UI main actor. PhotoKit cần usage description, request permission đúng lúc; limited không phải denied. PHImageManager có thể callback degraded + final, cancel request khi reuse.

### Xử lý ảnh

```swift
import ImageIO
import UIKit

func thumbnail(url: URL, maxPixelSize: Int) -> UIImage? {
    guard let source = CGImageSourceCreateWithURL(url as CFURL, nil) else {
        return nil
    }
    let options: [CFString: Any] = [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceCreateThumbnailWithTransform: true,
        kCGImageSourceThumbnailMaxPixelSize: maxPixelSize,
        kCGImageSourceShouldCacheImmediately: true
    ]
    guard let image = CGImageSourceCreateThumbnailAtIndex(
        source, 0, options as CFDictionary
    ) else { return nil }
    return UIImage(cgImage: image)
}
```

Downsample theo pixel size, orientation/crop phù hợp watch model, tránh decode full-size. Background (đang ở hậu cảnh) processing, cache (bộ nhớ đệm) theo ID/version/size, cancel reuse, xóa temp file; không upload ảnh khi không cần.

### Watch Face Installation

* ClockKit CLKWatchFaceLibrary.addWatchFace(at:completionHandler:) thêm .watchface hợp lệ theo system flow/compatibility; không tự ghi đè active face tùy ý.
* Photos-based face: hướng dẫn system Photos/watch face sharing (chia sẻ execution/nguồn đang chạy) flow; không có public API tự tạo third-party native face engine.
* WidgetKit (framework quản lý widget) complications cung cấp timeline/content trong slot hỗ trợ; ClockKit complications là API cũ. Widget khác watch face hoàn chỉnh.
* Validate file, model/watchOS support, người dùng confirmation, install failure. Cơ chế Watch Faces trong CV cần đối chiếu source/version.

**Liên hệ:** Watch Faces – photo customization, gallery, preview/install.

[PhotoKit](https://developer.apple.com/documentation/photokit) · [ClockKit](https://developer.apple.com/documentation/clockkit) · [WidgetKit](https://developer.apple.com/documentation/widgetkit)

## PhotoKit, image pipeline và watchOS chuyên sâu

### PhotoKit authorization và fetch

```swift
import Photos

func recentPhotos() async -> PHFetchResult<PHAsset>? {
    let status = await PHPhotoLibrary.requestAuthorization(for: .readWrite)
    guard status == .authorized || status == .limited else { return nil }
    let options = PHFetchOptions()
    options.sortDescriptors = [NSSortDescriptor(key: "creationDate", ascending: false)]
    options.fetchLimit = 100
    return PHAsset.fetchAssets(with: .image, options: options)
}
```

PhotoKit cần usage description, limited chỉ cho subset người dùng chọn. Nếu chỉ chọn ảnh, PHPicker/PhotosPicker không cần full library access. PHAsset là metadata/reference, không phải UIImage. Asset iCloud có thể chưa local; isNetworkAccessAllowed và progressHandler tùy nhu cầu.

```swift
import Photos
import UIKit

func requestThumbnail(asset: PHAsset, size: CGSize,
                      completion: @escaping (UIImage?) -> Void) -> PHImageRequestID {
    let options = PHImageRequestOptions()
    options.deliveryMode = .opportunistic
    options.resizeMode = .fast
    options.isNetworkAccessAllowed = false
    return PHImageManager.default().requestImage(
        for: asset, targetSize: size, contentMode: .aspectFill, options: options
    ) { image, info in
        if info?[PHImageCancelledKey] as? Bool == true { return }
        // May receive degraded and final; check PHImageResultIsDegradedKey.
        completion(image)
    }
}
```

size tính pixel, không phải point. Cell giữ request ID, cancelImageRequest khi reuse, check asset.localIdentifier trước apply. PHCachingImageManager preheat vùng gần visible, stopCachingImages khi scroll xa.

### SwiftUI PhotosPicker (iOS 16+)

```swift
import SwiftUI
import PhotosUI

struct PickPhotoView: View {
    @State private var selection: PhotosPickerItem?
    @State private var image: UIImage?

    var body: some View {
        VStack {
            PhotosPicker("Choose photo", selection: $selection, matching: .images)
            if let image {
                Image(uiImage: image).resizable().scaledToFit()
            }
        }
        .task(id: selection) {
            guard let selection else { return }
            guard let data = try? await selection.loadTransferable(type: Data.self),
                  !Task.isCancelled else { return }
            image = UIImage(data: data)
        }
    }
}
```

Ví dụ đơn giản cho ảnh nhỏ; production dùng file representation/custom Transferable và ImageIO downsample, tránh load full-size Data/UIImage. Xử lý loading/error, cancel khi selection đổi. Không upload ảnh nếu không cần.

### Watch face vs complication vs watch app

| Khái niệm | Vai trò |
| --- | --- |
| Watch face | Mặt đồng hồ system cung cấp, tùy chỉnh trong giới hạn Apple |
| .watchface | File chia sẻ mặt đồng hồ hợp lệ, system import |
| Complication | Nội dung nhỏ trong slot hỗ trợ, WidgetKit timeline |
| watchOS app | UI app riêng, không phải native system face |

CLKWatchFaceLibrary import file hợp lệ tùy OS/device, user/system kiểm soát cài đặt; không tự ghi đè active face tùy ý. WidgetKit complication (thông tin nhỏ trên mặt đồng hồ) timeline entries và reload budget do system quyết định; không update mỗi giây tùy ý. ClockKit legacy và WidgetKit availability khác nhau.

## Ảnh nguồn, preview và mặt đồng hồ là ba lớp khác

User chọn ảnh bằng PhotosPicker/PHPicker với phạm vi được cấp; app xử lý thumbnail, lưu asset cần thiết và sync file theo quy ước. Preview image không phải mặt đồng hồ native có logic tùy ý. Hệ thống Apple Watch cung cấp các khả năng import/share/complication giới hạn, cần thiết kế sản phẩm trong API và entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh) được hỗ trợ.

## Kiểm tra kiến thức

### 1. PhotosUI vs PhotoKit?

PhotosUI picker cho người dùng chọn asset/file, thường phù hợp quyền tối thiểu khi chỉ cần một số ảnh. PhotoKit dùng khi cần query/manage library, cần authorization (kiểm tra quyền truy cập) theo phạm vi; limited access có thể không thấy toàn bộ ảnh. Không xin full photo access chỉ để người dùng chọn một ảnh.

### 2. Ảnh 12 megapixel RAM?

Bitmap (ảnh đã biểu diễn theo pixel) RGBA 12 triệu pixel khoảng 48 triệu byte, chưa gồm buffer/texture. File JPEG có thể vài MB vì nén; decode full-size rồi resize vẫn tạo peak memory. Downsample từ source theo pixel target, cache limit và cancel request khi reuse/scroll.

### 3. Có tạo third-party native face hoàn chỉnh?

Không nên hứa khả năng tự tạo native watch face bất kỳ bằng API public. App có thể cung cấp preview, chia sẻ/import face được hệ thống hỗ trợ, complication qua WidgetKit và watch app riêng theo giới hạn API. Phân biệt giao diện watch app với native watch face hệ thống.

### Câu hỏi ôn tập bổ sung

**1000 ảnh?**

Pagination, downsampling, cache limit, bounded prefetch, cancel, stable ID.

**PHAsset vs UIImage?**

PHAsset metadata/identifier của library, UIImage decoded image object; fetch targetSize theo pixel, iCloud/limited permission.

**PHPicker result có thể dùng file URL lâu dài?**

ItemProvider temporary file phải copy khi callback còn hiệu lực, validate type/size, cleanup. Không assume toàn bộ photo library quyền truy cập.

**WidgetKit complication có update mỗi giây?**

Timeline/reload budget do system quản lý; không bảo đảm arbitrary refresh. Face installation và complication là API khác nhau.

## Bài thực hành

- Picker + thumbnail, test iCloud/offline/limited/cancel, gallery memory; tạo WidgetKit complication demo trên watchOS hỗ trợ.
- Chọn ảnh từ PhotosPicker/PHPicker, downsample, test quyền limited/denied và mô tả luồng share/install được hỗ trợ.

**Bài trước:** [WatchConnectivity và WCSession](watch-connectivity.md)

**Bài tiếp theo:** [Monetization, In-App Purchase và Analytics](../monetization/README.md)
