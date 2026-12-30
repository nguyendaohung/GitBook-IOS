# Phần 8. Tính năng hệ thống iOS

Nhiều tính năng không chỉ là một màn hình iOS: hệ điều hành quản lý permission, app extension (thành phần mở rộng của ứng dụng), background (đang ở hậu cảnh) event và quyền truy cập dữ liệu. Mỗi bài sẽ phân biệt phần việc của main app, hệ thống, extension và backend (nếu có).

**Mục tiêu:** Lập flow thực tế cho notification, deep link (liên kết mở một đích trong app), location, lọc cuộc gọi/SMS, đăng nhập và thanh toán; xử lý quyền và trạng thái lỗi.

## Lộ trình trong phần này

1. [UserNotifications, APNs và Deep Link](notifications.md) — Thông báo remote đi từ backend tới APNs (Apple Push Notification service) rồi hệ điều hành quyết định delivery; local notification không cần server.
2. [Core Location, Permission và Map SDK](core-location.md) — Map hiển thị viewport (vùng nội dung đang hiển thị) nhưng Core Location phụ trách cung cấp vị trí theo quyền và độ chính xác được cấp.
3. [CallKit và Call Directory Extension](callkit.md) — CallKit hỗ trợ tích hợp cuộc gọi VoIP với hệ thống; Call Directory cung cấp danh sách nhận diện/chặn.
4. [Message Filter Extension và App Groups](message-filter.md) — Main app có thể lưu rule phân loại, nhưng iOS gọi extension khi có message query đủ điều kiện; app không có quyền đọc tùy ý inbox.
5. [Authentication và Security](authentication-security.md) — Hiểu vai trò provider, backend, app session, refresh và logout.
6. [External Payment và QR Code](payment-qr.md) — Backend xác nhận giao dịch hoặc quyền redeem, QR truyền một định danh.
7. [WidgetKit, App Groups và App Intents](widgetkit-app-intents.md) — Hệ thống lên lịch timeline; app và extension chia sẻ snapshot đúng cách.

## Thực hành cuối phần

Vẽ flow notification đến một route bảo vệ bằng session, mô tả denied/disabled/missing states. Extension và backend làm các phần khác nhau; test trên thiết bị khi API (giao diện giao tiếp giữa các thành phần/hệ thống) yêu cầu.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
