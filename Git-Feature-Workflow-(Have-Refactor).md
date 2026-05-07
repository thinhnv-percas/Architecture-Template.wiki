# Git Feature Workflow — Percas Studio
 
> Quy trình này áp dụng cho toàn bộ feature development trên dự án.  
> Mọi bước đều bắt buộc trừ khi có chú thích riêng.
 
---
 
## Nhánh và vai trò
 
| Nhánh | Vai trò |
|---|---|
| `develop` | Nhánh tích hợp chính, luôn build được |
| `feature/TASK-ID_short-desc` | Nhánh phát triển từng feature, tạo từ `develop` |
| `refactor_v_{version_build}` | Buffer tích lũy feature theo build cycle, tách từ `refactor` |
| `refactor` | Nhánh release ổn định, chỉ Director merge vào |
 
---
 
## Giai đoạn 1 — Khởi tạo feature
 
### Bước 01 · Tạo nhánh feature
 
```bash
git checkout develop
git pull origin develop
git checkout -b feature/TASK-ID_short-desc
```
 
- Đặt tên theo convention: `feature/TASK-ID_short-desc` (ví dụ: `feature/SL-142_combo-multiplier`).
- Ghi nhận Task ID trong Notion (Percas Wiki) và chuyển trạng thái task sang **In Progress** trước khi bắt đầu code.
---
 
## Giai đoạn 2 — Phát triển
 
### Bước 02 · Implement & self-review
 
- Code theo GDD đã approved — không tự ý thay đổi spec.
- Chạy test cục bộ (Unity Play Mode) trước khi push lần đầu.
- Trước khi mở PR, tự review lại diff: không còn debug log, commented-out code, hay hardcoded value.
### Bước 03 · Commit nhỏ, rõ nghĩa
 
```
[TASK-ID] verb: what changed
```
 
Ví dụ:
 
```
[SL-142] add: ComboMultiplierService with base formula
[SL-142] fix: clamp multiplier max to RemoteConfig value
[SL-142] test: add edge case for zero-combo reset
```
 
- Mỗi commit chỉ làm một việc.
- Tránh commit kiểu `fix`, `update`, `wip` không có context.
- Commit nhỏ giúp resolve conflict trên `refactor_v` dễ hơn đáng kể.
---
 
## Giai đoạn 3 — Pull Request vào Develop
 
### Bước 04 · Mở PR → `develop`
 
PR description bắt buộc gồm:
 
```
## Mục tiêu
[Mô tả ngắn feature này làm gì]
 
## Thay đổi chính
- ...
- ...
 
## Cách test thủ công
1. ...
2. ...
 
## Link
- Notion task: [URL]
- GDD section: [URL hoặc tên section]
```
 
- Assign đúng reviewer.
- Không self-merge dù có quyền.
- Không merge nếu chưa có ít nhất **1 approval**.
### Bước 05 · Cập nhật Notion
 
- Chuyển task sang trạng thái **In Review**.
- Paste link PR vào task card.
- Reviewer được notify qua Notion comment — không chỉ dựa vào GitHub notification.
---
 
## Giai đoạn 4 — Code Review
 
### Bước 06 · Reviewer kiểm tra
 
Reviewer đối chiếu theo thứ tự:
 
1. **GDD** — logic có khớp spec không?
2. **Architecture Template** — pattern có đúng convention không? (MVP, UniTask, UserDataService gateway, save key format...)
3. **QA Test Plan** — có edge case nào bị bỏ sót không?
Khi comment, phân biệt rõ:
 
- `[blocker]` — phải fix trước khi merge.
- `[suggestion]` — cải thiện tùy ý, không block merge.
### Bước 07 · Fix & re-request review
 
- Author fix từng `[blocker]`, reply từng comment sau khi xử lý xong.
- Sau khi fix mới re-request review — không push thêm commit rồi tự approve.
- Tối đa **2 round review**. Nếu còn bất đồng sau round 2, escalate lên Director, không để block lâu.
---
 
## Giai đoạn 5 — Merge vào Develop
 
### Bước 08 · Squash & merge
 
- Dùng **Squash merge** để giữ `develop` history sạch.
- Xóa nhánh feature ngay sau merge:
```bash
git branch -d feature/TASK-ID_short-desc
git push origin --delete feature/TASK-ID_short-desc
```
 
- Cập nhật task Notion sang **Done**.
### Bước 09 · Smoke test nhanh (≤ 10 phút)
 
Người thực hiện merge tự chạy build `develop` trên Editor hoặc thiết bị, xác nhận:
 
- [ ] Build không bị lỗi compile.
- [ ] Feature vừa merge hoạt động ở luồng cơ bản.
- [ ] Không có regression visible ngay (màn hình chính, luồng level, IAP trigger...).
Nếu phát hiện vấn đề, revert merge ngay — không để overnight.
 
