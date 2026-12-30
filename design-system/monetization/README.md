# Phần 10. Monetization, In-App Purchase và Analytics

Từ Watch Faces miễn phí sang premium không chỉ cần nút Purchase. App phải biết quyền hiện tại của người dùng, xử lý trạng thái pending, restore/revocation, quảng cáo và tracking đúng privacy. Hãy phân biệt giao dịch với quyền truy cập.

**Mục tiêu:** Thiết kế subscription flow, entitlement, ads và event tracking có khả năng đối soát, kiểm thử.

## Lộ trình trong phần này

1. [StoreKit 1/2: In-App Purchase, Subscription và Entitlement](storekit.md) — Khi người dùng mua premium, một purchase result không tự bảo đảm quyền truy cập lâu dài.
2. [Ads, Analytics và Attribution](ads-analytics.md) — Quảng cáo là phần UI và business rule, Analytics đo hành vi, Attribution đo nguồn thu hút người dùng.

## Thực hành cuối phần

Mô phỏng purchase pending/success/expired/revoked và restore, rồi kiểm tra ad policy, privacy và event tracking chỉ ghi dữ liệu cần thiết.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
