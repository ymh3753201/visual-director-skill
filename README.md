

# Visual Director Skill

中文社交图文视觉导演 Skill。它帮助 Codex 或 Claude Code 把一个选题、一段草稿、一张截图、一个产品图、PPT 内容或已有页面，变成可发布、可复用、可演示的专业图文方案。

它不是普通文案模板，而是一个“视觉导演工作流”：先判断内容任务，再自动匹配视觉风格，然后规划页面结构、统一视觉母版、每页图像提示词、发布文案和自检清单。

## 核心能力

- 支持小红书、抖音、快手、B 站、公众号、知识卡片、课程卡片、商品卡片等热门自媒体和内容平台。
- 内置 32 套视觉风格 / 图像提示词模板。
- 根据选题关键词、内容类型、传播目标、读者情绪和平台画幅，自动匹配主风格与辅助风格。
- 如果用户提供已有页面或参考图，可以审查页面风格问题，例如是否像 PPT、是否文字太小、是否模板感太强。
- 支持 3:4、9:16、16:9、1:1、公众号横版封面等常见画幅。
- 支持从“轻量方案”升级到“提示词包”或“最终图片交付”。
- 支持把案例包装成适合自媒体展示的 Before / After 演示。

> 说明：更准确的说法是“自动匹配风格，并能审查/点评已有页面的风格问题”。如果说“自动批评风格”，容易让人误解成只会挑错。

## 支持的平台和画幅

| 平台 / 场景 | 推荐画幅 | 适合输出 |
| --- | --- | --- |
| 小红书图文 | 1080x1440，3:4 | 多页图文、封面、教程、观点、种草 |
| 抖音 / 快手图文 | 1080x1920，9:16 | 图文视频、竖版封面、强标题视觉 |
| 视频封面 / 口播封面 | 1080x1920，9:16 | 人物口播、知识视频、短视频封面 |
| B 站封面 / 课程横版页 | 1920x1080，16:9 | 视频封面、直播课、课程插页、横版演示 |
| 公众号封面 | 900x383 或 2.35:1 | 横版封面、文章头图 |
| 知识卡片 / 朋友圈 | 1080x1080，1:1 | 单点观点、清单、知识卡 |
| 电商详情头图 | 1080x1440 或 1080x1350 | 产品卖点、商品卡片、详情页头图 |

## 32 套内置风格

当前仓库内置 32 套风格，其中包括“文化旅行 / 文学漫游风”，用于永州柳宗元这类历史人文和文旅选题。

部分风格示例：

- 深色科技杂志风：适合 AI、Agent、Vibe Coding、技术观点。
- Notion 高级卡片风：适合教程、工具清单、工作流。
- 高级商业提案风：适合企业服务、产业方案、商业增长。
- 口播视频封面风：适合抖音、快手、视频号封面。
- 16:9 横版演示页风：适合 B 站封面、课程页、直播课插页。
- 文化旅行 / 文学漫游风：适合城市文旅、历史人文、古文名篇、文学现场。

完整风格库见：

```text
plugins/visual-director/skills/visual-director/docs/style_system.md
plugins/visual-director/skills/visual-director/templates/image_prompt_template.md
```

## 真实案例

### 案例 1：一句文旅选题生成小红书图文

输入只有一句：

```text
在永州感受柳宗元写的千古名篇
```

Skill 会自动判断：

- 内容类型：文化旅行 + 故事型 + 情绪共鸣 + 轻知识科普。
- 平台画幅：小红书 1080x1440，3:4。
- 推荐风格：文化旅行 / 文学漫游风。
- 辅助风格：城市生活编辑风 + 高级白底杂志风 + 情绪共鸣 / 夜间独白风。
- 页面结构：封面、背景、文学价值、名篇现场、慢走路线、拍摄建议、金句总结、结尾引导。

示例图（README 使用压缩缩略图；完整 PNG 在同一案例目录中）：

<p align="center">
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-01.jpg" alt="永州柳宗元图文 Page 01" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-02.jpg" alt="永州柳宗元图文 Page 02" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-03.jpg" alt="永州柳宗元图文 Page 03" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-04.jpg" alt="永州柳宗元图文 Page 04" width="24%" />
</p>

<p align="center">
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-05.jpg" alt="永州柳宗元图文 Page 05" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-06.jpg" alt="永州柳宗元图文 Page 06" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-07.jpg" alt="永州柳宗元图文 Page 07" width="24%" />
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/yongzhou-liuzongyuan/thumbs/page-08.jpg" alt="永州柳宗元图文 Page 08" width="24%" />
</p>

完整方案见：

```text
plugins/visual-director/skills/visual-director/examples/example_output_yongzhou_liuzongyuan_plan.md
```

### 案例 2：一句防晒选题生成抖音竖版图文

输入只有一句：

```text
盛夏高温防晒刚需
```

Skill 会自动判断：

- 内容类型：教程型 + 清单型 + 痛点提醒型。
- 平台画幅：抖音图文 1080x1920，9:16。
- 推荐风格：封面用反差冲击封面风，内页用高级工具清单风。
- 辅助风格：红绿对错对比风 + 课程讲义 / 高级黑板风。
- 页面结构：封面、痛点、误区、选择方法、场景操作、随身清单、总结公式、评论引导。
- 内容边界：不绑定具体产品，不做夸张医疗承诺，防晒建议采用常识化表达，并参考 FDA 和 AAD 的公开防晒说明。

