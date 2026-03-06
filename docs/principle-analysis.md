# EvoSkill 原理分析

## 1. 核心思想：将 Agent 配置视为可进化的"程序"

EvoSkill 的核心洞察是：**把 AI Agent 的配置（系统提示词 + 技能集合）当作一个"程序"，通过进化算法自动迭代优化**，而非依赖人工的 prompt engineering。

每个"程序"是一个版本化的组合：
- **System Prompt**：系统提示词，决定 Agent 的行为方式
- **Skills**：存储在 `.claude/skills/` 下的可复用能力文件

## 2. 五阶段进化循环

整个自我改进循环遵循五个阶段：

```
┌──────────────┐
│  Base Agent   │  ← 用当前最佳程序尝试回答基准问题
└──────┬───────┘
       │ 收集失败案例
       ▼
┌──────────────┐
│   Proposer    │  ← 分析失败模式，提出改进方案（新技能/编辑技能/修改 prompt）
└──────┬───────┘
       │ 改进提案
       ▼
┌──────────────┐
│  Generator    │  ← 根据提案生成具体的技能文件或重写系统提示
└──────┬───────┘
       │ 新程序变体
       ▼
┌──────────────┐
│  Evaluator    │  ← 在验证集上评估新程序变体的性能
└──────┬───────┘
       │ 分数
       ▼
┌──────────────┐
│   Frontier    │  ← 维护 Top-N 最佳程序，淘汰最差的
└──────────────┘
```

## 3. 关键机制详解

### 3.1 Frontier（前沿）机制 — 进化选择

- 使用 **git 分支** 存储每个程序版本（`program/base`, `program/iter-skill-1` 等）
- 使用 **git tag** 标记前沿成员（`frontier/base`, `frontier/iter-skill-3` 等）
- 维护 Top-N（默认 3 个）最高分程序
- 新变体只有 **分数超过前沿中最差的** 才能加入，否则被淘汰（`discard`）
- 支持三种父代选择策略：`best`（贪心）、`random`（随机）、`round_robin`（轮询）

### 3.2 两种进化模式

| 模式 | 优化目标 | 实现方式 |
|------|---------|---------|
| `skill_only` | 发现/改进可复用技能 | Skill Proposer → Skill Generator → 写入 `.claude/skills/` |
| `prompt_only` | 优化系统提示词 | Prompt Proposer → Prompt Generator → 重写 `prompt.txt` |

### 3.3 Feedback Descent（反馈下降）

项目引用了论文 arxiv.org/abs/2511.07919 的思想：

**核心算法：**
```
1. 初始化：x* ← x0，feedback_history ← []
2. 循环 t = 1 到 max_iterations:
   a. 提议：candidate ← proposer(x*, feedback_history)
   b. 比较：preference, rationale ← evaluator(x*, candidate)
   c. 记录：feedback_history.append(rationale)
   d. 更新：如果候选更优 → x* ← candidate, feedback_history ← []
   e. 早停：如果连续 k 次无改进，停止
3. 返回 x*
```

与传统基于标量奖励的优化不同，这里使用 **结构化文本反馈（rationale）** 而非单一数值来引导优化方向。

### 3.4 失败驱动的改进

- 每轮迭代从训练集中 **Round-Robin 采样** 多个类别的问题
- Base Agent 尝试作答，收集 **失败案例**（得分 < 0.8）
- 将所有失败案例的完整执行轨迹（trace）传给 Proposer
- Proposer 分析 **跨失败的共同模式**，而非针对单一错误过拟合
- 反馈历史记录（`feedback_history.md`）包含所有过去的提案及其 **结果（IMPROVED/DISCARDED）**，让 Proposer 可以学习哪些方向有效

### 3.5 渐进式截断与容错

为应对上下文窗口限制，提出了 **三级截断策略**：

| 级别 | Head 字符 | Tail 字符 | 反馈行数 | 最大失败数 |
|------|----------|----------|---------|-----------|
| 0（完整） | 60,000 | 60,000 | 全部 | 全部 |
| 1（适度） | 20,000 | 10,000 | 20 | 3 |
| 2（激进） | 5,000 | 2,000 | 5 | 2 |

如果所有截断级别都失败，还会尝试 **单一最短失败回退**。

## 4. Git 作为版本管理基础设施

利用 Git 的分支和标签机制实现完整的进化算法基础设施：

- **分支** = 程序个体（`program/base`, `program/iter-skill-5`）
- **标签** = 前沿成员标记（`frontier/base`）
- **YAML 配置** = `.claude/program.yaml` 存储系统提示、工具列表、分数
- **技能文件** = `.claude/skills/` 目录下的 Markdown 文件
- **Checkout** = 切换到不同的程序版本进行评估
- **分支删除** = 淘汰不合格的变体

这保证了 **完全的可复现性** —— 每个程序版本的完整状态都保存在 git 历史中。

## 5. 多 Agent 协作架构

系统使用 **5 个专用 Agent** 协同工作：

```
LoopAgents:
├── base           → 执行任务、回答问题的主 Agent
├── skill_proposer → 分析失败，提出技能改进方案
├── prompt_proposer → 分析失败，提出 prompt 改进方案
├── skill_generator → 根据提案生成具体的技能文件
└── prompt_generator → 根据提案重写系统提示词
```

每个 Agent 有独立的系统提示词和输出模式（结构化 Schema）。

## 6. 评分机制

默认使用 **多容差加权评分**：

```python
容差级别: [0%, 1%, 2.5%, 5%, 10%]
权重:     1/(1+20*tol) → [1.00, 0.83, 0.67, 0.50, 0.33]
```

精确匹配权重最高，容差越大权重越低，鼓励 Agent 追求精确答案。

同时支持 **自定义评分函数**（如 LLM 评判、代码执行验证等）。

## 7. 总结：类比生物进化

| 生物进化概念 | EvoSkill 对应 |
|-------------|--------------|
| 个体 | 程序（系统提示 + 技能集合） |
| 种群 | 前沿（Frontier，Top-N 程序） |
| 基因 | 技能文件 / 系统提示词 |
| 变异 | Proposer + Generator 生成新技能/改写 prompt |
| 适应度 | 在验证集上的评分 |
| 自然选择 | 分数超过最差前沿成员才能存活 |
| 环境压力 | 失败案例驱动的改进方向 |
| 遗传记忆 | feedback_history.md 记录过去的成功/失败 |

核心创新在于：**用 LLM 本身作为变异算子**（而非随机变异），让变异是有方向性的 —— 基于对失败案例的深度分析来提出改进，再由另一个 LLM 实现改进。这比随机搜索高效得多。
