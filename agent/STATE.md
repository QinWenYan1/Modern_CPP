# 项目状态

最后核对日期为 2026-12-18。**当前在第 9 步，[17.9 线程池与线程中断](../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md)（8 点）已写入工作区，等待用户阅读确认后推进到第 10 步。** 17.1–17.8 已交接，九篇正式文稿共 85 个知识点。整章采用 2026-11-29 批准的十一步计划，第 5–9 步按 Williams 书序排列。[当前计划](PLAN.md#eleven-steps)

## 内容地图

本仓库是面向 C++ 学习者的中文知识库。第 1–16 章是《C++ Primer》第 5 版读书笔记，第 17 章扩展并发，第 18 章整理开发工具链。正式成果在各章目录，读者从[总导航](../README.md)进入。当前工作只阅读相关笔记、协作文档和指定材料。习题源码不在本任务范围内。

| 第 17 章重组文稿 | 工作树核实情况 | 用户阅读与交接 |
|---|---|---|
| [17.1 并发基础与线程管理](../Chapter17_concurrency_parallelism/note_17_1_thread_management.md) | 8 点，文件自述为候选稿，仍保留早期用料说明 | 用户曾表示读完并进入下一篇。历史用料与现行限制的差异见[问题账本](AUDIT.md#a4)。 |
| [17.2 共享数据与互斥同步](../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md) | 9 点，涵盖数据竞争、锁与接口设计 | 用户认可本次笔记并转入下一篇。 |
| [17.3 条件变量与线程协作](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md) | 9 点，已写入等待、通知、队列和关闭流程 | 用户审阅过队列例子，随后授权进入 17.4。 |
| [17.4 异步任务与结果传递](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md) | 9 点，当前版知识点 5 的两种加法均已运行得到 7 | 用户指示开始 17.5。知识点 1 的 `optional` 来源问题推迟到第 10 步。 |
| [17.5 原子类型与原子操作](../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md) | 9 点，已写入工作区，文件名及 `#id1`–`#id9` 锚点已核对；审阅期润色了知识点 3、5、8、9 的表述 | 用户已读完并指示推进到 17.6。 |
| [17.6 内存模型与内存序](../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md) | 12 点已写入，审阅期补齐 Mermaid 图并按三样简化工序重构了知识点 1、4、10、11。12 个锚点在来源台账均有对应入口。 | 用户已读完并指示推进到 17.7。 |
| [17.7 并发数据结构：从加锁到无锁](../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md) | 11 点已写入，审阅期补齐知识点 1、3、5、7–11 的因果链与短句分层；文件名、`#id1`–`#id11` 锚点与来源台账已核对 | 用户已读完并指示推进到 17.8。 |
| [17.8 并发代码设计与性能](../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md) | 10 点已写入（含用户要求增补的内存对齐与填充；审阅期润色 `#id4` 树节点指针避伪共享提示），配 2 张高清 PNG 与 5 张 Mermaid 图；文件名、`#id1`–`#id10` 锚点与来源台账已同步核对 | 用户已读完并指示推进到 17.9。 |
| [17.9 线程池与线程中断](../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md) | 8 点已获批写入，配工作窃取高清 PNG 与 4 张 Mermaid 图；文件名、`#id1`–`#id8` 锚点、图片路径与来源台账已同步核对 | 用户刚批准落盘，等待阅读确认后推进至第 10 步。 |

上表的点数来自文稿。用户允许继续阅读下一篇与技术验收分别记录。各点的出处、证据强度和待确认事项见[第 17 章来源对照](sources/chapter17.md)。

## 已确认的协作约定

- 第 17 章围绕 C++11/14/17 面试主干，每轮按用户阅读速度推进一篇或一处修改。用户要讨论、解释或看草稿时在聊天交付，获准写入后再改对应范围。示例可由 Agent 核查，用户无需做编程练习。
- 新知识限于用户提供的两份 PDF 及三篇原始旧笔记。PDF 文件名、版本辨别、页码口径和存放位置说明在[来源对照](sources/chapter17.md)维护。两份 PDF 均为 C++11/14 版本，C++17 专有内容缺少出处时不写，登记为遗留问题。三篇原始材料分别是[线程基础](../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md)、[同步原语](../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md)和[原子操作与内存模型](../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md)。
- **每个知识点的来源写两份**，一份在聊天里供用户逐点检查，一份在 `agent/` 里供交接。按实际采纳、原文已读、仅目录定位及教学改编作区分。历史材料不足就标待确认。正式笔记正文专注讲解。
- 修改旧知识点的标题、编号、位置、正文、代码、表格或图片前，按篇列出原文、拟改和理由并申请批准。用户自己修改过的段落以当前工作树为准。发现问题先登记；记录问题不会授予修改权限。
- 每篇交付时在聊天报告本次改动、逐点材料、逐项验收和待申请修改。验收分为通过、待确认、未完成，分别核查主题覆盖、技术准确性、原文保护、格式链接和来源追溯。

## 整体路线及恢复条件

第 17 章按九篇笔记、一次遗留问题集中处理和一次全章导航验收推进。新篇顺序跟随 Williams 原书：17.5 原子（第 5.2 节）、17.6 内存序（第 5.3 节）、17.7 加锁与无锁数据结构（第 6、7 章）、17.8 设计与性能（第 8 章）、17.9 线程池与中断（第 9 章）。深度按面试要求，只摘关键片段。完整步骤、各篇专项验收和当前执行位置集中在[第 17 章十一步计划](PLAN.md#eleven-steps)。旧稿和重组稿并存，各层级 README 留到第 11 步统一更新。遗留问题（含暂缓的旧文修改）统一在第 10 步处理，见[问题账本](AUDIT.md)。

<a id="handoff-setup"></a>
## 已完成的协作资料搭建

2026-11-29，协作资料搭建六项全部通过。交付物包括两个根入口、STATE／PLAN／AUDIT、三项项目技能和第 17 章逐点来源台账。搭建开始时仓库版本为 `f687585`，当时 17.4 已有工作区编辑。搭建时核过 128 处本地链接、35 个知识点的标题及锚点和五个问题编号，三项技能通过格式验证。独立接手演练中，接手者仅凭仓库资料就找到了 17.4 的阅读停点、17.5 的启动条件和来源双份交付规则。[协作入口](../AGENTS.md#agent-handoff)
