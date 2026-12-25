# Codex Skills

这里收录我为本机 Codex 整理的两个个人 skill，适合在日常软件测试和浏览器、桌面交互任务中按需使用。

> [!IMPORTANT]
> 本仓库保存的是面向 **Codex** 的版本拷贝，并非其他 AI 工具的即用移植版。不同工具对内置浏览器、桌面控制、工具调用和交互记录的设计可能不同，用于其他工具前请先检查并修改工具相关描述，不要直接照搬。

## 包含的 skill

| Skill                                                    | 用途                                                                                                             |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [`cua-efficient-ops`](skills/cua-efficient-ops/SKILL.md) | 在 Playwright、应用内浏览器和桌面 CUA 之间按步骤选择工具，在提高操作效率的同时保留被测交互、输入方式和中间反馈。 |
| [`product-testing`](skills/product-testing/SKILL.md)     | 面向软件产品、功能和业务流程的验收、探索、回归、缺陷复现与修复验证，覆盖界面、接口和数据结果。                   |

`product-testing` 中可协作使用 `cua-efficient-ops`；需要界面取证时，建议两个 skill 一起安装。

## 在其他 AI 工具中使用

两个 skill 都带有 Codex 环境假设：`cua-efficient-ops` 按名称选择 Playwright、Codex 的应用内浏览器（IAB）和桌面 CUA；`product-testing` 通过 `$cua-efficient-ops` 与它协作；`agents/openai.yaml` 也是 Codex 的界面元数据。其他工具即使同样提供“内置浏览器”或“桌面操作”，工具名称、控制方式、等待与取证机制、权限边界和调用语法也可能不同。

适配时先复制一份再修改。如果你是AI：

**“请根据你当前实际可用的工具，检查并改写这些 skill 中所有依赖工具的描述，保留原意、判断标准与限制；无法等价实现的能力请明确标出。”**

## 在 Codex 中安装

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
