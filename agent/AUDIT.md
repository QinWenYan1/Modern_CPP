# 项目问题账本

首次登记日期为 2026-11-29，最终核对与结案日期为 2026-12-26。本账本登记的 A1–A8 共八项问题已全部结案：A3 于 2026-11-29 修订核验完成，其余七项于 2026-12-26 [计划第 10 步](PLAN.md#eleven-steps)按用户决定集中处理完毕。原三篇旧笔记（`note_17_1_thread_basics.md`、`note_17_2_synchronization_primitives.md`、`note_17_3_atomic_and_memory_model.md`）已由重组后的 17.1–17.9 完全替代并退入 Git 历史，下文保留纯文本历史引注。处理结论已同步至[本轮计划](PLAN.md)与[第 17 章来源对照](sources/chapter17.md)。

| 编号 | 类型 | 状态 | 读者会遇到的问题 |
| --- | --- | --- | --- |
| [A1](#a1) | 适用条件遗漏 | 已结案（2026-12-26，旧稿删除） | 默认构造的线程对象析构前也必须调用 `join()` 吗？ |
| [A2](#a2) | 概念与前提混淆 | 已结案（2026-12-26，旧稿删除） | 忙等待一定导致死锁吗？条件变量解决的具体问题是什么？ |
| [A3](#a3) | 讲解缺少承接 | 已结案（2026-11-29，已修订核验） | 使用 `packaged_task` 后能先 `join()` 再取结果吗？为什么还要介绍 `promise`？ |
| [A4](#a4) | 历史来源与现行范围 | 已结案（2026-12-26，页首统一） | 17.1 起草时用过哪些材料，哪些只能作为今天的回溯核对依据？ |
| [A5](#a5) | 段落的来源待补证 | 已结案（2026-12-26，批准保留） | 哪份指定材料支持 17.4 知识点 1 中关于 `std::optional` 的对照？ |
| [A6](#a6) | 计划主题缺少材料 | 已结案（2026-12-26，保持不写） | C++17 并行算法执行策略、`is_always_lock_free` 等内容能否写入第 17 章？ |
| [A7](#a7) | 技术表述不准确 | 已结案（2026-12-26，旧稿删除） | 原子操作一定是单条 CPU 指令吗？`weak` 伪失败是“交换成功却返回 false”吗？ |
| [A8](#a8) | 技术表述不准确 | 已结案（2026-12-26，旧稿删除） | `relaxed` 禁止单线程内不同原子变量重排吗？`release` 对任意线程的任意 `acquire` 都可见吗？ |

<a id="a1"></a>
## A1 线程对象析构规则遗漏 `joinable()` 条件

- **原文与影响**　旧 17.1 知识点 3 警告写有“每个线程对象都必须二选一”，篇末核心总结第 4 条也把这项要求用于所有线程对象。照此理解，读者会在默认构造的对象上调用 `join()` 或 `detach()`，这两项操作都要求对象仍关联一个执行线程（历史引注：旧 17.1 `note_17_1_thread_basics.md` 知识点 3，已留存于 Git 历史）。
- **证据**　新 17.1 知识点 4 给出了默认构造、线程函数已返回但尚未汇合、已汇合或分离等状态。登记时另用 C++11 验证了默认构造这个反例。`std::thread t;` 的 `t.joinable()` 为 `false`，直接离开作用域，程序正常退出。[新 17.1 知识点 4](../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id4)
- **结案结论（2026-12-26）**　用户批准删除被完全替代的三篇旧笔记（`note_17_1_thread_basics.md` 等，Git 历史永久保留）；重组稿[17.1 知识点 4](../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id4)已准确区分 `joinable()` 条件与各类线程状态，问题随之消除并结案。

<a id="a2"></a>
## A2 条件变量的用途被概括为防止死锁

- **原文与影响**　旧 17.2 知识点 8 的标题为“为避免死锁而生”，正文从“忙等待循环反复抢锁检查条件”直接推到“死锁”，篇末总结第 4 条又重复了这个定位。读者难以判断问题出在持续占着锁，还是出在频繁解锁后反复检查（历史引注：旧 17.2 `note_17_2_synchronization_primitives.md` 知识点 8，已留存于 Git 历史）。
- **证据**　按旧文的生产者、消费者场景推演：消费者持锁等待队列变为非空，而生产者必须取得同一把锁才能入队，双方就无法推进。消费者若每次检查后都释放锁，生产者就有机会入队，反复轮询会造成空查和锁竞争。新 17.3 分开解释了这两种情形，以及 `wait` 怎样释放锁进入等待、醒来后重新加锁检查条件。[新 17.3 知识点 1](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id1) · [知识点 3](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id3)
- **结案结论（2026-12-26）**　用户批准删除被完全替代的三篇旧笔记（`note_17_2_synchronization_primitives.md` 等，Git 历史永久保留）；重组稿[17.3 知识点 1](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id1)与[知识点 3](../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id3)已完整区分忙等待、阻塞等待与死锁，问题随之消除并结案。

<a id="a3"></a>
## A3 `packaged_task` 与 `promise` 的过渡遗漏了线程执行什么函数

- **用户反馈与旧版本**　用户询问为何不能在 `join()` 后从打包任务取得结果。提交 `de6df33` 的 17.4 知识点 5 从“任务保存返回值”转向“主线程又该从哪里拿到这个数”，缺少直接运行普通函数时返回值由谁保存的说明。
- **已修订**　2026-11-29 的提交 `f687585` 给出了同一道加法的两种写法。第一种在启动前从任务取得 `future`，随后可以先 `worker.join()` 再 `result.get()`。第二种由普通线程函数调用 `promise.set_value()` 明确交付结果。对应的发包例子说明工作线程可以在本地发送完成时写入结果，随后继续发下一包。[当前 17.4 知识点 5](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id5)
- **核验范围**　登记时重新读取工作区该点的两个代码块，补齐测试所需头文件，并给第一段添加 `main` 和输出语句。两段均使用 Clang 以 C++11 模式编译运行，各输出 `7`。这项结果仅覆盖这两段加法代码。17.4 整篇的阅读确认仍以用户反馈为准。

<a id="a4"></a>
## A4 17.1 的起草材料和后来限定的三类来源适用时间不同

- **原文与证据**　17.1 初稿页首曾记载，起草时参考旧 17.1、Manning 第 1、2 章公开导览，并用 C++17 工作草案 N4659 正文核对规则。其中 Manning 对应的是章节导览。页首能证明当时列出的材料类别，无法单独证明每个知识点阅读过哪本书的哪一页。[17.1 正式稿](../Chapter17_concurrency_parallelism/note_17_1_thread_management.md)
- **影响与处理**　用户后来把新增知识的来源限定为两份指定 PDF 和三篇旧笔记。用获准材料回溯核对既有结论时，已逐点记录定位和核对日期；历史采用情况与回溯核对边界分别记录在[第 17 章来源记录](sources/chapter17.md#s17-1)。
- **结案结论（2026-12-26）**　用户批准将 17.1 页首统一为与 17.2–17.9 一致的正式版风格（移除“候选稿 / N4659 / 见文末”等过渡说明），并将初稿历史起草依据完整保留在[第 17 章来源记录](sources/chapter17.md#s17-1)，问题已结案。

<a id="a5"></a>
## A5 `future` 与 `optional` 的对照只有一侧定位到正文

2026-11-29 建立台账时，按知识点核对了[17.4 知识点 1](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id1)。清单 4.6 能支撑其中的 `future` 示例；两份指定 PDF 和三篇旧笔记中，本轮尚未定位到解释 C++17 `std::optional` 与 `std::nullopt` 的对应正文。这是材料定位缺口。若取得符合范围的出处，可在原编号回填并同步聊天报告；若要调整该段，等用户决定。[本次来源核对](sources/chapter17.md#optional-gap)

2026-11-29 补充：用 PDFKit 提取两份 PDF 全文后检索 `optional`、`nullopt`，均未找到相关正文，缺口确认。用户决定推迟到第 10 步集中处理。

- **结案结论（2026-12-26）**　用户批准保留[17.4 知识点 1](../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id1)中的 `std::optional` 对比作为**教学类比**，正式笔记原文零改动，并在[来源台账](sources/chapter17.md#optional-gap)标注说明，问题已结案。

<a id="a6"></a>
## A6 C++17 并行与原子特性超出指定材料范围

- **缺口**　原计划 17.8 包含 C++17 执行策略。用户提供的 Williams 为 C++11 第一版，第 8 章只讲自行实现并行 `for_each`、`find`、`partial_sum`（§8.5，PDF 259–275 页）；Meyers 只覆盖 C++11/14。`std::atomic<T>::is_always_lock_free` 同样没有正文出处。
- **处理**　2026-11-29 用户批准修订计划：17.5、17.8 不写这些 C++17 内容，推迟到第 10 步做最终决定。
- **结案结论（2026-12-26）**　用户确认继续保持不写 `std::execution::par` 与 `is_always_lock_free` 等 C++17 特性，第 17 章正式定型为 C++11/14 并发体系，问题已结案。

<a id="a7"></a>
## A7 旧 17.3 对原子指令和伪失败的表述不准确

- **原文与影响**　旧 17.3 知识点 3（`note_17_3_atomic_and_memory_model.md`，已留存于 Git 历史）写 `std::atomic` 把原子写“最小化到单个 CPU 指令”，警告又说对 `std::atomic<int>` 的 `count++` 是“单条原子指令”；同节示例只有两个线程，正文却说“三个线程共加 3 次”。旧 17.3 知识点 9 把伪失败写成“某一次即便交换成功，也仍然返回 `false`”。读者会以为原子操作必然无锁、伪失败时值已被改。
- **证据**　Williams 第 5 章引言（PDF 109 页）称原子操作“通常”缩减到 1~2 条指令；§5.2.1（112 页）说明库可用内部锁实现，只有 `atomic_flag` 保证无锁。§5.2.3（118 页）说明伪失败时值不变、未发生存储。本机 `std::atomic<Big>`（64 字节）的 `is_lock_free()` 为 `false`。
- **结案结论（2026-12-26）**　用户批准删除被完全替代的三篇旧笔记（`note_17_3_atomic_and_memory_model.md` 等，Git 历史永久保留）；重组稿[17.5 知识点 2](../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id2)与[知识点 6](../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id6)已按正确规则讲解并验证通过，问题随之消除并结案。

<a id="a8"></a>
## A8 旧 17.3 对 `relaxed`、`consume` 与 `release/acquire` 的同步边界表述过宽或不准确

- **原文与影响**　旧 17.3 知识点 7（`note_17_3_atomic_and_memory_model.md`，已留存于 Git 历史）称“单个线程内的原子操作都是顺序执行的，不允许指令重排”；旧 17.3 知识点 8 把 `consume` 描述为调用虚构接口 `x.release()` 后能确保读到第三次写；旧 17.3 知识点 9 称“发生在释放（release）操作之前的所有写操作，对其他线程的任何获取（acquire）操作都是可见的”。读者容易误以为不同原子变量的 `relaxed` 操作不可重排，或以为 `release/acquire` 具备跨变量全局同步效果。
- **证据**　Williams §5.3.3（PDF 131–132 页、清单 5.5）说明 `relaxed` 只禁止同一线程对**同一个**原子变量重排，不同变量可自由重排；PDF 137–140 页（清单 5.7、5.8）说明 `release/acquire` 仅在**同一原子变量**上**成对**同步，且 `acquire` 必须读到 `release` 写入的值（或其释放序列的值）；PDF 144–145 页（清单 5.10）说明 `consume` 保证的是读到发布指针后通过数据依赖链访问的目标对象可见，并无 `x.release()` 成员函数。
- **结案结论（2026-12-26）**　用户批准删除被完全替代的三篇旧笔记（`note_17_3_atomic_and_memory_model.md` 等，Git 历史永久保留）；重组稿[17.6 知识点 7](../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id7)、[知识点 8](../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id8)、[知识点 9](../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id9)已按准确同步边界撰写并核验通过，问题随之消除并结案。