---
 
## Giai đoạn 6 — Ngay lập tức: PR vào refactor_v_{version}
 
> **Đây là bước quan trọng nhất để không bị missing task.**
 
### Bước 10 · Mở PR → `refactor_v_{version_build}` ngay trong ngày
 
**Ngay sau khi merge vào `develop`** (không chờ qua ngày hôm sau), mở PR từ commit vừa merge vào nhánh `refactor_v_{version_build}` tương ứng với build cycle hiện tại.
 
```bash
# Nhánh refactor_v đã tồn tại sẵn, chỉ cần mở PR trên GitHub
# Source: develop (hoặc nhánh feature trước khi xóa)
# Target: refactor_v_{version_build}
```
 
Mục đích: buffer `refactor_v` luôn phản ánh đúng trạng thái `develop`, reviewer không bị ngợp vì xử lý hàng chục PR dồn vào một lúc trước build.
 
### Bước 11 · Ghi nhận conflict sớm
 
- Nếu có conflict với `refactor_v_{ver}`, **ghi nhận ngay vào Notion** (comment vào task card tương ứng).
- Không tự ý resolve conflict nếu không chắc về tác động — tag người liên quan để xử lý.
- **Không để conflict tồn đọng quá 2 ngày.**
---
 
## Giai đoạn 7 — Build cycle: review buffer
 
### Bước 12 · Checklist trước build (PM + Director)
 
Trước khi build mới, PM + Director chạy qua toàn bộ PR đang mở trong `refactor_v_{ver}`:
 
- [ ] Không có task nào ở trạng thái Done trong Notion mà chưa có PR trong `refactor_v`.
- [ ] Tất cả conflict đã được resolve.
- [ ] Không có PR nào đang ở trạng thái chờ review quá 3 ngày.
### Bước 13 · QA regression trên refactor_v
 
- Chạy regression test theo QA Test Plan trên nhánh `refactor_v_{ver}`.
- Không merge vào `refactor` nếu test chưa pass.
- QA sign-off là điều kiện bắt buộc — không có exception.
---
 
## Giai đoạn 8 — Merge vào Refactor (build mới)
 
### Bước 14 · Merge `refactor_v_{ver}` → `refactor`
 
- **Director thực hiện.** PM hoặc developer không tự merge vào `refactor`.
- Dùng **merge commit** (không squash) để giữ lịch sử build rõ ràng.
- Tag version ngay sau merge:
```bash
git tag v{version_build} -m "Build {version_build}"
git push origin v{version_build}
```
 
### Bước 15 · Tạo `refactor_v_{version+1}` ngay
 
Ngay sau khi merge xong, tạo nhánh buffer cho build cycle tiếp theo:
 
```bash
git checkout refactor
git pull origin refactor
git checkout -b refactor_v_{version+1}
git push origin refactor_v_{version+1}
```
 
Mục đích: developer có target để push PR bất cứ lúc nào, không có khoảng hở giữa hai build cycle.
 
---
 
## Tóm tắt luồng
 
```
develop (pull mới nhất)
  └─► feature/TASK-ID_xxx
          │
          │  [code, commit, self-review]
          │
          ▼
      PR → develop
          │
          │  [code review, fix, approve]
          │
          ▼
    Squash merge vào develop
          │
          ├─► Smoke test (≤10 phút)
          │
          └─► PR → refactor_v_{ver}  ◄── NGAY TRONG NGÀY
                      │
                      │  [tích lũy cả build cycle]
                      │
                      ▼
              QA regression pass
                      │
                      ▼
          Merge → refactor  (Director)
                      │
                      ▼
          Tạo refactor_v_{ver+1}  ◄── chu kỳ tiếp theo
```
 
---
 
## Quy tắc cứng
 
| # | Quy tắc |
|---|---|
| R1 | PR vào `refactor_v` phải mở **ngay trong ngày** sau khi merge vào `develop` |
| R2 | Không merge vào `develop` nếu chưa có **ít nhất 1 approval** |
| R3 | Conflict trên `refactor_v` phải được **ghi nhận trong Notion ngay** — không để qua 2 ngày |
| R4 | **Director** là người duy nhất merge vào `refactor` và handle build/release |
| R5 | QA sign-off là điều kiện bắt buộc trước khi merge `refactor_v` vào `refactor` |
| R6 | Xóa nhánh feature **ngay sau khi merge** vào `develop` |
| R7 | `refactor_v_{ver+1}` phải được tạo **ngay sau** khi merge build cycle trước |
 
---
 
*Tài liệu này được quản lý tại Notion — Percas Wiki. Mọi thay đổi quy trình cần được Director approve trước khi cập nhật.*