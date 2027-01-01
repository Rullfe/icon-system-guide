---
name: icon-system-guide
display_name: "图标系统规范"
description: "为网站、Web 应用、移动端或后台界面选定并落地一套统一的图标系统。当需要为 UI 挑选图标库、在界面中插入功能图标、评审或替换现有图标（Emoji/Unicode/手写 SVG）、在 AGENTS.md 或项目规则中写入图标约束时使用。覆盖图标库选型（Lucide/Phosphor/Heroicons/Tabler/Remix/Radix/Bootstrap/Iconoir 及大厂系统）、禁用项、一致性规范与可复用的规则模板。"
---

# 图标系统规范

## 核心原则

界面图标必须来自**同一套成熟图标库**，全站/全端只选一套，不混用。问题的本质不是 SVG 格式，而是缺少统一的图标设计系统：成熟库在同一网格、统一线宽、统一圆角、统一视觉大小下绘制；临时手写或生成的图标往往线宽不一、圆角不同、比例混乱、重心不稳。

## 三条硬禁令

在任何界面代码中，禁止以下做法作为功能图标：

1. **直接使用 Emoji**（🏠 🔍 🔔 🛒 ❤️ 等）——观感像临时 Demo，跨平台字形不一致。
2. **用 Unicode 字符代替图标**（→ ✓ ✕ ★ ● 等）——不同系统和字体下显示效果可能完全不同。
3. **临时手写/生成 SVG 图标**——每个图标都像来自不同设计师，单独看能用，放在一起就很丑。

例外：Emoji/Unicode 可用于纯文案表情表达，但不得承担功能图标角色；品牌 Logo 优先用 Simple Icons 或官方素材，不走上述禁令。

## 执行流程

### 1. 判断项目类型，只选一套图标库

先确定产品形态，从下表中选**恰好一套**；拿不准时，默认先用 **Lucide**。完整目录（含大厂开放系统与图标检索网站）见 [references/icon-libraries.md](references/icon-libraries.md)。

| 项目类型 | 首选图标库 |
| --- | --- |
| 智能应用 / SaaS / 通用工具 | Lucide |
| 年轻 C 端 / 创意产品 / PPT | Phosphor |
| 极简网页 / Tailwind 官网 | Heroicons |
| 后台 / 数据 / 工具系统 | Tabler Icons |
| 国内互联网 / 移动端 | Remix Icon |
| 设置面板 / 组件小尺寸场景 | Radix Icons |
| 传统企业站 / 快速开发 | Bootstrap Icons |
| React / Vue / Flutter 现代界面 | Iconoir |
| Android / 功能型应用 | Material Symbols |
| 桌面端 / 企业软件 | Fluent UI Icons |
| 企业后台 / 数据平台 | Carbon Icons |
| 国内 React 中后台 | Ant Design Icons |

选型规则：搜索找图标可以跨库，**正式使用不要跨库**；参考同类型大厂的图标体系，不要在一个项目里混用两套及以上风格。

### 2. 遵守一致性规范

落地所选库时保持统一：

- **网格 Grid**：基于同一基础网格（常用 24px）。
- **线宽 Stroke**：全站统一线宽（常用 2px）。
- **圆角 Corner**：统一圆角半径（常用 4px）。
- **视觉大小 Optical Size**：图标视觉重心与平衡一致，不按框像素机械对齐。
- 尺寸、线宽、间距在项目内统一配置（如统一的 Icon 组件封装）。

### 3. 把规则写进项目默认约束文件

不要每次对话重新提醒。将图标规则写入项目的 `AGENTS.md`（或 PROJECT RULES / 项目规范文件），约束后续所有界面代码的生成与修改。可直接复用 [references/agents-md-template.md](references/agents-md-template.md) 中的规则块与选型提示词模板。

## 评审与替换现有图标

遇到已有界面时，逐项检查：

- 是否出现 Emoji、Unicode 字符、手写 SVG 充当功能图标 → 替换为选定库中的对应图标。
- 是否混用了两套及以上图标库 → 收敛到一套，其余用同库近义图标替换。
- 找不到对应图标时，**在同库中选近义图标**，不要引入新库或自绘 SVG。

## 参考资源

- [references/icon-libraries.md](references/icon-libraries.md)：8 套通用图标库、7 套大厂开放图标系统、6 个图标检索网站的用途与适用场景。
- [references/agents-md-template.md](references/agents-md-template.md)：可粘贴进 AGENTS.md 的 ICON SYSTEM 规则块，以及按项目类型单选图标库的提示词模板。

## 配套素材（assets/）

原始讲解图已随技能一并保存，便于对照查阅：

- `assets/01-emoji-vs-unified-system.webp`：Emoji 图标 vs 统一图标系统对比
- `assets/02-three-common-problems.webp`：三种常见凑图标做法（Emoji / Unicode / 手写 SVG）
- `assets/03-no-icon-system.webp`：问题本质是缺少图标设计系统
- `assets/04-general-icon-libraries.webp`：8 套通用图标库选型
- `assets/05-big-tech-systems.webp`：7 套大厂开放图标系统
- `assets/06-icon-websites.webp`：6 个图标检索网站
- `assets/07-choose-by-project-type.webp`：按项目类型单选图标库的提示词示例
- `assets/08-rules-in-project-file.webp`：将图标规则写入项目约束文件
