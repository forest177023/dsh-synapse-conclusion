# dsh-synapse-conclusion

在 [dsh-synapse](https://github.com/liangmianya/dsh-synapse) 的画布上增加「结论会话」「归并收束」「单轮回退」的本地扩展。

目标不是把对话做得更长，而是让探索留在分支里、只让结论回到主干：

- 分支是真实 DSH 会话，fork 之后互不回写；
- 归并时把一个或多个分支压成一条**结构化结论**（决策 / 约束 / 理由 / 来源）；
- 结论本身也是一个独立短会话，不携带任何探索过程；
- 可选把结论作为一条消息回注到你选定的目标会话，主干只收到压缩结果。

## 与原版 dsh-synapse 的差异

| 能力 | dsh-synapse | dsh-synapse-conclusion |
|---|---|---|
| 画布 / 卡片 / 拖拽 | ✅ | ✅（沿用） |
| 从卡片建分支 | ✅ | ✅ |
| 结论会话 | ❌ | ✅ `POST /synapse/api/conclusions` |
| 多卡归并（Ctrl 多选） | ❌ | ✅ |
| AI 起草结论 | ❌ | ✅ `POST /synapse/api/conclusions/draft` |
| 结论回注指定会话 | ❌ | ✅ |
| 结论卡片视觉区分 | ❌ | ✅ 橙色边框 |
| 单轮归档（画布层） | ❌ | ✅ 卡片底部 / 详情页「归档本轮」 |
| 单轮回退（建分支） | ❌ | ✅ 详情页「回退到此」 |
| 删除卡片 / 恢复归档 | ❌ | ✅ |
| 独立数据目录 | `$DSH_HOME/synapse/` | `$DSH_HOME/synapse-conclusion/` |

## 安装

需要 DSH `>= 0.2.2-rc.1` 的 Web UI profile。

```sh
dsh plugin --profile desktop add /path/to/dsh-synapse-conclusion
```

或从本仓库：

```sh
dsh plugin --profile desktop add github:<owner>/dsh-synapse-conclusion
```

安装后在 DSH 顶部切到「会话地图」。

## 用法

### 归并收束

1. 点开一张卡片 → 详情页底部「归并成结论」；或按住 `Ctrl` 多选卡片 → 底部「归并选中 N」
2. 点「AI 起草」可让模型根据来源会话生成一版草稿，再手动修改
3. 「决策」必填；「归并到」选择目标会话（不选则只生成结论会话）
4. 提交后画布出现橙色边框的结论卡片

### 单轮归档与回退

- **归档本轮**：只从画布隐藏这一轮，写入该 thread 的 `archivedTurns`
- **回退到此**：从该轮的答复处 fork 出新会话，并挂到原会话下
- **恢复归档 N**：画布底部按钮，一键恢复所有被归档的轮次
- **删除卡片**：从画布移除卡片（不删除 DSH 会话内容）

> ⚠️ 归档只影响**画布显示**，不改变 DSH 会话日志，也不缩短模型上下文。
> 要真正从后续请求里移除内容，需要使用派生会话（见下）。

## 已知限制

- **归档不等于删除**：DSH 会话 append-only，画布归档只隐藏渲染。
- **派生会话（从上下文移除轮次）尚未实现**：真正“修正提示词后不再污染上下文”需要 seed 重建派生会话，目前是规划项。
- 回退产生的新分支没有自己的消息，画布上显示为「分支起点」卡片。
- 结论会作为真实会话出现在 DSH 侧栏。
- 移植自 dsh-synapse，其数据目录与元数据结构沿用上游设计。

## 实现要点

- **结论 = 真实会话**：通过 `agents.create({ seed })` 写入一条结构化 `user/message`，不触发模型。
- **投影修正**：结论会话的 seed 是自身内容而非继承前缀，创建后强制从 `seq 0` 投影。
- **AI 起草**：Host 侧读取来源会话（热会话走 `snapshotEvents()`，冷会话走日志读取，回退到已投影消息），调用 `ctx.llm.stream()` 生成 JSON 草稿；草稿只填表单，不写任何会话。
- **cwd 继承**：从来源卡片的 workspace 路径继承，避免结论落到 `_no-cwd`。
- **回退分支**：`fork-session` → `POST /synapse/api/threads/:id/branch` 建立父子关系，画布才会画出分支连线。

## 数据与边界

- 画布元数据：`$DSH_HOME/synapse-conclusion/workspaces.json`
- 结论会话登记：`$DSH_HOME/synapse-conclusion/conclusions.json`
- 不修改 DSH 的会话日志格式，不新增事件类型。

## 许可

基于 [dsh-synapse](https://github.com/liangmianya/dsh-synapse)（MIT）修改，同样以 MIT 发布。原版权归原作者所有。
