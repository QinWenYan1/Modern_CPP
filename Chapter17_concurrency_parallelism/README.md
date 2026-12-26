# 📘 Chapter 17 - 并发与并行 (Concurrency and Parallelism)

> **章节定位**：C++ 拓展部分第一篇——基于 Williams《C++ 并发编程实战》第 1 版与 Meyers《Effective Modern C++》相关条款重组的 C++11/14 并发与并行 9 篇完整体系（共 85 个知识点），上接第 16 章模板与泛型编程，下启第 18 章开发工具链。  
> 本章涵盖：线程管理、互斥同步、条件变量、异步任务与期物、原子类型、内存模型与内存序、并发数据结构、并发性能与内存对齐、线程池与协作式中断

[← 上一章：第 16 章 - 模板与泛型编程](../Chapter16_templates_and_generic_programming/README.md) · [↑ 返回根目录](../README.md) · [→ 下一章：第 18 章 - C++ 开发工具](../Chapter18_extension/README.md)

---

## 📋 章节导航与重难点

### 17.1 [并发基础与线程管理 (Concurrency Basics and Thread Management)](./note_17_1_thread_management.md)
- **核心**：
  - 区分并发(concurrency)与并行(parallelism)，以及进程(process)与线程(thread)的地址空间和协作模型
  - `std::thread` 构造即启动执行线程，通过 `join()`、`detach()` 与 `joinable()` 管理线程关联状态
  - 线程所有权(ownership)仅支持移动不可拷贝，结合 RAII 守卫(scoped thread / guard)保障异常安全收尾
  - 线程标识 `std::thread::id`、`sleep_for`/`yield` 调度提示，以及 `thread_local` 线程局部存储(thread-local storage)
- **难点**：
  - `joinable()` 仅表示对象仍关联执行线程，不代表线程函数是否仍在运行
  - 析构或移动赋值覆盖仍处于 `joinable()` 状态的 `std::thread` 会直接调用 `std::terminate()` 终止程序
  - `std::ref` 与引用捕获不能延长局部对象生命周期，且 `sleep`/`yield` 无法替代线程同步

### 17.2 [共享数据与互斥同步 (Sharing Data Between Threads)](./note_17_2_sharing_data_between_threads.md)
- **核心**：
  - 区分竞态条件(race condition)、数据竞争(data race)与数据结构不变量(invariant)
  - 互斥量(mutex)与临界区(critical section)保护，使用 `std::lock_guard` 实现异常安全自动解锁
  - 合并接口（如线程安全栈的 `pop`）消除固有竞态，配合 `std::lock` 一次性获取多把锁避免死锁(deadlock)
  - `std::unique_lock` 支持推迟加锁(`defer_lock`)、中途解锁以缩小持锁范围及所有权转移
  - 一次性初始化 `std::call_once` / 局部 `static`、读写锁(shared lock)、递归锁(`std::recursive_mutex`)与定时锁(`std::timed_mutex`)
- **难点**：
  - 向锁外传出受保护数据的指针或引用会让调用者绕过锁机制，破坏数据不变量
  - 成员函数各自加锁不等于接口线程安全，`empty()` 与 `top()`/`pop()` 分步调用仍存在竞态窗口
  - `const` 查询若在内部惰性写入缓存同样属于写操作，使用共享锁会触发数据竞争

### 17.3 [条件变量与线程协作 (Condition Variables and Thread Coordination)](./note_17_3_condition_variables.md)
- **核心**：
  - 条件变量(condition variable)取代轮询(polling)，让线程在共享状态未就绪时睡眠等待并在变化后被唤醒
  - `wait(lock, pred)` 的原子协作流程：睡眠前释放互斥锁，返回前重新加锁并复查谓词(predicate)
  - `wait_and_pop` 将等待与出队合二为一，取出任务后在锁外处理以提升多消费者并发度
  - `notify_one()` 与 `notify_all()` 的分工、限时等待(`wait_until` / `wait_for`)以及队列优雅关闭(graceful shutdown)
- **难点**：
  - 通知(notification)本身不会被持久保存，必须依靠受锁保护的共享状态配合谓词防止错过通知(lost wakeup)
  - 必须使用带谓词的 `wait` 或 `while` 循环复查条件，防止虚假唤醒(spurious wakeup)或其他消费者抢先取走任务
  - 循环限时等待若反复传入相对时长会不断延长总超时，必须锁定统一的截止时刻(deadline)

