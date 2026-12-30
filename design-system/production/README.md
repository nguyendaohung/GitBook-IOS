# Phần 11. Testing, Performance và Release

Một feature chỉ hoàn thành khi chạy đúng, có thể test, đo lường và phát hành an toàn. Chương này nối kiến thức Xcode, concurrency, memory và architecture vào quy trình làm việc thực tế từ commit đến App Store.

**Mục tiêu:** Tạo test đúng phạm vi, profile lỗi, quản lý Git/CI, signing và checklist phát hành bảo mật.

## Lộ trình trong phần này

1. [Unit Test, Integration Test, UI Test và Swift Testing](testing.md) — Kiểm thử đúng giúp xác nhận behavior quan trọng mà không phụ thuộc chi tiết UI.
2. [Instruments và Production Debugging](performance.md) — Khi người dùng phản ánh scroll lag hoặc memory tăng, ta không sửa code theo cảm giác.
3. [Git: Branch, Commit, Merge, Rebase và Pull Request](../git.md) — Git cho phép tách công việc khỏi nhánh đang phát hành và review changes trước khi tích hợp.
4. [Dependencies, Signing, CI/CD và App Store Release](release.md) — Build chạy trên máy developer không bằng một bản release tái tạo được.
5. [Localization, Accessibility, Security và AI-assisted Development](production-practices.md) — Khi app phát hành, correctness còn gồm bản địa hóa, bảo mật, quyền riêng tư, accessibility và cách review thay đổi do AI hỗ trợ.

## Thực hành cuối phần

Thêm unit test cho feature Gallery, đo scroll/memory, tạo branch/PR, cấu hình CI và kiểm tra archive/signing/TestFlight checklist.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
