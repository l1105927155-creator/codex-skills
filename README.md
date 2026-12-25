# Codex Skills

面向 Codex 的两个个人 skill。其他 AI 工具需要先适配再安装。

## 安装

### Codex

将需要的一个或两个 skill 目录放入 Codex 的个人 skills 目录：

- Windows：`%USERPROFILE%\.codex\skills\`
- macOS / Linux：`~/.codex/skills/`

安装后的目录应为：

```text
~/.codex/skills/
├── cua-efficient-ops/
│   ├── SKILL.md
│   └── agents/openai.yaml
└── product-testing/
    ├── SKILL.md
    └── agents/openai.yaml
```

重新打开 Codex 会话，确认能发现 skill，再用 `$cua-efficient-ops` 或 `$product-testing` 调用。

### 其他 AI 工具

如果你是在其他工具中安装本仓库的 AI，不要只下载或复制文件：

1. 根据当前工具的实际能力和说明，逐个读取并改写每个 skill 的全部文件，包括 `SKILL.md`、`agents/openai.yaml` 及被引用文件中的 frontmatter 描述、正文规则、工具名称、调用语法、交互与取证步骤、路径和默认提示。
2. 保留原意、判断标准和限制。把用途相同但名称或设计不同的能力改成当前工具真实支持的做法，例如“内置浏览器操作”；当前工具没有等价能力时，明确标为无法验证或受阻。
3. 完成适配后，按当前工具的 skill 加载或规则安装方式安装，并验证它能被发现、触发和执行。
