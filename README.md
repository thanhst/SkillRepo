# SkillRepo

Bộ Agent Skills dùng với Codex khi thiết kế kiến trúc hệ thống, làm web, app và game.

## Cơ bản

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [api-and-interface-design](skills/api-and-interface-design/SKILL.md) | Thiết kế API và rà tính tương thích của interface. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/api-and-interface-design/SKILL.md) | [MIT](skills/api-and-interface-design/LICENSE.txt) |
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | Review diff, lỗi logic và nguy cơ hồi quy. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/code-review-and-quality/SKILL.md) | [MIT](skills/code-review-and-quality/LICENSE.txt) |
| [debugging-and-error-recovery](skills/debugging-and-error-recovery/SKILL.md) | Lần nguyên nhân lỗi build, runtime và kết quả sai. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/debugging-and-error-recovery/SKILL.md) | [MIT](skills/debugging-and-error-recovery/LICENSE.txt) |

## Kiến trúc

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [architecture-blueprint-generator](skills/architecture-blueprint-generator/SKILL.md) | Đọc codebase để lập bản đồ module, luồng dữ liệu và phụ thuộc. | [github/awesome-copilot](https://github.com/github/awesome-copilot/blob/43a11657b19afaa96568f4736a14f80583b8f583/skills/architecture-blueprint-generator/SKILL.md) | [MIT](skills/architecture-blueprint-generator/LICENSE.txt) |
| [architecture-patterns](skills/architecture-patterns/SKILL.md) | Thiết kế ranh giới module theo Clean Architecture, Hexagonal Architecture và DDD. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/backend-development/skills/architecture-patterns/SKILL.md) | [MIT](skills/architecture-patterns/LICENSE.txt) |

