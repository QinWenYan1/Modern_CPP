# 当前计划：第 17 章并发与并行十一步交付

**当前在第 5 步，[17.5 原子类型与原子操作](../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md)已写入工作区，等用户阅读确认后推进到 17.6。** 17.4 已由用户指示推进。2026-11-29 用户批准按 Williams 书序重排第 5–9 步，总步数由 9 项变为 11 项。[17.4 笔记](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md)

## 目标与交付方式

前九步每步交付一篇面向初学者的 C++11/14/17 并发面试笔记，按用户阅读节奏推进。第十步集中处理遗留问题，第十一步统一更新导航并验收全章。前九项按**单篇交付且用户已指示推进**勾选。目前已写入 5 篇，已推进 4 篇（17.5 待阅读确认）。各篇仍待确认的技术或来源问题单列，九篇技术验收通过、遗留问题处理后才启动第十一步。

深度统一按面试要求：讲清问题、原因和解法思路，只摘关键代码片段，不整段复刻书中完整实现。新篇知识点顺序跟随 Williams 原书章节顺序，与前四篇已讲内容重复的小节不再展开，只做回链。

每篇分别检查主题覆盖、技术准确性、原文保护、格式与链接、来源追溯，使用“通过／待确认／未完成”记录结果。每篇先在聊天交付草稿和逐点来源，用户同意后写入正式文件，同时更新[内部台账](sources/chapter17.md)。旧知识点如需调整，先列出原文、拟改内容和理由请用户批准。材料范围及详细约定见[项目状态](STATE.md)。

<a id="nine-steps"></a>
<a id="eleven-steps"></a>
## 十一步清单与专项验收

<!-- plan-progress: 第17章并发与并行十一步交付 -->

