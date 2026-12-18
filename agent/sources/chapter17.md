# 第 17 章逐知识点来源对照

核对日期为 2026-12-18。每篇交付时，在聊天中给出同一份逐点对照，在此保留具体位置。下列 85 项对应当前工作区的 17.1–17.9。定位指向用来核对知识点的正文，范围是所列结论和例子。用户阅读、整篇验收及本轮任务另见[项目状态](../STATE.md)和[当前计划](../PLAN.md)。

## 材料与读法

- **Williams** 指用户提供的 `Anthony Williams - C++并发编程实战(中文版) (0) - libgen.lc.pdf`。PDF 第 3 页列有英文书名 *C++ Concurrency in Action* 和副标题 *Practical Multithreading*，正文按这份中文 C++11 版本的节号定位。第二版网页目录不作为该 PDF 的正文证据。
- **Meyers** 指用户提供的英文 `Scott_Meyers_Effective_Modern_C++.pdf`。按 Item（条款）号定位。本文所有页码均为 **PDF 阅读器从 1 开始的物理页码**，例如该 PDF 第 260 页对应印刷页 242。两本书在原工作区的仓库同级 `ebook/`，该目录在 Agent 工作区之外，沙箱无法直接读取；2026-11-29 用户改为在会话中上传两份 PDF，PDF 不放入仓库。换会话或换机器时按文件名定位，或请用户重新上传。版本辨别：Williams 共 527 页，Meyers 共 334 页。
- **旧笔记** 限于下列三份。第 17.1 旧稿 ①–④ 为并发背景、启动线程、线程标识与等待、首个多线程程序。第 17.2 旧稿 ①–④ 为互斥量与锁，⑤–⑦ 为 future 与 packaged_task，⑧–⑩ 为条件变量、生产消费与通知选择。旧 17.3 供对照原子及内存模型。具体用到的点在表内链接到原锚点。[旧 17.1][old1] · [旧 17.2][old2] · [旧 17.3][old3]
- **正文核对**表示本次从两份 PDF 的实际页面提取并读取了所列内容。直接沿用的旧例、原书清单片段、综合推导和自拟示例分开标注。没有历史讲义或聊天明示时，表中的可复核出处只说明这次核对到什么，初稿实际采用哪份资料仍待历史记录佐证。缺少正文支撑时在对应行标明。

<a id="s17-1"></a>
## 17.1 并发基础与线程管理

