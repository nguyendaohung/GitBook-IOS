# Core Location, Permission và Map SDK

Core Location là framework cung cấp vị trí và các thông tin liên quan đến vị trí theo quyền người dùng cấp. Map SDK (bộ công cụ và thư viện phát triển) chịu trách nhiệm hiển thị bản đồ, còn Core Location giúp xác định người dùng đang ở đâu. Hãy xem quá trình kiểm tra quyền, lấy tọa độ, kiểm tra độ chính xác và cập nhật giao diện.

## Cách hoạt động

Khi người dùng vào map, app kiểm tra authorization (kiểm tra quyền truy cập) rồi chỉ yêu cầu mức chính xác cần cho feature; CLLocationManager nhận update, app render marker/camera và dừng update khi không cần. Map SDK có trách nhiệm render riêng. Từ chối quyền hoặc reduced accuracy (độ chính xác vị trí giảm) phải có UI thay thế.

## Các khái niệm và cách sử dụng

CoreLocation lấy vị trí, heading, region monitoring. CLLocationManager delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) nhận location, authorization và error. GPS chỉ là một trong các nguồn; accuracy phụ thuộc môi trường, quyền và cấu hình.

```swift
import CoreLocation

final class LocationService: NSObject, CLLocationManagerDelegate {
    private let manager = CLLocationManager()
    private var wantsLocation = false
    private var requestedPermission = false

    override init() {
        super.init()
        manager.delegate = self
        manager.desiredAccuracy = kCLLocationAccuracyHundredMeters
    }

    // Gọi từ main thread khi người dùng yêu cầu vị trí.
    func start() {
        wantsLocation = true
        handleAuthorization()
    }

    private func handleAuthorization() {
        guard wantsLocation else { return }
        switch manager.authorizationStatus {
        case .notDetermined:
            guard !requestedPermission else { return }
            requestedPermission = true
            manager.requestWhenInUseAuthorization()
        case .authorizedAlways, .authorizedWhenInUse:
            wantsLocation = false
            manager.requestLocation()
        case .denied, .restricted:
            wantsLocation = false
            // Cho phép nhập địa chỉ thủ công hoặc hướng dẫn Settings.
        @unknown default:
            wantsLocation = false
        }
    }

    func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
        handleAuthorization()
    }

    func locationManager(_ manager: CLLocationManager,
                         didUpdateLocations locations: [CLLocation]) {
        guard let location = locations.last,
              location.horizontalAccuracy >= 0 else { return }
        // Kiểm tra timestamp/accuracy trước khi cập nhật camera.
    }

    func locationManager(_ manager: CLLocationManager,
                         didFailWithError error: Error) {
        // Báo lỗi; locationUnknown có thể là lỗi tạm thời.
    }
}
```

Khởi tạo và gọi service trên main thread (luồng thực thi) để delegate nhận callback (hàm được gọi lại khi có sự kiện hoặc kết quả) trên run loop phù hợp. Nếu quyền đã được cấp từ lần trước, gọi `handleAuthorization()` trực tiếp; không chờ một callback thay đổi quyền có thể không xảy ra. Chỉ yêu cầu vị trí sau thao tác người dùng. Info.plist cần NSLocationWhenInUseUsageDescription; Always chỉ khi feature thực sự cần, có usage description và background (đang ở hậu cảnh) capability phù hợp. Reduced accuracy (iOS 14+) có thể đủ nearby; request temporary full accuracy với purpose key nếu cần. Không bật background chỉ để gọi API (giao diện giao tiếp giữa các thành phần/hệ thống) liên tục.

### Map4D SDK / Map SDK

* Coordinate latitude/longitude (WGS84 thông thường, kiểm tra SDK contract), camera center/zoom/bearing/tilt; marker, polyline route, polygon, overlay.
* Geocoding (chuyển địa chỉ thành tọa độ): address → coordinate; reverse geocoding (chuyển tọa độ thành địa chỉ): coordinate → address; routing dùng road network, ETA tùy traffic/server, không chỉ khoảng cách đường chim bay.
* Camera idle/debounce/throttle (giới hạn tốc độ phát sự kiện) search; cancel/ignore kết quả cũ không còn phù hợp, query theo viewport (vùng nội dung đang hiển thị) bounding box, marker clustering/reuse, cache tile/data theo SDK licensing.
* 2D/3D/4D là khả năng của platform, không suy ra cách renderer nội bộ từ CV. Xác minh tên API/version Map4D SDK đã dùng trước phỏng vấn.

**Liên hệ:** Map4D, Karaoke nearby notification, DaPass gợi ý cafe.

## CoreLocation chuyên sâu

### Permission, accuracy và lifecycle

Authorization WhenInUse/Always khác accuracy full/reduced. Không xin Always ngay khi app chỉ cần nearby. Info.plist purpose string rõ; denied hướng dẫn Settings và fallback manual search. iOS background location có điều kiện capability/authorization và system policy; stop khi không cần. CLLocation có timestamp, horizontalAccuracy; accuracy âm là invalid.