- [x] **1 · 交付[17.1 并发基础与线程管理](../Chapter17_concurrency_parallelism/note_17_1_thread_management.md)**（8 点）。解释并发与并行、线程状态及析构后果、传参和引用的生命周期、移动、异常与 RAII、线程标识、休眠及 `thread_local`。用户已读完并转入下一篇。早期用料与当前来源限制的差异见 [A4](AUDIT.md#a4)，历史来源仍待确认。
- [x] **2 · 交付[17.2 共享数据与互斥同步](../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md)**（9 点）。区分竞态条件与数据竞争，比较锁与互斥量，解释多锁死锁、初始化与后续访问，以及容器、`const` 和 `shared_ptr` 的线程安全边界。用户认可文稿并转入下一篇。
- [x] **3 · 交付[17.3 条件变量与线程协作](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md)**（9 点）。说明等待、释放锁、唤醒和重新加锁，区分条件与通知，覆盖虚假唤醒、错过通知、超时、通知选择、生产消费及关闭队列。用户看过队列例子后授权进入 17.4。
- [x] **4 · 交付[17.4 异步任务与结果传递](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md)**（9 点）。讲清 `promise/future/shared_future/packaged_task/async` 的分工，以及执行策略、等待和取值、异常传递、一次性通知、future 析构等待的条件。用户指示开始 17.5。知识点 1 的 `optional` 对照来源推迟到第 10 步（[A5](AUDIT.md#a5)）。
- [ ] **5 · 交付[17.5 原子类型与原子操作](../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md)**（9 点，已写入，待用户阅读确认）。材料：Williams §5.1.1–5.2.7（PDF 109–123 页）、Meyers Item 40（289 页起）、旧 17.3。依次讲普通 `++` 的读改写与数据竞争、原子不等于无锁也不等于单条指令、`atomic_flag` 自旋锁、`load/store/exchange` 与不可拷贝、CAS 成败与 `expected` 改写、`weak/strong` 与虚假失败、指针和整型的 `fetch_` 系列及复合表达式、自定义类型原子化条件与自由函数、`volatile` 不能同步。示例全部使用默认 `seq_cst`，内存序留到 17.6。
- [ ] **6 · 交付 17.6 内存模型与内存序 (Memory Model and Memory Ordering)**（预计 11 点）。材料：Williams §5.1.3、§5.3（PDF 111、123–152 页）、旧 17.3。依次讲内存位置与修改顺序、重排、同步发生、先行发生、六种内存序、`seq_cst`、`relaxed`、`release/acquire` 配对、`consume`（简讲）、释放序列、栅栏与发布非原子数据。旧 17.3 的四种一致性模型放在篇末区分概念。
- [ ] **7 · 交付 17.7 并发数据结构：从加锁到无锁 (Concurrent Data Structures: From Locks to Lock-Free)**（预计 11 点）。材料：Williams 第 6、7 章（PDF 153–229 页）。加锁部分讲设计准则（§6.1）、细粒度锁队列（§6.2.3）、查询表与链表的锁粒度（§6.3），§6.2.1–6.2.2 已在 17.2、17.3 讲过只回链。无锁部分讲阻塞、无锁、无等待三种进度保证、利弊、无锁栈 CAS 循环、内存回收问题、风险指针、引用计数、内存序回顾、ABA、忙等待与帮助其他线程。
- [ ] **8 · 交付 17.8 并发代码设计与性能 (Designing Concurrent Code and Performance)**（预计 9 点）。材料：Williams 第 8 章（PDF 231–275 页）。讲三种划分工作方式、线程数与超额认购、缓存乒乓与伪共享、数据紧凑与访问模式、并行算法异常安全、Amdahl 定律、隐藏延迟与提高响应、并行 `for_each` 实现示意。C++17 执行策略不写，见 [A6](AUDIT.md#a6)。
- [ ] **9 · 交付 17.9 线程池与线程中断 (Thread Pools and Thread Interruption)**（预计 8 点）。材料：Williams 第 9 章（PDF 277–303 页）。线程池部分讲最简单线程池、提交任务返回 `future`、等待依赖任务、本地队列减少竞争、工作窃取；中断部分简讲协作式中断与中断条件变量等待（2 点）。覆盖旧 README 的线程池习题。
- [ ] **10 · 集中处理遗留问题**。逐项向用户提交 [A1](AUDIT.md#a1)、[A2](AUDIT.md#a2)、[A4](AUDIT.md#a4)、[A5](AUDIT.md#a5)、[A6](AUDIT.md#a6)、[A7](AUDIT.md#a7) 及期间新登记问题的原文、拟改与理由，按用户决定处理并记录验证结果。
- [ ] **11 · 统一更新导航并验收全章**。更新[第 17 章 README](../Chapter17_concurrency_parallelism/README.md)、[根 README](../README.md)及其他受影响的 README，补齐跨篇及上下章链接。核查路径、锚点、返回链接和旧内容去向，列明涉及 AGENTS.md 或 CLAUDE.md 的必要调整。

<!-- /plan-progress -->

## 当前步骤与验证记录

17.5 正式文件 `note_17_5_atomic_types_and_operations.md` 已落盘（9 点，锚点与来源台账已同步），等待用户阅读完成并指示进入 17.6（起草 17.6 前需重新提供两份 PDF 材料）。

| 核对日期 | 对象 | 实际结果与待确认内容 |
|---|---|---|
| 2026-11-29 | 17.1–17.4 | 四篇共 35 个知识点的标题及锚点已与来源台账对应。17.1 初稿的历史用料与后来回溯核对的材料分开登记。[来源记录](sources/chapter17.md) |
| 2026-11-29 | 17.4 知识点 5 | 两种加法示例补足编译外壳后，以 C++11 运行均输出 7。此次验证范围为这两个示例。[A3](AUDIT.md#a3) |
| 2026-11-29 | 17.4 知识点 1 | 指定材料可支撑 `future` 示例；两份 PDF 全文检索无 `optional`/`nullopt` 正文，来源待确认，推迟到第 10 步。[A5](AUDIT.md#a5) |
| 2026-11-29 | 两份 PDF | 用 PDFKit 提取全文：Williams 527 页，第 3 页为 C++11 中文版书名页；Meyers 334 页，第 260 页对应印刷页 242。与台账版本一致。 |
| 2026-11-29 | 计划修订 | 用户批准按书序重排第 5–9 步、新增 17.9 与遗留问题步，总数 9→11。原 17.5（含无锁）拆为 17.5 原子与 17.7 无锁，以免无锁实现先于内存序出现。 |
| 2026-11-29 | 17.5 草稿 | 9 点草稿在聊天交付（会话产物 `draft_note_17_5_atomic_types_and_operations.md`）。全部示例补齐外壳后以 Apple Clang 16、C++11 编译运行，结果与正文一致；`is_lock_free` 输出为本机平台结果。新登记旧 17.3 表述问题 [A7](AUDIT.md#a7)。整篇阅读确认待用户反馈。 |
| 2026-11-30 | 17.5 正式稿 | 用户已将 17.5 写入 `note_17_5_atomic_types_and_operations.md`（529 行）。已核对一级标题与文件名一致、9 个知识点标题及 `#id1`–`#id9` 锚点齐全，同步更新来源台账与计划状态。整篇阅读确认待用户反馈。 |

旧 17.1 的析构表述和旧 17.2 的条件变量表述分别登记在 [A1](AUDIT.md#a1)、[A2](AUDIT.md#a2)，统一在第 10 步提交用户决定。协作资料搭建结果和验证证据留在[项目状态](STATE.md#handoff-setup)。
