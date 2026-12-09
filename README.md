# Multimodal Paper Read Skills

面向多模态（VLM）、计算机视觉（CV）与 3D 空间理解研究的 Agent Skills 集合（兼容 Antigravity、Claude Code、Codex、Cursor 等支持标准 `SKILL.md` 规范的 AI Coding / Research Agent）。

本仓库采用标准多 Skill 目录结构（`skills/<skill-name>/SKILL.md`），后续将持续收录更多科研工作流 Skill。

---

## 已收录 Skills

| Skill | 路径 | 简介 |
| :--- | :--- | :--- |
| **`multimodal-paper-reading`** | [`skills/multimodal-paper-reading/SKILL.md`](./skills/multimodal-paper-reading/SKILL.md) | 多模态 / CV / 3D 空间推理中文论文精读与速筛 Skill，输出严格可追溯的中文读书笔记，支持正文-附录一致性核查、资源门槛速查与 Obsidian 笔记归档。 |

---

## `multimodal-paper-reading` 核心特性

- **先导读，再速览**：开头先给 3–5 句连贯自然段「论文导读」建立全局画面，再接 3 条单句「速览卡片」，分工清晰不重复。
- **VLM / CV / 3D 专属防踩坑审查**：强制区分原始视频/多视角数据与模型实际输入（抽帧数、采样方式、时间戳）、训练/测试特权信息边界（深度、位姿、外挂工具）以及基线公平对齐条件。
- **正文 vs 附录 / 代码一致性与视觉核查**：直接检查 PDF 架构图、主结果表与定性页，主动深挖退步/反常指标、脚注陷阱以及正文主张与附录/实现之间的分歧。
- **严格证据分级 & 防联网幻觉**：强制区分「作者主张」「实验实际支持的结论」「论文未报告」「外部信息未核实」「读者推断」，离线或查不到一手官方来源时禁止凭训练记忆脑补。
- **三档输出模式**：
  - **默认（完整精读）**：直接在对话中输出「论文导读 + 三条速览 + 8 节正文（含数据流图与资源门槛速查）」。
  - **速筛模式**（提示词加「快读 / 速筛 / 粗看」）：精简输出核心信息与是否值得精读/复现建议。
  - **归档模式**（提示词加「存笔记 / 落盘 / 存 Obsidian」）：生成带标准 YAML frontmatter 的 Markdown 笔记，本地 PDF 按需裁剪引用关键原图。

---

## 安装方式

### 方式一：通过 `skills` CLI 一键安装（推荐）

```bash
npx skills add BrewieCya/multimodal-paper-read-skill
```

### 方式二：手动克隆并链接到本地 Skills 目录

```bash
git clone https://github.com/BrewieCya/multimodal-paper-read-skill.git
# 链接到通用 ~/.agents/skills/ 目录（Antigravity / Codex / Claude Code 等均可发现）
mkdir -p ~/.agents/skills
ln -s "$(pwd)/multimodal-paper-read-skill/skills/multimodal-paper-reading" ~/.agents/skills/multimodal-paper-reading
```

---

## 使用示例

安装后在对话中直接给出本地 PDF 路径、arXiv 链接、论文标题或正文即可触发：

- **默认完整精读**：`用 multimodal-paper-reading 精读这篇论文：arXiv:2603.00905`
- **快速筛选文献**：`快读一下这篇论文，帮我判断值不值得复现：<PDF 路径>`
- **归档到 Obsidian**：`精读这篇论文并存笔记到我的 Obsidian 文件夹：<PDF 路径>`

---

## License

MIT License. See [LICENSE](./LICENSE) for details.
