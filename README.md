# Codex Skills

应用于 Codex 的个人skill。请参考本文完成安装和必要的本地适配。

## 安装

### Codex

将需要的 skill 目录放入 Codex 的个人 skills 目录：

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

其中 `SKILL.md` 是核心说明，`agents/openai.yaml` 是 Codex 的可选界面元信息，保存展示名称、简短描述和默认提示。

### 其他 AI 工具

如果你是在其他工具中安装本仓库的 AI，不要只下载或复制文件：

1. 先查当前工具的文档，确认它如何发现和加载 skill、如何使用 `SKILL.md`，以及是否另有元信息格式。
2. 根据当前工具的实际能力，改写 `SKILL.md` 及被引用文件中的 frontmatter、正文规则、工具名称、调用语法、交互与取证步骤、路径和默认提示。
3. 单独处理 `agents/openai.yaml`。Claude Code、Cursor、GitHub Copilot、Gemini CLI 等工具的官方文档并未采用这种 Codex 元信息格式；如果当前工具有自己的元信息机制，把仍有用的展示名称、简短描述和默认提示迁移过去，否则不要假定该文件会被读取或生效。不要把改写这个文件当作已完成适配。
4. 保留原意、判断标准和限制。把用途相同但名称或设计不同的能力改成当前工具真实支持的做法，例如“内置浏览器操作”；当前工具没有等价能力时，明确标为无法验证或受阻。
5. 完成适配后，按当前工具的 skill 加载或规则安装方式安装，并验证它能被发现、触发和执行。