```swift
import CoreLocation

func isUsable(_ location: CLLocation,
              maxAge: TimeInterval = 30,
              maxAccuracy: CLLocationAccuracy = 100) -> Bool {
    location.horizontalAccuracy >= 0 &&
    location.horizontalAccuracy <= maxAccuracy &&
    abs(location.timestamp.timeIntervalSinceNow) <= maxAge
}

func distance(from a: CLLocationCoordinate2D,
              to b: CLLocationCoordinate2D) -> CLLocationDistance {
    CLLocation(latitude: a.latitude, longitude: a.longitude)
        .distance(from: CLLocation(latitude: b.latitude, longitude: b.longitude))
}
```

distance là đường thẳng địa lý, không phải road distance/ETA. desiredAccuracy và distanceFilter là hint, không bảo đảm callback đúng interval. requestLocation một lần; startUpdatingLocation liên tục; significant-change/region monitoring phù hợp nhu cầu tiết kiệm pin tùy OS và permission. CLGeocoder reverseGeocodeLocation có async/callback; tránh gọi mỗi location update, cache/debounce.

### Map rendering và viewport

```text
Camera gesture -> camera idle/debounce -> viewport bounds
-> search API -> map DTO -> diff marker IDs -> render
```

Camera center/zoom/bearing/tilt; marker là point, polyline route là chuỗi tọa độ, polygon area. Clustering theo zoom/viewport giảm marker. Không render toàn bộ dataset nếu chỉ thấy một vùng. Map4D SDK API phụ thuộc version, dùng adapter để domain không phụ thuộc SDK. Route API có start/end/waypoints, travel mode, traffic; ETA là estimate. Cache theo tile/viewport/version, tôn trọng license.

## Chọn accuracy và lifetime theo nhu cầu

Map nearby chỉ cần vị trí gần đúng, khác dẫn đường liên tục. App nên giải thích lý do xin quyền, yêu cầu When In Use khi người dùng mở chức năng, kiểm tra status đã thay đổi hoặc đã cấp, gọi requestLocation một lần nếu chỉ cần định vị. CLLocation có timestamp và horizontalAccuracy; không dùng dữ liệu cũ hoặc invalid làm tọa độ mới.

## Kiểm tra kiến thức

### 1. Khi nào dùng requestLocation thay startUpdatingLocation?

requestLocation lấy một update phù hợp khi người dùng bấm định vị hiện tại; delegate báo kết quả/lỗi. startUpdatingLocation yêu cầu update liên tục cho tracking/navigation; phải dừng khi không còn cần. Chọn desiredAccuracy hợp nhu cầu, xử lý reduced accuracy, timestamp cũ, denied và background constraints.

### 2. Map search sai sau pan nhanh?

Mỗi camera viewport có query/generation. Debounce event khi camera idle, cancel request cũ, chỉ apply response thuộc viewport đang hiện hành. Nếu A về muộn hơn B, bỏ A. Request cancellation giảm tải nhưng kiểm tra generation bảo vệ UI kể cả server vẫn trả kết quả.

### 3. distance(from:) có là khoảng cách đường đi?

Không. CLLocation.distance tính khoảng cách địa lý gần theo đường thẳng, không xét mạng lưới đường, cấm rẽ, traffic hay mode đi lại. Routing/ETA cần dịch vụ map/routing phù hợp; không dùng khoảng cách thẳng để tuyên bố thời gian di chuyển chính xác.

### Câu hỏi ôn tập bổ sung

**User tắt precise location?**

Chấp nhận approximate cho nearby hoặc giải thích lý do xin full accuracy đúng lúc.

**Camera pan tạo nhiều request?**

Debounce camera idle, distinct viewport, cancel request cũ, cache/dedup marker.

**Accuracy tốt nhất có nên dùng luôn?**

Không, tốn pin; chọn theo feature, stopUpdates khi không cần.

**Geofence và push notification khác nhau?**

Region monitoring phát event vị trí theo hệ thống; push là server gửi APNs. Có thể kết hợp nhưng không đảm bảo thời điểm chính xác.

**CLLocation timestamp cũ và accuracy âm?**

Reject invalid accuracy, kiểm tra age/max accuracy theo feature; không update camera từ stale sample.

**Background location có luôn chạy nếu Always?**

Không, system policy/capability/configuration/permission và feature-specific behavior; tiết kiệm pin, stop khi không cần.

## Bài thực hành

- Mock location provider, test denied/reduced/stale, tính khoảng cách 2 điểm, debounce viewport search.
- Test permission denied/reduced accuracy, thay đổi map camera và stop location updates khi không dùng.

**Bài trước:** [UserNotifications, APNs và Deep Link](notifications.md)

**Bài tiếp theo:** [CallKit và Call Directory Extension](callkit.md)
