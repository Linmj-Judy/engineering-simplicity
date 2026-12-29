# Engineering Simplicity and Minimalism

A skill for Claude Code, Codex, and Antigravity CLI (`agy`) that helps coding agents avoid overengineering research software.

让编程助手在科研项目中优先保证科学正确性、实验效率和可读性，用尽可能小的改动解决实际问题。

## What changes in practice · 使用效果

Suppose you ask an agent to cache features so you can rerun an experiment with a different plot style. What should trigger recomputation?

- **A different plot color:** reuse the cached features.
- **A change to feature normalization:** recompute the affected features.
- **An unrelated edit elsewhere in the repository:** leave the cache alone.

The skill asks the agent to inspect the existing cache first, validate the scientific inputs and outputs, and avoid inventing a global code hash, a manifest format, or a migration tool. If a new persistent format or dependency really is needed, the agent should explain why and ask first.

核心原则是区分**计算结果是否正确**和**文件是否发生变化**。例如，改配色不应重算特征，改归一化方法才需要重算受影响的部分。已有外部接口要求的校验仍应保留。

[Read the full rules · 查看完整规则](SKILL.md)

## Install · 安装

Clone the repository into a directory named `engineering-simplicity`, then run the commands below **from its root** on Linux or macOS. Keep only the lines for the clients you use. The links point to the same checkout, so `git pull` updates all installations.

将仓库克隆到名为 `engineering-simplicity` 的目录，在该目录内执行下列命令，按需选择客户端。如果目标已存在，先检查旧安装，不要直接覆盖。

```bash
skill_dir="$(pwd -P)"

# Claude Code
mkdir -p "$HOME/.claude/skills"
ln -s "$skill_dir" "$HOME/.claude/skills/"

# Codex
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
ln -s "$skill_dir" "${CODEX_HOME:-$HOME/.codex}/skills/"

# Antigravity CLI (agy)
mkdir -p "$HOME/.gemini/config/skills"
ln -s "$skill_dir" "$HOME/.gemini/config/skills/"
```

Start a new session and ask the agent to use `engineering-simplicity`. For example:

> Use engineering-simplicity to review this patch. Which changes are necessary for the experiment, and which can we remove without changing the results?

> 用 engineering-simplicity 审查这次改动。哪些是实验必需的？哪些可以删掉而不改变实验结果？

## Apply by default · 默认启用

Installing a skill makes it discoverable. To request it by default, **append** the corresponding line to each client's global instructions. Keep any existing instructions.

安装后，客户端可按需加载 Skill。若希望默认应用，请将对应内容**追加**到全局指令文件中，不要覆盖已有配置。

**Claude Code** — `~/.claude/CLAUDE.md`

```text
@skills/engineering-simplicity/SKILL.md
```

**Codex** — `~/.codex/AGENTS.md` (adjust the path if using a custom `CODEX_HOME`)

```text
Before designing, implementing, refactoring, or reviewing code, read and follow `~/.codex/skills/engineering-simplicity/SKILL.md` by default.
```

**Antigravity CLI** — `~/.gemini/config/AGENTS.md`

```text
@[Engineering Simplicity and Minimalism](skills/engineering-simplicity/SKILL.md)
```

The skill is a set of instructions, not a hook or a linter. It does not block commands or change files by itself.

这是给编程助手的行为指引。
