# SkillRepo

Bộ Agent Skills dùng với Codex khi thiết kế kiến trúc hệ thống hoặc làm UI.

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [architecture-blueprint-generator](skills/architecture-blueprint-generator/SKILL.md) | Đọc codebase để lập bản đồ module, luồng dữ liệu, phụ thuộc và sơ đồ kiến trúc. | [github/awesome-copilot](https://github.com/github/awesome-copilot/blob/43a11657b19afaa96568f4736a14f80583b8f583/skills/architecture-blueprint-generator/SKILL.md) | [MIT](skills/architecture-blueprint-generator/LICENSE.txt) |
| [architecture-patterns](skills/architecture-patterns/SKILL.md) | Thiết kế ranh giới module với Clean Architecture, Hexagonal Architecture và Domain-Driven Design. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/backend-development/skills/architecture-patterns/SKILL.md) | [MIT](skills/architecture-patterns/LICENSE.txt) |
| [frontend-ui-engineering](skills/frontend-ui-engineering/SKILL.md) | Triển khai UI responsive, quản lý trạng thái và kiểm tra khả năng truy cập. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/frontend-ui-engineering/SKILL.md) | [MIT](skills/frontend-ui-engineering/LICENSE.txt) |
| [frontend-design](skills/frontend-design/SKILL.md) | Chọn hướng thiết kế, bố cục, bảng màu và typography theo sản phẩm. | [anthropics/skills](https://github.com/anthropics/skills/blob/6e83444ffacecd38b93d1be8381967de84a427f6/skills/frontend-design/SKILL.md) | [Apache-2.0](skills/frontend-design/LICENSE.txt) |

Mỗi link nguồn trỏ đến đúng commit được lưu trong repo này. File hướng dẫn và tài liệu tham chiếu giữ nguyên nội dung từ upstream.

## Dùng trong Codex

Để dùng trên một máy, đặt toàn bộ thư mục của skill cần dùng vào `~/.agents/skills/`. Để dùng riêng trong một dự án, đặt thư mục vào `.agents/skills/` của dự án.

Ví dụ, gửi `Dùng $architecture-blueprint-generator để vẽ sơ đồ kiến trúc và luồng dữ liệu của repo này`.

Hai skill UI tập trung chủ yếu vào web. Với desktop, có thể áp dụng nguyên tắc bố cục, phân cấp thông tin, focus và khả năng truy cập theo framework đang dùng.