### 17.4 [异步任务与结果传递 (Asynchronous Tasks and Futures)](./note_17_4_asynchronous_tasks_and_futures.md)
- **核心**：
  - 期物(future)与共享状态(shared state)模型，一次性在线程间传递计算结果或跨线程异常
  - 三种任务提交与交付机制：`std::async`、`std::packaged_task` 与 `std::promise` 的职责分工
  - `wait()`、`get()`、`valid()` 与限时状态检查(`ready` / `timeout` / `deferred`)，以及 `promise<void>` / `future<void>` 一次性完成通知
  - 多线程并发读取同一结果时，通过 `std::shared_future` 为每个等待者分发独立副本
- **难点**：
  - 默认策略调用 `std::async` 允许延迟求值(`std::launch::deferred`)，不保证一定会开启新线程
  - 对 `deferred` 状态任务循环调用 `wait_for` 永远不会触发执行，需要显式调用 `wait()` 或 `get()`
  - 源自实际异步执行的 `std::async` 的最后一个关联 `future` 在析构时会阻塞等待后台线程结束

### 17.5 [原子类型与原子操作 (Atomic Types and Operations)](./note_17_5_atomic_types_and_operations.md)
- **核心**：
  - 原子操作(atomic operation)保证单次读写或读-改-写(read-modify-write)不可分割，消除数据竞争
  - `std::atomic_flag` 是标准唯一保证无锁的原子类型，可用 `test_and_set()` 与 `clear()` 实现自旋锁(spinlock)
  - `std::atomic<bool>` 的 `load()`、`store()`、`exchange()` 与不可拷贝语义，以及用 `is_lock_free()` 检测底层无锁支持
  - 比较/交换原语 CAS(compare-and-swap)：`compare_exchange_weak()` 与 `compare_exchange_strong()` 的失败回写语义
  - 整型与指针的 `fetch_add` 等复合原子操作、可平凡拷贝自定义类型的原子化与非成员原子函数
- **难点**：
  - 原子操作不等同于无锁实现或单条 CPU 指令，也不规定多个线程的执行先后顺序
  - 同一表达式中的多次原子操作（如 `n = n + 1`）合起来并不原子，中间仍可被其他线程插队
  - `compare_exchange_weak` 可能出现伪失败(spurious failure)而须配合循环，且 `volatile` 只管特殊硬件内存、不能做线程同步

### 17.6 [内存模型与内存序 (Memory Model and Memory Ordering)](./note_17_6_memory_model_and_memory_ordering.md)
- **核心**：
  - 内存模型(memory model)界定内存位置(memory location)与单变量全局修改顺序(modification order)
  - 串联单线程序前(sequenced-before)与跨线程同步发生(synchronizes-with)，构建可传递的先行发生(happens-before)因果链
  - 六种 `std::memory_order` 对应的三种内存模型：`seq_cst` 全局单一总序、`acquire`/`release`（含 `acq_rel`/`consume`）成对同步与 `relaxed` 宽松序
  - 释放序列(release sequence)支持多消费者 RMW 延续同一次发布，内存栅栏(memory fence)可安全发布非原子数据
  - 辨析分布式四大一致性模型（线性、顺序、因果、最终一致性）与 C++11 内存序的概念差异
- **难点**：
  - 结构体中相邻位域(bit-field)共享同一内存位置，多线程并发写不同位域仍构成数据竞争
  - `release`/`acquire` 仅保证成对同步而非全局总序，不同观察者对无关变量的修改可能看到相反顺序
  - `memory_order_consume` 仅保护数据依赖链且极易误用，工程实战通常改用 `memory_order_acquire`
  - 内存栅栏的同步点位于栅栏本身，必须夹在普通数据操作与原子信号操作之间才能生效

