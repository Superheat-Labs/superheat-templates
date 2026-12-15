[English](./README.md) | [简体中文](./README.zh-CN.md)

# Superheat™ 模板库

品牌标准的模板、设计系统和 AI 智能体技能,用于制作 **Superheat 融资路演 PPT、销售 PPT 和白皮书**,让团队里的任何人都能做出符合品牌的文档,而不用从空白页开始(仓库 `Superheat-Labs/superheat-templates`)。

本仓库不托管、不部署任何服务。每个模板都是一个自包含的 HTML 文件:复制、填写、在 Chrome 中打开、打印成 PDF。可以手动完成,也可以让 **Claude Code** 或 **Codex** 帮你生成(见[配合 AI 智能体使用](#配合-ai-智能体使用))。

> 加热器只是商品,**呈现方式**不该是。每一份 Superheat 的 PPT 和白皮书都应看起来出自同一体系:同样的橙色、同样的 Geist 标题、同样的 DM Mono 数字、同样的像素风格。

## 开发流程

只有一个分支:`main`。从 `main` 拉分支,向 `main` 提 PR。没有 CI、没有构建步骤、也没有部署;改动在 Chrome 中目测检查(见 [Testing a change](./CONTRIBUTING.md#testing-a-change))。

品牌 CSS 有意放在两处:标准版在 `design-system/superheat-*.css`,内联版在 `templates/*/template.html`。任何 CSS 改动都要在同一个提交里同时改两处。完整规则见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 技术栈

- 纯 HTML 和 CSS,无依赖、无构建步骤
- PPT 模板里有一小段原生 JS(翻页、主题同步、页码、进度条)
- Google Fonts:Geist、DM Mono、Press Start 2P
- 用 Chrome 的打印对话框导出 PDF
- Claude Code 技能(`skills/`)和通用的智能体操作手册(`AGENTS.md`)

## 系统设计

```mermaid
flowchart LR
  Author["团队成员"]
  Agent["Claude Code 或 Codex"]
  subgraph Repo["superheat-templates"]
    Rules["AGENTS.md, CLAUDE.md<br/>skills/"]
    Tpl["templates/*/template.html"]
  end
  Doc["填写好的 HTML PPT 或白皮书"]
  Chrome["Chrome"]
  Fonts["Google Fonts"]
  PDF["PDF"]
  Workspace["superheat-workspace<br/>参考 PPT 和 memo"]

  Author -->|提需求| Agent
  Author -->|手动复制| Tpl
  Agent -->|读取| Rules
  Agent -->|复制并填写| Tpl
  Tpl --> Doc
  Doc -->|打开| Chrome
  Chrome -->|加载字体| Fonts
  Chrome -->|打印| PDF
  Rules -.->|风格参考| Workspace
```

- 作者向智能体提出需求;智能体按 `AGENTS.md` 或对应技能操作,复制模板,填完所有 `[[占位符]]`,交回一个 HTML 文件。
- 或者作者手动复制模板并填写。
- 成品在 Chrome 中打开,从 Google Fonts 加载三种字体,打印成 `1280×720` 横向 PDF(PPT)或 US-Letter 纵向 PDF(白皮书)。

## 依赖关系

```mermaid
flowchart TD
  subgraph Agents["智能体层"]
    Claude["CLAUDE.md"]
    AgentsMd["AGENTS.md"]
    SkDeck["skills/superheat-pitch-deck"]
    SkPaper["skills/superheat-whitepaper"]
  end
  subgraph Brand["design-system/"]
    Tokens["superheat-tokens.css"]
    DeckCss["superheat-deck.css"]
    PaperCss["superheat-whitepaper.css"]
    Bible["README.md 品牌手册"]
  end
  Components["components/README.md"]
  DeckTpl["templates/pitch-deck"]
  PaperTpl["templates/whitepaper"]
  Fonts["Google Fonts"]

  Claude --> AgentsMd
  AgentsMd --> SkDeck
  AgentsMd --> SkPaper
  SkDeck --> DeckTpl
  SkPaper --> PaperTpl
  SkDeck --> Bible
  SkPaper --> Bible
  SkDeck --> Components
  SkPaper --> Components
  DeckCss --> Tokens
  PaperCss --> Tokens
  Tokens -.->|内联到| DeckTpl
  DeckCss -.->|内联到| DeckTpl
  Tokens -.->|内联到| PaperTpl
  PaperCss -.->|内联到| PaperTpl
  Tokens --> Fonts
```

虚线表示手动保持同步的副本,不是 import。没有其他 Superheat 仓库依赖本仓库;技能通过把 `skills/` 复制到其他项目的 `.claude/skills/` 来使用。

## 可以做什么

| 模板                                               | 输出                       | 技能                   |
| -------------------------------------------------- | -------------------------- | ---------------------- |
| [`templates/pitch-deck/`](./templates/pitch-deck/) | 16:9 幻灯片,横向 PDF      | `superheat-pitch-deck` |
| [`templates/whitepaper/`](./templates/whitepaper/) | US-Letter 页面,纵向 PDF   | `superheat-whitepaper` |

## 配合 AI 智能体使用

在 **Claude Code** 或 **Codex** 中打开本仓库,然后说:

> “用这份 memo 做一个 Superheat 路演 PPT。” · “写一份关于 X 的 Superheat 白皮书。”

智能体会自动读取规则(`CLAUDE.md` / [`AGENTS.md`](./AGENTS.md)),复制对应模板,填充内容,并交回可直接打印成 PDF 的 HTML 文件。无需任何配置。

想在其他项目的 Claude Code 里使用这些技能,安装一次即可(按项目安装和软链接方式见 [skills/README.md](./skills/README.md)):

```bash
cp -r superheat-templates/skills/*  ~/.claude/skills/
```

**手动制作:** 复制 [`templates/pitch-deck/template.html`](./templates/pitch-deck/) 或 [`templates/whitepaper/template.html`](./templates/whitepaper/),替换其中的 `[[占位符]]`,在 Chrome 中打开,打印成 PDF。

## 品牌速览

- **颜色:** 唯一强调色 Superheat 橙 `#FF5500`,配黑/白底。绝不使用第二种颜色。
- **字体:** **Geist**(标题和正文,字重 400/300)、**DM Mono**(所有数字和数据)、**Press Start 2P**(像素风小标题和标签)。
- **手法:** 标题用两种颜色表达重点:铺垫用黑色,落点用 `<span class="a">橙色</span>`。数字一律用等宽字体。每页只留一个橙色亮点。
- **语气:** 用论断而非标签;数字优先;始终保留诚实的注脚。

完整规则见 [design-system/README.md](./design-system/README.md)。

## 项目结构

```text
superheat-templates/
├── design-system/               # 品牌规范:颜色、字体、组件、语气、标准 CSS
│   ├── README.md                # 品牌手册(从这里开始)
│   ├── superheat-tokens.css     # 颜色、字体族、reset
│   ├── superheat-deck.css       # 16:9 PPT 布局和组件
│   └── superheat-whitepaper.css # Letter 页面布局和组件
├── templates/                   # 复制即用的起点(自包含 HTML)
│   ├── pitch-deck/              # template.html 和说明
│   └── whitepaper/              # template.html 和说明
├── components/                  # 每种区块的可复制粘贴代码
├── skills/                      # Claude Code 技能:superheat-pitch-deck、superheat-whitepaper
├── examples/                    # 指向标准参考 PPT 和白皮书的说明
├── AGENTS.md                    # 智能体操作手册(任意工具):工作流和品牌规则
├── CLAUDE.md                    # Claude Code 专用说明(其余遵循 AGENTS.md)
└── CONTRIBUTING.md              # 如何修改品牌规则并保持一致
```

## 文档

| 文件                                                               | 内容                                         |
| ------------------------------------------------------------------ | -------------------------------------------- |
| [design-system/README.md](./design-system/README.md)               | 品牌手册:颜色 token、字体、文档类型、节奏、语气。 |
| [components/README.md](./components/README.md)                     | PPT 和白皮书每种区块的可复制代码。           |
| [templates/pitch-deck/README.md](./templates/pitch-deck/README.md) | PPT 快速上手、幻灯片目录、主题、注意事项。   |
| [templates/whitepaper/README.md](./templates/whitepaper/README.md) | 白皮书快速上手、页面和区块目录、注意事项。   |
| [skills/README.md](./skills/README.md)                             | 两个 Claude Code 技能的安装和使用。          |
| [examples/README.md](./examples/README.md)                         | 参考 PPT 和 memo 的位置以及值得学习的地方。  |
| [AGENTS.md](./AGENTS.md)                                           | 智能体工作流、品牌规则、区块目录、交付前检查。 |
| [CLAUDE.md](./CLAUDE.md)                                           | Claude Code 说明。                           |
| [CONTRIBUTING.md](./CONTRIBUTING.md)                               | 修改品牌、添加组件、检查改动。               |

## 环境要求

- Chrome(字体、版式和打印 PDF 都以它为准)。
- 可选:Claude Code 或 Codex,让智能体帮你生成文档。

## 安装

把本仓库克隆到你写文档的项目旁边:技能会在附近(通常是同级目录)查找 `superheat-templates`,找不到时会询问路径。没有需要安装的包,也没有环境变量。

## 开发

- 在 `design-system/superheat-*.css` 中修改品牌规则,再把改动的规则原样复制到对应 `templates/*/template.html` 的 `<style>` 中。
- 修改 token(颜色、字体)时,同时更新 `design-system/README.md` 中的 token 表和 `components/README.md` 中的代码片段。
- 新组件:CSS 放进设计系统,内联到模板并加上带 `[[占位符]]` 的示例区块,在 `components/README.md` 加一条,并在模板 README 的目录表中加一行。

## 质量检查

没有自动检查。合并前:

- 在 Chrome 中打开改过的模板:字体正常加载、版式不乱、PPT 主题能切换。
- 打印成 PDF 并**开启背景图形**:PPT 为横向 `1280×720`,白皮书为纵向 Letter 且分页正确。
- 与参考 PPT 和 memo 对比,确认没有走样。

## 导出 PDF

两个模板都能在 Chrome 中零配置打印(`Ctrl/Cmd-P` → **另存为 PDF**、**开启背景图形**、**边距设为无**):

- **PPT:** 布局选**横向**,若有选项选纸张 `1280×720`。屏幕上用 ← → 和空格翻页。
- **白皮书:** 布局选**纵向**,纸张选 **Letter (8.5×11)**。

## 常用命令

| 命令                                                     | 说明                             |
| -------------------------------------------------------- | -------------------------------- |
| `cp templates/pitch-deck/template.html ../my-deck.html`  | 从模板新建一份 PPT。             |
| `cp templates/whitepaper/template.html ../my-paper.html` | 从模板新建一份白皮书。           |
| `cp -r skills/* ~/.claude/skills/`                       | 为 Claude Code 安装两个技能。    |
| `grep -n '\[\[' my-deck.html`                            | 查找还没填写的占位符。           |

## 注意事项

- 在各自的项目里制作文档,不要放在本仓库:`scratch/` 和 `drafts/` 已被 git 忽略,正是为此。
- 不要把模板改成引用外部 CSS、不要添加依赖、不要修改模板的 `<script>`;自包含的单文件正是重点。
- 参考 PPT 和 memo 位于私有仓库 `superheat-workspace` 的 `market-research/` 下(见 [examples/README.md](./examples/README.md))。
- 修改品牌基础(颜色、三种字体、核心字体手法)需要批准,并在一个提交里全部改完。
