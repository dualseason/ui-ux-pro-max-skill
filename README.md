# UI/UX Pro Max Skill：安装与使用（Claude / Codex / Gemini）

> 项目：`nextlevelbuilder/ui-ux-pro-max-skill`  
> 目标：把 UI/UX 设计智能（风格/配色/字体/UX 规则/图表/多栈指南）接入到你的 AI 助手里。

---

## 0) 前置条件

### 必需
- **Python 3.x**（用于运行 `search.py` 搜索/设计系统生成脚本）
- （可选）**Node.js + npm**（用于使用官方 CLI：`uipro-cli`）

### Windows 快速安装
```powershell
# Python
winget install Python.Python.3.12

# Node.js (可选，用 uipro-cli 才需要)
winget install OpenJS.NodeJS.LTS
```

验证：
```powershell
python --version
node --version
npm --version
```

---

## 1) 安装方式 A（推荐）：使用 `uipro-cli`（项目级，一次生成 Claude/Codex/Gemini 等配置）

这种方式会把 skill 文件安装到**当前项目目录**（不是全局）。适合：你希望每个项目携带自己的 skill 配置。

```powershell
# 全局安装 CLI
npm install -g uipro-cli

# 进入你的项目根目录
cd D:\path\to\your-project

# 一次性安装到所有支持的助手配置目录
uipro init --ai all
```

只安装到指定助手：
```powershell
uipro init --ai claude
uipro init --ai codex
uipro init --ai gemini
```

---

## 2) 安装方式 B：全局安装（更适合 Codex；Claude 建议 Marketplace）

### 2.1 Claude Code（全局，Marketplace）
在 Claude Code 里执行：
```text
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### 2.2 Codex CLI（全局，安装到 `~/.codex/skills/`）
用 Codex 自带的 `skill-installer` 从 GitHub 拉取并安装：

```powershell
$installer = "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py"
python $installer --repo nextlevelbuilder/ui-ux-pro-max-skill --path .codex/skills/ui-ux-pro-max

# 关键：重启 Codex（让它重新加载 skills）
```

安装位置默认是：
- `C:\Users\<你>\.codex\skills\ui-ux-pro-max\`

### 2.3 Gemini CLI（全局：尝试安装到 `~/.gemini/skills/`）
Gemini 的“全局 skills”支持在不同版本里可能不一致。你可以先按下面方式安装到：
- `C:\Users\<你>\.gemini\skills\ui-ux-pro-max\`

```powershell
$installer = "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py"
python $installer --repo nextlevelbuilder/ui-ux-pro-max-skill --path .gemini/skills/ui-ux-pro-max --dest "$env:USERPROFILE\.gemini\skills"

# 然后重启 Gemini CLI
```

如果你的 Gemini CLI **不读取全局** `~/.gemini/skills/`：
- 改用“安装方式 A（项目级）”，或
- 手动把 repo 里的 `.gemini/skills/ui-ux-pro-max/` 拷贝到**项目根目录**的 `.gemini/skills/`。

---

## 3) 怎么用（对话触发）

### 3.1 Claude Code
通常会自动触发：
```text
Build a landing page for my SaaS product.
```

### 3.2 Codex CLI
通常会自动触发；也可显式调用：
```text
$ui-ux-pro-max Build a landing page for my SaaS product.
```

### 3.3 Gemini CLI
通常会自动触发：
```text
Build a dashboard UI for healthcare analytics.
```

建议在需求里补充这些信息，效果更稳：
- 产品类型：SaaS / 电商 / 后台 / 落地页 / 作品集
- 行业：金融 / 医疗 / 教育 / 美妆 / 游戏
- 风格关键词：minimal / glassmorphism / brutalism / dark mode
- 技术栈：`React` / `Next.js` / `Vue` / `Svelte` / `Tailwind` / `shadcn/ui`

---

## 4) 高级用法：直接运行搜索脚本（纯控制台输出）

> 适合：你想快速查“风格/配色/字体/UX 规则/图表/栈指南”，然后再把结果喂给模型生成 UI。

### 4.1 生成完整 Design System（推荐从这里开始）
```powershell
python <skill_dir>\scripts\search.py "fintech banking dashboard" --design-system -p "MyApp"
```

### 4.2 按域搜索（style / color / typography / ux / chart / landing / product）
```powershell
python <skill_dir>\scripts\search.py "glassmorphism dark" --domain style
python <skill_dir>\scripts\search.py "healthcare" --domain color
python <skill_dir>\scripts\search.py "elegant luxury" --domain typography
python <skill_dir>\scripts\search.py "accessibility forms" --domain ux
python <skill_dir>\scripts\search.py "analytics dashboard" --domain chart
```

### 4.3 按技术栈检索实现建议（stack guidelines）
```powershell
python <skill_dir>\scripts\search.py "form validation" --stack react
python <skill_dir>\scripts\search.py "responsive layout" --stack html-tailwind
python <skill_dir>\scripts\search.py "app router" --stack nextjs
```

### 4.4 JSON 输出（方便二次处理）
```powershell
python <skill_dir>\scripts\search.py "glassmorphism" --domain style --json
```

`<skill_dir>` 你需要替换成实际路径，例如：
- Codex 全局：`%USERPROFILE%\.codex\skills\ui-ux-pro-max`
- Claude 项目内：`.claude\skills\ui-ux-pro-max`
- Gemini 项目内：`.gemini\skills\ui-ux-pro-max`

示例（Codex 全局真实写法）：
```powershell
python "$env:USERPROFILE\.codex\skills\ui-ux-pro-max\scripts\search.py" "fintech banking" --design-system
```

---

## 5) 注意：`--persist` 会写文件

`--persist` 会在当前目录生成 `design-system/`（用于跨会话层级检索）。如果你只想控制台输出，就**不要**加它。

---

## 6) 常见问题

- **安装后没生效**：重启对应的 CLI / 应用（Codex、Gemini、Claude Code）。
- **Python 找不到**：用 `python --version` 确认；必要时重新安装或把 Python 加到 PATH。
- **Gemini 全局不生效**：优先用“方式 A（项目级）”在项目根目录生成 `.gemini/skills/`。

---

## 7) 参考
- GitHub：`https://github.com/nextlevelbuilder/ui-ux-pro-max-skill`
