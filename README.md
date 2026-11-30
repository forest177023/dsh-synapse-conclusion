# dsh-synapse-conclusion

在 [dsh-synapse](https://github.com/liangmianya/dsh-synapse) 的画布上增加「结论会话」与「归并收束」的本地扩展。

目标不是把对话做得更长，而是让探索留在分支里、只让结论回到主干：

- 分支是真实 DSH 会话，fork 之后互不回写；
- 归并时把一个或多个分支压成一条**结构化结论**（决策 / 约束 / 理由 / 来源）；
- 结论本身也是一个独立短会话，不携带任何探索过程；
- 可选把结论作为一条消息回注到源会话，主干只收到压缩结果。

## 与原版 dsh-synapse 的差异

| 能力 | dsh-synapse | dsh-synapse-conclusion |
|---|---|---|
| 画布 / 卡片 / 拖拽 | ✅ | ✅（沿用） |
| 从卡片建分支 | ✅ | ✅ |
| 结论会话 | ❌ | ✅ `POST /synapse/api/conclusions` |
| 多卡归并（Ctrl 多选） | ❌ | ✅ |
| AI 起草结论 | ❌ | ✅ `POST /synapse/api/conclusions/draft` |
| 结论回注源会话 | ❌ | ✅ |
| 结论卡片视觉区分 | ❌ | ✅ 橙色边框 |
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

1. 打开任意工作区的会话地图。
2. 点开一张卡片，在详情页底部点「归并成结论」；或按住 `Ctrl` 多选卡片后点底部的「归并选中 N」。
3. 表单里可以点「AI 起草」让模型根据来源会话生成一版草稿，然后手动修改。
4. 「决策」必填；「创建后把结论作为消息回注到源会话」按需勾选。
5. 提交后，画布出现一张橙色边框的结论卡片，内容只含结论，不含探索过程。

## 实现要点

- **结论 = 真实会话**：通过 `agents.create({ seed })` 写入一条结构化 `user/message`，不触发模型。
- **投影修正**：结论会话的 seed 是自身内容而非继承前缀，因此创建后强制从 `seq 0` 投影。
- **AI 起草**：Host 侧读取来源会话（热会话走 `snapshotEvents()`，冷会话走日志读取，回退到已投影消息），调用 `ctx.llm.stream()` 生成 JSON 草稿；草稿只填表单，不写任何会话。
- **cwd 继承**：从来源卡片的 workspace 路径继承，避免结论落到 `_no-cwd`。
- **回注**：画布通过 `postMessage` 请求客户端用原生 `prompt` 把结论发回源会话。

## 数据与边界

- 画布元数据：`$DSH_HOME/synapse-conclusion/workspaces.json`
- 结论会话登记：`$DSH_HOME/synapse-conclusion/conclusions.json`
- 不修改 DSH 的会话日志格式，不新增事件类型。
- 结论是可被 DSH 原生检索的真实会话，因此也会出现在左侧会话列表中。

## 许可

基于 [dsh-synapse](https://github.com/liangmianya/dsh-synapse)（MIT）修改，同样以 MIT 发布。原版权归原作者所有。
