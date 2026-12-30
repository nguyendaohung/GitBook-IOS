# Phần 12. Mở rộng: Cross-platform

Đây là phần bổ trợ sau khi đã hiểu native iOS. React Native và Power Apps phục vụ những nhu cầu khác nhau; kiến thức về state, networking và data ownership (quyền sở hữu và quản lý vòng đời) vẫn có giá trị khi chuyển sang công nghệ khác.

**Mục tiêu:** Hiểu component, runtime (thời điểm chương trình thực thi), data source, giới hạn native integration và cách chọn công nghệ theo dự án.

## Lộ trình trong phần này

1. [React Native, JavaScript và Axios](react-native.md) — React Native chia sẻ phần logic JavaScript/TypeScript và component UI đa nền tảng, nhưng native iOS runtime, permission, SDK (bộ công cụ và thư viện phát triển) và signing (ký mã hoặc dữ liệu) vẫn tồn tại.
2. [Microsoft Power Apps và Power Fx](power-apps.md) — Power Apps ưu tiên các quy trình nghiệp vụ và CRUD (tạo, đọc, cập nhật, xóa dữ liệu) low-code, khác dự án consumer iOS tùy biến sâu.

## Thực hành cuối phần

Tạo app list nhỏ hoặc form CRUD với dữ liệu giả; nêu vai trò JS/native module hoặc connector/delegation (đẩy xử lý truy vấn về data source) thay vì so sánh chung chung.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
