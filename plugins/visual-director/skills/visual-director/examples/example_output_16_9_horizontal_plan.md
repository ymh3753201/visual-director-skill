# 示例输出：16:9 横版演示页

## 原始输入

```text
用 Visual Director Skill，把“如何使用 Visual Director Skill”做成 16:9 横版演示页，适合放到 B 站视频或直播课里。先给方案摘要和提示词，不要直接出图。
```

## 交付模式判断

本次使用：轻量图文规划 + 提示词包。

原因：

- 用户明确要求 16:9 横版。
- 使用场景是 B 站视频或直播课，不是小红书竖版。
- 用户明确说“不要直接出图”，所以不进入图片交付模式。

## 方案摘要与待确认点

- 推荐平台 / 画幅：B 站视频插页 / 直播课演示页，1920x1080px，strict 16:9 landscape canvas。
- 推荐页数：5 页横版演示页。
- 推荐主风格：16:9 横版演示页风。
- 推荐辅助风格：软件界面 UI 风 + Before / After 作品集风。
- 推荐结构：封面、痛点、流程、案例、引导。
- 需要确认：
  1. 是否只做横版，不再同步小红书 3:4？
  2. 是否使用深色科技工具感？
  3. 是否需要把页面做成视频章节图？
  4. 是否继续生成完整逐页提示词？

## 统一视觉母版

- 画布：1920x1080px，strict 16:9 landscape canvas。
- 安全边距：左右 120px，上下 90px。
- 网格：12 列网格，8px spacing system。
- 标题区：左侧 38%-42%，标题最多 2 行。
- 主视觉区：右侧 48%-52%，展示软件界面、流程图或结果卡片。
- 正文区：1-3 个短模块，不写长段落。
- 色彩：近黑背景、暖白文字、银灰辅助文字、荧光绿强调。
- 字体：中文粗黑体标题，正文使用中等字重无衬线，英文注释用 Inter。

母版锁定前缀：

```text
Series visual master lock: create one page of the same Visual Director Skill horizontal social visual series, 1920x1080px, strict 16:9 landscape canvas, no portrait, no square, no crop, no extra border. Keep identical safe margins, typography system, color tokens, card radius, line weight, and icon style across all horizontal pages. Use a 12-column grid and 8px spacing system. Keep title-safe zones clean and high contrast. This page belongs to the same horizontal visual series; only the main visual and information structure may change.
```

## 横版结构

| 页码 | 页面任务 | 标题 | 构图方式 |
| --- | --- | --- | --- |
| 01 | 封面 | 这个 Skill，不只是写文案 | 左标题，右侧软件界面和输出卡片 |
| 02 | 痛点 | 为什么你的 AI 图文像 PPT？ | 左侧痛点标题，右侧 Before / After 对比 |
| 03 | 流程 | 它会先判断，再生成 | 横向流程图：主题、受众、风格、页面、提示词 |
| 04 | 案例 | 一句话输入，得到 5 类结果 | 右侧结果卡片：结构、母版、提示词、文案、检查 |
| 05 | 引导 | 想要这个 Skill？ | 大标题 + 评论关键词 + 3 个使用场景 |

## Page 01 提示词

```text
Series visual master lock: create one page of the same Visual Director Skill horizontal social visual series, 1920x1080px, strict 16:9 landscape canvas, no portrait, no square, no crop, no extra border. Keep identical safe margins, typography system, color tokens, card radius, line weight, and icon style across all horizontal pages. Use a 12-column grid and 8px spacing system. Keep title-safe zones clean and high contrast. This page belongs to the same horizontal visual series; only the main visual and information structure may change.

生成一张 1920x1080px、strict 16:9 landscape 的横版演示封面，主题是「如何使用 Visual Director Skill」。左侧 40% 放大标题「这个 Skill，不只是写文案」，副标题为「它会判断内容、选择风格、拆页面、写提示词」。右侧 50% 展示抽象软件界面和 5 张输出结果卡片。近黑背景，暖白标题，荧光绿强调 Skill 和关键连线。整体像 B 站视频封面和高端课程插页，不像普通 PPT。
负面：竖图、方图、裁切、普通 PPT 感、密集 bullet、左右平均呆板分栏、文字太小、缺少主视觉。
```

## 自检

- [x] 已明确 16:9 横版画幅。
- [x] 已使用 `1920x1080px, strict 16:9 landscape canvas`。
- [x] 负面提示词没有写 `no landscape`。
- [x] 已写 `no portrait, no square, no crop`。
- [x] 已避免普通 PPT 感。
