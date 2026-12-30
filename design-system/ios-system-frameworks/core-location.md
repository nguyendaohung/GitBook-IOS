# Core Location, Permission và Map SDK

Map hiển thị viewport nhưng Core Location phụ trách cung cấp vị trí theo quyền và độ chính xác được cấp. GPS/network/location có latency và battery cost; đừng xin Always permission hoặc giữ location updates nếu feature không cần.

## Cơ chế hoạt động

Khi người dùng vào map, app kiểm tra authorization rồi chỉ yêu cầu mức chính xác cần cho feature; CLLocationManager nhận update, app render marker/camera và dừng update khi không cần. Map SDK có responsibility render riêng. Từ chối quyền hoặc reduced accuracy phải có UI thay thế.

## Các khái niệm cần nắm

CoreLocation lấy vị trí, heading, region monitoring. CLLocationManager delegate nhận location, authorization và error. GPS chỉ là một trong các nguồn; accuracy phụ thuộc môi trường, quyền và cấu hình.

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

Khởi tạo và gọi service trên main thread để delegate nhận callback trên run loop phù hợp. Nếu quyền đã được cấp từ lần trước, gọi `handleAuthorization()` trực tiếp; không chờ một callback thay đổi quyền có thể không xảy ra. Chỉ yêu cầu vị trí sau thao tác người dùng. Info.plist cần NSLocationWhenInUseUsageDescription; Always chỉ khi feature thực sự cần, có usage description và background capability phù hợp. Reduced accuracy (iOS 14+) có thể đủ nearby; request temporary full accuracy với purpose key nếu cần. Không bật background chỉ để gọi API liên tục.

### Map4D SDK / Map SDK

* Coordinate latitude/longitude (WGS84 thông thường, kiểm tra SDK contract), camera center/zoom/bearing/tilt; marker, polyline route, polygon, overlay.
* Geocoding: address → coordinate; reverse geocoding: coordinate → address; routing dùng road network, ETA tùy traffic/server, không chỉ khoảng cách đường chim bay.
* Camera idle/debounce/throttle search; cancel/ignore stale result, query theo viewport bounding box, marker clustering/reuse, cache tile/data theo SDK licensing.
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


## Kiểm tra kiến thức

**Khi nào dùng requestLocation thay startUpdatingLocation?**

Một lần lấy vị trí vs theo dõi liên tục; stop khi không cần để giảm pin.

**User tắt precise location?**

Chấp nhận approximate cho nearby hoặc giải thích lý do xin full accuracy đúng lúc.

**Camera pan tạo nhiều request?**

Debounce camera idle, distinct viewport, cancel request cũ, cache/dedup marker.

**Accuracy tốt nhất có nên dùng luôn?**

Không, tốn pin; chọn theo feature, stopUpdates khi không cần.

**Geofence và push notification khác nhau?**

Region monitoring phát event vị trí theo hệ thống; push là server gửi APNs. Có thể kết hợp nhưng không đảm bảo thời điểm chính xác.

**Map search sai sau pan nhanh?**

Cancel/ignore stale result theo query generation; debounce camera idle, diff marker ID.

**CLLocation timestamp cũ và accuracy âm?**

Reject invalid accuracy, kiểm tra age/max accuracy theo feature; không update camera từ stale sample.

**distance(from:) có là khoảng cách đường đi?**

Không, geodesic straight-line; routing server/SDK tính road network, ETA tùy traffic.

**Background location có luôn chạy nếu Always?**

Không, system policy/capability/configuration/permission và feature-specific behavior; tiết kiệm pin, stop khi không cần.

## Bài thực hành

- Mock location provider, test denied/reduced/stale, tính khoảng cách 2 điểm, debounce viewport search.
- Test permission denied/reduced accuracy, thay đổi map camera và stop location updates khi không dùng.

**Bài trước:** [UserNotifications, APNs và Deep Link](notifications.md)

**Bài tiếp theo:** [CallKit và Call Directory Extension](callkit.md)
