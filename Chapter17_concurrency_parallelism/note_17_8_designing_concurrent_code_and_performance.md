# 📘 17.8 并发代码设计与性能 (Designing Concurrent Code and Performance)

> 本节覆盖：线程间划分工作的三种套路、硬件并发数与超额认购、缓存乒乓与伪共享、数据紧凑与访问模式、并行算法异常安全、Amdahl 定律、隐藏延迟与提高响应能力，以及并行 `for_each`/`find`/`partial_sum` 实战思路。全部基于 C++11/14 语义，不引入 C++17 执行策略。

---

## 🧠 核心概念总览

1. [*知识点1: 线程间划分工作的三种套路：提前分块、递归拆分、按任务分工与流水线*](#id1)
2. [*知识点2: 线程数不是越多越好：硬件并发数、超额认购与切换代价*](#id2)
3. [*知识点3: 缓存乒乓与伪共享：没改同一个变量，为什么多核还是卡成单核？*](#id3)
4. [*知识点4: 数据紧凑与访问模式：同一线程紧挨着放，跨线程隔开，矩阵分块更吃缓存*](#id4)
5. [*知识点5: 并行算法中的异常安全：别让未捕获异常和未汇合线程触发 terminate*](#id5)
6. [*知识点6: 可扩展性与 Amdahl 定律：为什么核数翻 100 倍，程序可能连 3 倍都提不到？*](#id6)
7. [*知识点7: 用多线程隐藏延迟与提高响应能力：别让 CPU 干等 I/O，别让界面卡死*](#id7)
8. [*知识点8: 实战一：并行 for_each——手写分块版 vs std::async 递归版*](#id8)
9. [*知识点9: 实战二：带提前终止的并行 find 与带前后依赖的并行 partial_sum*](#id9)

---

<a id="id1"></a>
## ✅ 知识点1: 线程间划分工作的三种套路：提前分块、递归拆分、按任务分工与流水线

前面几节学会了建线程、加锁、条件变量、异步任务和并发容器。真要动手把一个完整业务改成多线程时，第一步面临的问题是：**手头这堆活，该怎么分给多个线程干？**

**理论**

- **一句话结论**：划分工作无非两条大路——**按数据切**（大家都干一样的活，只是各自算一部分数据）或**按任务切**（各线程当不同工种，各司其职或串成流水线）。
- **三种核心划分方式对比（Williams §8.1.1–§8.1.3）**：

  | 划分方式 | 适用前提 | 怎么分 | 容易踩的坑（然后呢？） |
  |---|---|---|---|
  | **处理前提前分块** | 数据总量已知、元素互不依赖（如 `for_each`、`accumulate`） | 切成连续大块分给各线程，最后汇总 | 如果最后一步合并完全串行且耗时，会拖慢整体加速比 |
  | **运行时递归拆分** | 处理前不知道怎么切（如快排先分区才知左右大小） | 每层递归拆出子块丢给异步任务或任务栈 | **每层无脑新开线程会把线程开爆、拖垮系统** → 必须用 `std::async` 或按核数限流 |
  | **按任务类型分工** | 数据动态到达、长度未知（如网络包、用户按键、视频流） | **分离关注**（UI 线程 vs 后台线程）或**流水线（pipeline）** | 若两个线程通信太频繁、天天互等，切线程开销反超收益 → 不如合并成单线程 |

- **为什么“流水线”有时比“按数据分块”体验更好？（Williams §8.1.3 视频解码例）**
  - 假设 4 核处理 20 帧，每帧 4 道工序、每道 3 秒（总耗时 12 秒/帧）：
    - **按数据分块**：4 核各算 5 帧 → 每隔 12 秒一次性吐出 4 帧（中间白屏干等 12 秒，视频一卡一卡）。
    - **流水线**：4 核各负责 1 道工序，队列串联 → 只要等前 12 秒预热完，之后**每 3 秒平滑吐出 1 帧**，播放极其流畅！
  - **结论**：批处理追求总耗时，优先**数据分块**；持续流式输入、追求**平滑输出节拍**，优先**流水线**。

**示例/实践**

四阶段流水线（Pipeline）的数据流动：

```mermaid
flowchart LR
    In["数据流输入"] --> T1["线程 1：工序 A"]
    T1 -->|"队列 1"| T2["线程 2：工序 B"]
    T2 -->|"队列 2"| T3["线程 3：工序 C"]
    T3 -->|"队列 3"| T4["线程 4：工序 D"]
    T4 --> Out["每 3 秒平滑输出 1 项"]
```

- 每条队列都是线程安全队列（见 17.3 [知识点8](./note_17_3_condition_variables.md#id8) / 17.7 [知识点2](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id2)）。
- 线程 1 刚把第 1 项塞进队列 1，就能立刻处理第 2 项，不必等后面工序做完。

**注意点**

> ⚠️ **分离关注的反面陷阱（Williams §8.1.3）**：不要为了“看起来架构清晰”强行拆出很多线程。如果发现线程 A 和线程 B 共享大量数据、几乎每步都要互相等待，说明切分边界划错了——直接合并成一个线程往往更快更简单。

---

<a id="id2"></a>
## ✅ 知识点2: 线程数不是越多越好：硬件并发数、超额认购与切换代价

选好了划分套路，紧接着就要拍板：**到底开多少个线程最合适？** 4 核机器跑纯计算任务，开 100 个线程为什么反而比开 4 个慢得多？

**理论**

- **一句话结论**：**活跃可运行的线程数一旦超过 CPU 硬件线程数，就会触发超额认购（oversubscription）**——操作系统把时间浪费在反复切线程和倒腾缓存上，性能不升反降。
- **先分清 C++ 并发里“线程”的三层含义（Meyers Item 35）**：
  - **硬件线程（hardware thread）**：CPU 核心真正能同时干活的执行单元（如 4 核 8 线程机器就是 8 个）。
  - **软件线程（software / OS thread）**：操作系统调度的系统线程；属于**有限系统资源**，无节制乱开会直接耗尽资源、抛出 **`std::system_error`** 异常！
  - **`std::thread`**：C++ 程序里指向底层软件线程的句柄对象。
- **超额认购（oversubscription）发生后会怎样？**
  - **前提**：不是“总线程数 > 核数”就叫超额认购，而是**同时处于就绪可运行状态（没在等 I/O 或锁）的软件线程数 > 硬件线程数**。
  - **恶果 1（上下文切换开销）**：OS 只能按时间片轮流切换，CPU 算力白白耗在保存/恢复寄存器和内核调度上。
  - **恶果 2（缓存冷启动 + 缓存污染，Meyers Item 35）**：线程下次醒来若被调度到**另一个 CPU 核心**上跑，新核心的缓存里全不是它的数据（缓存变冷、疯狂读主存），同时它还会把原核心里别人刚攒好的热缓存挤掉（污染别人的缓存）！
- **怎么选线程数？`hardware_concurrency()` 的隐藏大坑（Williams §8.2.1）**
  - 用 `std::thread::hardware_concurrency()` 可查询硬件支持的并发线程数（若平台无法获取会返回 **`0`**，写代码必须给保底值如 `2`）。
  - **隐藏坑**：它**看不到**同一程序里其他模块、或同一机器上其他进程也开了多少线程！如果每个函数都各自按 `hardware_concurrency()` 开满线程，叠加起来立刻严重超额认购。
  - **然后呢？（工程解法）**：
    - 简单异步任务：优先用默认策略的 `std::async`（把线程数调度和防超额认购甩给标准库运行时；Meyers Item 35）。
    - 高频任务系统：统一交给全局**线程池**控总量（详见 17.9），绝不让每个子模块各自乱开线程。

**示例/实践**

并行算法里经典的“控线程数 + 保底 + 防小数据白开线程”计算模板（Williams 清单 8.2 / 8.7 通用片段）：

```cpp
unsigned long const min_per_thread = 25;                        // 每个线程至少干 25 项活
unsigned long const max_threads = (length + min_per_thread - 1) / min_per_thread;
unsigned long const hardware_threads = std::thread::hardware_concurrency();
unsigned long const num_threads =
    std::min(hardware_threads != 0 ? hardware_threads : 2, max_threads);
```

- **`max_threads` 在防什么**：如果一共只有 30 个元素，向上取整只需 2 个线程；避免为几十个数傻开 16 个线程，创建线程的开销比算数据本身还大。
- **`hardware_threads != 0 ? ... : 2`**：兜底防 `hardware_concurrency()` 返回 `0` 时把线程数算成 0。
- **注意主线程也要算 1 份**：后面通常只额外创建 `num_threads - 1` 个子线程，主线程自己算最后一块，不浪费自己这个现成线程！

**注意点**

> 💡 别把“线程数 ≤ 核数”背死！这是针对 **CPU 密集型**（一直在算、不阻塞）任务的铁律；如果线程大部分时间都在等磁盘或网络 I/O 阻塞着，反而可以适当多开线程“藏住等待时间”（见[知识点7](#id7)）。

---

<a id="id3"></a>
## ✅ 知识点3: 缓存乒乓与伪共享：没改同一个变量，为什么多核还是卡成单核？

线程数严格控制在了核数以内，而且线程 A 只改 `arr[0]`、线程 B 只改 `arr[1]`——既没抢同一个变量，也没加互斥锁。为什么双核一起跑反而比单核还慢好几倍？

**理论**

- **一句话结论**：CPU 缓存按 **缓存行（cache line，通常 32 或 64 字节）** 同步；多个核心反复修改**同一条缓存行**里的数据（哪怕是两个无关变量），都会引发**缓存乒乓（cache ping-pong）**和**伪共享（false sharing）**，把多核拖慢成单核。
- **先懂缓存乒乓（Williams §8.2.2）**
  - **只读不打架**：两个核心同时读同一个变量时，各自 L1 缓存留一份只读副本，完全并行、零冲突。
  - **一写就搬家**：一旦核心 1 修改变量，硬件必须通知核心 2 缓存失效，并把最新数据从核心 1 搬到核心 2——**一次跨核搬运相当于白白浪费成百上千条 CPU 指令**！
  - **常见高发区**：
    - 全局原子计数器（就算用 `memory_order_relaxed` 的 `counter.fetch_add(1)`，因为它是读-改-写，照样必须把最新值在各核缓存间踢来踢去！）。
    - **锁本身也会乒乓**：每次加锁/解锁都要原子修改 `std::mutex` 内部状态（连读写锁的读者都要改读者计数！）→ 高频抢锁时，存着互斥量的那条缓存行同样会在多核间疯狂乒乓。
- **再懂伪共享（Williams §8.2.3）**
  - **为什么没改同一个变量也会乒乓？**
    - 一个 `int` 只有 4 字节，一条缓存行有 64 字节，能塞下 16 个 `int`。
    - 线程 A 改 `arr[0]`，硬件不得不把**整条 64 字节缓存行**独占搬到核心 1；下一纳秒线程 B 改 `arr[1]`，硬件又得把**同一条缓存行**强行抢回核心 2！
    - 逻辑上各改各的互不相干，硬件上却把一条缓存行当乒乓球踢，叫**伪共享**。
- **怎么排查和解决？（然后呢？）**
  - **排查（Williams §8.3.2）**：临时在热点变量之间塞一大块填充（如 `char padding[...]`）把它们强行推到不同缓存行；一测性能如果暴涨，就实锤是伪共享！
  - **解决**：
    1. **隔开写热点**：用填充或对齐让不同线程频繁写入的变量落到**不同缓存行**。
    2. **先算局部、最后汇总**：线程循环里改自己的栈上局部变量（绝不共享），算完一整块后再往共享变量里汇总一次。

**示例/实践**

伪共享触发缓存乒乓的过程（`arr[0]` 和 `arr[1]` 落在同一条 64 字节缓存行里）：

```mermaid
flowchart LR
    C1["核心 1 (线程 A 写 arr[0])"] <-->|"整条 64B 缓存行来回抢夺、反复失效"| C2["核心 2 (线程 B 写 arr[1])"]
    CL["同一缓存行：[ arr[0] | arr[1] | ... 共 64B ]"] -.-> C1
    CL -.-> C2
```

Williams §8.3.2 排查数组伪共享与锁伪共享的填充思路（工程落地常按缓存行大小 64 字节对齐/填充）：

```cpp
struct padded_counter {
    unsigned long value;
    char padding[64];         // 把相邻元素硬隔开到不同缓存行，消除伪共享
};
padded_counter counters[4];   // 4 个线程各改各的 counters[i].value，互不打架
```

- **没加 `padding` 时**：`counters[0].value` 和 `counters[1].value` 仅隔 8 字节，铁定挤在同一条缓存行里，4 个线程同时 `++` 会严重缓存乒乓。
- **加上 `padding` 后**：每个元素的 `value` 独占不同缓存行，4 核各写各的 L1 缓存，互不干扰。

**注意点**

> ⚠️ 呼应 17.7 [知识点5](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id5)：无锁结构虽然没用 `mutex`，但如果所有线程都在疯狂 CAS 同一个全局 `head`，同样会引发剧烈的缓存乒乓，实测未必比细粒度锁快！

---

<a id="id4"></a>
## ✅ 知识点4: 数据紧凑与访问模式：同一线程紧挨着放，跨线程隔开，矩阵分块更吃缓存

为了防伪共享，我们把不同线程的数据尽量隔开；那**同一个线程自己要访问的数据**，是不是也越散越好？同样是并行算 1000×1000 矩阵乘法，为什么仅仅换一种切法，内存读取量就能直接砍掉 5 倍？

**理论**

- **一句话结论**：**同一线程访问的数据要尽量紧凑（紧挨着放）**，以吃满缓存行、减少缓存缺失；**不同线程频繁写入的数据要尽量隔开**，以防伪共享——这就是并发数据结构内存布局的黄金平衡。
- **为什么同一线程的数据太散会拖垮性能？（数据紧凑 / data proximity，Williams §8.2.4）**
  - 同一线程用到的数据如果分散在不同缓存行里：每条加载进来的缓存行都夹杂着大量无关数据 → **迅速撑爆宝贵的 CPU 缓存**，把刚用过的热数据挤出去，被迫反复回主存加载（缓存缺失暴增），连单线程都变慢。
  - **连锁后果**：一旦发生线程切换或跨核迁移，数据越分散，操作系统/硬件要重新加载的缓存行越多，切换代价雪上加霜。
- **优化数据访问模式的三条铁律（Williams §8.3.2）**
  1. **同线程紧挨**：让同一线程访问的数据在内存中紧凑排列。
  2. **少读总量**：尽量减少每个线程需要扫过的总数据量。
  3. **跨线程隔开**：让不同线程并发修改的数据落到不同缓存行。
- **经典案例：1000×1000 矩阵乘法切法对比（Williams §8.3.1，100 核各算 1 万个结果元素）**

| 切分方式 | 每个线程要读多少源元素 | 缓存与伪共享表现 |
|---|---|---|
| **按 10 行切**（各算 10×1000） | 左矩阵 10 行（1 万）+ 整个右矩阵（100 万）= **101 万** | 写入行连续（伪共享小），但每个核都把右矩阵全扫一遍，读量太大 |
| **按 100×100 正方形小块切** | 左矩阵 100 行（10 万）+ 右矩阵 100 列（10 万）= **20 万** | 读取总量直接**砍掉 5 倍**，缓存缺失大幅降低，整体显著更快 |

- **实战取舍：互斥锁和它保护的数据，该紧挨着放还是隔开？（Williams §8.3.2）**
  - **低竞争**：紧挨着放同一缓存行更好——线程拿到锁时，顺便就把要改的数据一起预加载进缓存了。
  - **高竞争**：必须隔开——因为别的线程来抢锁时的原子操作会反复抢走这条缓存行，连累当前持锁线程读写业务数据时也跟着缓存失效！

**示例/实践**

内存布局选型速查（同线程 vs 跨线程）：

```mermaid
flowchart LR
    Q{"两个热点字段谁来写？"}
    Q -->|"同一个线程先后读写"| A["紧挨着放（同缓存行）→ 一次加载全命中"]
    Q -->|"不同线程并发修改"| B["填充/对齐隔开（不同缓存行）→ 消除伪共享"]
```

- 切分大数组（如 `parallel_for_each`）时，一定要给每个线程分**一整段连续切片**（如 `0..999`、`1000..1999`），绝不要交错分（如线程 0 算偶数下标、线程 1 算奇数下标）——交错分既破坏单线程紧凑性，又制造 100% 的伪共享！

**注意点**

> 💡 数据结构（如链表、二叉树）的节点本身在堆上分散分配，容易缓存不友好；但如果树的节点只存指针、实际业务数据独立存放，修改业务数据时反而能避开业务数据与树结构节点之间的伪共享（Williams §8.3.2）。

---

<a id="id5"></a>
## ✅ 知识点5: 并行算法中的异常安全：别让未捕获异常和未汇合线程触发 terminate

单线程函数里抛异常，调用栈自动展开把异常往上抛给调用者就完事了；但在并行算法里开了一排子线程，如果中途主线程或子线程抛异常，为什么整个进程会直接崩溃（`std::terminate`）？怎么把并行算法写到异常安全？

**理论**

- **一句话结论**：并行算法有两大异常死穴——**子线程未捕获异常**和**主线程中途抛异常留下未 `join()` 线程**，都会触发 `std::terminate()`。
  - **解法**：手动管线程用 **`packaged_task/future` + `join_threads`**；想更省心直接用 **`std::async`**。
- **原始并行算法为什么一抛异常就崩？（Williams 清单 8.2）**
  1. **死穴 1（子线程抛异常）**：子线程函数里没人 `catch`，异常**无法跨线程调用栈自动传回主线程** → 运行时直接调用 `std::terminate()` 强杀进程！
  2. **死穴 2（主线程中途抛异常）**：比如循环建第 3 个线程失败，或主线程算最后一块时抛异常 → 栈展开销毁 `std::vector<std::thread>` 时，前 2 个已启动的线程依然 `joinable()` → 析构立刻触发 `std::terminate()`（呼应 17.1 [知识点6](./note_17_1_thread_management.md#id6)）！
- **解法一：手动管线程 = `packaged_task/future` + `join_threads`（Williams 清单 8.3–8.4）**
  - **封死死穴 1**：把工作函数装进 `std::packaged_task`，主线程拿走 `std::future`。
    - 子线程抛异常会被捕获存进共享状态，等主线程调 `futures[i].get()` 时安全重新抛出（呼应 17.4 [知识点6](./note_17_4_asynchronous_tasks_and_futures.md#id6)）。
  - **封死死穴 2**：用 RAII 守卫 `join_threads` 管住整个 `vector<std::thread>`。
    - 无论正常返回还是中途抛异常，离开作用域时析构函数都会把每个 `joinable()` 线程安全 `join()` 掉。
- **解法二：更简洁 = `std::async` 递归分块（Williams 清单 8.5）**
  - `std::async` 返回的 `std::future` 一次把两个死穴全封死：
    - 后台任务抛异常 → 存进 `future`，在 `.get()` 时重抛。
    - 主线程算自己那一半时抛异常 → 栈展开销毁局部 `future` 时，**`std::async` 专属的 `future` 析构函数会自动阻塞等待后台任务结束**（呼应 17.4 [知识点8](./note_17_4_asynchronous_tasks_and_futures.md#id8)），不会留下悬空线程！

**示例/实践**

Williams §8.4.1 可复用的批量线程 RAII 守卫（清单 8.4 核心组件）：

```cpp
class join_threads {
    std::vector<std::thread>& threads;
public:
    explicit join_threads(std::vector<std::thread>& t) : threads(t) {}
    ~join_threads() {
        for (unsigned long i = 0; i < threads.size(); ++i)
            if (threads[i].joinable()) threads[i].join();
    }
};
```

- **使用时成员/局部变量顺序绝不能反**：必须**先声明 `std::vector<std::thread> threads;`，再声明 `join_threads joiner(threads);`**。
- **为什么？** C++ 局部变量按声明**逆序析构**：先析构 `joiner` 把全部线程安全 `join()` 完，再销毁 `threads` 容器，才能保住不触发 `std::terminate()`！

用 `std::async` 写出的极简异常安全并行累加（Williams 清单 8.5 精简）：

```cpp
template<typename Iterator, typename T>
T parallel_accumulate(Iterator first, Iterator last, T init) {
    unsigned long const length = std::distance(first, last);
    if (length <= 25) return std::accumulate(first, last, init);
    Iterator mid = first;
    std::advance(mid, length / 2);
    std::future<T> first_half =
        std::async(parallel_accumulate<Iterator, T>, first, mid, init);
    T second_half = parallel_accumulate(mid, last, T());
    return first_half.get() + second_half;
}
```

- 若 `second_half` 递归中途抛异常，栈展开先销毁 `first_half`——它的析构函数会等左半边异步任务跑完再退出，彻底杜绝线程泄漏和访问已失效数据。
- 若左半边异步任务抛异常，`first_half.get()` 会把异常安全重抛到调用者手里。

**注意点**

> ⚠️ 若有**多个**工作线程同时抛出异常，`for` 循环逐个调 `futures[i].get()` 时，只会把遇到的第一个异常抛给调用者（其余被丢弃）；如果业务必须收集全部异常，需自行配合 `std::nested_exception` 等机制汇总（Williams §8.4.1）。

---

<a id="id6"></a>
## ✅ 知识点6: 可扩展性与 Amdahl 定律：为什么核数翻 100 倍，程序可能连 3 倍都提不到？

写完一个线程安全又异常安全的并行程序后，老板问你：“咱买台 100 核服务器，这程序能快 100 倍吗？” 决定多线程程序能快多少的数学天花板是什么？

**理论**

- **一句话结论**：**可扩展性（scalability）** 衡量加核后能把单次耗时缩多短、或单位时间多干多少活；**Amdahl 定律**指出——**程序里无法并行的串行占比 `f_s`，直接锁死了最大加速比上限 `1 / f_s`**。
- **Amdahl 定律公式（Williams §8.4.2）**
  - 把程序执行时间粗略分成两部分：**串行部分**占比 `f_s`（只能单核执行，如初始化、大锁临界区、单线程结果汇总），**并行部分**占比 `1 - f_s`（可平分给 `N` 个处理器核心）。
  - 理论最大性能加速比 `P` 为：

$$P = \frac{1}{f_s + \frac{1 - f_s}{N}}$$

- **代入数字一眼看透上限（Williams §8.4.2 推算）**：

| 串行占比 `f_s` | 4 核加速比 | 16 核加速比 | 无限核（`N → ∞`）上限 | 结论 |
|---|---:|---:|---:|---|
| `0%`（全并行） | `4.0x` | `16.0x` | `∞`（线性扩展） | 理想状态，几乎遇不到 |
| `10%` | `3.1x` | `6.4x` | **`10.0x`** | 就算堆到 1000 核也破不了 10 倍 |
| `33.3%`（`1/3`） | `2.0x` | `2.67x` | **`3.0x`** | **1/3 串行 = 永远超不过 3 倍！** |

- **这条定律对写代码的直接指导（然后呢？）**
  1. **加核没效果，别怪多线程，先找串行点**：哪怕只有 10% 的时间卡在一把粗粒度大锁或线程互等上，再多核也救不了你 → 先缩减临界区、把锁拆细、把最终汇总也并行化。
  2. **增大问题规模有时能拉高加速比**：给并行段喂更多数据，让并行计算时间占比扩大，变相把串行占比 `f_s` 压小。
  3. **分清两类扩展目标**：有的是**降延迟**（同样的数据量跑得更快），有的是**提吞吐**（相同时间内处理更多请求/数据）——划分任务前要先想清楚你追求哪一个。

**示例/实践**

串行瓶颈如何卡死多核加速：

```mermaid
flowchart LR
    S["串行部分 f_s = 1/3 (单核硬扛，加核不缩)"] --> P["并行部分 1-f_s = 2/3 (N 核平分，极限缩到 0)"]
    P --> R["总耗时下限 = 1/3 → 加速比死锁在 3x 以内"]
```

**注意点**

> 💡 面试高频追问：“为什么实际多核加速比连 Amdahl 公式算出来的理论值都达不到？” 因为公式还没算上**线程创建/切换开销、锁竞争、缓存乒乓和伪共享**——实际工程里，串行占比 + 硬件通信开销会进一步压低上限。

---

<a id="id7"></a>
## ✅ 知识点7: 用多线程隐藏延迟与提高响应能力：别让 CPU 干等 I/O，别让界面卡死

前面知识点 2 说“活跃线程数超过 CPU 核数会超额认购变慢”，那什么时候反而**应该**多开线程、甚至在单核机器上也值得用多线程？

**理论**

- **一句话结论**：线程**阻塞等 I/O 时不占 CPU**，此时适当多开线程可以把等待时间“藏”起来（**隐藏延迟**）；把耗时活挪到后台线程、留专用线程收事件，则能让用户界面永远不卡死（**提高响应能力**）。
- **场景 1：用多线程隐藏延迟（Williams §8.4.3）**
  - **为什么这里不怕超额认购？**
    - 超额认购针对的是**都在抢 CPU 算力**的活跃线程。
    - 如果线程大半时间卡在等磁盘读文件、等网络回包，它处于阻塞态、**根本不用 CPU**；这时如果只开和核数一样的线程，CPU 就会干瞪眼发呆！
  - **例子（杀毒软件）**：1 个线程遍历文件系统放路径进队列 + **多个扫描线程**读文件并查毒。当扫描线程 A 卡在等磁盘读取时，OS 立刻切到扫描线程 B 跑 CPU 查毒，把 I/O 延迟无缝填满。
  - **边界与替代思路（然后呢？）**：
    - 线程数仍不是越多越好（开太满又会撞上频繁上下文切换），最佳数量高度依赖 I/O 等待占比，**必须实测调优**。
    - 除了多开线程，还可以用**异步 I/O**，或让等待中的线程**顺手去干任务栈里的其他活**（如 Williams 清单 8.1 并行快排边等边排其他块）。
- **场景 2：用多线程提高响应能力（Williams §8.4.4）**
  - **单线程事件循环的痛点**：GUI 程序靠主循环不断 `get_event()` → `process(event)`；如果主线程自己跑一个 10 秒的耗时任务，界面彻底冻结，连用户点“取消”都收不到！
  - **解法（职责分离，Williams 清单 8.6）**：留 1 个**专用 GUI 线程**只处理界面事件；重活扔给独立**后台工作线程**，用原子标志 `task_cancelled` 支持随时取消，干完后往 GUI 事件队列发完成消息。

**示例/实践**

GUI 线程与后台任务线程的协作模型：

```mermaid
flowchart LR
    GUI["GUI 专用线程 (事件循环永不阻塞)"] -->|"start_task：启动后台线程"| BG["后台工作线程 (循环检查 task_cancelled)"]
    GUI -.->|"stop_task：置 task_cancelled = true 并 join"| BG
    BG -->|"干完活：post_gui_event(task_complete)"| GUI
```

后台任务支持随时响应取消的核心片段（Williams 清单 8.6 精简）：

```cpp
std::atomic<bool> task_cancelled(false);

void task() {
    while (!task_complete() && !task_cancelled.load()) {
        do_next_operation();            // 分小步执行，每步检查是否被取消
    }
    if (task_cancelled.load()) perform_cleanup();
    else post_gui_event(task_complete_evt);
}
```

- **`task_cancelled` 为什么用 `std::atomic<bool>`**：GUI 线程改它、后台线程每步读它，用原子变量既无数据竞争，又无需为查一次标志去抢互斥锁。
- **为什么 `task()` 要拆成 `do_next_operation()` 小步循环**：如果后台一口气闷头跑 10 秒不查标志，GUI 线程就算把 `task_cancelled` 设成 `true` 并 `join()`，还是得傻等 10 秒才停得下来！

**注意点**

> 💡 如果你想在 GUI 线程里用 `std::async` 把重活丢到后台，**必须显式指定 `std::launch::async`**（Meyers Item 35–36，呼应 17.4 [知识点2](./note_17_4_asynchronous_tasks_and_futures.md#id2)）——默认策略可能延迟到 GUI 线程自己同步执行，反而把界面卡死！

---

<a id="id8"></a>
## ✅ 知识点8: 实战一：并行 for_each——手写分块版 vs std::async 递归版

把前面学的数据分块、控线程数、防伪共享和异常安全全部串起来，怎么落到真实代码里？先看最简单、最经典的并行算法：**并行版 `std::for_each`**。

**理论**

- **一句话结论**：并行 `for_each` 用**连续分块**保缓存友好，用 **`future<void>::get()`** 传子线程异常。
  - 相比手写 `thread + packaged_task + join_threads`，用 **`std::async` 递归二分**代码短一半，还能防超额认购。
- **并行与串行 `std::for_each` 的核心差异（Williams §8.5.1）**
  - 串行版严格按从头到尾顺序对每个元素调用 `f`；并行版**不保证执行顺序**，因此要求 `f` 对各元素的处理**互不依赖、无数据竞争**。
- **两种实现路线对比（Williams 清单 8.7 vs 清单 8.8）**

| 路线 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **手写分块版（清单 8.7）** | 提前按 `hardware_concurrency()` 算块数 + `packaged_task<void()>` + `join_threads` | 明确可控，直接一次切完连续大块 | 样板代码长；多处并发调用易超额认购 |
| **`std::async` 递归版（清单 8.8）** | 区间长度 `≥ 2 * min_per_thread` 就对半切，左半给 `std::async`，右半当前线程递归 | **极简、天生异常安全**，由标准库调度防超额认购 | 依赖标准库 `std::async` 的调度质量 |

- **关键细节：返回类型是 `void`，为什么还要存 `std::future<void>` 并调 `.get()`？**
  - **为了把工作线程的异常传回主线程！** 哪怕 `for_each` 不返回计算结果，只要不调 `future.get()`，子线程里 `f` 抛出的异常就会被静默吞掉；调一次 `.get()` 既等它跑完，又把异常安全重抛出来。

**示例/实践**

用 `std::async` 实现的异常安全并行 `for_each`（Williams 清单 8.8）：

```cpp
template<typename Iterator, typename Func>
void parallel_for_each(Iterator first, Iterator last, Func f) {
    unsigned long const length = std::distance(first, last);
    if (!length) return;
    unsigned long const min_per_thread = 25;
    if (length < 2 * min_per_thread) {
        std::for_each(first, last, f);                // 区间够小，直接串行算完
    } else {
        Iterator const mid = first + length / 2;      // 对半切分（随机访问迭代器）
        std::future<void> first_half =
            std::async(&parallel_for_each<Iterator, Func>, first, mid, f);
        parallel_for_each(mid, last, f);              // 当前线程算右半边
        first_half.get();                             // 等左半边完成并传递异常
    }
}
```

- **为什么阈值是 `2 * min_per_thread`（50）而不是 `min_per_thread`（25）**：保证对半切完后，左右两半各自至少还能分到 25 个元素，不至于切出一堆过碎的小任务白白增加调度开销。
- **为什么右半边出错也不会泄漏左半边线程**：若 `parallel_for_each(mid, last, f)` 抛异常，栈展开销毁局部对象 `first_half`（来自 `std::async` 的 `future`），其析构函数会阻塞等左半边结束，安全收尾。

**注意点**

> ⚠️ 上面代码写了 `first + length / 2`，仅适用于随机访问迭代器（如 `vector`）；若要兼容 `list` 等前向迭代器，需改用 `std::advance(mid, length / 2)`（像清单 8.5 那样）。

---

<a id="id9"></a>
## ✅ 知识点9: 实战二：带提前终止的并行 find 与带前后依赖的并行 partial_sum

`for_each` 每个元素完全独立，最好并行；但工程里常遇到两类更棘手的算法——**“找到一个就该立刻停”**（`std::find`）和**“后一项依赖前一项结果”**（`std::partial_sum` 前缀和）。这两类怎么并行？

**理论**

- **一句话结论**：遇到**可提前结束**的算法，靠**共享原子停止标志**通知所有队友立刻收工；遇到**前后依赖**的算法，靠**分块传递边界值**（普通多核）或**倍增步长 + 栅栏同步**（超大规模核）打破串行链。
- **难题 A：带提前终止——并行 `std::find`（Williams §8.5.2，清单 8.9–8.10）**
  - **为什么不能各找各的、全找完再汇总？**
    - 串行 `find` 遇到第一个匹配就立刻停；如果目标刚好在开头 1% 位置，并行版要是傻傻把剩下 99% 全扫完，反而比串行还慢！
  - **解法**：所有线程共享一个 `std::atomic<bool> done(false)`：
    - 循环条件多查一步 `!done.load()`；**谁先找到匹配（或捕获到异常），立刻设 `done = true`**，叫停全部队友。
    - 手写线程版用 `std::promise<Iterator>` 传首个结果（多人同时找到时，后写 `promise` 抛出的重复设置异常直接忽略，算良性竞态）；`std::async` 递归版直接靠返回值 + `std::ref(done)` 传递。
  - **代价与坑（然后呢？）**：
    1. 每遍历一个元素都要多做一次原子 `load()`，会拉慢单次循环速度。
    2. **不保证返回最靠前的匹配项**！即使前半段也有匹配值，如果后半段线程先撞见，就可能返回靠后的迭代器（与串行 `std::find` 语义不同）。
- **难题 B：带前后数据依赖——并行 `std::partial_sum`（Williams §8.5.3，清单 8.11–8.13）**
  - 例子：输入 `[1, 2, 3, 4, 5]` → 前缀和输出 `[1, 3, 6, 10, 15]`，每项都依赖前面所有项。
  - **方案 1（分块传递末尾值，适合普通多核，总计算量 `O(N)`）**：
    - 各块先并行算出局部前缀和：`[{1,3,6}, {4,9,15}, {7,15,24}]`。
    - 块 1 把末尾 `6` 通过 `promise/future` 传给块 2；块 2 收到后**先把 `6` 加到自己末尾（`15+6=21`）立刻传给块 3**，再去更新块内其余元素 → 让块 3 尽早动起来，无需等块 2 全部改完！
  - **方案 2（倍增步长 + 栅栏 `barrier`，适合核数 ≈ 元素数的超大规模并行，仅 `log2(N)` 轮，总计算量 `O(N log N)`）**：
    - 第 1 轮隔 1 项加、第 2 轮隔 2 项加、第 3 轮隔 4 项加……每轮所有位置并行算。
    - **为什么需要栅栏（barrier）同步？** 防止跑得快的线程提前进下一轮，覆盖掉别人还没读完的旧值。
    - **栅栏怎么工作？** 像过山车**所有座位坐满才发车**；C++11 标准库未提供，Williams 清单 8.12 用原子计数 `spaces` + 代际号 `generation` 自旋手写演示。

**示例/实践**

并行 `find` 借助原子停止标志提前收工的核心循环（Williams 清单 8.10 精简）：

```cpp
for (; (first != last) && !done.load(); ++first) {
    if (*first == match) {
        done.store(true);      // 大喊“找到了！”，叫停其他线程
        return first;
    }
}
return last;                   // 没找到，或已被队友提前叫停
```

- 传给子线程或 `std::async` 时，`done` 必须用 **`std::ref(done)`** 按引用共享（`std::atomic` 不可拷贝，且大家必须看同一面旗子）。

分块并行 `partial_sum` 的“先传末尾、再补块内”流水思路：

```mermaid
flowchart LR
    B1["块 1 局部和：{1, 3, 6}"] -->|"promise 传末尾 6"| B2["块 2：先改末尾 15+6=21"]
    B2 -->|"立刻传末尾 21"| B3["块 3：先改末尾 24+21=45，再加块内其余项"]
    B2 --> B2R["同步补加块 2 其余项：{10, 15, 21}"]
```

**注意点**

> ⚠️ 为什么分块 `partial_sum` 不能直接用 `std::async` 改写？（Williams §8.5.3）因为块 2 的任务必须等块 1 发来 `future`；如果 `std::async` 偷偷把块 1 延迟执行（`deferred`），块 2 死等块 1 永远不会运行的 `promise`，可能直接卡死！这种有任务间同步依赖的算法，必须确保各任务真的同时在跑。

---

## 🔑 核心要点总结

1. **先选对工作划分方式**：数据量固定且独立用**提前分块**；运行中才知道怎么切用**递归拆分（必须限线程数）**；流式数据、追求平滑节拍或界面响应，用**职责分离 + 流水线**。
2. **盯紧三大硬件性能杀手**：活跃线程超核数会引发**超额认购**（切线程 + 缓存冷启动/污染）；多线程写同一条 64 字节缓存行会引发**缓存乒乓与伪共享**；单线程数据太分散会引发**缓存缺失**——口诀：**同线程紧挨，跨线程隔开**。
3. **并行算法绝不能忽略异常安全**：子线程未捕获异常和主线程抛异常遗留未 `join()` 线程，都会直接触发 `std::terminate()`；靠 `packaged_task/future + join_threads` 或 `std::async` 兜底。
4. **看清上限与适用边界**：**Amdahl 定律**决定串行占比 `f_s` 锁死最大加速比 `1 / f_s`，优化先砍串行瓶颈；但面对 **I/O 阻塞**和 **GUI 事件循环**，多开线程可以隐藏延迟、保持响应。
5. **复杂算法照样有并行套路**：`for_each` 直接分块/递归；`find` 加共享原子停止标志提前收工（但不保位置最靠前）；`partial_sum` 靠分块先传末尾值或倍增步长 + 栅栏打破依赖。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 线程间划分工作有哪三种常见方式？ | **处理前分块**（如 `for_each`）、**运行时递归划分**（如快排，注意控线程数）、**按任务类型分工**（职责分离 / 流水线） |
| 什么是超额认购（oversubscription）？为什么会变慢？ | **就绪可运行**的软件线程数 > 硬件线程数；引发频繁上下文切换，且线程跨核调度会导致**缓存冷启动与缓存污染** |
| `hardware_concurrency()` 有什么坑？ | 可能返回 `0`（必须给保底值）；且它看不到其他模块/进程开的线程，多处调用容易叠加超额认购 |
| 什么是缓存乒乓（cache ping-pong）和伪共享（false sharing）？ | 多核反复修改同一缓存行导致整行在核心间来回搬运（乒乓）；不同线程修改**互不相关却落在同一 64B 缓存行**的变量也会乒乓（伪共享） |
| 怎么排查和消除伪共享？ | 用足够字节填充/对齐把跨线程写入的热点变量隔到不同缓存行（测出性能飙升即实锤），或各线程先改栈上局部变量最后汇总 |
| 并发数据结构内存布局的黄金原则是什么？ | **同一线程**访问的数据紧挨着放（吃满缓存行、防缓存缺失）；**不同线程**频繁写入的数据隔开（防伪共享）；减少单线程读取总量（如矩阵分小块） |
| 并行算法抛异常为什么容易触发 `std::terminate()`？怎么解决？ | ① 子线程异常未捕获无法跨栈传播；② 主线程中途抛异常导致已建 `std::thread` 析构时仍 `joinable()`。解法：`packaged_task/future + join_threads`（先建 `threads` 后建 `joiner`），或用 `std::async` |
| Amdahl 定律公式是什么？串行占 1/3 时无限多核最快几倍？ | $P = \frac{1}{f_s + (1 - f_s)/N}$；串行占 `1/3` 时极限加速比永远**不超过 3 倍**，所以优化首要砍串行瓶颈 |
| 既然怕超额认购，为什么 I/O 密集任务还要多开线程？ | 线程等磁盘/网络 I/O 时处于**阻塞态**不占 CPU；多开线程可在阻塞期间让 CPU 跑别的任务，**隐藏 I/O 延迟** |
| 并行 `std::find` 怎么做到提前终止？和串行版有什么语义差别？ | 共享 `std::atomic<bool> done`，谁先找到就设 `true` 叫停其余线程；差别是**不保证返回位置最靠前的匹配项** |
| `partial_sum` 前后依赖怎么并行？ | 普通多核用**分块传递末尾值**（收到前块和先改自己末尾立刻往下传）；超大规模核用**倍增步长 + 栅栏（barrier）** |

**记忆口诀**：分活三招块递归流，核数限流防超额；六四缓存行防乒乓，同线紧凑跨线隔；异常守卫先线后锁，Amdahl 串行锁上限；I/O 藏延迟界面独立，`find` 举停旗前缀传尾。

<!-- License for the accompanying book code excerpts by Anthony Williams.
Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization
obtaining a copy of the software and accompanying documentation covered by
this license (the "Software") to use, reproduce, display, distribute,
execute, and transmit the Software, and to prepare derivative works of the
Software, and to permit third-parties to whom the Software is furnished to
do so, all subject to the following:

The copyright notices in the Software and this entire statement, including
the above license grant, this restriction and the following disclaimer,
must be included in all copies of the Software, in whole or in part, and
all derivative works of the Software, unless such copies or derivative
works are solely in the form of machine-executable object code generated by
a source language processor.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. IN NO EVENT
SHALL THE COPYRIGHT HOLDERS OR ANYONE DISTRIBUTING THE SOFTWARE BE LIABLE
FOR ANY DAMAGES OR OTHER LIABILITY, WHETHER IN CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
-->