示例总览：

<p align="center">
  <img src="./plugins/visual-director/skills/visual-director/assets/examples/douyin-sunscreen-20260630/contact-sheet.png" alt="抖音盛夏防晒图文 8 页总览" width="100%" />
</p>

完整方案见：

```text
plugins/visual-director/skills/visual-director/examples/example_output_douyin_sunscreen_plan.md
```

## 适合场景

- 小红书 3:4 多页图文。
- 抖音 / 快手 9:16 图文或视频封面。
- B 站封面、课程封面、直播课 16:9 横版演示页。
- 公众号封面、知识卡片、课程卡片、商品卡片。
- 把普通草稿、截图、PPT、产品图改成更高级的社交图文。
- 给粉丝演示 AI 工作流，输出 Before / After 案例和口播脚本。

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

## 快速试用

```text
用 $visual-director，把“在永州感受柳宗元写的千古名篇”做成一套小红书图文。先给我风格判断、8 页结构、统一视觉母版和每页提示词。
```

```text
用 $visual-director，把“为什么你的 AI 图文总像 PPT”做成一个 Before / After 演示案例。我要发自媒体视频，输出 8 页图文结构、每页提示词、30 秒口播和评论区领取引导。
```

```text
用 $visual-director，把这个主题同时适配成小红书 3:4 图文、抖音 9:16 视频封面、1:1 知识卡片。
```

## 安装与部署

这个仓库按“开源分享 + 主流 AI Agent 工具可用”的方式组织：外层是 Codex plugin，内层是标准 skill 文件夹。对普通使用者来说，推荐按自己使用的工具选择一种安装方式。

| 使用工具 | 推荐方式 | 适合谁 |
| --- | --- | --- |
| Codex | Codex plugin 安装 | 想直接在 Codex 里用 `$visual-director` 的用户 |
| Claude Code | 复制到 `.claude/skills` | 想在 Claude Code 里调用这个 skill 的用户 |
| 其他 Agent 工具 | 复制完整 `visual-director` skill 文件夹 | 支持本地 Agent Skill / 自定义指令目录的工具 |
| 二次开发 | GitHub fork / clone | 想改风格、改模板、加案例的人 |

重要说明：不要只复制 `SKILL.md`。这个 skill 依赖 `docs/`、`templates/`、`examples/`、`assets/` 等文件夹，只复制一个文件会导致风格库、提示词模板和案例丢失。

下面命令使用 `rsync -a --delete`，意思是“完整同步文件夹，并删除旧版本残留文件”。如果你手动改过目标目录，请先备份再执行。

### Codex 推荐安装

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
rsync -a --delete visual-director-skill/plugins/visual-director/skills/visual-director/ ~/.agents/skills/visual-director/
```

旧版 Codex 如果仍使用 `~/.codex/skills`，可以复制到：

```bash
mkdir -p ~/.codex/skills
rsync -a --delete visual-director-skill/plugins/visual-director/skills/visual-director/ ~/.codex/skills/visual-director/
```

### Claude Code 安装

用户级安装：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p ~/.claude/skills
rsync -a --delete visual-director-skill/plugins/visual-director/skills/visual-director/ ~/.claude/skills/visual-director/
```

项目级安装：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p .claude/skills
rsync -a --delete visual-director-skill/plugins/visual-director/skills/visual-director/ .claude/skills/visual-director/
```

安装后开启新会话，输入：

```text
用 visual-director，帮我把这个主题做成 8 页小红书图文方案。先给方案摘要和待确认点，不要直接出图。
```

### 通用 Agent Skill 安装

如果你使用的是其他支持“本地 skill / 自定义工具说明”的 AI Agent 工具，可以复制完整 skill 文件夹：

```bash
git clone https://github.com/ymh3753201/visual-director-skill.git
mkdir -p ~/your-agent-skills/visual-director
rsync -a --delete visual-director-skill/plugins/visual-director/skills/visual-director/ ~/your-agent-skills/visual-director/
```

复制后确认目标目录里至少包含：

```text
visual-director/
├── SKILL.md
├── docs/
├── templates/
├── examples/
└── assets/
```

### 升级更新

如果已经安装过，推荐先更新仓库，再重新复制完整 skill 文件夹：

```bash
cd visual-director-skill
git pull
# 根据安装时选择的目标路径替换 ~/.agents/skills/ 或 ~/.claude/skills/
rsync -a --delete plugins/visual-director/skills/visual-director/ ~/.agents/skills/visual-director/
```

更新后建议打开一个新的 Codex / Claude Code 会话，让工具重新读取 skill 内容。

### 二次开发

如果你要基于这个 skill 做自己的版本，建议 fork 本仓库后修改：

- `SKILL.md`：主流程和触发规则。
- `docs/style_system.md`：风格库、关键词匹配、平台判断。
- `templates/image_prompt_template.md`：每套风格对应的图像提示词模板。
- `examples/`：案例说明和示范输出。
- `assets/examples/`：案例图片素材。

修改后先跑本地校验，再提交到自己的 GitHub 仓库：

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py plugins/visual-director/skills/visual-director
python3 /path/to/plugin-creator/scripts/validate_plugin.py plugins/visual-director
```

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

## 维护

本仓库采用 MIT License。

本地校验：

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py plugins/visual-director/skills/visual-director
python3 /path/to/plugin-creator/scripts/validate_plugin.py plugins/visual-director
```
