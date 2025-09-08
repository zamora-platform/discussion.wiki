# Coding Conventions — Backend Kotlin

Mục tiêu: dịch vụ an toàn, dễ mở rộng, hiệu năng tốt. Áp dụng cho Kotlin (Spring Boot/Ktor).

## 1. Kiến trúc & Tổ chức
- Clean/Hexagonal: tách domain, application (use case), infrastructure (adapters, persistence, http).
- Thư mục gợi ý: domain/, app/, infra/ (hoặc layer theo dự án). Tránh phụ thuộc ngược: domain không phụ thuộc infra.
- Mỗi module có boundary rõ ràng, expose interface, ẩn implementation.

## 2. Ngôn ngữ & Cấu hình
- JVM target phù hợp (17+), bật strict null-safety (mặc định Kotlin).
- Gradle Kotlin DSL (build.gradle.kts). Quản lý versions tập trung (version catalog).
- Bật tính năng Format tự động, Optimize imports trước khi commit.

## 3. Quy tắc mã hóa Kotlin
- Tên: camelCase cho biến/hàm; PascalCase cho class/object; UPPER_SNAKE_CASE cho hằng.
- File < 400 dòng. Hàm < 50–80 dòng; tách nhỏ theo trách nhiệm.
- Data class cho DTO, Value class (inline) cho identifier/vo khi phù hợp.
- Tránh nullable không cần thiết; dùng sealed class/Result cho kết quả có lỗi.
- Ưu tiên immutability: val thay vì var; copy() cho biến thể.
- Extensions cho logic liên quan type; tránh lạm dụng nếu mất rõ ràng.

## 4. Coroutines & Bất đồng bộ
- Sử dụng structured concurrency: scope do DI quản lý (ví dụ Spring bean scope hoặc applicationScope trong Ktor).
- Đánh dấu suspend cho I/O; không chặn (no blocking) trong dispatcher Default/Main. Dùng withContext(Dispatchers.IO) khi cần.
- Luôn handle cancellation, timeout; không nuốt CancellationException.

## 5. I/O, Persistence
- Repository pattern cho persistence; domain chỉ thấy interface.
- Transaction rõ ràng; không lồng vô ý. Dùng @Transactional đúng tầng (service/use-case) với Spring.
- Mapping: dùng mapper tách biệt giữa entity và domain model.

## 6. API (HTTP/GRPC)
- DTO vào/ra rõ ràng, validation bằng annotations hoặc Validator riêng.
- Chuẩn hóa lỗi: problem+json hoặc envelope lỗi có mã/code, message, traceId.
- Versioning API (/v1) và backward compatibility.

### 6b. GraphQL (Backend Kotlin)
- Schema design:
  - Tên type PascalCase, field camelCase. Mô tả bằng description (""" ... """) rõ ràng.
  - Tránh overfetch: chia Query/Mutation theo use-case; dùng input types cho tham số phức tạp.
  - Pagination: ưu tiên cursor-based (Relay-style: edges/nodes/pageInfo) cho list lớn; offset phù hợp với dataset nhỏ.
  - Nullability: default non-null (!) cho field bắt buộc; null có nghĩa rõ ràng (unknown/absent). Tránh trả list nullable nếu không cần.
  - Versioning: dùng deprecationReason; không phá vỡ backward, thêm field mới thay vì đổi nghĩa field cũ.
- N+1 & DataLoader:
  - Luôn dùng DataLoader (batching, caching per request) cho quan hệ 1-to-many/many-to-one.
  - Không gọi repository trong vòng lặp field resolver; gom ids và batch load.
- Resolvers:
  - Query/Mutation/FieldResolver mỏng: ủy quyền sang service/use-case. Không truy cập ORM trực tiếp trong resolver trừ adapter/infrastructure.
  - Trả về Result/exception mapping nhất quán: map domain error → GraphQLError có extensions.code, message thân thiện.
- Validation & Input:
  - Validate input ở boundary: annotation validator hoặc validator thủ công trong use-case; trả lỗi có path và code.
  - Giới hạn kích thước input (file upload dùng multipart spec riêng, lưu ý bảo mật và kiểm tra MIME/size).
- Performance:
  - Projection/selection: tận dụng DataFetchingEnvironment/selected fields hoặc JPA projections để chỉ lấy cột cần thiết.
  - Caching có chủ đích ở service hoặc loader (per-request), tránh cache cross-user khi dữ liệu riêng tư.
  - Tracing/metrics: bật Apollo/GraphQL tracing theo môi trường; log chậm theo threshold với operationName, variables đã được redact.
- Subscriptions (nếu dùng):
  - Dùng WebSocket; backpressure/flow với Kotlin Flow/Reactive Streams; auth lại khi subscribe; hủy khi client disconnect.
- Testing:
  - Unit test resolver/service: MockK repository; test mapping lỗi → GraphQLError.
  - Integration test: thực thi query/mutation thực qua HTTP với schema thật; dùng Testcontainers cho DB; snapshot response (bỏ trường không ổn định).
- Tooling & Format:
  - Lưu schema.graphqls chuẩn hoá; bật check drift (schema registry nếu có). Tạo codegen types nếu phù hợp (client/server).
  - Quy ước commit liên quan GraphQL: feat(graphql): add productConnection with cursor pagination; fix(graphql): batch load categories via DataLoader.

## 7. Error handling & Logging
- Không bắt Exception chung chung. Bắt cụ thể và map sang lỗi domain/API.
- Dùng logger (slf4j): log ở ranh giới (controller, interceptor), tránh spam ở core.
- Mỗi log có context: requestId/traceId, userId. Mức: error khi mất dữ liệu/hỏng nghiệp vụ; warn cho bất thường; info cho sự kiện chính; debug cho chi tiết dev.

## 8. Bảo mật
- Không log dữ liệu nhạy cảm (token, password, PII). Mask nếu cần.
- CORS, CSRF (tuỳ server), rate limiting, input sanitization.
- Secrets qua config server/vault; không commit .properties thật. Cung cấp application-example.yml.
- Nguyên tắc tối thiểu quyền với DB và dịch vụ ngoài.

## 9. Testing
- Unit test: JUnit5 + MockK. Tên test rõ ràng: should_doX_whenY.
- Integration test: chạy trên profile test, dùng Testcontainers cho DB.
- Coverage ý nghĩa cho domain và use-case; tránh test giòn.

## 10. Hiệu năng & Tài nguyên
- Connection pool cấu hình hợp lý; timeouts cho HTTP/DB.
- Caching có chủ đích (Caffeine/Redis) với TTL; đo đạc trước tối ưu.
- Streaming/reactive khi cần throughput cao; không lạm dụng.

## 11. Documentation
- KDoc cho public API, use-case quan trọng.
- ADR (Architecture Decision Record) khi có quyết định lớn.

## 12. Kotlin Style gợi ý (tóm tắt)
- Dấu ngoặc: mở cùng dòng, khoảng trắng hợp lý. 2 hoặc 4 spaces nhất quán.
- Chuỗi nhiều dòng dùng trimIndent/trimMargin.
- Biểu thức if/when trả về giá trị nên khai báo val trực tiếp.

## 13. Example BE-related commits
- feat(domain): add PriceCalculator for orders
- fix(infra): configure HikariCP to prevent connection leaks
- refactor(app): split PaymentService into UseCase + Adapter