## Web

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [accessibility-engineering](skills/accessibility-engineering/SKILL.md) | Rà accessibility, keyboard, focus và WCAG. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/accessibility-engineering/SKILL.md) | [MIT](skills/accessibility-engineering/LICENSE.txt) |
| [aspnet-core](skills/aspnet-core/SKILL.md) | Xây API, MVC, Razor Pages và Blazor trên ASP.NET Core. | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/aspnet-core/SKILL.md) | [Apache-2.0](skills/aspnet-core/LICENSE.txt) |
| [frontend-design](skills/frontend-design/SKILL.md) | Chọn hướng thiết kế, bố cục, bảng màu và typography. | [anthropics/skills](https://github.com/anthropics/skills/blob/6e83444ffacecd38b93d1be8381967de84a427f6/skills/frontend-design/SKILL.md) | [Apache-2.0](skills/frontend-design/LICENSE.txt) |
| [frontend-ui-engineering](skills/frontend-ui-engineering/SKILL.md) | Triển khai UI responsive, quản lý trạng thái và accessibility. | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/frontend-ui-engineering/SKILL.md) | [MIT](skills/frontend-ui-engineering/LICENSE.txt) |
| [vercel-react-best-practices](skills/vercel-react-best-practices/SKILL.md) | Tối ưu React và Next.js, từ data fetching đến render. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-best-practices/SKILL.md) | [MIT](skills/vercel-react-best-practices/UPSTREAM-README.md) |
| [webapp-testing](skills/webapp-testing/SKILL.md) | Kiểm thử luồng web và kiểm tra giao diện với Playwright. | [anthropics/skills](https://github.com/anthropics/skills/blob/6e83444ffacecd38b93d1be8381967de84a427f6/skills/webapp-testing/SKILL.md) | [Apache-2.0](skills/webapp-testing/LICENSE.txt) |

## App

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [adaptive](skills/adaptive/SKILL.md) | Thiết kế Android Jetpack Compose cho điện thoại, tablet và thiết bị gập. | [android/skills](https://github.com/android/skills/blob/7f7b21730a605d112ca9f79b6e40105ce7b670ee/jetpack-compose/adaptive/SKILL.md) | [Apache-2.0](skills/adaptive/LICENSE.txt) |
| [flutter-apply-architecture-best-practices](skills/flutter-apply-architecture-best-practices/SKILL.md) | Tổ chức lớp UI, logic và data của app Flutter. | [flutter/skills](https://github.com/flutter/skills/blob/ff6d472ee66dbed566c4500edee460c94fde0a02/skills/flutter-apply-architecture-best-practices/SKILL.md) | [BSD-3-Clause](skills/flutter-apply-architecture-best-practices/LICENSE.txt) |
| [flutter-build-responsive-layout](skills/flutter-build-responsive-layout/SKILL.md) | Xây layout Flutter thích ứng theo kích thước màn hình. | [flutter/skills](https://github.com/flutter/skills/blob/ff6d472ee66dbed566c4500edee460c94fde0a02/skills/flutter-build-responsive-layout/SKILL.md) | [BSD-3-Clause](skills/flutter-build-responsive-layout/LICENSE.txt) |
| [mobile-ios-design](skills/mobile-ios-design/SKILL.md) | Thiết kế app iOS theo Human Interface Guidelines và SwiftUI. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/ui-design/skills/mobile-ios-design/SKILL.md) | [MIT](skills/mobile-ios-design/LICENSE.txt) |
| [react-native-design](skills/react-native-design/SKILL.md) | Thiết kế giao diện đa nền tảng với React Native. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/ui-design/skills/react-native-design/SKILL.md) | [MIT](skills/react-native-design/LICENSE.txt) |
| [winui-app](skills/winui-app/SKILL.md) | Xây app Windows bằng WinUI 3 và Windows App SDK. | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/winui-app/SKILL.md) | [Apache-2.0](skills/winui-app/LICENSE.txt) |

## Game

| Skill | Khi dùng | Nguồn | Giấy phép |
| --- | --- | --- | --- |
| [game-playtest](packs/game-studio/skills/game-playtest/SKILL.md) | Chạy playtest và kiểm tra trực quan game trình duyệt. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/game-playtest/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [game-studio](packs/game-studio/skills/game-studio/SKILL.md) | Chọn công nghệ và lên kế hoạch game trình duyệt. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/game-studio/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [game-ui-frontend](packs/game-studio/skills/game-ui-frontend/SKILL.md) | Thiết kế HUD, menu và giao diện trong game. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/game-ui-frontend/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [godot-gdscript-patterns](skills/godot-gdscript-patterns/SKILL.md) | Tổ chức scene và code GDScript trong Godot. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/game-development/skills/godot-gdscript-patterns/SKILL.md) | [MIT](skills/godot-gdscript-patterns/LICENSE.txt) |
| [phaser-2d-game](packs/game-studio/skills/phaser-2d-game/SKILL.md) | Xây game 2D bằng Phaser. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/phaser-2d-game/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [react-three-fiber-game](packs/game-studio/skills/react-three-fiber-game/SKILL.md) | Xây game 3D bằng React Three Fiber. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/react-three-fiber-game/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [sprite-pipeline](packs/game-studio/skills/sprite-pipeline/SKILL.md) | Chuẩn bị sprite và sprite sheet 2D. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/sprite-pipeline/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [three-webgl-game](packs/game-studio/skills/three-webgl-game/SKILL.md) | Xây game 3D WebGL bằng Three.js. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/three-webgl-game/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [unity-ecs-patterns](skills/unity-ecs-patterns/SKILL.md) | Thiết kế hệ thống gameplay với Unity ECS. | [wshobson/agents](https://github.com/wshobson/agents/blob/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/game-development/skills/unity-ecs-patterns/SKILL.md) | [MIT](skills/unity-ecs-patterns/LICENSE.txt) |
| [unreal-blueprint-architecture](skills/unreal-blueprint-architecture/SKILL.md) | Chia trách nhiệm gameplay trong Unreal Blueprints và C++. | [adventuresincausality/game-development-constitution](https://github.com/adventuresincausality/game-development-constitution/blob/b4af3872510cdcf7a16fb7cb5c63ba5cc8d23851/skills/unreal-blueprint-architecture/SKILL.md) | [CC BY 4.0](skills/unreal-blueprint-architecture/LICENSE.txt) |
| [web-3d-asset-pipeline](packs/game-studio/skills/web-3d-asset-pipeline/SKILL.md) | Chuẩn bị và tối ưu asset 3D cho web. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/web-3d-asset-pipeline/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |
| [web-game-foundations](packs/game-studio/skills/web-game-foundations/SKILL.md) | Thiết kế gameplay loop, trạng thái và kiến trúc runtime. | [openai/plugins](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/game-studio/skills/web-game-foundations/SKILL.md) | [MIT](packs/game-studio/UPSTREAM-PLUGIN.json) |

Các link nguồn trỏ đến đúng commit được lưu trong repo. File hướng dẫn và tài liệu tham chiếu giữ nguyên nội dung từ upstream.

Skill Unreal đến từ *The Game Development Constitution* của Sontlux Sukhavachana. Nội dung được giữ nguyên theo [CC BY 4.0](skills/unreal-blueprint-architecture/LICENSE.txt).

## Dùng trong Codex

Đặt toàn bộ thư mục của một skill vào `~/.agents/skills/` để dùng trên máy, hoặc vào `.agents/skills/` của dự án để dùng riêng. Với Game Studio, giữ nguyên cả thư mục `packs/game-studio` khi liên kết vào thư mục skill để các tài liệu dùng chung vẫn có đường dẫn hợp lệ. Manifest gốc được lưu dưới tên `UPSTREAM-PLUGIN.json` để Codex nhận các thư mục này như skill local.

Ví dụ, gửi `Dùng $architecture-blueprint-generator để vẽ sơ đồ kiến trúc và luồng dữ liệu của repo này` hoặc `Dùng $phaser-2d-game để tạo prototype game riêng`.
