# Phần 9. Apple Watch và CarPlay

Watch và CarPlay là các môi trường do hệ thống kiểm soát, không đơn giản là màn hình iPhone nhỏ hơn. Ta học cách chuyển dữ liệu sang companion app, sử dụng thư viện ảnh có quyền phù hợp và làm việc với template hệ thống.

**Mục tiêu:** Chọn cơ chế đồng bộ theo lifetime, tách watch face khỏi complication và hiểu giới hạn entitlement CarPlay.

## Lộ trình trong phần này

1. [WatchConnectivity và WCSession](watch-connectivity.md) — Điện thoại và Watch có connectivity thay đổi, không phải lúc nào cũng reachable.
2. [PhotoKit, PhotosUI và Watch Faces](photo-watch-faces.md) — Một app gallery cần cho người dùng chọn ảnh, thu nhỏ preview, rồi tạo trải nghiệm Watch phù hợp khả năng API hệ thống.
3. [Apple CarPlay: Entitlement, Scene và Template](../apple-carplay.md) — CarPlay dùng giao diện do iOS kiểm soát theo category nhằm phù hợp ngữ cảnh lái xe.

## Thực hành cuối phần

Tạo flow chọn ảnh trên phone, chuyển dữ liệu sang Watch, kiểm tra reachability và persistence snapshot. Nêu giới hạn face và entitlement CarPlay.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
