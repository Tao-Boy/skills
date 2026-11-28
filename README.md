# skills

个人 Agent Skills 集合，遵循开放 [Agent Skills](https://github.com/agentskills/agentskills) 规范，兼容 Claude Code、GitHub Copilot CLI、Amp、Codex、OpenCode、OpenClaw、Hermes Agent 等宿主。

## 目录结构

```text
skills/
└── book-to-skill/        # 数理教科书交互式导学转换 Skill
    ├── SKILL.md          # Skill 主指令与数理导学生成模板
    ├── LICENSE.md        # 上游 MIT 许可证声明
    ├── book_to_skill/    # 文档提取与远程读取核心 Python 包
    ├── references/       # MCP 远程检索阅读参考协议
    ├── scripts/          # 文档提取入口脚本 (extract.py)
    └── tools/            # 生成结果安全扫描与 SKILL.md 校验脚本
```

## 收录 Skills

### `book-to-skill`（数理教科书导学版）

基于上游 [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)（MIT License）精简并专用于**数学、物理教科书与讲义**的改造版本。

- **知识依赖图与学习路线（`roadmap`）**：显式映射前置章节与核心主线/选修分支。
- **苏格拉底式章节与概念导学（`learn` / `explain`）**：动机与几何/物理直觉 → 严谨定义与原书符号 → 定理/方程与成立条件 → 极限与量纲检验 → 阶段自测。
- **推导与证明伴读（`derive`）**：先给证明主线与关键构造，按需逐步互动展开。
- **习题四级提示梯（`hint`）**：考点定位 → 思路方向 → 关键首步 → 完整解答（默认不剧透）。
- **诊断自测与反例辨析（`quiz`）**：概念辨析、去掉假设测试、经典反例，出错时回溯至薄弱前置章节。
- **双语友好与公式保真**：正文跟随原书语言，支持中文对话导学并保留原书术语、符号约定与标准 LaTeX 公式。

## 安装使用

```bash
# 通过跨宿主 skills CLI 安装
npx skills add https://github.com/Tao-Boy/skills --skill book-to-skill

# 或手动复制到个人 skills 目录（以跨 Agent 目录为例）
git clone https://github.com/Tao-Boy/skills.git
cp -r skills/skills/book-to-skill ~/.agents/skills/book-to-skill
```

检查本地文档提取依赖：

```bash
python3 skills/book-to-skill/scripts/extract.py --check
```

## License

- 本仓库遵循 [MIT License](LICENSE)。
- `skills/book-to-skill/` 基于 [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) 修改，保留其原始 MIT 许可证于 [skills/book-to-skill/LICENSE.md](skills/book-to-skill/LICENSE.md)。
