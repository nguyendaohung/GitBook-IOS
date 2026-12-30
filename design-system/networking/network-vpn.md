# Network.framework và NetworkExtension (VPN)

Network.framework giúp ứng dụng theo dõi và thực hiện các kết nối mạng. NetworkExtension (framework Apple cho tính năng mạng mở rộng) cung cấp những cơ chế mở rộng, trong đó có VPN (mạng riêng ảo). Chúng ta sẽ tìm hiểu cách ứng dụng cài cấu hình, xin quyền, khởi động tunnel (đường hầm truyền lưu lượng qua kết nối VPN) và theo dõi trạng thái, đồng thời phân biệt VPN đã kết nối với API (giao diện giao tiếp giữa các thành phần/hệ thống) thực sự hoạt động.

## Cách hoạt động

Tách ra ba lớp: NWPathMonitor/NWConnection theo dõi và tạo kết nối; backend (máy chủ cung cấp dữ liệu và nghiệp vụ) cung cấp configuration/credentials theo thiết kế; NetworkExtension/system quản lý VPN profile và provider. Người dùng phải cấp quyền phù hợp; observe status và timeout, không dùng network path để chứng minh tunnel hoạt động.

## Các khái niệm và cách sử dụng

Network.framework cung cấp NWPathMonitor, NWConnection (TCP/UDP/TLS), NWListener. URLSession (API Apple để thực hiện network transfer) làm việc ở tầng HTTP (giao thức trao đổi request và response); NetworkExtension cho system-managed VPN và network extension. Network.framework không tự tạo VPN.

```swift
import Network

final class NetworkMonitor {
    private let monitor = NWPathMonitor()
    private let queue = DispatchQueue(label: "network.monitor")

    func start(onChange: @escaping @Sendable (Bool, Bool) -> Void) {
        monitor.pathUpdateHandler = { path in
            onChange(path.status == .satisfied, path.isExpensive)
        }
        monitor.start(queue: queue)
    }

    // Sau cancel, tạo NetworkMonitor mới nếu cần theo dõi lại.
    func stop() { monitor.cancel() }
}
```

NWPath có status, usesInterfaceType(.wifi/.cellular), isExpensive, isConstrained; satisfied không chứng minh endpoint (địa chỉ hoặc thao tác API) truy cập được. Update UI trên main actor. Monitor đã cancel không restart. NWConnection dùng start(queue:), stateUpdateHandler, send/receive, cancel; TCP (giao thức truyền byte stream tin cậy) stream không bảo toàn message boundary, UDP (giao thức datagram) không đảm bảo delivery/order.

### VPN flow

| API | Vai trò |
| --- | --- |
| NEVPNManager | Personal VPN dùng IKEv2/IPsec |
| NETunnelProviderManager | Cấu hình custom packet tunnel |
| NEPacketTunnelProvider | Extension xử lý packet, thiết lập network settings |
| NEVPNConnection | startVPNTunnel, stopVPNTunnel, status |

1. Bật capability/entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh) theo target (đơn vị sản phẩm build) và protocol thực tế.
2. loadFromPreferences (loadAllFromPreferences với tunnel provider), cấu hình server, credential (thông tin chứng thực) reference, enabled.
3. saveToPreferences, load lại nếu cần, người dùng đồng ý thêm VPN configuration (tập tham số cấu hình).
4. startVPNTunnel; theo dõi NEVPNStatusDidChange: invalid/disconnected/connecting/connected/reasserting/disconnecting.
5. stopVPNTunnel khi người dùng yêu cầu; xử lý quyền bị từ chối, stale config, network handover, provider fail. Start thành công không đảm bảo connected.

```swift
import NetworkExtension

func connectConfiguredVPN() async throws {
    let manager = NEVPNManager.shared()
    try await manager.loadFromPreferences()
    guard manager.isEnabled else { throw VPNError.notConfigured }
    try manager.connection.startVPNTunnel()
}

enum VPNError: Error { case notConfigured }
```

