# Quy tắc đặt tên Branch & Viết Commit cho Git

Mục tiêu: lịch sử rõ ràng, dễ review, CI/CD tự động mượt mà.

## 1. Nhánh (Branch Naming)
- Mẫu chung: <type>/<short-topic> hoặc <type>/<scope>/<short-topic>
- type hợp lệ:
  - feat: tính năng mới
  - fix: sửa lỗi
  - refactor: thay đổi cấu trúc, không đổi hành vi
  - perf: tối ưu hiệu năng
  - chore: việc lặt vặt (build, deps, scripts)
  - docs: tài liệu
  - test: thêm/cải tiến test
  - hotfix: vá gấp trên production
- scope: module/phần hệ (tuỳ dự án): web, api, auth, payments, mobile…
- short-topic: kebab-case, ngắn gọn, mô tả mục tiêu.
- Ví dụ:
  - feat/ui/add-pagination
  - fix/api/handle-401-refresh-token
  - docs/update-readme
  - hotfix/prod/payment-timeout
- Nếu có ticket ID: <type>/<scope>/<id>-<short-topic> (VD: feat/api/1234-add-user-search)

## 2. Nhánh chính và luồng làm việc
- main (hoặc master): luôn ổn định, deploy được.
- develop (tuỳ): tích hợp tính năng (nếu dùng Gitflow). Nếu không, dùng trunk-based với feature branches ngắn hạn.
- release/*: chuẩn bị bản phát hành (Gitflow). hotfix/*: vá nhanh từ main.
- Ưu tiên pull request nhỏ, sống ngắn; rebase trước khi merge để lịch sử sạch (trừ khi dự án chọn merge commit).

## 3. Commit Message Convention (chuẩn Conventional Commits mở rộng)
- Format:
  type(scope)?: subject
  
  body (tuỳ chọn)
  
  footer (tuỳ chọn)
- type: như phần branch. Thêm build, ci nếu cần.
- subject: dùng tiếng Anh, thì hiện tại, không viết hoa toàn bộ, không dấu chấm cuối câu, <= 72 ký tự.
- scope: tuỳ chọn, mô tả phần bị ảnh hưởng (ui, api, auth, infra…).
- body: giải thích “cái gì” và “tại sao”, cách triển khai chính, ràng buộc/ảnh hưởng phụ. Khuyến khích viết bằng tiếng Anh.
- footer: BREAKING CHANGE: mô tả thay đổi phá vỡ tương thích; hoặc refer ticket IDs (Closes #123).

### Ví dụ commit tốt
- feat(ui): add pagination for product list
- fix(auth): refresh token on API 401
- refactor(domain): consolidate price calculation logic into PriceCalculator
- perf(api): cache search results for 5 minutes
- docs: add setup instructions for local environment
- test(api): add integration tests for /orders
- chore(deps): upgrade spring-boot to 3.3.2

### Quy tắc bổ sung
- Một commit cho một mục đích; tránh commit khổng lồ.
- Không commit file build, secrets, .env thật. Cập nhật .gitignore đúng.
- Chạy test/linters trước commit (pre-commit hook nếu có).
- Sử dụng squash merge để giữ lịch sử sạch nếu team thống nhất.

## 4. Tag & Release Notes (gợi ý)
- Tag theo semver: vMAJOR.MINOR.PATCH (v1.4.2).
- Tự động tạo release notes từ Conventional Commits (changelog). Dùng công cụ như release-please, semantic-release.