17.1 页首保留旧起草说明，记录了使用 N4659 正文及 Manning 第二版目录导览的历史。本表重新用获准的本地材料核对主体结论。历史上仅据导览定位的部分，不记作读过第二版正文。

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 并发、并行与进程/线程](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id1) | Williams §1.1.1 计算机系统中的并发、§1.1.2 并发的途径，10–14 页。§1.2.1–1.2.3，14–16 页。§1.3.1–1.3.2，16–17 页。 | [旧 17.1 ①][o1_1] 对应 C++11 前的背景。进程与线程的对比、并发与并行的解释为整理。 |
| [2. std::thread 的创建与执行](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id2) | Williams §2.1.1 启动线程，22–24 页。附录 D.7.1 线程构造，519–520 页。Meyers Item 35，259–260 页核对普通线程入口的返回值。 | [旧 17.1 ②][o1_2] 的创建规则。保留[旧 17.1 ④][o1_4] 的 `hello world.` 代码。 |
| [3. 线程传参、引用捕获与对象生命周期](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id3) | Williams §2.2 向线程函数传递参数，29–32 页。§2.1.1 清单 2.1，24–25 页。附录 A.5.1 捕获局部变量，334–336 页。 | 整数自增与 `std::ref(value)` 是笔记自拟例。书中传引用与局部对象失效的例子是其核对依据。 |
| [4. join、detach、joinable 与线程对象状态](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id4) | Williams §2.1.2–2.1.4，25–28 页。附录 D.7.1，520–524 页。Meyers Item 37，268–270 页列出可汇合与不可汇合的状态。 | 承接[旧 17.1 ③][o1_3] 的 `join`。状态表和 `associated_after` 片段为整理。 |
| [5. 线程所有权与移动](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id5) | Williams §2.3 转移线程所有权，32–35 页。附录 D.7.1，520–521 页。 | 移动后由谁负责收尾，覆盖仍关联线程的对象时的后果均有正文支撑。变量 `first`、`second` 为自拟演示。 |
| [6. 线程析构、异常与 RAII 管理](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id6) | Williams §2.1.1 清单 2.1，24–25 页。§2.1.3 特殊情况下的等待，清单 2.2、2.3，25–27 页。构造/析构见附录 D.7.1，519–520 页。Meyers Item 37，269–275 页可交叉核对 RAII。 | 沿用书中 `f()` 和 `thread_guard` 两种写法。例中辅助函数的示意实现与书中两份清单分别看待。 |
| [7. 线程标识、休眠与让出执行](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id7) | Williams §2.5 识别线程，38–39 页。D.7.1 的 `get_id`，523 页。D.7.2 的 `this_thread` 接口，524–526 页。 | [旧 17.1 ③][o1_3] 对应标识。休眠 10 毫秒片段是自拟示例。 |
| [8. thread_local 与线程局部存储](../../Chapter17_concurrency_parallelism/note_17_1_thread_management.md#id8) | Williams 附录 A.8 线程本地变量，341–342 页，含每线程独立实例、线程退出时析构、跨线程指针的寿命。 | 线程私有整数计数器为自拟示例。 |

<a id="s17-2"></a>
## 17.2 共享数据与互斥同步

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 竞态条件使结果依赖执行顺序，数据竞争导致未定义行为](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id1) | Williams §3.1、§3.1.1–3.1.2，40–43 页，图 3.1。§5.1.1–5.1.2，109–111 页区分内存位置和数据竞争。 | [旧 17.2 ①][o2_1] 的临界区概念是前置。双链表来自原书，电影票和普通整数是解释用例。 |
| [2. 读写链表共用一把 mutex，由 lock_guard 自动解锁](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id2) | Williams §3.2.1 C++ 中使用互斥量，43–44 页，清单 3.1。 | [旧 17.2 ①][o2_1]、[②][o2_2]、[③][o2_3] 提供互斥量、手动解锁与 RAII 的已有概念。链表代码来自原书。 |
| [3. 传出内部指针或引用可能让调用者绕过锁](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id3) | Williams §3.2.2，44–46 页，清单 3.2。§5.2.7，122–123 页阐述针对 `shared_ptr` 的原子访问。Meyers Item 19，143–144 页阐述共享计数。 | 泄露内部地址的回调来自清单。指针变量、不同副本和目标对象三层边界是结合引用计数与 §5.1.2 的整理。 |
| [4. 线程安全栈应把判空、取值和删除合成一次出栈操作](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id4) | Williams §3.2.3，46–52 页，清单 3.3–3.5。§5.1.1–5.1.2，109–111 页。Meyers Item 6，61–62 页展示 `vector<bool>` 的位存储与代理。 | 合并出栈步骤的接口来自原书。编号 42、17 和时序图为教学演绎。不同下标的说明综合了位存储与内存位置规则。 |
| [5. 用 std::lock 一起获取多把锁，避免加锁顺序造成死锁](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id5) | Williams §3.2.4–3.2.5，52–59 页，清单 3.6。§7.1.2–7.1.4，187–188 页解释饥饿、活锁及进展。 | 交换代码取自清单 3.6。持锁等待线程、回调的环形等待和饥饿表里的排队情境是综合说明。 |
| [6. 用 unique_lock 把独立计算移到锁外，缩短持锁时间](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id6) | Williams §3.2.6–3.2.8，59–63 页，`defer_lock`、移动、`get_and_process_data` 与比较两个对象的局限。§4.1.1，72–74 页核对等待时解锁。 | 承接[旧 17.2 ④][o2_4] 的 `unique_lock`。取数据、锁外计算、加锁写回选自 §3.2.8。 |
| [7. call_once 和局部 static 保护初始化，后续并发修改仍需同步](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id7) | Williams §3.3.1 保护共享数据的初始化过程，64–67 页，清单 3.11、3.12 及局部静态对象示例。 | 收、发共享同一 `once_flag` 的代码按书例简化。后续收发需要单独判断同步，依据原书的初始化边界。 |
| [8. 读写锁允许并发读取，const 查询写缓存时也要独占](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id8) | Williams §3.3.2，67–69 页，清单 3.13 的 Boost DNS 缓存。Meyers Item 16，121–124 页核对 `const` 查询内部写缓存。 | DNS 表根据书中两个成员函数整理。缓存可能写数据的补充来自 Meyers。 |
| [9. 递归锁允许同一线程重复加锁，定时锁支持限时等待](../../Chapter17_concurrency_parallelism/note_17_2_sharing_data_between_threads.md#id9) | Williams §3.3.3 嵌套锁，69 页。D.5.1–5.4，476–491 页，定时获取见 D.5.3，485–486 页。 | 递归加锁、尝试取得锁和限时获取的对照表，以及批量写入场景，按接口条件整理。 |

<a id="s17-3"></a>
## 17.3 条件变量与线程协作

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 队列为空时，消费者可以睡眠等待任务到来](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id1) | Williams §4.1，71–72 页的轮询与 100 毫秒休眠。§4.1.1，72–74 页引入条件变量。 | [旧 17.2 ⑧][o2_8] 的等待需求。消费者刚睡下时到货的时间顺序为讲解。 |
| [2. 队列保存任务，通知提醒消费者检查队列](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id2) | Williams §4.1.1，72–74 页，清单 4.1。Meyers Item 39，281–285 页核对条件与通知的区别。 | [旧 17.2 ⑨][o2_9] 提供 `produced_nums`、`notified` 和生产者入队片段。 |
| [3. wait 在睡眠前释放锁，返回前重新拿锁](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id3) | Williams §4.1.1，清单 4.1，72–74 页。D.2.1 的 `wait` 与谓词重载，388–389 页。 | 条件变量的已有概念见[旧 17.2 ⑧][o2_8]。带谓词的等待片段来自清单，时序图是整理。 |
| [4. 通知可能先到，睡前检查队列就不会错过已有任务](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id4) | Williams D.2.1 的 `notify_one/all`、`wait`，387–389 页。Meyers Item 39，281–285 页描述先通知后等待的情形。 | 结合[旧 17.2 ⑨][o2_9] 的队列状态，例中的任务 42、不同到达顺序为演绎。 |
| [5. 醒来后重新检查条件，再决定是否取任务](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id5) | Williams §4.1.1，73–74 页，D.2.1，388–389 页。Meyers Item 39，282–284 页。 | [旧 17.2 ⑨][o2_9] 的 `while (!notified)`。真正收到通知、但其他消费者先取走任务的分支是结合旧例的解释。 |
| [6. wait_and_pop 把等待和出队合起来，任务在锁外处理](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id6) | Williams §4.1.2 使用条件变量构建线程安全队列，75–79 页，清单 4.3–4.5。清单 4.4 是等待取值，清单 4.5 的 `try_pop(T&)` 在 79 页。 | [旧 17.2 ⑨][o2_9] 在同一轮中取完一批。与书中一次取一项的接口做对照。任务 1、2、3 为解释。 |
| [7. 一项任务可唤醒一个消费者，所有人都要响应时再广播](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id7) | Williams §4.1.2，79–80 页，比较一个数据项与多方响应事件。D.2.1，387–388 页。 | [旧 17.2 ⑩][o2_10] 比较两种通知。消费者都醒来但只有一人领到任务的表格为整理。 |
| [8. 限时等待要守住同一个截止时刻](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id8) | Williams §4.3.2–4.3.4，93–97 页，尤其 §4.3.3 清单 4.11（95–96 页）。D.2.1 的限时等待，389–393 页。 | 500 毫秒的 `wait_loop` 来自清单。第 490 毫秒被唤醒的时间线为讲解。 |
| [9. 关闭队列时叫醒所有消费者，取完剩余任务再退出](../../Chapter17_concurrency_parallelism/note_17_3_condition_variables.md#id9) | Williams §4.1.1 清单 4.1，72–74 页，最后一块数据令循环退出。§4.1.2，79–80 页，所有等待者都要响应时广播。 | 从[旧 17.2 ⑨][o2_9] 的持续循环扩展。共享 `closed`、排空后返回及两个消费者退出是笔记选定的设计，书中没有这段关闭代码。 |

<a id="s17-4"></a>
## 17.4 异步任务与结果传递

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 用 future 接收一次任务的结果](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id1) | Williams §4.2、§4.2.1，80–81 页，清单 4.6。Meyers Item 35，259–260 页，Item 38，276–277 页的共享状态。 | [旧 17.2 ⑤][o2_5] 提供 future 的已有概念。整数例来自清单。当前段末新增的 `std::optional` 对照另见下方待核对项。 |
| [2. async 提交函数，执行策略决定函数何时运行](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id2) | Williams §4.2.1，81–83 页，D.4.5，474–475 页。Meyers Item 36，263–268 页解释默认、异步、延迟策略。 | 在清单 4.6 的计算场景上显式设置 `launch::deferred`，是笔记改写。 |
| [3. wait 等就绪，get 取结果，限时等待还要识别延迟任务](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id3) | Williams §4.3.2，94 页的 35 毫秒例。D.4.1 的 `valid/wait/get` 及限时等待，451–454 页。Meyers Item 36，265–266 页。 | [旧 17.2 ⑥][o2_6] 使用等待“屏障”的说法。笔记区分等结果与等线程退出。 |
| [4. 用 packaged_task 把任务交给指定线程，提交者用 future 取回结果](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id4) | Williams §4.2.2 任务与期望，83–86 页，清单 4.8、4.9。 | 第一段 `return 7` 是[旧 17.2 ⑦][o2_7] 的例子。GUI 线程的任务队列来自清单 4.9，整数任务的队列时序图为改写。 |
| [5. 用 promise 写入结果，用 future 取回结果](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id5) | Williams §4.2.2，83–84 页。§4.2.3，86–87 页，清单 4.10 发包分支。D.4.4，468–471 页。D.7.1，522–523 页的 `join`。Meyers Item 35，259–260 页对照普通线程与任务取值。 | [旧 17.2 ⑦][o2_7] 对应打包任务。两种 `3 + 4` 是自拟对照。发完一个包时写入布尔值是书中场景。先前聊天已报告两种片段在 C++11 下验证得到 7。 |
| [6. 计算失败也能交付，调用者在 get 处收到异常](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id6) | Williams §4.2.4 为“期望”存储“异常”，87–89 页。D.4.4，470–472 页。 | 负数开平方与 `set_exception(current_exception())` 有正文对应。“负责交付者离开”和 `broken_promise` 见 89 页。 |
| [7. 多个线程读取同一结果时，各持一份 shared_future 副本](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id7) | Williams §4.2.5 多个线程的等待，89–91 页，图 4.1。D.4.1 的 `share`，451 页。D.4.2，454–460 页。 | 以两个读者取同一个整数和 Mermaid 图解释副本共享状态，属于笔记重述。 |
| [8. 最后一个 future 析构时，可能要等 async 启动的线程结束](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id8) | Meyers Item 38，276–280 页，尤其 278 页的三个条件。Williams D.4.5，474–475 页。 | 是否由 async 创建、是否实际异步、是否是最后一个关联者。任务已结束时无须再等。用 `write_report` 示意，非原书完整程序。 |
| [9. 只需通知一次完成时，用 `promise<void>` 和 `future<void>`](../../Chapter17_concurrency_parallelism/note_17_4_asynchronous_tasks_and_futures.md#id9) | Meyers Item 39，284–288 页，比较一次性通知与条件变量，并用共享 future 通知多方。Williams §4.1.2 末、§4.2，79–80 页。 | 设置 `port = 8080` 的启动通知为自拟示例，依据书中的一次性事件。 |

<a id="s17-5"></a>
## 17.5 原子类型与原子操作

2026-11-29 草稿在聊天交付，2026-11-30 正式文件已写入工作区并核对 9 个锚点（待用户阅读确认）。全部依据为从 PDF 实际提取的正文。示例统一改为默认内存序，由 Agent 用 Apple Clang 16 以 C++11 编译运行。

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 普通变量的自增要分读、改、写三步，并发修改会构成数据竞争](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id1) | Williams §5.1.2，111 页；§5.2 引言，112 页。Meyers Item 40，291 页的交错四步。 | 交错表按 Meyers 四步改为普通 `int`。`hits` 计数器为自拟示例，运行输出 200000。 |
| [2. 原子操作保证不可分割，但不等于无锁，也不等于单条指令](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id2) | Williams 第 5 章引言，109 页的“1~2 个 CPU 指令”；§5.2.1，112–113 页的 `is_lock_free` 与 `atomic_flag` 保证无锁。 | 结构体 `A` 来自[旧 17.3 ④][o3_4]，`Big` 为自拟。本机输出 true/true/false，属平台结果。纠正旧 17.3 ③“单条指令”的说法，见 [A7](../AUDIT.md#a7)。旧 17.3 ② 的“锁代价”只作引入背景。 |
| [3. atomic_flag 只能设置和清除，足以实现自旋锁](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id3) | Williams §5.2.2，115–116 页，清单 5.1。 | 清单 5.1 去掉 acquire/release 参数，属改写；`lock_guard` 用法为自拟，运行输出 200000。 |
| [4. atomic\<bool\> 用 load、store、exchange 读写，原子对象不能拷贝](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id4) | Williams §5.2.3，117 页；§5.2.2，116 页的不可拷贝理由。Meyers Item 40，295–296 页 `load/store` 转移值。 | `b(true)`、`load/store/exchange` 片段来自 117 页并去掉内存序参数。`bool_spinlock` 为自拟，对应[旧 17 章 README](../../Chapter17_concurrency_parallelism/README.md) 原书习题 2。拷贝编译失败已实测。 |
| [5. 比较/交换只在当前值等于预期值时写入，失败时改写 expected](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id5) | Williams §5.2.3，117 页。 | 中文版 117 页“当两值相等时，存储预期值”为误译，按同页上下文和函数签名写作存入期望写入的新值。认领状态示例为自拟，输出 `claimed`、`seen 1`。 |
| [6. weak 版本可能伪失败，要放进循环；strong 版本适合单次判断](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id6) | Williams §5.2.3，118 页；§5.2.5，120 页的“缺失操作用 `compare_exchange_weak` 循环完成”。 | 书中循环片段原样保留。翻倍示例为自拟，十线程输出 1024。“循环用 weak、单次用 strong”沿用[旧 17.3 ⑨][o3_9]，旧稿“交换成功也返回 false”的表述不采用，见 [A7](../AUDIT.md#a7)。 |
| [7. 指针和整型提供 fetch_ 系列，一个表达式里的多次原子操作合起来并不原子](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id7) | Williams §5.2.4–5.2.5，119–120 页。Meyers Item 40，290 页（`cout << ai` 只有读取原子）、296 页（两步操作整句不原子）。 | 指针例来自 120 页，去掉内存序片段；中文版“p减1，并返回原始值”注释与断言矛盾，按断言改为新值，运行断言通过。整数四种写法为自拟，输出 5、7、7、9。`n = n + 1` 的结论为依据 Meyers 两处的推导。[旧 17.3 ③][o3_3] 的 `fetch_add` 概念沿用。 |
| [8. 自定义类型要满足按字节拷贝和比较才能原子化，另有非成员版本的原子函数](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id8) | Williams §5.2.6，120–121 页；§5.2.7，122–123 页的 `atomic_` 前缀函数与 `shared_ptr` 例。 | `Point` 交换为自拟，已运行。`shared_ptr` 例来自 123 页，补全 `my_data` 后运行输出 42。 |
| [9. volatile 用于特殊内存，不能用来做线程同步](../../Chapter17_concurrency_parallelism/note_17_5_atomic_types_and_operations.md#id9) | Meyers Item 40，289–297 页，含 291 页计数器、292–293 页 `valAvailable`、292 页脚注 6（顺序保证限于顺序一致）、293–295 页特殊内存、297 页 `volatile std::atomic<int>`。 | 并发传信号例综合[旧 17.3 ①][o3_1]与 Meyers 292–293 页；计数器与 `hw_port` 例来自 Meyers 291、297 页。对比表为整理。 |

<a id="s17-6"></a>
## 17.6 内存模型与内存序

2026-12-01 草稿在会话交付，2026-12-02 获用户批准写入正式文件 `note_17_6_memory_model_and_memory_ordering.md`（12 点，待用户阅读确认）。全部依据为从两份 PDF 实际提取的正文及旧 17.3，可执行示例均已补足外壳并以 Apple Clang 16.0.0、C++11 编译运行验证。

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与核对边界 |
|---|---|---|
| [1. 内存模型界定内存位置边界，并保证单变量有统一的修改顺序](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id1) | Williams §5.1 引言、§5.1.1–5.1.3，109–112 页（内存模型定位、图 5.1、对象与内存位置四原则、修改顺序）。 | `PacketHeader` 依据图 5.1 改写，按译者注改为标准未命名 0 宽度位域 `unsigned : 0;`；回链 17.2 知识点 4。 |
| [2. 编译器重排、CPU 乱序与多核缓存会打破代码书写顺序](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id2) | Williams §5.3 引言，123–125 页（清单 5.2）；§5.3.3 非排序一致内存模型，130–131 页。Meyers Item 40，292 页（独立赋值重排与硬件乱序）。 | 承接[旧 17.3 ①][o3_1]的重排背景与[旧 17.3 ⑥][o3_6]的“原子性 vs 内存序”区分。清单 5.2 修正原文 `sleep` 与 `"\m"` 笔误为 `sleep_for` 与 `"\n"`。 |
| [3. 同步发生只在原子操作之间建立，把写线程和读线程连起来](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id3) | Williams §5.3 引言、§5.3.1，124–126 页。 | 复用清单 5.2 的 `data_ready` 读写拆解表，属教学整理。 |
| [4. 先行发生串联单线程序前与跨线程同步，消除普通变量的数据竞争](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id4) | Williams §5.3.2，126–127 页（清单 5.3、序前与线程间先行传递性）；§5.3 图 5.2，125 页。 | 保留清单 5.3 原例；Mermaid 因果链图依据图 5.2 绘制。 |
| [5. 六种 memory_order 对应三种内存模型，不同操作有各自的合法标签](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id5) | Williams §5.3.3 引言，127 页（六选项、三模型、架构开销）；§5.2.2，115–116 页（`clear`/`test_and_set` 标签限制）；§5.2.3，118–119 页（CAS 双内存序参数）。 | 承接[旧 17.3 ⑥][o3_6]的六种选项表（注明分组口径差异）。CAS 等价片段取自 119 页，兑现 17.5 知识点 6 伏笔。 |
| [6. memory_order_seq_cst 保证全局单一总序，最直观但同步代价最高](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id6) | Williams §5.3.3 排序一致队列，128–130 页（清单 5.4、图 5.3）。Meyers Item 40 脚注 6，292 页（优先坚持 `seq_cst`）。 | 承接[旧 17.3 ⑩][o3_10]的默认序定位。保留清单 5.4 原例，反证推理按 129–130 页整理。 |
| [7. memory_order_relaxed 只保原子性与单变量修改顺序，不提供跨线程同步](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id7) | Williams §5.3.3 自由序列，131–137 页（清单 5.5、计数员与记事本类比 136–137 页）。 | 保留清单 5.5 原例；沿用[旧 17.3 ⑦][o3_7]的 100 线程计数器例。不采用旧 17.3 ⑦“单线程内所有原子操作不允许重排”的过宽说法，见 [A8](../AUDIT.md#a8)。 |
| [8. release 与 acquire 成对建立同步，acq_rel 可在多线程间传递](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id8) | Williams §5.3.3 获取-释放序列，137–143 页（清单 5.7、5.8、5.9 及 143 页单变量 `sync` 合并例、锁与 `acquire/release` 类比）。 | 承接[旧 17.3 ⑨][o3_9]的屏障直觉与三线程 `acq_rel` 场景。修正清单 5.8 放错行的注释；不采用旧 17.3 ⑨“对其他线程任意 acquire 都可见”的说法，见 [A8](../AUDIT.md#a8)。 |
| [9. memory_order_consume 只保证数据依赖链上的可见性，实战通常改用 acquire](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id9) | Williams §5.3.3 数据相关性，143–146 页（清单 5.10、`kill_dependency`）。 | 承接[旧 17.3 ⑧][o3_8]的数据依赖对比提醒。清单 5.10 修正 `sleep` 为 `sleep_for`；不采用旧 17.3 ⑧虚构 `x.release()` 等表述，见 [A8](../AUDIT.md#a8)。 |
| [10. 释放序列让多个消费者的读-改-写共享同一次 release 发布](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id10) | Williams §5.3.4，146–148 页（清单 5.11、图 5.7）。 | 依据清单 5.11 简化为 3 线程极简示例（`data` + `count`），补 Mermaid 图与 `acquire` vs `acq_rel` 对比表。 |
| [11. 内存栅栏把同步点放在栅栏处，原子操作与栅栏都能安全发布非原子数据](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id11) | Williams §5.3.5–5.3.6，149–152 页（清单 5.12、150 页反例、清单 5.13、152 页自旋锁同步原理）；§5.2.2 清单 5.1，116 页。 | 由清单 5.13 去掉 `main` 样板简化为核心双线程对比并配 Mermaid 图；提取清单 5.1 `lock`/`unlock` 两行核心代码回扣 17.5 知识点 3。 |
| [12. 概念辨析：四种一致性模型与 C++ 内存序不是一回事](../../Chapter17_concurrency_parallelism/note_17_6_memory_model_and_memory_ordering.md#id12) | 旧 17.3 知识点 5、10；两份指定 PDF 未使用。 | 概念沿用[旧 17.3 ⑤][o3_5]的四种一致性模型及[旧 17.3 ⑩][o3_10]的工程对应关系，补充对照表与概念分界（Agent 整理）。 |

<a id="s17-7"></a>
## 17.7 并发数据结构：从加锁到无锁

2026-12-07 草稿在会话交付，2026-12-11 获用户批准写入正式文件 `note_17_7_concurrent_data_structures_from_locks_to_lock_free.md`（11 点，用户已读完并推进至 17.8）。全部依据为从 Williams PDF 第 6、7 章实际提取的正文；Meyers 与三篇旧笔记 **本篇未使用**。细粒度队列、手递手链表、无锁栈与版本号结构核心片段已补足外壳并以 Apple Clang 16、C++11 编译运行通过。

| 当前知识点 | 可复核的资料正文（PDF 页） | 例子与简化说明 |
|---|---|---|
| [1. 并发数据结构设计的两大目标：既要线程安全，又要尽量减少串行化](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id1) | Williams §6.1–6.1.1，153–155 页（安全底线与最小化序列化四问）；§6.2.1–6.2.2，155–161 页仅回链。 | 对照表回链 17.2 知识点 4、17.3 知识点 6。 |
| [2. 细粒度锁队列用虚拟节点分离头尾，让入队和出队真正并发](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id2) | Williams §6.2.3，161–168 页（图 6.1、清单 6.4–6.6）。 | 由清单 6.6 提取 `push`/`pop_head` 核心片段并配 Mermaid 分离图；后台补足外壳实测通过。 |
| [3. 查询表靠哈希分桶加读写锁扩容并发，链表靠手递手加锁按节点并发](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id3) | Williams §6.3.1–6.3.2，176–185 页（清单 6.11、6.13）。 | 三结构对照表据 177–178 页整理；由清单 6.13 提取 `for_each` 核心手递手循环并配 Mermaid 图，后台实测通过。 |
| [4. 阻塞、非阻塞有锁、无锁与无等待：分清不同进度保证的强弱](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id4) | Williams §7.1–7.1.3，186–188 页（清单 7.1 自旋锁）。 | 四档对比表据 186–188 页整理；摘清单 7.1 `lock`/`unlock` 两行回扣 17.5 知识点 3。 |
| [5. 无锁结构的利与弊：容忍线程挂起、无死锁，但实现复杂且吞吐未必更高](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id5) | Williams §7.1.4，188–189 页（并发最大化、鲁棒性、活锁、原子开销与缓存乒乓、平台 `is_lock_free`）。 | 利弊对比表与选型速查为正文提炼整理。 |
| [6. 无锁栈靠 CAS 循环原子更新栈顶，用 shared\_ptr 避开出栈拷贝异常](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id6) | Williams §7.2.1，189–192 页（清单 7.2–7.3）。 | 由清单 7.3 精简类外壳保留 `node`/`push`/`pop` 核心片段；后台补足清理外壳实测通过。 |
| [7. 无锁结构最大的拦路虎：出栈节点不能直接 delete，否则触发悬空指针](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id7) | Williams §7.2.2，193–197 页（清单 7.4–7.5、图 7.1）。 | 悬空指针竞态 Mermaid 图据 191、193 页整理；延迟回收代码由清单 7.4–7.5 提炼核心分支。 |
| [8. 风险指针让线程访问节点前先占座，没人指着时再安全删除](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id8) | Williams §7.2.3，197–199 页（清单 7.6 风险指针 `pop` 与二次核对循环）。 | 由清单 7.6 精简核心占座与回收代码并配 Mermaid 流程图。 |
| [9. 引用计数回收不能盲信 shared\_ptr，手写需拆成外部计数和内部计数](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id9) | Williams §7.2.4，205–210 页（清单 7.9–7.11）。 | 由清单 7.10–7.11 提炼 `counted_node_ptr`/`node` 结构与 Mermaid 流程，说明对平台 DWCAS 的依赖。 |
| [10. 无锁内存序优化铁律：先用 seq\_cst 写对，再按依赖放宽并借力释放序列](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id10) | Williams §7.2.5，210–212 页（清单 7.12）；§7.3.1，227–228 页。 | 摘取 211 页 `push` 与 `increase_head_count` 两段 CAS 内存序对比，回链 17.6 知识点 10 释放序列。 |
| [11. 无锁最后两大关卡：用版本号防 ABA，用线程互助消灭忙等待](../../Chapter17_concurrency_parallelism/note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id11) | Williams §7.2.6，223–226 页（清单 7.20–7.21 线程互助）；§7.3.3–7.3.4，228–229 页（ABA 问题与版本号、识别忙等待与互助）。 | ABA 流程配 Mermaid 图；`TaggedPtr` 版本号结构为自拟示意，后台以 C++11 编译验证通过（本机 `is_lock_free() == true`）。 |

<a id="s17-8"></a>
## 17.8 并发代码设计与性能

2026-12-16 草稿在会话交付并获用户批准写入正式文件 `note_17_8_designing_concurrent_code_and_performance.md`（2026-12-17 按用户要求在知识点 4 后增补“内存对齐与内存填充”为知识点 5，共 10 点，用户已读完并推进至 17.9）。主体依据为从 Williams PDF 第 8 章（231–275 页）与 Meyers Item 35–36（PDF 259–266 页，印刷 241–248 页）实际提取的正文；知识点 5 的 C++11 自然对齐与 `alignas`/`alignof` 对比系用户批准增补的 C++11 语言基础补充；三篇旧笔记 **本篇未使用**；C++17 并行执行策略按 [问题 A6](../AUDIT.md#a6) 留空。线程数计算、`padded_counter`/`AlignedCounter`、`join_threads`、并行 `accumulate`/`for_each`/`find` 均已补足外壳以 Apple Clang `-std=c++11 -Wall -Wextra -pthread` 零警告编译运行通过。

| 当前知识点 | 可复核的资料正文（PDF 页） | 例子与简化说明 |
|---|---|---|
| [1. 线程间划分工作的三种套路：提前分块、递归拆分、按任务分工与流水线](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id1) | Williams §8.1、§8.1.1–8.1.3，231–239 页（清单 8.1 限线程思路、视频解码流水线例）。 | 三方式对比表与四阶段流水线 Mermaid 图为正文综合整理。 |
| [2. 线程数不是越多越好：硬件并发数、超额认购与切换代价](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id2) | Williams §8.2.1、§8.2.5，239–240、243 页，清单 8.2/8.7（248、260 页）；Meyers Item 35，259–263 页（三种线程含义、`system_error`、超额认购与缓存冷启动/污染）。 | 线程数计算模板摘自清单 8.2/8.7 简化，后台以 C++11 编译运行通过。 |
| [3. 缓存乒乓与伪共享：没改同一个变量，为什么多核还是卡成单核？](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id3) | Williams §8.2.2–8.2.3，240–242 页；§8.3.2 填充排查法，246–247 页。 | 缓存乒乓 Mermaid 图与 `padded_counter` 填充示意据 §8.2.3、§8.3.2 简化整理，后台实测通过。 |
| [4. 数据紧凑与访问模式：同一线程紧挨着放，跨线程隔开，矩阵分块更吃缓存](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id4) | Williams §8.2.4、§8.3.1–8.3.2，242–247 页（1000×1000 矩阵切法对比、锁与数据同/异缓存行权衡、三条布局原则）。 | 矩阵对照表与选型 Mermaid 图据正文数据整理；配图 `images/matrix_blocking_comparison.png` 由 Agent 据 245 页 1000×1000 切块数据编程绘制（原书 244 页图 8.3 仅示意单元素乘法定义）。 |
| [5. 内存对齐与内存填充：先分清“地址规矩”和“塞空字节”，再选对防伪共享写法](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id5) | 缓存行与 `char padding[...]` 防伪共享：Williams §8.2.3、§8.3.2，242、246–247 页（正文已读）；对齐提及：Williams §5.1.1（110 页）、Meyers Item 15（115 页）。C++11 默认对齐规则与 `alignas`/`alignof` 对比：两份 PDF 无专节展开，系 2026-12-17 按用户要求增补的 C++11 标准语言基础。 | `PaddedCounter`/`AlignedCounter` 对比代码为自拟示例，经 Apple Clang C++11 实测通过（`sizeof` 分别为 72/64、`alignof` 分别为 8/64）；配图 `images/alignment_vs_padding.png` 由 Agent 按 `draw-note-diagram` 技能编程绘制。 |
| [6. 并行算法中的异常安全：别让未捕获异常和未汇合线程触发 terminate](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id6) | Williams §8.4.1，247–255 页（清单 8.2–8.5）。 | `join_threads` 守卫取自 252 页，`std::async` 版 `parallel_accumulate` 由清单 8.5 简化，后台实测通过。 |
| [7. 可扩展性与 Amdahl 定律：为什么核数翻 100 倍，程序可能连 3 倍都提不到？](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id7) | Williams §8.4.2，255–256 页（可扩展性、Amdahl 公式及 `f_s=0`、`f_s=1/3` 算例）。 | 数值对照表与瓶颈 Mermaid 图由 Agent 据公式整理。 |
| [8. 用多线程隐藏延迟与提高响应能力：别让 CPU 干等 I/O，别让界面卡死](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id8) | Williams §8.4.3–8.4.4，256–259 页（杀毒软件例、清单 8.6 GUI 分离）；Meyers Item 35–36，262、264–265 页（GUI 显式指定 `std::launch::async`）。 | 协作 Mermaid 图与后台取消循环由清单 8.6 简化整理。 |
| [9. 实战一：并行 for_each——手写分块版 vs std::async 递归版](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id9) | Williams §8.5.1，259–261 页（清单 8.7–8.8）。 | 两种路线表据正文对比整理；示例代码取自清单 8.8 精简，后台实测正常路径与异常传播通过。 |
| [10. 实战二：带提前终止的并行 find 与带前后依赖的并行 partial_sum](../../Chapter17_concurrency_parallelism/note_17_8_designing_concurrent_code_and_performance.md#id10) | Williams §8.5.2–8.5.3，261–275 页（清单 8.9–8.13）。 | `find` 核心循环由清单 8.10 简化并实测通过；`partial_sum` 流水 Mermaid 图据 267 页分块例整理（修正中文 PDF 第 267 页 `24+21=55` 印误为 `45`）。 |

<a id="s17-9"></a>
## 17.9 线程池与线程中断

2026-12-18 草稿在会话交付并获用户批准写入正式文件 `note_17_9_thread_pools_and_thread_interruption.md`（8 点，813 行，待用户阅读确认）。依据为从 Williams PDF 第 9 章（277–303 页）、Meyers Item 35–37（PDF 259–263、267、272–275 页）实际提取的正文，以及旧章 [README 习题 1](../../Chapter17_concurrency_parallelism/README.md)；三篇旧笔记 **本篇未使用**；严格限定 C++11/14，不引入未获授权的 C++17 `invoke_result_t` 或 C++20 `jthread`/`stop_token`。全部 6 组核心 C++11 实现已补足外壳以 Apple Clang 16.0.0 (`-std=c++11 -Wall -Wextra -pthread`) 零警告编译运行通过；高清配图 `images/thread_pool_work_stealing.png` 由 Agent 按 `draw-note-diagram` 技能编程绘制并视觉自检通过。

| 当前知识点 | 可复核的资料正文（PDF 页） | 旧稿、例子与简化说明 |
|---|---|---|
| [1. 最简单的线程池：固定线程、任务队列与成员声明顺序铁律](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id1) | Williams §9.1（277 页，公务车池类比与设计三问）、§9.1.1（277–279 页，清单 9.1）；Meyers Item 35（262–263 页，系统线程池与自建时机）、Item 37（272–273、275 页，`std::thread` 放成员列表最后）。 | 三篇旧笔记未使用。示例由清单 9.1 简化并补 `hardware_concurrency()==0` 兜底（修正 PDF 279 页 `worker_queue`/“数据”印误），C++11 实测通过。 |
| [2. 提交任务返回 future：为什么 std::function 装不下 packaged\_task，必须自写 function\_wrapper](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id2) | Williams §9.1.2（280–283 页，清单 9.2 `function_wrapper` 与 `submit()`、清单 9.3 `parallel_accumulate` 块粒度与异常安全）。 | 三篇旧笔记未使用。`function_wrapper` 与 `submit()` 由清单 9.2 简化并经 C++11 实测（含异常重抛）；Mermaid 图为整理；未照抄清单 9.3 漏参代码。 |
| [3. 面试手写通用线程池：变参 enqueue、shared\_ptr 适配与条件变量优雅关池](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id3) | 旧章 [README](../../Chapter17_concurrency_parallelism/README.md) 习题 1（L60–74）；Meyers Item 36（267 页，C++11 变参 `result_of<F(Ts...)>::type`）；Williams §4.1.1–4.1.2、§9.1.1–9.1.2（278–282 页）。 | 覆盖旧 README 习题 1（修正 `p`/`pool` 与 `life`/`meaning` 两处笔误）；`shared_ptr<packaged_task>` + CV 通用实现与对比表为面试综合整理，C++11 实测通过（含排空剩余任务）。 |
| [4. 等待依赖任务的致命陷阱：线程池死锁与 run\_pending\_task() 解法](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id4) | Williams §9.1.3（283–285 页，清单 9.4 `run_pending_task()`、清单 9.5 基于线程池的并行快排）。 | 三篇旧笔记未使用。代码由清单 9.4–9.5 简化（修正 PDF 285 页清单 9.5 误多 `!` 的编译/逻辑错），2 线程小池实测递归快排零死锁；对比 Mermaid 图为整理。 |
| [5. 告别单全局队列热点：用 thread\_local 本地队列消灭锁竞争与缓存乒乓](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id5) | Williams §9.1.4（285–287 页，清单 9.6 `thread_local` 本地队列、无锁全局队列仍缓存乒乓、分治负载不均）。 | 三篇旧笔记未使用。代码由清单 9.6 简化（补全原书漏掉的 `std::move(f)`）并经 C++11 实测。 |
| [6. 工作窃取 (Work Stealing)：自己队头 LIFO 吃热缓存，空闲线程队尾 FIFO 偷大块](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id6) | Williams §9.1.5（287–292 页，清单 9.7 `work_stealing_queue`、清单 9.8 工作窃取池与环状扫描、动态扩缩容尾注）；Meyers Item 35（262 页，工业调度器采用 work-stealing）。 | 三篇旧笔记未使用。代码由清单 9.7–9.8 精简（修正清单 9.8 单循环建队列+启线程的数据竞争 BUG，拆为双循环）并实测通过；配图 `images/thread_pool_work_stealing.png` 由 Agent 据 §9.1.4–§9.1.5 编程绘制并视觉核验。 |
| [7. 协作式线程中断：为什么不能强杀线程，以及 interruptible\_thread 安全退出链路](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id7) | Williams §9.2–§9.2.2（292–294 页，清单 9.9 `interruptible_thread`、`interruption_point()`）、§9.2.6（300 页，顶层 `catch` 防 `terminate`）、§9.2.7（301–303 页，清单 9.13 先全中断再全 `join`）；Meyers Item 37（274–275 页及脚注 3）。 | 三篇旧笔记未使用。代码整合清单 9.9 与 §9.2.2/§9.2.6 并经 C++11 实测（验证 RAII 栈回溯）；修正 PDF 300 页“异常传入析构函数”误译；时序 Mermaid 图为整理。 |
| [8. 中断沉睡中的阻塞等待：条件变量的竞态缝隙与 condition\_variable\_any 根治方案](../../Chapter17_concurrency_parallelism/note_17_9_thread_pools_and_thread_interruption.md#id8) | Williams §9.2.3（294–297 页，清单 9.10–9.11 `notify_all`、RAII 守卫与 1ms 超时）、§9.2.4（297–299 页，清单 9.12 `condition_variable_any` + `custom_lock`）、§9.2.5（299–300 页，`future::wait_for` 兜底）。 | 三篇旧笔记未使用。`custom_lock` 由清单 9.12 简化并与方案 A/`future` 版均经 C++11 实测（含 30 轮竞态窗口压测；修正 PDF 299 页 `uf.wait_for` 多写 `lk` 且漏 `)` 的编译错）；对比表与时序 Mermaid 图为整理。 |

<a id="optional-gap"></a>
## 待补证的位置

17.4 知识点 1 的 C++17 `std::optional` 与 `std::nullopt` 对比在当前笔记中可见。清单 4.6 只支撑 future 一侧。本次对两份 PDF 正文和三份指定旧稿未定位到相应 optional 说明，因此将这部分标为**来源待确认**。保留原文，等用户给出来源或决定处理。[问题 A5](../AUDIT.md#a5)

后续笔记写入或用户改动某一知识点时，重新核对受影响的行。聊天报告应交代书中正文与笔记补例分别支撑什么。

[old1]: ../../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md
[o1_1]: ../../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md#id1
[o1_2]: ../../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md#id2
[o1_3]: ../../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md#id3
[o1_4]: ../../Chapter17_concurrency_parallelism/note_17_1_thread_basics.md#id4
[old2]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md
[o2_1]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id1
[o2_2]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id2
[o2_3]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id3
[o2_4]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id4
[o2_5]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id5
[o2_6]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id6
[o2_7]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id7
[o2_8]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id8
[o2_9]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id9
[o2_10]: ../../Chapter17_concurrency_parallelism/note_17_2_synchronization_primitives.md#id10
[old3]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md
[o3_1]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id1
[o3_3]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id3
[o3_4]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id4
[o3_5]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id5
[o3_6]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id6
[o3_7]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id7
[o3_8]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id8
[o3_9]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id9
[o3_10]: ../../Chapter17_concurrency_parallelism/note_17_3_atomic_and_memory_model.md#id10
