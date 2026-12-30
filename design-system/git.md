# Git: Branch, Commit, Merge, Rebase và Pull Request

Git cho phép tách công việc khỏi nhánh đang phát hành và review changes trước khi tích hợp. Merge bảo toàn lịch sử, rebase replay commit lên base mới và thay commit ID; chọn theo chính sách nhóm, không theo sở thích.

## Merge và Rebase khác nhau thế nào?

```text
Ban đầu: A─B─C  main
             └─D─E  feature (tách từ B)

Merge:   A─B─C────M  (merge commit nếu cần)
            └─D─E─┘

Rebase:  A─B─C─D'─E'  feature
```

Merge tích hợp hai lịch sử; nếu target chưa phân nhánh có thể fast-forward. Rebase replay các commit feature trên base mới, tạo commit ID mới. Interactive rebase có thể squash/drop theo chủ đích, rebase thông thường không tự xóa commit.

Dùng merge khi cần giữ lịch sử nhánh hoặc branch đang chia sẻ. Dùng rebase local feature theo quy ước team khi muốn lịch sử tuyến tính; không rebase main hoặc nhánh người khác đang dùng khi chưa thống nhất.

Với conflict, đọc cả hai thay đổi, quyết định behavior đúng, chạy build/test rồi stage và tiếp tục. Không xử lý conflict chỉ bằng accept ours/theirs một cách máy móc.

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

## Kiểm tra kiến thức

**merge vs rebase?**

Merge kết hợp history, rebase replay commit trên base mới và rewrite IDs.

**revert vs reset?**

Revert an toàn cho shared history vì commit mới; reset thay local ref, có thể mất work.

**Conflict xử lý?**

Đọc cả hai changes, resolve theo behavior, build/test, stage và continue/commit.

**GitBook sync nên sửa main trực tiếp?**

Ưu tiên branch/PR review, giữ SUMMARY/links/assets, merge theo sync config; không rewrite main.

**Pull request vs commit?**

Commit snapshot change; PR review/merge branch, có diff/checks.

## Bài thực hành

Tạo hai nhánh có conflict trên repo thử nghiệm, xử lý bằng merge/rebase, kiểm tra log --graph. Không force push nhánh chia sẻ.

**Bài trước:** [Instruments và Production Debugging](production/performance.md)

**Bài tiếp theo:** [Dependencies, Signing, CI/CD và App Store Release](production/release.md)
