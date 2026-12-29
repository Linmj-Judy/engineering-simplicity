# Engineering Simplicity

> Before adding a mechanism, ask: **What would actually break without it?**
>
> 新增一套机制之前，先问一句：**没有它，到底会出什么问题？**

A skill for Claude Code, Codex, and Antigravity CLI (`agy`) that helps coding agents keep research software simple. It asks agents to reuse working code, make the smallest change that solves the problem, and verify the scientific result.

这是一个给科研编程助手用的 Skill。能直接调用现有函数，就别再包一层。只需要改评分逻辑，就别重跑模型。省下的是不必要的工作，不能省的是对结果的验证。

[Read the full rules · 查看完整规则](SKILL.md) · [Install · 安装](#install) · [Apply by default · 默认启用](#defaults)

## What changes in practice · 实际效果

### “Add a new metric.” · “加一个评估指标。”

Suppose the saved predictions already contain everything the new metric needs. An agent could build a metric registry, introduce a new result format, and rerun inference because the repository changed. Instead, it should reuse the evaluation code, compute the metric from saved predictions, and check it against a small example with a known answer.

假设已有预测包含新指标需要的全部信息，直接在现有评估代码里加上指标，再用一个能手算出答案的例子验证即可。没必要新建指标注册表、换结果格式，或因为代码变了就重跑推理。

| Change · 改动 | What to recompute · 需要重算什么 |
| --- | --- |
| Plot colors · 修改配色 | Redraw the plot only · 只重绘图表 |
| Scoring formula · 修改评分公式 | Recompute affected scores from saved predictions · 复用预测，只重算相关分数 |
| Model weights · 更换模型权重 | Rerun that model and update dependent scores · 重跑该模型，更新依赖它的分数 |
| One new independent input · 新增一条独立输入 | Compute the new prediction and update aggregates · 只补算新预测，更新汇总统计 |

The key word is **independent**. If adding a sample changes a normalization statistic shared by all inputs, earlier predictions may need to be recomputed too.

关键在于输入是否**独立**。如果新增样本改变了所有输入共用的归一化统计量，旧预测也可能需要重算。判断依据是计算结果是否可能改变。

### “Check the experiment.” · “检查实验有没有问题。”

A checksum can tell you whether a file changed. It cannot tell you whether the test set leaked into training. Check the split, weights, inputs, and evaluation method directly. Keep required integrity and safety checks.

文件校验值能帮你判断文件有没有变，却不能告诉你测试集是否混进了训练集。该查的是数据划分、模型权重、输入和评估方法。外部接口和安全要求规定的检查仍然要保留。

If a new persistent format, protocol, dependency, or subsystem is necessary, the agent should explain why and **get your approval first**.

确实需要新增持久化格式、协议、依赖或子系统时，助手应先解释原因，**征得你的同意后再动手**。

<a id="install"></a>
## Install · 安装

On Linux or macOS, clone the repository and run the block for each client you use. If a link or directory already exists, inspect it before replacing it.

在 Linux 或 macOS 上克隆仓库，按需执行对应客户端的命令。如果目标已存在，先检查旧安装，不要直接覆盖。

```bash
git clone https://github.com/Linmj-Judy/engineering-simplicity.git
cd engineering-simplicity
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

All links point to the same checkout. Run `git pull` there to update them all. Start a new session and try:

所有软链接都指向同一份仓库。在仓库中运行 `git pull` 即可统一更新。新开一个会话试试：

> Use engineering-simplicity to review this patch. What can we remove without changing the experiment's results?

> 用 engineering-simplicity 审查这次改动。哪些部分删掉也不会影响实验结果？

<a id="defaults"></a>
## Apply by default · 默认启用

Installation makes the skill available on demand. To use it by default, **append** the corresponding line to your client's global instructions. Keep existing instructions intact.

安装后可按需调用。若希望默认应用，请将对应内容**追加**到全局指令文件中，不要覆盖已有配置。

**Claude Code** — `~/.claude/CLAUDE.md`

```text
@skills/engineering-simplicity/SKILL.md
```

**Codex** — `~/.codex/AGENTS.md` (adjust both paths if using a custom `CODEX_HOME`)

```text
Before designing, implementing, refactoring, or reviewing code, read and follow `~/.codex/skills/engineering-simplicity/SKILL.md` by default.
```

**Antigravity CLI** — `~/.gemini/config/AGENTS.md`

```text
@[Engineering Simplicity](skills/engineering-simplicity/SKILL.md)
```

The skill guides the agent’s decisions. It does not intercept commands or modify files on its own.

这个 Skill 只指导助手如何做决策，不会自行拦截命令或修改文件。