### 17.7 [并发数据结构：从加锁到无锁 (Concurrent Data Structures: From Locks to Lock-Free)](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md)
- **核心**：
  - 并发数据结构设计的两大目标：守住线程安全与异常安全，同时把串行化(serialization)区域压到最小
  - 细粒度锁(fine-grained locking)实践：虚拟节点(dummy node)队列分头尾、哈希分桶配读写锁、链表手递手加锁(hand-over-hand locking)
  - 四档进度保证划分：阻塞(blocking)、非阻塞有锁、无锁(lock-free)与无等待(wait-free)
  - 无锁栈的 CAS 原子更新与三种无锁内存回收方案：延迟删除、风险指针(hazard pointer)与分离内外引用计数
  - 无锁进阶收尾：先 `seq_cst` 后精准放宽内存序、版本号防 ABA 问题(ABA problem)以及线程互助(helping)消除忙等
- **难点**：
  - 自旋锁属于非阻塞有锁而非无锁，且无锁容器在高竞争下受缓存乒乓拖累未必比细粒度锁吞吐更高
  - 无锁结构出栈节点不能直接 `delete`，否则并发读取同一节点的线程会踩悬空指针触发未定义行为
  - 风险指针设置后必须二次核对 `head` 防删除缝隙，手写引用计数须拆分外部计数避免先解引用再递增
  - 内存复用触发的 ABA 问题会骗过普通 CAS，多步无锁操作若等待他人完成则会退化为隐式锁

