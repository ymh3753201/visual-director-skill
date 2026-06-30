# Visual Director Skill

中文社交图文视觉导演 Skill。它帮助 Codex 或 Claude Code 把选题、草稿、截图、产品图、PPT 内容或已有页面，变成可发布、可复用、可演示的图文方案。

它不是普通文案模板，重点是：内容定位、风格判断、页面结构、统一视觉母版、图像提示词、页面审查、发布文案和 Before / After 演示包装。

## 适合场景

- 小红书 3:4 图文。
- 抖音 / 快手 9:16 图文或视频封面。
- B 站封面、课程封面、直播课 16:9 横版演示页。
- 公众号封面、知识卡片、课程卡片、商品卡片。
- 把普通草稿、截图、PPT、产品图改成更高级的社交图文。
- 给粉丝演示 AI 工作流，输出 Before / After 案例和口播脚本。

## 仓库结构

```text
visual-director-skill/
├── .agents/plugins/marketplace.json
├── plugins/visual-director/
│   ├── .codex-plugin/plugin.json
│   └── skills/visual-director/
│       ├── SKILL.md
│       ├── docs/
│       ├── templates/
│       ├── examples/
│       └── assets/
├── LICENSE
└── README.md
```

## Codex 安装

推荐使用 Codex plugin 方式安装：

```bash
codex plugin marketplace add ymh3753201/visual-director-skill
codex plugin add visual-director@visual-director-skill
```

安装后打开一个新线程，输入：

```text
用 $visual-director，把“普通人怎么用 AI 提升副业效率”规划成一套小红书图文。先不要出图，给我结构、风格、每页提示词和发布文案。
```

如果你的 Codex 暂时不能安装 plugin，也可以直接复制 skill 目录：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p ~/.agents/skills
cp -R visual-director-skill/plugins/visual-director/skills/visual-director ~/.agents/skills/visual-director
```

旧版 Codex 如果仍使用 `~/.codex/skills`，可以复制到：

```bash
mkdir -p ~/.codex/skills
cp -R visual-director-skill/plugins/visual-director/skills/visual-director ~/.codex/skills/visual-director
```

## Claude Code 安装

用户级安装：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p ~/.claude/skills
cp -R visual-director-skill/plugins/visual-director/skills/visual-director ~/.claude/skills/visual-director
```

项目级安装：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p .claude/skills
cp -R visual-director-skill/plugins/visual-director/skills/visual-director .claude/skills/visual-director
```

安装后开启新会话，输入：

```text
用 visual-director，帮我把这个主题做成 8 页小红书图文方案。先给方案摘要和待确认点，不要直接出图。
```

## 快速试用

```text
用 $visual-director，把“为什么你的 AI 图文总像 PPT”做成一个 Before / After 演示案例。我要发自媒体视频，输出 8 页图文结构、每页提示词、30 秒口播和评论区领取引导。
```

```text
用 $visual-director，给我一套可复制到即梦或豆包的 8 页图像提示词包。
```

```text
用 $visual-director，把这个主题同时适配成小红书 3:4 图文、抖音 9:16 视频封面、1:1 知识卡片。
```

## 它会输出什么

Skill 会先判断用户真正需要哪种交付：

| 模式 | 适合场景 | 交付物 |
| --- | --- | --- |
| 快速诊断 | 改封面、改排版 | 问题诊断 + 修改建议 |
| 轻量图文规划 | 先看方案、录演示、粉丝试用 | 结构 + 风格 + 母版 + 文案 |
| 提示词包 | 拿去即梦、豆包、MJ、DALL-E 等工具生成 | 每页 prompt + 负面提示词 |
| 图片交付 | 明确要生成最终图片 | 视觉确认图 + 整套图片 |
| 发布包装 | 已有图，只缺发布文案 | 标题 + 正文 + 标签 + 评论 |
| 演示案例包装 | 做自媒体视频、展示给粉丝 | Before / After + 口播脚本 |

如果你没有明确说“出图”，它会优先给方案或提示词包，不会强行生成图片。

如果你明确说“生成图片”“开始出图”“直接生成最终图”，它会先做 1 张视觉确认图，确认后再批量生成整套图片。

## 示例图

<p align="center">
  <img src="./plugins/visual-director/skills/visual-director/assets/covers/cover-vibe-coding.png" alt="Vibe Coding 封面示例" width="30%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/covers/cover-yiwu-ai.png" alt="AI 商业封面示例" width="30%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/covers/cover-phone-dashboard.png" alt="手机信息仪表盘封面示例" width="30%" />
</p>

## 维护

本仓库采用 MIT License。

本地校验：

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py plugins/visual-director/skills/visual-director
python3 /path/to/plugin-creator/scripts/validate_plugin.py plugins/visual-director
```
