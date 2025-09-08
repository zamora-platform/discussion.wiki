# Coding Conventions — Frontend TypeScript

Mục tiêu: đảm bảo mã dễ đọc, nhất quán, dễ bảo trì, giảm bug. Áp dụng cho dự án frontend dùng TypeScript (React/Vue/Svelte… tuỳ stack, quy tắc vẫn hữu ích).

## 1. Kiến trúc & Tổ chức mã
- Thư mục theo tính năng (feature-first) thay vì thuần theo loại file khi sản phẩm lớn: feature/components, feature/hooks, feature/services.
- Tách rõ: UI (components) / State (store/hooks) / Data (api/services) / Util (lib/helpers).
- Mỗi component một thư mục kèm test, styles, và index.ts re-export nếu cần.
- Tránh file > 300–400 dòng; tách nhỏ theo trách nhiệm.

## 2. Ngôn ngữ & Cấu hình
- Bật strict mode: "strict": true, "noImplicitAny": true, "strictNullChecks": true.
- Module resolution: Node/Next tùy dự án, dùng paths alias (ví dụ @/shared/*).
- ESLint + Prettier bắt buộc. Prettier định dạng, ESLint quy tắc; dùng eslint-config-airbnb-typescript hoặc những preset đáng tin.

## 3. Kiểu dữ liệu (Typing)
- Ưu tiên type thay vì interface cho unions, utility types; interface cho object có thể merge/extend nhiều nơi.
- Không dùng any; nếu bắt buộc, dùng unknown và thu hẹp type (type narrowing).
- Dùng readonly cho dữ liệu bất biến; Immutable patterns.
- API models: định nghĩa ở một nơi duy nhất (types/models.ts hoặc @/entities/*).
- Hàm public export cần có kiểu trả về tường minh.

## 4. Tên biến, hàm, file
- camelCase cho biến/hàm; PascalCase cho component/class; UPPER_SNAKE_CASE cho hằng số.
- Tên file: PascalCase cho component React (Button.tsx), kebab-case cho hooks/utils (use-fetch.ts).
- Tên rõ nghĩa, tránh viết tắt mơ hồ: btn, cfg, rsp…

## 5. Components (Vue 3 + TypeScript)
- Ưu tiên Single File Component (SFC) với <script setup lang="ts">; chỉ dùng Composition API, tránh Options API cho code mới.
- Đặt tên component PascalCase; file .vue trùng tên component. Tên component dùng tiền tố theo domain khi cần (e.g., UserCard.vue).
- Props/Emits: dùng defineProps/defineEmits có typing rõ ràng; tránh any. Dùng as const cho emits tuple khi phù hợp.
- Reactivity: không mutate trực tiếp props; nếu cần local copy, dùng const local = ref(props.value) và đồng bộ có kiểm soát.
- Computed vs ref: dùng computed cho giá trị dẫn xuất; watch chỉ khi thực sự cần side-effect. Tránh watchEffect cho logic phức tạp.
- Composables: hàm dùng chung đặt trong /composables, tên bắt đầu bằng useXxx, có typing và trả về API rõ ràng.
- State management: ưu tiên Pinia với defineStore và typing đầy đủ; tách store theo domain. Tránh lạm dụng global store cho state cục bộ.
- Router: định nghĩa route meta có kiểu; lazy-load route components; tránh logic nặng trong guard đồng bộ.
- Template: key ổn định cho v-for; tránh logic phức tạp trong template, đẩy vào computed/hàm nhỏ.
- Slots: khai báo slot rõ ràng; với TS, cân nhắc defineSlots (Vue Macros) nếu dự án dùng.
- Style: dùng scoped hoặc CSS Modules; đặt class theo BEM hoặc theo công cụ (Tailwind) nhất quán.
- Testing: component test với @vue/test-utils + Testing Library; mock network bằng MSW tương tự React.

## 6. Trạng thái & Bất biến
- Không mutate trực tiếp state. Dùng spread hoặc helpers (immer khi phù hợp).
- Tách local UI state và server-state (React Query/TanStack Query) để caching, retries, pagination dễ dàng.

## 7. Bất đồng bộ & Gọi API
- Tất cả request đi qua một lớp service (apiClient) có interceptors (auth, logging, error mapping).
- Dùng async/await; luôn try/catch và chuẩn hóa lỗi.
- Định nghĩa rõ DTO và domain model, có mapper nếu khác nhau.
- Timeout hợp lý; hủy request khi unmount (AbortController/Query cancellation).

## 8. Xử lý lỗi & Logging
- Không nuốt lỗi. Hiển thị thông báo thân thiện người dùng, log chi tiết ở console dev hoặc monitoring.
- Phân loại lỗi: validation, network, server, unexpected.

## 9. Bảo mật cơ bản
- Không lưu token lâu trong localStorage nếu có thể; ưu tiên httpOnly cookie.
- Escape/encode dữ liệu dynamic, tránh XSS. Không render dangerouslySetInnerHTML trừ khi đã sanitize.
- Không commit secrets (.env, keys). Dùng .env.example.

## 10. Kiểm thử
- Unit test cho utils, hooks; component test bằng Testing Library; e2e bằng Playwright/Cypress.
- Quy ước đặt tên test: *.test.ts(x) cùng thư mục hoặc __tests__.
- Mock network bằng MSW.

## 11. Styling
- Một giải pháp nhất quán: CSS Modules, Tailwind, hoặc CSS-in-JS. Tránh trộn tuỳ tiện.
- Theme, spacing, color sử dụng design tokens; tránh hardcode.

## 12. Hiệu năng
- Code-splitting theo route/feature. Lazy load, Suspense.
- Tránh re-render: key ổn định, dependency arrays chính xác.
- Debounce/throttle cho sự kiện dày (scroll, resize, input).

## 13. Documentation
- JSDoc/TSDoc cho public API, hooks phức tạp.
- README cho mỗi feature lớn nếu có logic đáng kể.

## 14. Quy tắc ESLint gợi ý
- no-unused-vars: error; eqeqeq: error; no-console: warn (cho phép console.error/warn trong dev).
- @typescript-eslint/explicit-module-boundary-types: warn cho lib; off cho app nếu rườm rà.
- react-hooks/exhaustive-deps: error nếu dùng React.
- Vue: bật plugin vue và các rule cốt lõi: vue/no-mutating-props, vue/no-unused-components, vue/require-v-for-key, vue/no-v-html (hoặc hạn chế khi đã sanitize), vue/valid-define-emits, vue/valid-define-props.

## 15. Ví dụ commit liên quan FE
- feat(ui): add Button with variant and size
- fix(api): handle 401 by refreshing token automatically
- refactor(state): extract userStore from sessionStore