### 17.8 [并发代码设计与性能 (Designing Concurrent Code and Performance)](./note_17_8_designing_concurrent_code_and_performance.md)
- **核心**：
  - 线程间划分工作的三种套路：处理前提前分块、运行时递归拆分、按任务职责分工与流水线(pipeline)
  - 依据 `std::thread::hardware_concurrency()` 控制并发度，规避超额认购(oversubscription)与频繁上下文切换
  - 定位并消除缓存乒乓(cache ping-pong)、伪共享(false sharing)与缓存缺失，坚持同线程紧凑、跨线程隔开原则
  - 区分内存对齐(alignment)与内存填充(padding)，优先使用 `alignas(64)` 对齐隔离跨线程写入热点
  - 并行算法异常安全守卫(`join_threads`)、Amdahl 定律(Amdahl's law)上限分析、I/O 隐藏延迟与并行 `for_each`/`find`/`partial_sum` 实战
- **难点**：
  - 多线程修改互不相关的变量时，只要落在同一 64 字节缓存行就会发生伪共享导致多核退化为单核
  - 仅手动填充 `char padding[64]` 无法控制结构体起始地址对齐，仍可能与前序变量撞在同一缓存行
  - 并行算法中子线程未捕获异常或主线程中途抛异常遗留未汇合线程，都会直接触发 `std::terminate()`

### 17.9 [线程池与线程中断 (Thread Pools and Thread Interruption)](./note_17_9_thread_pools_and_thread_interruption.md)
- **核心**：
  - 固定线程池(thread pool)基础架构与成员声明顺序铁律(`done` → `work_queue` → `threads` → `joiner`)
  - 提交任务返回 `std::future` 的双路线：只移动类型擦除 `function_wrapper`，以及变参 `enqueue` + `shared_ptr` + 条件变量睡眠关池
  - 解决池内任务互等死锁：`wait_for(0s)` 配合 `run_pending_task()` 下场协助消费队列任务
  - 多核高并发演进：以 `thread_local` 本地队列消除全局队列竞争，再升级为队头 LIFO / 队尾 FIFO 的工作窃取(work stealing)
  - 协作式线程中断(cooperative interruption)：`interrupt_flag` 握手传递、`interruption_point()` 抛异常栈回溯与 `condition_variable_any` 唤醒阻塞等待
- **难点**：
  - 线程池成员声明顺序写反会先销毁队列再停线程导致悬空崩溃，构造中途抛异常若未设 `done = true` 会使 `joiner` 永久死等
  - `std::packaged_task` 只移动不可拷贝而无法直接存入 `std::function<void()>`，且须在 `std::move` 前调用 `get_future()`
  - 固定线程池中父任务直接阻塞在 `future.get()` 等待同池子任务会占满全部工作线程引发死锁
  - 普通 `std::condition_variable` 在检查中断标志与进入睡眠间存在竞态缝隙，需用短超时循环或 `condition_variable_any` 联锁消除

---

## 💡 核心速查

| 主题 | 典型需求 | 核心工具与关键原则 | 对应小节 |
|---|---|---|---|
| 线程管理 | 启动线程、移动所有权与异常安全收尾 | `std::thread`、`join()`/`detach()`、RAII 守卫、`thread_local` | [17.1](./note_17_1_thread_management.md) |
| 互斥同步 | 保护共享不变量与避免多锁死锁 | `std::mutex`、`lock_guard`/`unique_lock`、`std::lock`、`call_once`、读写锁 | [17.2](./note_17_2_sharing_data_between_threads.md) |
| 条件变量 | 生产者-消费者阻塞等待与优雅关队 | `std::condition_variable` + `unique_lock` + 谓词 `wait(lk, pred)` + 截止时刻 | [17.3](./note_17_3_condition_variables.md) |
| 异步期物 | 异步求值并跨线程传递结果或异常 | `std::async` / `packaged_task` / `promise` + `future` / `shared_future` | [17.4](./note_17_4_asynchronous_tasks_and_futures.md) |
| 原子类型 | 消除标量数据竞争、实现自旋锁与 CAS | `std::atomic<T>`、`atomic_flag`、`is_lock_free()`、`compare_exchange_weak/strong` | [17.5](./note_17_5_atomic_types_and_operations.md) |
| 内存序 | 建立跨线程因果可见性与优化同步开销 | 默认 `seq_cst`，进阶 `release`/`acquire`、释放序列、`atomic_thread_fence` | [17.6](./note_17_6_memory_model_and_memory_ordering.md) |
| 并发数据结构 | 拆分锁粒度或构建无锁并发容器 | 虚拟节点队列 / 哈希分桶 / 手递手链表；无锁 CAS + 风险指针 / 双计数 / 版本号防 ABA | [17.7](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md) |
| 性能与内存对齐 | 划分并行任务并排除多核缓存瓶颈 | 分块 / 递归 / 流水线、防超额认购、`alignas(64)` 消伪共享、Amdahl 定律、`join_threads` | [17.8](./note_17_8_designing_concurrent_code_and_performance.md) |
| 线程池与协作中断 | 复用线程、动态均衡负载与安全停线 | `done → queue → threads → joiner`、`run_pending_task()`、工作窃取、`interruptible_thread` + `cv_any` | [17.9](./note_17_9_thread_pools_and_thread_interruption.md) |

---

## ✏️ 原书习题

1. **线程池 (Thread Pool)**：请编写一个简单的线程池，支持指定工作线程数、变参入队并返回 `std::future`（完整实现见 [17.9 知识点3](./note_17_9_thread_pools_and_thread_interruption.md#id3)）：
   ```cpp
   ThreadPool pool(4); // 指定四个工作线程

   // 将任务在池中入队，并返回一个 std::future
   auto f = pool.enqueue([](int life) {
       return life;
   }, 42);

   // 从 future 中获得执行结果
   std::cout << f.get() << std::endl;
   ```
2. **原子互斥锁 (Atomic Spinlock)**：请使用 `std::atomic<bool>`（或 `std::atomic_flag`）实现一个互斥自旋锁（参考实现见 [17.5 知识点3](./note_17_5_atomic_types_and_operations.md#id3) 与 [17.5 知识点4](./note_17_5_atomic_types_and_operations.md#id4)）。

---

## 📚 进一步阅读

- Anthony Williams, *C++ Concurrency in Action* (1st ed., Manning, 2012) / [《C++ 并发编程实战》（中文版）](https://book.douban.com/subject/26386925/)
- Scott Meyers, *Effective Modern C++* (O'Reilly, 2014) — Chapter 7: The Concurrency API (Items 35–40)
- [线程支持库与原子操作库文档（cppreference）](https://en.cppreference.com/w/cpp/thread)
- Herlihy, M. P., & Wing, J. M. (1990). Linearizability: a correctness condition for concurrent objects. *ACM Transactions on Programming Languages and Systems*, 12(3), 463–492.

---

[← 上一章：第 16 章 - 模板与泛型编程](../Chapter16_templates_and_generic_programming/README.md) · [↑ 返回根目录](../README.md) · [→ 下一章：第 18 章 - C++ 开发工具](../Chapter18_extension/README.md)

---

> 🧵 *"并发不是让程序跑得更快，而是让程序在正确的前提下跑得更快。"*
