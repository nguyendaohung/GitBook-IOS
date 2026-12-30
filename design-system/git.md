# 😁 GIT

**Merge và rebase** là hai phương pháp khác nhau để tích hợp các thay đổi từ các nhánh khác nhau trong quản lý mã nguồn.

**Merge (kết hợp)** là quá trình thêm các thay đổi từ một nhánh vào nhánh khác. Với merge, các thay đổi từ nhánh nguồn được giữ nguyên và thêm vào nhánh đích bằng fast-forward khi đủ điều kiện hoặc merge commit mới. Điều này có nghĩa là lịch sử của các nhánh được giữ nguyên và hiển thị rõ ràng trên đồ thị git.

**Rebase (sắp xếp lại)** là quá trình di chuyển các thay đổi từ một nhánh và đặt chúng lên đỉnh của một nhánh khác. Với rebase, các thay đổi từ nhánh nguồn được đặt lên đỉnh của nhánh đích dưới dạng một chuỗi commit mới. Điều này có nghĩa là lịch sử của các nhánh được sắp xếp lại một cách tuần tự và như vậy, sẽ không có commit gộp riêng biệt như trong trường hợp của merge. Rebase sẽ move base lên commit mới nhất của nhánh cha

Vì các thay đổi được sắp xếp lại trong rebase, việc giải quyết xung đột có thể khó hơn so với merge, vì các thay đổi được áp dụng theo thứ tự và không được tách ra như trong trường hợp của merge.

**Sử dụng Merge khi:**

* Cần tích hợp các thay đổi từ nhiều người dùng hoặc nhánh trong một thời điểm cụ thể.
* Các nhánh cần được giữ nguyên lịch sử riêng biệt.
* Có xung đột giữa các commit và cần giải quyết thủ công hoặc sử dụng công cụ hỗ trợ để giải quyết.
* Không cần xóa các commit không cần thiết hoặc lịch sử không cần thiết.

**Sử dụng Rebase khi:**

* Cần tạo một lịch sử commit liền mạch và không bị gián đoạn.
* Muốn giữ các commit của nhánh nguồn nhưng muốn chúng được đặt lên đỉnh của nhánh đích.
* Không có xung đột hoặc ít xung đột giữa các commit.
* Chỉnh lịch sử nhánh cá nhân chưa chia sẻ (interactive rebase); không rebase tùy tiện trên nhánh chung.

## Kiến thức bổ sung

### Git thực tế

```bash
git status
git switch -c feature/catalog
git add .
git commit -m "feat: add catalog search"
git fetch origin
git rebase origin/main
# Nếu có conflict: sửa file, git add, rồi git rebase --continue
git push -u origin feature/catalog
```

Ví dụ trên dành cho nhánh cá nhân mới. Pull Request (đề xuất gộp thay đổi để review) được mở sau khi push và kiểm tra. Nếu nhánh đã chia sẻ, không viết lại lịch sử khi chưa thống nhất với team. `revert` tạo commit đảo thay đổi, còn `reset` di chuyển branch/index/working tree tùy mode; `reset --hard` có thể làm mất thay đổi chưa commit.

## Kiểm tra kiến thức

**Câu 1: merge vs rebase?**

Merge kết hợp lịch sử hai branch, có thể tạo merge commit. Rebase phát lại commit của branch trên base mới, tạo SHA mới và lịch sử tuyến tính. Rebase hữu ích với branch cá nhân; nếu branch nhiều người dùng, rewrite lịch sử gây divergence. Chọn theo team convention, kiểm tra conflict và tests.

**Câu 2: revert vs reset?**

revert tạo commit đảo thay đổi và giữ lịch sử, thích hợp commit đã merge/shared. reset dịch ref/working tree theo mode và có thể làm mất commit khỏi branch, nguy hiểm nếu shared hoặc có uncommitted work. Kiểm tra status, tạo backup khi cần; không force-push main để undo release.

**Câu 3: Conflict xử lý?**

Đọc cả hai phiên bản và ý định thay đổi, không chọn ours/theirs máy móc. Merge/rebase rồi sửa conflict, stage, chạy tests/link checks và xem diff cuối. Với markdown mục lục, bảo đảm path mới và navigation; với code, kiểm tra business behavior sau khi gộp.
