# Codex Skills

这里收录我为本机 Codex 整理的两个个人 skill，适合在日常软件测试和浏览器、桌面交互任务中按需使用。

## 包含的 skill

| Skill | 用途 |
| --- | --- |
| [`cua-efficient-ops`](skills/cua-efficient-ops/SKILL.md) | 在 Playwright、应用内浏览器和桌面 CUA 之间按步骤选择工具，在提高操作效率的同时保留被测交互、输入方式和中间反馈。 |
| [`product-testing`](skills/product-testing/SKILL.md) | 面向软件产品、功能和业务流程的验收、探索、回归、缺陷复现与修复验证，覆盖界面、接口和数据结果。 |

`product-testing` 中可协作使用 `cua-efficient-ops`；需要界面取证时，建议两个 skill 一起安装。

## 安装

将需要的 skill 目录复制到 Codex 的个人 skills 目录：

- Windows：`%USERPROFILE%\.codex\skills\`
- macOS / Linux：`~/.codex/skills/`

复制后目录结构应类似：

```text
~/.codex/skills/
├── cua-efficient-ops/
│   ├── SKILL.md
│   └── agents/openai.yaml
└── product-testing/
    ├── SKILL.md
    └── agents/openai.yaml
```

重新打开 Codex 会话后，可通过 `$cua-efficient-ops` 或 `$product-testing` 显式调用；Codex 也可以根据任务描述自动选用。

## 仓库结构

```text
skills/
├── cua-efficient-ops/
└── product-testing/
```

每个 skill 的核心说明位于各自的 `SKILL.md`，`agents/openai.yaml` 保存展示名称和默认提示。
