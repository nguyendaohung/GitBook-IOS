# Git: Branch, Commit, Merge, Rebase và Pull Request

Git là công cụ quản lý phiên bản mã nguồn. Chúng ta có thể lưu thay đổi bằng Commit (bản ghi thay đổi mã nguồn), phát triển tính năng trên Branch (nhánh tham chiếu tới lịch sử commit) riêng và dùng Pull Request (đề xuất thay đổi để review) để trao đổi, kiểm tra code trước khi đưa vào nhánh chung. Bài này giải thích Merge (gộp lịch sử nhánh), Rebase (phát lại commit trên base mới), Revert và các tình huống xung đột thường gặp.

## Merge và Rebase khác nhau thế nào?

```text
Ban đầu: A─B─C  main
             └─D─E  feature (tách từ B)

Merge:   A─B─C────M  (merge commit nếu cần)
            └─D─E─┘

Rebase:  A─B─C─D'─E'  feature
```

Merge tích hợp hai lịch sử; nếu target (đơn vị sản phẩm build) chưa phân nhánh có thể fast-forward. Rebase replay (phát lại giá trị trước đó cho subscriber mới) các commit feature trên base mới, tạo commit ID mới. Interactive rebase có thể squash/drop theo chủ đích, rebase thông thường không tự xóa commit.

Dùng merge khi cần giữ lịch sử nhánh hoặc branch đang chia sẻ. Dùng rebase local feature theo quy ước team khi muốn lịch sử tuyến tính; không rebase main hoặc nhánh người khác đang dùng khi chưa thống nhất.

Với conflict (xung đột thay đổi), đọc cả hai thay đổi, quyết định behavior đúng, chạy build/test rồi stage và tiếp tục. Không xử lý conflict chỉ bằng accept ours/theirs một cách máy móc.

## Git thực tế

```bash
git status
git switch -c feature/catalog
git add .
git commit -m "feat: add catalog search"
git fetch origin
git rebase origin/main
# Resolve conflict, git add file, git rebase --continue
git push -u origin feature/catalog
```

Rebase rewrite commit IDs, không xóa commit tùy ý nếu không interactive/squash/drop. Không rebase shared branch mà không thống nhất team; force-with-lease chỉ khi cần và được phép, tránh force push main. Merge có thể fast-forward (không merge commit) hoặc tạo merge commit; preserve history. Squash merge gộp changes thành commit mới. revert tạo commit đảo changes, reset di chuyển ref/index/worktree theo mode; reset --hard có thể mất local work. Cherry-pick copy commit patch, conflict vẫn cần review.

## Một thay đổi đi từ branch tới main

Commit ghi snapshot và lịch sử; branch là ref trỏ commit; PR là đề xuất review trước khi merge. Với giáo trình hoặc app, tạo nhánh feature/docs, commit nhỏ theo mục tiêu, push, review diff/test. Merge giữ lịch sử branch; rebase viết lại commit trên base mới; không rebase/force-push nhánh chung tùy ý.

## Kiểm tra kiến thức

### 1. merge vs rebase?

Merge kết hợp lịch sử hai branch, có thể tạo merge commit. Rebase phát lại commit của branch trên base mới, tạo SHA mới và lịch sử tuyến tính. Rebase hữu ích với branch cá nhân; nếu branch nhiều người dùng, rewrite lịch sử gây divergence. Chọn theo team convention, kiểm tra conflict và tests.

### 2. revert vs reset?

revert tạo commit đảo thay đổi và giữ lịch sử, thích hợp commit đã merge/shared. reset dịch ref/working tree theo mode và có thể làm mất commit khỏi branch, nguy hiểm nếu shared hoặc có uncommitted work. Kiểm tra status, tạo backup khi cần; không force-push main để undo release.

### 3. Conflict xử lý?

Đọc cả hai phiên bản và ý định thay đổi, không chọn ours/theirs máy móc. Merge/rebase rồi sửa conflict, stage, chạy tests/link checks và xem diff cuối. Với markdown mục lục, bảo đảm path mới và navigation; với code, kiểm tra business behavior sau khi gộp.

### Câu hỏi ôn tập bổ sung

**GitBook sync nên sửa main trực tiếp?**

Ưu tiên branch/PR review, giữ SUMMARY/links/assets, merge theo sync config; không rewrite main.

**Pull request vs commit?**

Commit snapshot change; PR review/merge branch, có diff/checks.

## Bài thực hành

Tạo hai nhánh có conflict trên repo thử nghiệm, xử lý bằng merge/rebase, kiểm tra log --graph. Không force push nhánh chia sẻ.

**Bài trước:** [Instruments và Production Debugging](production/performance.md)

**Bài tiếp theo:** [Dependencies, Signing, CI/CD và App Store Release](production/release.md)
