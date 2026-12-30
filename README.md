# Engineering Simplicity

> Before adding a mechanism, ask: **What would actually break without it?**
>
> 新增一套机制之前，先问一句：**没有它，到底会出什么问题？**

> Before running an experiment, ask: **What decision would its result change?**
>
> 做实验之前，先问一句：**实验结果会改变下一步的决策吗？**

> Before starting more work, ask: **Will this bring us meaningfully closer to the research goal?**
>
> 再加一项工作之前，先问一句：**它真的能让我们更接近科研目标吗？**

A skill for Claude Code, Codex, and Antigravity CLI (`agy`) that helps coding agents keep research software simple and spend compute where it matters. Reuse working code and existing results, make the smallest change that solves the problem, and verify the scientific result.

这是一个给科研编程助手用的 Skill。能直接调用现有函数，就别再包一层。能用现有结果回答的问题，就别再占用 GPU。省下的是不必要的工作，不能省的是对结果的验证。

[Read the full rules · 查看完整规则](SKILL.md) · [Install · 安装](#install) · [Apply by default · 默认启用](#defaults)

## What changes in practice · 实际效果

### “Do we need two training runs?” · “有必要分两次重训吗？”

Suppose a run takes eight hours on all four available GPUs. You want to shuffle batches and adjust warmup to fit the training budget. A separate run just to isolate the effect of shuffling would cost **32 GPU-hours** and delay the combined run by **eight hours**.

假设你只有四张 GPU，跑一轮要占满四张卡八小时。现在想打乱批次顺序，同时按实际训练步数调整预热期。如果先单独跑一轮来测打乱顺序的效果，就要多花 **32 卡时**，还得晚 **8 小时**才能开始跑组合方案。

**If the goal is a better model**, check sample coverage and plot or inspect the learning-rate schedule on CPU. If you would use both changes either way, include them in the next planned run and evaluate the combined result against the existing baseline.

**如果目标是尽快得到更好的模型**，先在 CPU 上检查样本有没有遗漏、重复，学习率曲线是否符合预期。如果无论单项结果如何都打算采用这两项改动，就合进下一次原本要跑的训练，再用已有基线评估整体效果。

**If the claim is that shuffling alone improves performance**, the combined result cannot establish that. A controlled comparison may be worth the time. Check whether existing runs already answer the question first.

**如果论文要证明单独打乱顺序就能提升性能**，组合实验无法支持这个结论。先看已有结果能否回答，再决定是否值得补做受控对照。

### “Do we need to rerun an old comparison?” · “以前做过的对照，还要重跑吗？”

Suppose an earlier study changed both sample order and batch composition. It cannot isolate the effect of shuffling, but it may still guide the choice of sampler. A new architecture alone is not a reason to start over. First ask what the old results leave unresolved and whether the answer would change the model you choose or a claim you plan to make.

假设以前的对照同时改了样本顺序和批次组成。它无法单独证明打乱顺序的作用，但仍可帮你选择采样方案。换了架构，不代表过去的经验就要清零。重跑前先说清楚：旧结果还没回答什么？答案会改变模型选择或论文结论吗？

**When is it time to write?** If the goal is to beat the state of the art on a specific metric, use validation data to select the model and compare it fairly with the strongest relevant baselines. Once the target is met and the evidence supports the paper’s central claim, start writing. If a secondary metric reveals a serious failure, address it. Otherwise, don't delay the paper to explain every training choice.

**什么时候可以开始写论文？** 如果目标是在指定指标上超过 SOTA，就用验证集选模型，按统一口径与有代表性的最强基线比较。目标达成、核心科学主张有充分证据支持，就开始写。次要指标若暴露了严重问题，应该处理；否则，不必为了逐项解释训练细节而推迟写作。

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

A checksum can tell you whether a file changed. It cannot tell you whether the test set leaked into training. Check the split, weights, inputs, and evaluation method directly.

文件校验值能帮你判断文件有没有变，却不能告诉你测试集是否混进了训练集。该查的是数据划分、模型权重、输入和评估方法。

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

To apply the skill from the start of every coding task, add the block below to your client's global instructions. If you already have a rule or import for this skill, replace just that part. Keep your other instructions.

想让助手从设计阶段就遵循这套规则，把下面的模板加到对应的全局指令文件中。如果之前已配置过这个 Skill，只替换旧规则或导入行，保留其他指令。

| Client · 客户端 | Global instructions · 全局指令文件 | Skill path in the template · 模板中的 Skill 路径 |
| --- | --- | --- |
| Codex | `~/.codex/AGENTS.md` | `~/.codex/skills/engineering-simplicity/SKILL.md` |
| Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/skills/engineering-simplicity/SKILL.md` |
| Antigravity CLI (`agy`) | `~/.gemini/config/AGENTS.md` | `~/.gemini/config/skills/engineering-simplicity/SKILL.md` |

Copy the block as written for Codex. For Claude Code or `agy`, replace only the skill path with the one in the table. If you set `CODEX_HOME`, use that directory instead of `~/.codex` in both Codex paths.

Codex 可直接复制。Claude Code 和 `agy` 只需把模板中 `SKILL.md` 所在的那一行换成表里的对应路径。如果自定义了 `CODEX_HOME`，请将 Codex 两个路径中的 `~/.codex` 都换成实际目录。

```markdown
## Engineering Simplicity (Mandatory)

Before designing, implementing, modifying, debugging, refactoring,
or reviewing code, or planning experiments, training runs, or
ablations, always read and follow the `engineering-simplicity` skill:

`~/.codex/skills/engineering-simplicity/SKILL.md`

Apply it by default, even when not explicitly requested, and
alongside any other relevant skills.

Use it to guide decisions from the beginning of the task,
not merely as a final cleanup step.

Keep both the implementation and the development process
as simple as the actual requirements allow.

If already loaded, do not reload it unnecessarily.
Follow it silently without generating additional checklists,
compliance reports, or documentation unless requested.
```

Start a new session after saving. · 保存后新开一个会话。

The skill guides the agent’s decisions. It does not intercept commands or modify files on its own.

这个 Skill 只指导助手如何做决策，不会自行拦截命令或修改文件。