Ví dụ Personal VPN đã cấu hình. Với custom tunnel, provider startTunnel/stopTunnel, setTunnelNetworkSettings và packetFlow; engine đảm nhiệm encryption/authentication (xác thực danh tính), DNS/route/transport (tầng vận chuyển dữ liệu). Không tự viết crypto. WireGuard/OpenVPN thường cần engine/SDK + packet tunnel. Giao thức FastVPN chưa được ghi trong CV.

### CoreTelephony / Cellular

CTTelephonyNetworkInfo.serviceCurrentRadioAccessTechnology có thể trả radio technology (LTE, NR...), tùy OS/hardware; không đảm bảo carrier data, signal strength hay tốc độ. Dùng NWPath để biết interface; tránh private API, hiển thị Unknown khi không có dữ liệu.

**Liên hệ:** FastVPN – kết nối một chạm, permission/state, cellular information. Xác nhận engine/protocol thực tế trước khi ghi vào CV.

[Network](https://developer.apple.com/documentation/network) · [Network Extension](https://developer.apple.com/documentation/networkextension)

## Network và VPN chuyên sâu

### TCP, UDP, TLS và DNS

TCP là byte stream tin cậy, có connection, ordering, retransmission và congestion control; không bảo toàn message boundary. UDP gửi datagram, không bảo đảm giao/thứ tự; ứng dụng hoặc protocol bên trên tự xử lý loss. TLS mã hóa và xác thực peer trên transport phù hợp. DNS phân giải hostname; NWPath satisfied không chứng minh DNS hoặc server hoạt động. VPN định tuyến traffic qua tunnel, có thể full/split tunnel tùy policy.

```swift
import Network

final class TCPProbe {
    private let queue = DispatchQueue(label: "tcp.probe")
    private var connection: NWConnection?

    func start(host: String, port: UInt16) {
        guard let port = NWEndpoint.Port(rawValue: port) else { return }
        stop() // Không để kết nối probe cũ chạy song song.
        let connection = NWConnection(host: NWEndpoint.Host(host),
                                      port: port, using: .tcp)
        self.connection = connection
        connection.stateUpdateHandler = { state in
            switch state {
            case .ready: print("TCP connected")
            case .waiting(let error): print(error)
            case .failed(let error): print(error)
            default: break
            }
        }
        connection.start(queue: queue)
    }

    func stop() {
        connection?.cancel()
        connection = nil
    }
}
```

Đây là TCP connect probe, không phải HTTP latency hay ICMP ping. Khi gửi/nhận, dùng send/receive; TCP framing cần length prefix/delimiter. Callback không mặc định main thread. .ready chỉ chứng minh connection tương ứng ready.

### Personal VPN vs Packet Tunnel

| Thành phần | Personal VPN | Custom Packet Tunnel |
| --- | --- | --- |
| Manager | NEVPNManager | NETunnelProviderManager |
| Protocol | IKEv2/IPsec | NETunnelProviderProtocol |
| Engine | System | Provider + engine/SDK |
| Extension | Không cần custom packet provider | NEPacketTunnelProvider |
| Packet | System xử lý | packetFlow đọc/ghi IP packets |

Flow: load preferences → cấu hình protocol/credential → save (system approval) → load lại → start → observe NEVPNStatusDidChange → stop. start thành công không có nghĩa connected. Không start song song khi connecting; dùng state machine và timeout. Credential lưu Keychain/reference theo API, không nhúng key/password vào UserDefaults.

```swift
import NetworkExtension

final class PacketTunnelProvider: NEPacketTunnelProvider {
    override func startTunnel(options: [String: NSObject]?,
                              completionHandler: @escaping (Error?) -> Void) {
        // Production: negotiate remote engine, then set network settings
        // using assigned address, routes, DNS and MTU; start packet loop.
        completionHandler(NSError(domain: "ExampleTunnel", code: 1))
    }

    override func stopTunnel(with reason: NEProviderStopReason,
                             completionHandler: @escaping () -> Void) {
        // Stop engine, timers, packet loop and release sockets.
        completionHandler()
    }
}
```

Ví dụ khung provider cố ý trả lỗi vì không có engine/server/key negotiation. Không phải VPN chạy được. Provider dùng setTunnelNetworkSettings, NEIPv4Settings/NEIPv6Settings, DNS, MTU và included/excluded routes; packetFlow đọc/ghi IP packets với engine. WireGuard/OpenVPN cần engine phù hợp; không tự viết crypto. Kiểm tra IPv6, DNS leak và route loop theo threat model.

### Test

Test permission cancel, config invalid, server unreachable, Wi-Fi→cellular, airplane mode, app kill/relaunch, stop lúc connecting, reconnect, IPv6/DNS. Test device thật và entitlement. Không log nội dung traffic.

## Từ file cấu hình VPN đến tunnel thực sự hoạt động

Main app thường lấy config được backend cấp, xác thực cấu hình, lưu credential an toàn, dùng NetworkExtension API và xin quyền VPN theo hệ thống. Với tunnel protocol tùy biến, Packet Tunnel extension là process do hệ thống quản lý; engine đàm phán kết nối, thiết lập route/DNS/MTU rồi giao tiếp packetFlow và server. NEVPNStatus.connected nói về trạng thái session, không chứng minh mọi host/API đều reachable. Không giả định VPN giữ main app chạy nền.

## Kiểm tra kiến thức

### 1. App bị kill thì VPN sao?

VPN provider hoạt động với lifecycle riêng do iOS quản lý. Tùy cấu hình, trạng thái session, on-demand và system policy, tunnel có thể tiếp tục dù main app không còn chạy. Khi mở app đọc manager/status hiện tại và reconcile config; không dựa vào timer hoặc biến connected của process cũ.

### 2. VPN connected nhưng API timeout?

Tách trạng thái tunnel khỏi reachability của endpoint. Kiểm tra DNS, route đưa traffic qua đúng tunnel, MTU, server VPN, TLS và backend origin, path change; thử request cụ thể và thu metrics. Không tắt HTTPS validation hoặc cấp quyền network chỉ để né lỗi. Có status connected vẫn phải xử lý request error.

### 3. Packet Tunnel provider startTunnel completion success lúc nào?

Chỉ báo success khi engine đã sẵn sàng và tunnel settings cần thiết được áp dụng thành công, theo quy ước provider. Nếu negotiation hoặc setTunnelNetworkSettings fail, trả lỗi, dọn tài nguyên. Completion không phải tín hiệu vừa nhận lệnh start; trả success quá sớm làm hệ thống và UI báo connected giả.

### Câu hỏi ôn tập bổ sung

**VPN khác HTTPS?**

VPN đưa traffic theo route qua tunnel tới VPN endpoint, bảo vệ đoạn truyền tùy protocol/config; HTTPS mã hóa và xác thực kết nối ứng dụng tới origin theo TLS. VPN không thay HTTPS, và HTTPS không tự đổi route/ẩn toàn bộ metadata như tunnel. Cả hai có threat model riêng.

**VPN switch Wi-Fi → 5G?**

Network path có thể thay đổi, connection hiện tại có thể mất hoặc cần reassert/reconnect theo engine. Theo dõi path/status, tránh start tunnel song song, retry/backoff có giới hạn và giữ state connecting rõ. Test đổi path, airplane mode, DNS/MTU và actual endpoint request.

**NWPathMonitor vs VPN status?**

Path phản ánh network route khả dụng; NEVPNStatus phản ánh VPN session. Cả hai không chứng minh endpoint hoạt động.

**TCP vs UDP framing?**

TCP byte stream cần framing/length prefix, UDP datagram giữ boundary nhưng có loss/reorder; protocol VPN quyết định.

## Bài thực hành

- Tạo fake VPN state reducer, test duplicate tap, permission denial, timeout, handover và reconnect.
- Vẽ luồng backend trả configuration → app cấu hình → system/provider → status update. Phân biệt lỗi permission, profile và tunnel.

**Bài trước:** [REST API với URLSession, Alamofire và Moya](api-client.md)

**Bài tiếp theo:** [Speed Test: Download, Upload và Latency](speed-test.md)
