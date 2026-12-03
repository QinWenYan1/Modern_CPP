# 📘 17.6 内存模型与内存序 (Memory Model and Memory Ordering)

> 17.5 的所有原子示例都省略了内存序参数，默认使用最强的顺序一致模型。可一旦去掉这个默认设置，为什么线程 1 明明先写 `x` 再写 `y`，线程 2 却可能看到 `y` 变了、`x` 还是旧值？本节沿着 C++11 内存模型展开：先界定内存位置与修改顺序，再用同步发生和先行发生串起跨线程因果链，接着逐一讲清六种 `memory_order`、释放序列、内存栅栏与发布非原子数据，最后把旧笔记中的四种一致性模型与 C++ 内存序做一次概念区分。示例均基于 C++11。

## 🧠 核心概念总览

1. [*知识点1: 内存模型界定内存位置边界，并保证单变量有统一的修改顺序*](#id1)
2. [*知识点2: 编译器重排、CPU 乱序与多核缓存会打破代码书写顺序*](#id2)
3. [*知识点3: 同步发生只在原子操作之间建立，把写线程和读线程连起来*](#id3)
4. [*知识点4: 先行发生串联单线程序前与跨线程同步，消除普通变量的数据竞争*](#id4)
5. [*知识点5: 六种 memory_order 对应三种内存模型，不同操作有各自的合法标签*](#id5)
6. [*知识点6: memory_order_seq_cst 保证全局单一总序，最直观但同步代价最高*](#id6)
7. [*知识点7: memory_order_relaxed 只保原子性与单变量修改顺序，不提供跨线程同步*](#id7)
8. [*知识点8: release 与 acquire 成对建立同步，acq_rel 可在多线程间传递*](#id8)
9. [*知识点9: memory_order_consume 只保证数据依赖链上的可见性，实战通常改用 acquire*](#id9)
10. [*知识点10: 释放序列让多个消费者的读-改-写共享同一次 release 发布*](#id10)
11. [*知识点11: 内存栅栏把同步点放在栅栏处，原子操作与栅栏都能安全发布非原子数据*](#id11)
12. [*知识点12: 概念辨析：四种一致性模型与 C++ 内存序不是一回事*](#id12)

---

<a id="id1"></a>
## ✅ 知识点1: 内存模型界定内存位置边界，并保证单变量有统一的修改顺序

17.5 用 `std::atomic` 消除了单个计数器的并发写问题，但多线程程序跑在多核 CPU 上时，编译器重排、CPU 乱序和各核独立缓存会让读写行为变得复杂。为了给程序员、编译器和不同硬件（如 x86、ARM）定出统一规则，C++11 引入了**内存模型（memory model）**——它本质上是一份规则合同，规定两件事：**内存怎么划分位置**，以及**多线程读写在什么条件下有序、无数据竞争**。

先看这份合同最底层的两条规则：结构体里哪些成员算同一个内存位置？单个原子变量被多线程修改时，各核心看到的数值变化有什么底线？

**理论**

- **对象与内存位置（memory location）** 的四条基本原则：
  1. 每个变量都是一个**对象（object）**，结构体或类中的成员变量也是它的子对象。
  2. 每个对象至少占用一个内存位置。
  3. **基本标量类型**（如 `int`、`double`、`T*`）各自独占一个内存位置，即使它们在结构体或数组中紧挨着存放。
  4. **相邻的位域（bit-field）共享同一个内存位置**。虽然它们是不同的对象，但如果两个线程同时修改相邻位域，就会构成数据竞争。
- **并发访问的边界**：两个线程访问**不同**内存位置时互不干扰；访问**同一**内存位置且至少有一个在写时，必须用互斥量或原子操作规定顺序，否则就是数据竞争（未定义行为）。
- **修改顺序（modification order）**：针对**单个原子变量**（如 `std::atomic<int> x(0);`），因为多核 CPU 每个核心都有独立缓存，C++ 必须定一条底线来防止不同核心看到互相打架的数值变化历史（普通非原子变量并发写直接是未定义行为，必须靠加锁才谈得上修改顺序）：
  - 假设线程 1 执行 `x.store(1)`，线程 2 执行 `x.store(2)`，线程 3 和线程 4 各自连续读两次 `x`：
  1. **绝不允许互相矛盾的观测顺序**：每次运行 `x` 的真实变化要么是 `0 → 1 → 2`，要么是 `0 → 2 → 1`。
     - ✅ **允许**：线程 3 读到 `(1, 2)`，线程 4 读到 `(1, 2)`、`(0, 2)` 或 `(1, 1)`（允许漏看中间值，方向不矛盾即可）。
     - ❌ **绝对禁止**：线程 3 读到 `(1, 2)`，**同时**线程 4 读到 `(2, 1)`。
  2. **同一个线程不能倒退读到旧值**：若本次变化是 `0 → 1 → 2`，线程 3 第一次读到 `1`，第二次只能读到 `1` 或 `2`，❌ **绝不能再倒退读回 `0`**；如果它随后写入 `3`，这个 `3` 也必须排在 `1` 之后。
  3. **只管单个变量自己，不管多个变量谁先谁后**：对两个原子变量 `x` 和 `y`（线程 1 改 `x = 1`，线程 2 改 `y = 1`），没有额外同步时，✅ **允许**线程 3 看到 `x == 1, y == 0`，**同时**线程 4 看到 `y == 1, x == 0`（不同变量间的先后顺序正是下一节内存序要管的事）。

**示例/实践**

下面这个结构体展示了哪些成员独占内存位置、哪些成员共享同一个内存位置：

```cpp
#include <string>

struct PacketHeader {
    int id;               // 独立内存位置
    double timestamp;     // 独立内存位置

    unsigned bf1 : 10;    // 占用 10 个 bit（无符号，可表示 0 ~ 1023，即 0 ~ 2^10 - 1）
    unsigned bf2 : 25;    // 占用 25 个 bit（无符号，可表示 0 ~ 33,554,431，即 0 ~ 2^25 - 1）
                          // bf1 与 bf2 是相邻位域，共享同一个内存位置

    unsigned : 0;         // 宽度为 0 的未命名位域：强制下一位域对齐到新边界
    unsigned bf4 : 9;     // 被 :0 隔开，拥有独立的内存位置
    std::string tag;      // 内部由多个内存位置组成
};
```

- 线程 1 改 `id`、线程 2 改 `timestamp`，操作的是不同内存位置，没有数据竞争。
- 线程 1 改 `bf1`、线程 2 改 `bf2`，虽然改的是两个成员名，却落在**同一个内存位置**上，不加同步就构成数据竞争。
  - **C/C++ 的位域（bit-field）机制** `指定 : N `的本质是放弃按字节独立寻址，改由编译器按比特位连续分配；
  - 只要连续写多个位域、中间没被打断且容量放得下，它们自然就会在同一个底层存储单元里排成相邻的比特段
- `unsigned : 0;` 把 `bf4` 推到下一个存储单元，因此改 `bf2` 和改 `bf4` 不会互相踩踏。

**注意点**

> 🔄 17.2 [知识点4](./note_17_2_sharing_data_between_threads.md#id4) 提到 `std::vector<bool>` 并发修改不同下标可能构成数据竞争，背后的根源正是这里的位域/按位打包规则：多个布尔元素挤在同一个存储单元（同一内存位置）里。

> 📋 Williams 中文版图 5.1 中写出了带名字的 0 宽度位域 `bf3`，译者注已指出标准 C++ 规定宽度为 0 的位域必须**未命名**（如 `unsigned : 0;`），本例按标准语法给出。

---

<a id="id2"></a>
## ✅ 知识点2: 编译器重排、CPU 乱序与多核缓存会打破代码书写顺序

既然每个独立对象都有所有线程共同认同的修改顺序，为什么多线程程序还会出现反直觉的结果？假如线程 1 先写普通变量 `data`，再把原子标志 `data_ready` 设为 `true`，为什么没有正确同步时，线程 2 可能先看到 `data_ready == true`，却读到旧的 `data`？

**理论**

- 并发代码的正确性面对的不只是“线程交替执行”，还有三层底层现实：
  1. **编译器指令重排（compiler reordering）**：在单线程语义不变的前提下，在代码变成机器指令之前，编译器为了优化寄存器分配、消除冗余读写或提升指令调度空间，编译器可以调换两个互不依赖的读写语句（例如把 `a = b; x = y;` 重排成 `x = y; a = b;`）。
  2. **CPU 乱序执行（out-of-order execution）**：即使编译器按原顺序生成了机器指令，现代处理器也可能为了流水线效率乱序发射和执行无关指令。
  3. **多核缓存与写缓冲区（cache & store buffer）**：不同核心各自拥有缓存和内部缓冲区，某个核心刚写入的数据可能还没刷到其他核心可见的层级；在非顺序一致模型下，**不同线程甚至没有必要对多个变量的事件顺序达成一致**。
- **原子性 vs 内存序（memory ordering）**：
  - **原子性（`std::atomic`）** 回答的是“**这一个变量**的读写会不会被看到一半”。
  - **内存序（`std::memory_order`）** 回答的是“这次原子操作**周围的其他读写**能不能越过它重排、以及何时对其他线程可见”。
- 把普通数据交给另一个线程消费时，不需要把整个数据结构都做成原子类型；常见做法是**用普通变量存数据，用一个原子标志规定先后顺序**。

**示例/实践**

Williams 清单 5.2 展示了如何用一个 `std::atomic<bool>` 标志，让写线程向普通 `std::vector<int>` 写入数据、读线程再安全取出：

```cpp
std::vector<int> data;
std::atomic<bool> data_ready(false);

void reader_thread()
{
    while (!data_ready.load())                                // 1
    {
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
    }
    std::cout << "The answer=" << data[0] << "\n";            // 2
}

void writer_thread()
{
    data.push_back(42);                                       // 3
    data_ready = true;                                        // 4
}
```

- `data` 是普通的非原子 `std::vector<int>`，直接并发读写会导致未定义行为。
- 写线程先执行 `data.push_back(42)`（3），再写入原子标志 `data_ready = true`（4）；读线程循环等待 `data_ready.load()` 返回 `true`（1），随后读取 `data[0]`（2）。
- 这段代码能安全输出 `The answer=42`，不是因为“代码写在前面就一定先被别人看到”，而是因为默认内存序下的原子读写在（4）和（1）之间建立了**同步发生**和**先行发生**关系（下两节拆解）。

**注意点**

> ⚠️ 不要把“写进了 `std::atomic`”等同于“周围所有变量都自动有序”。如果把清单 5.2 中 `data_ready` 的读写都改成最弱的 `memory_order_relaxed`（详见[知识点7](#id7)），即便 `data_ready` 本身仍是原子的，读线程看到 `true` 后去读 `data[0]` 依然是数据竞争（未定义行为）。

> 📋 Williams 中文版清单 5.2 原文写的是早期草案写法 `sleep(std::milliseconds(1))` 且把 `"\n"` 误印为 `"\m"`，此处已按 C++11 标准更正为 `sleep_for(std::chrono::milliseconds(1))` 和 `"\n"`。

---

<a id="id3"></a>
## ✅ 知识点3: 同步发生只在原子操作之间建立，把写线程和读线程连起来

清单 5.2 里，`writer_thread` 写了 `data_ready`，`reader_thread` 读到了 `true`。C++ 内存模型用什么规则把“一个线程里的写”和“另一个线程里的读”正式绑在一起？

**理论**

- **同步发生（synchronizes-with）**：一句话说，就是**写线程和读线程在同一个原子变量上“对上了暗号”**——一旦对上暗号，写线程在这之前改过的所有数据，就能安全交给读线程在这之后使用。
  - 它**只能建立在原子操作之间**（`std::mutex` 解锁与加锁、`promise` 与 `future` 之所以能同步，是因为底层封装了原子操作）。
- **什么时候才算“对上暗号”（三个缺一不可的条件）**：
  1. **操作的是同一个原子变量 `x`**：线程 A 写 `x`、线程 B 读 `y`，不会同步。
  2. **两端带有配对的内存序标记**（六种内存序将在[知识点5](#id5)–[知识点8](#id8)详细展开，此处先知道“默认不写参数就自动满足”即可）：例如默认的 `seq_cst`（见[知识点6](#id6)），或写端 `release` 配读端 `acquire`（见[知识点8](#id8)）；若改为最弱的 `relaxed`（见[知识点7](#id7)），则**不会**建立同步。
  3. **运行时读线程真的读到了写线程写入的值**：
     - ✅ 读到写操作 `W` 直接写入的值（或同一线程在 `W` 之后的写、或任意线程在 `W` 之后连续原子读-改-写 RMW 写入的值，见[知识点10](#id10)）→ **建立同步**。
     - ❌ 读线程跑得太快，只读到了写入前的旧值（如 `false`）→ **没对上暗号，不建立同步**。

**示例/实践**

回头看清单 5.2 中 `data_ready` 的每一次读写：

| 时刻 | 写线程 (`writer_thread`) | 读线程 (`reader_thread`) | 是否建立 `synchronizes-with` |
|---|---|---|---|
| 第 1 次检查 | 尚未执行 `data_ready = true` | `data_ready.load()` 读到 `false` | **否**（未读到写操作的值，继续休眠） |
| 第 2 次检查 | 执行 `data_ready = true`（操作 4） | `data_ready.load()` 读到 `true`（操作 1） | **是**（同一原子变量 + 默认适当标记 + 读到写入值） |

- 正是读到 `true` 的这一次 `load()`，把两个原本各自独立运行的线程搭起了跨线程同步的桥梁。

**注意点**

> 💡 可以把 `synchronizes-with` 理解成“**交接棒**”：写线程递出棒子（适当标记的写），读线程**真正接到这根棒子**（读到该值），交接才成立；扑空（读到旧值 `false`）不算同步。

---

<a id="id4"></a>
## ✅ 知识点4: 先行发生串联单线程序前与跨线程同步，消除普通变量的数据竞争

`synchronizes-with` 只连接了 `data_ready = true` 和 `data_ready.load()` 这两次原子操作，并没有直接碰到普通变量 `data`。那为什么写线程里的 `data.push_back(42)` 一定在读线程里的 `data[0]` 之前生效，而不构成数据竞争？

**理论**

普通变量并发读写之所以构成**数据竞争**，是因为写和读之间没有确定的先后关系。要证明清单 5.2 里的普通变量 `data` 安全，就必须在写线程的 `(A)` 和读线程的 `(D)` 之间建立一条严格的跨线程先后关系——C++ 标准称之为**先行发生（`happens-before`）**。

```cpp
// 线程 1（写）                     // 线程 2（读）
(A) data.push_back(42);            (C) while (!data_ready.load()); // 读到 true
(B) data_ready = true;             (D) std::cout << data[0];
```

这条 `happens-before` 链由两类基本顺序首尾拼接而成：

1. **单线程内的语句顺序——序前（`sequenced-before`）**：
   - 同一个线程里，分号隔开的上下两条语句天然有求值先后，上一条语句的效果一定先于下一条生效。因此线程 1 内 **`(A) < (B)`**，线程 2 内 **`(C) < (D)`**。
   - 例外：没有分号隔开的**同一条语句内**（如 `foo(get_num(), get_num())` 的两个函数实参），求值顺序未指定，彼此没有 `sequenced-before` 关系。
2. **跨线程的原子交接——同步发生（`synchronizes-with`）**：
   - 知识点 3 已说明，`(B)` 写原子标志 `data_ready = true` 与 `(C)` 读到 `true` 建立了同步，因此跨线程得到 **`(B) < (C)`**。
3. **三段相连得出结论**：
   - 把同线程序前与跨线程同步串起来：**`A < B < C < D` ⇒ `(A) happens-before (D)`**。

一旦成立 **`(A) happens-before (D)`**，编译器和 CPU 就必须遵守内存模型合同：写线程绝不能把 `(A)` 重排到 `(B)` 之后并需保证修改对外可见；读线程绝不能把 `(D)` 提前到 `(C)` 之前。结果是 **`(A)` 彻底写完并可见后，`(D)` 才开始读**——读写在逻辑上完全错开、绝不并发碰撞，从而消除了普通变量 `data` 上的数据竞争，并保证必然读到 `42`。

这也带来了两个贯穿后续所有小节的结论：
- **写代码时**：不必把 `std::vector` 这类复杂数据变成原子类型，只需改完一整批普通数据后，靠一个原子标志搭一次桥即可安全交接。
- **分析代码时**：后续知识点 5–11 讨论各种内存序与栅栏时，判断读写之间有没有数据竞争、能否读到新值，核心就是看能否画出一条连通的 `happens-before` 链——连得上就安全，中间任何一环断开（如把 `data_ready` 改为 `relaxed`）就会失效。

**示例/实践**

先看单线程内“同一条语句没有先行关系”的反例（Williams 清单 5.3）：

```cpp
#include <iostream>

void foo(int a, int b)
{
    std::cout << a << "," << b << std::endl;
}

int get_num()
{
    static int i = 0;
    return ++i;
}

int main()
{
    foo(get_num(), get_num()); // 两个实参的调用顺序未指定，可能输出 1,2 或 2,1
}
```

再把清单 5.2 的四个操作按“序前 + 同步发生”串成一条完整的 **happens-before** 因果链（对应 Williams 图 5.2）：

```mermaid
flowchart LR
    W1["写线程 (3)<br/>data.push_back(42)"]
    W2["写线程 (4)<br/>data_ready = true"]
    R0["读线程 早期循环<br/>load() -> false"]
    R1["读线程 (1)<br/>load() -> true"]
    R2["读线程 (2)<br/>读 data[0]"]

    W1 -->|"sequenced-before<br/>(A < B)"| W2
    W2 ==>|"synchronizes-with<br/>(B < C 交接棒)"| R1
    R0 -.->|"sequenced-before"| R1
    R1 -->|"sequenced-before<br/>(C < D)"| R2
```

- 推导结果：`(3) 写 data` → `(4) 写 data_ready` ⇒ `(1) 读到 true` → `(2) 读 data[0]`。
- 由传递性可得：`(3) happens-before (2)`。虽然 `data` 不是原子变量，但由于读写之间存在明确的先行发生关系，**不存在数据竞争**，读到的一定是 `42`。

**注意点**

> ⚠️ **常见误区**：不要把 `happens-before` 仅仅当成物理时钟上的“先发生”。两个无关线程的普通读写即使在时间上碰巧一先一后，只要没有通过同步建立 `happens-before` 链，依然是数据竞争；反之，只要建立了 `happens-before`，编译器和硬件必须保证前者的结果对后者可见。

---

<a id="id5"></a>
## ✅ 知识点5: 六种 memory_order 对应三种内存模型，不同操作有各自的合法标签

前面反复提到“适当标记的原子读写”可以建立同步，而默认情况下所有原子操作都自动使用最强的标记。C++11 到底提供了哪几种内存序选项？每种原子操作能传哪些选项？17.5 留下的“CAS 双内存序参数”又该怎么填？

**理论**

- C++11 在 `<atomic>` 中定义了 **6 种 `std::memory_order` 选项**，Williams 将它们归为 **3 种内存序模型**（旧笔记把 `consume` 单独列为第 4 种模型，只是分组口径不同，选项仍是这 6 个）：

  | 内存模型（Williams 分组） | 对应 `std::memory_order` 选项 | 同步强度与核心特点 |
  |---|---|---|
  | **顺序一致（sequentially consistent）** | `memory_order_seq_cst`（**默认**） | 最强：成对同步 + 所有 `seq_cst` 操作存在全局单一总序 |
  | **获取-释放（acquire-release）** | `memory_order_release`、`memory_order_acquire`、`memory_order_acq_rel`、`memory_order_consume` | 中等：无全局总序，在成对的读写之间建立同步（`consume` 仅限数据依赖） |
  | **宽松/自由（relaxed）** | `memory_order_relaxed` | 最弱：仅保证原子性与单变量修改顺序，不建立跨线程同步 |

- **不同类别的原子操作允许使用的内存序标签**（传非法标签属于未定义行为）：

  | 操作类别 | 代表函数 | 允许的 `memory_order` |
  |---|---|---|
  | **存储（store）** | `store()`、`atomic_flag::clear()` | `relaxed`、`release`、`seq_cst`（不能用 `acquire`/`consume`/`acq_rel`） |
  | **加载（load）** | `load()` | `relaxed`、`consume`、`acquire`、`seq_cst`（不能用 `release`/`acq_rel`） |
  | **读-改-写（RMW）** | `exchange()`、`fetch_add()`、`test_and_set()`、`compare_exchange_*()` | **全部 6 种均可** |

- **比较/交换（CAS）的双内存序参数规则**（承接 17.5 [知识点6](./note_17_5_atomic_types_and_operations.md#id6)）：
  - `compare_exchange_weak/strong(expected, desired, success_order, failure_order)` 允许分别为成功和失败指定内存序。
  - **失败时不写入内存**，因此 `failure_order` **不能**是 `release` 或 `acq_rel`，也**不能强于** `success_order`。
  - 若省略 `failure_order`（只传一个内存序参数），标准自动按成功序去掉 `release` 部分推导：
    - `release` → 失败序自动变为 `relaxed`；
    - `acq_rel` → 失败序自动变为 `acquire`；
    - 其余（`relaxed`/`consume`/`acquire`/`seq_cst`）→ 失败序与成功序相同；
    - 两个都不传 → 成功和失败都是 `seq_cst`。
- **硬件开销差异**：
  - 在弱序多核架构（如 ARM、PowerPC）上，`seq_cst` 往往需要比 `acquire/release` 更多的同步指令，`acquire/release` 又比 `relaxed` 多开销。
  - 在 **x86 / x86-64** 架构上，硬件内存模型本身较强，`acquire/release` 几乎不需要额外指令，`seq_cst` 的加载操作也无需额外处理，主要开销集中在 `seq_cst` 的存储操作上。

**示例/实践**

Williams §5.2.3 演示了 CAS 单参数与双参数的等价写法：

```cpp
#include <atomic>

std::atomic<bool> b(false);
bool expected = false;

// 显式指定成功用 acq_rel、失败用 acquire
b.compare_exchange_weak(expected, true,
                        std::memory_order_acq_rel,
                        std::memory_order_acquire);

// 只传一个参数 acq_rel 时，失败序自动去掉 release 语义变为 acquire，与上面等价
b.compare_exchange_weak(expected, true,
                        std::memory_order_acq_rel);
```

- 如果失败后只是在循环里重试、不需要和其他线程同步，常把失败序放宽为 `memory_order_relaxed`（例如成功 `acq_rel`、失败 `relaxed`），减少无谓的同步开销。

**注意点**

> ⚠️ `store()` 和 `atomic_flag::clear()` 是纯存储操作，不能传入 `memory_order_acquire` 或 `memory_order_acq_rel`；同理，`load()` 是纯加载操作，不能传入 `memory_order_release` 或 `memory_order_acq_rel`。

> 💡 记忆三类模型的层级：**`seq_cst`（全局统一顺序） > `acquire/release`（两两成对同步） > `relaxed`（各自原子不排队）**。

---

<a id="id6"></a>
## ✅ 知识点6: memory_order_seq_cst 保证全局单一总序，最直观但同步代价最高

在六种选项里，`memory_order_seq_cst` 是所有原子操作的默认值。它比“写与读成对同步”到底多保证了什么？为什么说用了它之后，多线程程序就像按某种交错顺序在单线程里运行一样容易推理？

**理论**

- **顺序一致（sequentially consistent，`memory_order_seq_cst`）** 在 `acquire/release` 成对同步（详见[知识点8](#id8)）的基础上，多加了一条最强的硬约束——**全局单一总序（single total order）**：
  - 不仅同一个原子变量有统一顺序，**程序中所有不同原子变量上的 `seq_cst` 读写，也全被拉进同一张全局排号表**。
  - **落地现象**：假设线程 `a` 执行 `x.store(true, seq_cst)`，线程 `b` 执行 `y.store(true, seq_cst)`。在这张全局排号表里，两者必分先后（要么 `x` 先变，要么 `y` 先变），❌ **绝对禁止**线程 `c` 看到“`x` 变了但 `y` 还没变”，**同时**线程 `d` 看到“`y` 变了但 `x` 还没变”。
  - 如果程序里所有原子操作都用 `seq_cst`，整个多线程程序的结果就等价于把各线程的代码交错穿插成一条单线程来跑，最符合人类直觉。
- **代价**：为了保证所有 CPU 核心看到同一张全局排号表，弱序多核架构（如 ARM）需要昂贵的处理器间全局同步指令；因此它是**最安全好写、但性能开销最高**的内存序。

**示例/实践**

Williams 清单 5.4 用四个线程（两个写线程、两个读线程）展示了只有全局总序才能提供的强保证：

```cpp
#include <atomic>
#include <cassert>
#include <thread>

std::atomic<bool> x, y;
std::atomic<int> z;

void write_x()
{
    x.store(true, std::memory_order_seq_cst);                 // 1
}

void write_y()
{
    y.store(true, std::memory_order_seq_cst);                 // 2
}

void read_x_then_y()
{
    while (!x.load(std::memory_order_seq_cst));
    if (y.load(std::memory_order_seq_cst))                    // 3
        ++z;
}

void read_y_then_x()
{
    while (!y.load(std::memory_order_seq_cst));
    if (x.load(std::memory_order_seq_cst))                    // 4
        ++z;
}

int main()
{
    x = false;
    y = false;
    z = 0;
    std::thread a(write_x);
    std::thread b(write_y);
    std::thread c(read_x_then_y);
    std::thread d(read_y_then_x);
    a.join();
    b.join();
    c.join();
    d.join();
    assert(z.load() != 0);                                    // 5：永远不会触发
}
```

**为什么 `assert(z.load() != 0)` 绝不会触发？** 看一条全局排号时间线（假设本次运行 `x` 先于 `y`）：

```mermaid
flowchart LR
    subgraph TA["线程 a"]
        A1["1. x = true (seq_cst)"]
    end
    subgraph TC["线程 c"]
        C1["读到 x == true"] --> C2["3. 读 y == false"]
    end
    subgraph TB["线程 b"]
        B1["2. y = true (seq_cst)"]
    end
    subgraph TD["线程 d"]
        D1["读到 y == true"] --> D2["4. 读 x 必为 true (z >= 1)"]
    end

    A1 ==>|"同步"| C1
    C2 -.->|"全局总序：y 必在后面写"| B1
    B1 ==>|"同步"| D1
```

1. 所有操作都是 `seq_cst`，存在唯一的一条全局总序，因此 `write_x`（1）和 `write_y`（2）必有先后。
2. 假设 `read_x_then_y` 中 `y.load()`（3）返回了 `false`。在全局总序中，这意味着：`(1) 写 x` → 读到 `x == true` → `(3) 读到 y == false` → `(2) 写 y`。也就是说，**`(1) 写 x` 必然排在 `(2) 写 y` 之前**。
3. 既然全局总序唯一，线程 `d`（`read_y_then_x`）看到的也是同一个顺序：等 `while(!y.load())` 读到 `y == true` 时，`(2) 写 y` 已经发生，那么排在它前面的 `(1) 写 x` 必然早已发生，因此 `(4) x.load()` **必定返回 `true`**，`++z` 至少执行一次。
4. 对称地，若（4）返回 `false`，则（3）必定返回 `true`。所以 `z` 最终只能是 `1` 或 `2`，**绝不可能是 `0`**。

**注意点**

> 💡 **工程铁律**（Meyers Item 40 脚注 6 与 Williams 共同建议）：放松内存序极其容易引入隐蔽 Bug，连专家也常出错。**能用默认 `seq_cst` 就先用默认 `seq_cst`**；只有在实测确认这里是性能瓶颈后，再降级到更弱的内存序。

> ⚠️ 如果把 `seq_cst` 操作和 `relaxed` 操作混用，使用 `relaxed` 的线程依然可能看到不同的事件顺序——全局总序只约束标记为 `seq_cst` 的操作。

---

<a id="id7"></a>
## ✅ 知识点7: memory_order_relaxed 只保原子性与单变量修改顺序，不提供跨线程同步

既然 `seq_cst` 代价最高，如果我们彻底拿掉跨线程同步约束，改用最轻的 `memory_order_relaxed`，程序里到底还剩下哪些保证、又会丢掉哪些保证？

**理论**

- **`memory_order_relaxed`（宽松序/自由序）保留的保证**：
  1. 操作本身依然是**原子的**（不可分割，不会构成数据竞争）。
  2. 所有线程仍然共享**每个原子变量各自**的修改顺序。
  3. 同一线程内对**同一个原子变量**的操作不能重排：读到新值后，后续不会再读到修改顺序里更早的旧值。
- **`memory_order_relaxed` 放弃的保证**：
  - **不建立任何 `synchronizes-with` 关系**。
  - 对**不同**原子变量的操作之间没有任何跨线程顺序保证，编译器、CPU 和缓存系统可以自由重排或以不同顺序暴露给其他线程。
- **Williams 的“小房间计数员”类比**（理解 `relaxed` 的最佳直觉模型）：
  - 把**每个原子变量**想象成一间独立小房子里拿着记事本的计数员，记事本上按顺序记着这个变量的修改历史（修改顺序）。
  - 写操作 = 打电话让他把新值追加到记事本末尾；读操作 = 打电话问他要一个值。他会记住上次给了你记事本的第几行，下次只给你同一行或更后面的行（单调不倒退），但**不会主动把最新值推送给别人**，不同房间之间也**完全不互通消息**。
  - 因此，即使线程 A 先给房间 `x` 打电话写了 `true`，再给房间 `y` 打电话写了 `true`，线程 B 问房间 `y` 拿到 `true` 后，再去问房间 `x` 时，房间 `x` 的计数员完全有权把记事本更早的那一行 `false` 报给它！

**示例/实践**

Williams 清单 5.5 只需要两个线程，就能演示 `relaxed` 打破代码书写顺序的现象：

```cpp
#include <atomic>
#include <cassert>
#include <thread>

std::atomic<bool> x, y;
std::atomic<int> z;

void write_x_then_y()
{
    x.store(true, std::memory_order_relaxed);                 // 1
    y.store(true, std::memory_order_relaxed);                 // 2
}

void read_y_then_x()
{
    while (!y.load(std::memory_order_relaxed));               // 3
    if (x.load(std::memory_order_relaxed))                    // 4
        ++z;
}

int main()
{
    x = false;
    y = false;
    z = 0;
    std::thread a(write_x_then_y);
    std::thread b(read_y_then_x);
    a.join();
    b.join();
    assert(z.load() != 0);                                    // 5：可能触发！
}
```

```mermaid
flowchart LR
    subgraph TA["线程 a"]
        A1["1. x = true (relaxed)"] -->|"同线程序前"| A2["2. y = true (relaxed)"]
    end
    subgraph TB["线程 b"]
        B1["3. 读到 y == true (relaxed)"] -->|"同线程序前"| B2["4. 读 x 可能仍为 false"]
    end

    A2 -.->|"网线 y 先到达（无同步）"| B1
    A1 -.->|"网线 x 延迟（无同步）"| B2
```

- 尽管在同一线程里（1）序前于（2），但 `x` 和 `y` 是两个不同变量，且（2）与（3）都是 `relaxed`，**没有建立 `synchronizes-with`**。因此线程 `b` 读到 `y == true` 后，在（4）处完全可能读到 `x == false`，导致 `z == 0` 触发断言。

那么 `relaxed` 到底适合什么场景？适合**只关心单个变量自身累加、不借它同步任何周围数据**的场景，比如旧笔记中的多线程纯计数器：

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

std::atomic<int> counter(0);
std::vector<std::thread> vt;
for (int i = 0; i < 100; ++i) {
    vt.emplace_back([&]() {
        counter.fetch_add(1, std::memory_order_relaxed);      // 只保原子加，不传其他数据
    });
}
for (auto& t : vt) t.join();
std::cout << "current counter: " << counter << std::endl;     // 必然是 100
```

- 这里 100 个线程不需要借 `counter` 传递其他变量的状态，最后通过 `t.join()` 同步后再读取总数，结果必然是 `100`。

**注意点**

> ⚠️ 不要以为“单线程内所有 `relaxed` 原子操作都不能重排”。标准只禁止同一线程对**同一个原子变量**的操作违背修改顺序；对**不同**原子变量的 `relaxed` 操作允许自由重排或跨线程乱序可见。

> 💡 单独使用 `relaxed` 极难驾驭；在需要传递数据时，它通常要和更强的内存序（`acquire/release` 或内存栅栏）配合使用。

---

<a id="id8"></a>
## ✅ 知识点8: release 与 acquire 成对建立同步，acq_rel 可在多线程间传递

`seq_cst` 维持全局总序开销偏大，`relaxed` 又完全无法保证跨线程的数据可见性。如果我们不需要全局所有线程对所有事件达成一致，只希望“写线程准备好数据后发布，读线程收到发布后就能看到这些数据”，该用什么？

**理论**

- **获取-释放序（acquire-release ordering）** 在 `relaxed` 的基础上引入了**成对同步（pairwise synchronization）**：
  - **`memory_order_release`（释放）**：用于写操作（或 RMW）。它保证本线程中位于它**之前**的所有读写操作，都不会被重排到它之后，并且对与之同步的获取操作可见（形象地说：**前面的操作不能往下越过我**）。
  - **`memory_order_acquire`（获取）**：用于读操作（或 RMW）。它保证本线程中位于它**之后**的所有读写操作，都不会被重排到它之前（形象地说：**后面的操作不能往上越过我**）。
  - **`memory_order_acq_rel`（获取-释放）**：仅用于 **读-改-写（RMW）** 操作，同时兼具 `acquire` 和 `release` 语义，既能与前面的 `release` 同步，又能与后面的 `acquire` 同步（**两边都不能越过**）。
- **核心边界（面试高频陷阱！）**：
  - `release` 与 `acquire` **没有全局单一总序**！同步只发生在**同一个原子变量**上、且 `acquire` 确实读到了 `release` 写入的值（或其释放序列上的值）的那一对线程之间。
  - 如果变量 `x` 和 `y` 由**两个不同线程**分别 `release` 写入，两个读线程各自 `acquire` 读取时，依然可能看到相反的顺序。
- **同步的可传递性**：因为 `happens-before` 可传递，线程 1 `release` → 线程 2 `acquire` 再 `release`（或直接用一次 `acq_rel` 的 RMW）→ 线程 3 `acquire`，即使线程 2 从未碰过原始数据，线程 3 也能安全看到线程 1 写入的全部数据。

**示例/实践**

**对照 1：没有全局总序（Williams 清单 5.7）**——把清单 5.4 的 `seq_cst` 换成 `release`/`acquire`：

```cpp
// write_x 中：x.store(true, std::memory_order_release);
// write_y 中：y.store(true, std::memory_order_release);
// read_x_then_y 中：while (!x.load(std::memory_order_acquire));
//                  if (y.load(std::memory_order_acquire)) ++z;
// read_y_then_x 中：while (!y.load(std::memory_order_acquire));
//                  if (x.load(std::memory_order_acquire)) ++z;
// assert(z.load() != 0);   // 可能触发！
```

- 因为 `x` 和 `y` 是由**两个独立线程**分别写的，`write_x` 与 `write_y` 之间没有任何 `happens-before` 约束。`read_x_then_y` 可以看到 `x==true, y==false`，同时 `read_y_then_x` 可以看到 `y==true, x==false`，最终 `z == 0` 触发断言！

**对照 2：单线程先写后发布（Williams 清单 5.8）**——把清单 5.5 的 `y` 改为 `release`/`acquire`：

```cpp
#include <atomic>
#include <cassert>
#include <thread>

std::atomic<bool> x, y;
std::atomic<int> z;

void write_x_then_y()
{
    x.store(true, std::memory_order_relaxed);                 // 1：先写 x（relaxed 即可）
    y.store(true, std::memory_order_release);                 // 2：release 发布 y
}

void read_y_then_x()
{
    while (!y.load(std::memory_order_acquire));               // 3：自旋等待 y 变为 true（acquire）
    if (x.load(std::memory_order_relaxed))                    // 4：一定读到 true
        ++z;
}
// 最终 assert(z.load() != 0) 绝不会触发
```

```mermaid
flowchart LR
    subgraph TA["线程 a"]
        A1["1. x = true (relaxed)"] -->|"前不越过 release"| A2["2. y = true (release)"]
    end
    subgraph TB["线程 b"]
        B1["3. 读到 y == true (acquire)"] -->|"后不越过 acquire"| B2["4. 读 x 必为 true"]
    end

    A2 ==>|"synchronizes-with 成对同步"| B1
```

- 推导链：`写 x (1)` —序前→ `release 写 y (2)` ==同步==> `acquire 读到 y==true (3)` —序前→ `读 x (4)`。
- 即使 `x` 本身只用 `relaxed`，因为它在 `release` 之前写入，而读 `x` 在 `acquire` 之后执行，`(1) happens-before (4)`，断言绝不会触发。

**对照 3：三线程传递同步与 `acq_rel`（Williams §5.3.3，合并清单 5.9 的单变量版本）**：

```cpp
std::atomic<int> data(0);
std::atomic<int> sync(0);

void thread_1()
{
    data.store(42, std::memory_order_relaxed);                // 1：准备数据
    sync.store(1, std::memory_order_release);                 // 2：发布阶段 1
}

void thread_2()
{
    int expected = 1;
    while (!sync.compare_exchange_strong(expected, 2,
                                         std::memory_order_acq_rel)) // 3：获取 1 并释放 2
        expected = 1;
}

void thread_3()
{
    while (sync.load(std::memory_order_acquire) < 2);         // 4：获取阶段 2
    assert(data.load(std::memory_order_relaxed) == 42);       // 5：必然为 42
}
```

```mermaid
flowchart LR
    subgraph T1["线程 1"]
        N1["1. data = 42 (relaxed)"] --> N2["2. sync = 1 (release)"]
    end
    subgraph T2["线程 2"]
        N3["3. CAS sync: 1 -> 2 (acq_rel)"]
    end
    subgraph T3["线程 3"]
        N4["4. 读到 sync == 2 (acquire)"] --> N5["5. 读 data 必为 42"]
    end

    N2 ==>|"同步 1 (release -> acquire)"| N3
    N3 ==>|"同步 2 (release -> acquire)"| N4
```

- 线程 2 的 `compare_exchange_strong` 用了 `memory_order_acq_rel`：它先以 `acquire` 同步了线程 1 的 `release`，再以 `release` 同步给线程 3 的 `acquire`。线程 2 根本没访问 `data`，线程 3 照样必然看到 `42`。

**注意点**

> ⚠️ **RMW 选序要小心**：对 `fetch_sub` 只标 `acquire`，即使它写入了新值，也**不会**和后续读操作同步（因为没有 `release` 语义）；对 `fetch_or` 只标 `release`，它的读部分也**不会**和之前的写同步（因为没有 `acquire` 语义）。需要双向衔接时必须用 `acq_rel`（或 `seq_cst`）。

> 📋 Williams 中文版清单 5.8 把“自旋，等待 y 被设置为 true”的注释误印在了第 1 行 `x.store` 旁，此处已移回第 3 行 `while` 处。

> 💡 和锁类比（Williams 143 页）：**给互斥量加锁 ≈ `acquire`，解锁 ≈ `release`**，两者也必须作用在**同一把互斥量**上才能同步临界区的数据。

---

<a id="id9"></a>
## ✅ 知识点9: memory_order_consume 只保证数据依赖链上的可见性，实战通常改用 acquire

`memory_order_acquire` 会把配对 `release` 之前的所有写操作都同步过来。如果读线程只是从原子指针里拿了一个地址，只打算访问**通过这个指针解引用出来的对象成员**，并不关心其他无关变量，C++11 里有没有更细粒度的选项？

**理论**

- **`memory_order_consume`** 是 `acquire` 的“缩水版”：它只保护**顺着读出值摸下去的数据（数据依赖链）**，不管其他无关变量。
- **什么是数据依赖？（用指针一眼看懂）**：
  - 线程 2 执行 `X* x = p.load(memory_order_consume)` 拿到了指针 `x`。
  - 接下来访问 `x->i`、`x->s`，必须先把 `x` 当地址去解引用，这就是**有数据依赖**（标准术语叫**携带依赖 carries-a-dependency-to**，跨线程结合 `release` 构成**前序依赖 dependency-ordered-before**）。
  - 如果线程 2 顺手去读另一个独立的全局变量 `a`，根本没用到 `x`，这就是**无数据依赖**。
- **落地对比（`release` 端先写了 `x->i = 42` 和无关变量 `a = 99`，最后 `p.store(x, release)`）**：
  - 用 `p.load(acquire)`：✅ `x->i == 42` **保证**看到，✅ `a == 99` 也**保证**看到。
  - 用 `p.load(consume)`：✅ `x->i == 42` **保证**看到，❌ `a == 99` **不保证**看到（可能读到旧值 `0`）。
- **`std::kill_dependency(val)`**：用来显式告诉编译器“后面的操作不需要跟踪这个值的依赖链了”，允许编译器继续做常规优化。

**示例/实践**

Williams 清单 5.10 对比了“有数据依赖的指针成员”和“无数据依赖的无关变量 `a`”：

```cpp
#include <atomic>
#include <cassert>
#include <chrono>
#include <string>
#include <thread>

struct X
{
    int i;
    std::string s;
};

std::atomic<X*> p(nullptr);
std::atomic<int> a(0);

void create_x()
{
    X* x = new X;
    x->i = 42;
    x->s = "hello";
    a.store(99, std::memory_order_relaxed);                   // 1：与指针 x 无依赖关系
    p.store(x, std::memory_order_release);                    // 2：发布指针
}

void use_x()
{
    X* x;
    while (!(x = p.load(std::memory_order_consume)))          // 3：consume 读入指针
        std::this_thread::sleep_for(std::chrono::microseconds(1));
    assert(x->i == 42);                                       // 4：必通过（依赖 x）
    assert(x->s == "hello");                                  // 5：必通过（依赖 x）
    assert(a.load(std::memory_order_relaxed) == 99);          // 6：不保证通过！
}
```

```mermaid
flowchart LR
    subgraph T1["线程 1"]
        X1["x->i = 42, x->s = hello"] --> X2["1. a = 99 (relaxed)"] --> X3["2. p = x (release)"]
    end
    subgraph T2["线程 2"]
        Y1["3. 读到 p (consume)"] --> Y2["4-5. 读 x->i / x->s 必可见"]
        Y1 --> Y3["6. 读 a 不保证看到 99"]
    end

    X3 ==>|"仅沿数据依赖同步"| Y1
    X1 -.->|"依赖指针 x 保证可见"| Y2
    X2 -.->|"与 x 无依赖 不保证"| Y3
```

- 断言（4）和（5）通过 `x` 解引用，对（3）处的 `p.load(consume)` 携带依赖，因此保证看到 `42` 和 `"hello"`。
- 断言（6）读取的是 `a`，和指针 `x` 毫无数据依赖，所以即使 `a.store(99)` 写在 `p.store` 前面，在 `consume` 下也不保证能读到 `99`；要让 `a` 也可见，必须把（3）换成 `memory_order_acquire`。

**注意点**

> ⚠️ **实战建议**：`consume` 的依赖链规则非常微妙、极易写错，Williams 也提醒这类底层优化必须谨慎使用，且要有性能实测数据证明其价值。面试知道它“只保数据依赖”即可，实际工程中通常直接使用 `memory_order_acquire`。

> 📋 清单 5.10 原文使用草案写法 `sleep(std::chrono::microseconds(1))`，此处同样按 C++11 标准写作 `sleep_for`。

---

<a id="id10"></a>
## ✅ 知识点10: 释放序列让多个消费者的读-改-写共享同一次 release 发布

前面的例子都是“一个写线程 `release` 写入一个值，一个读线程 `acquire` 读到那个值”。但如果有一个生产者放了 20 个任务并执行 `count.store(20, release)`，随后**两个消费者线程**分别用 `count.fetch_sub(1, acquire)` 抢下标：第一个消费者读到 `20` 并把 `count` 改成 `19`，第二个消费者读到的是 `19`——这已经不是生产者直接写入的 `20` 了！第二个消费者还能安全读取生产者写入的队列数据吗？

**理论**

- **释放序列（release sequence）** 正是用来解决“一写多读 + 中间有原子读-改-写”的规则：
  - 当一个原子变量上的写操作 `W` 带有 `release`、`acq_rel` 或 `seq_cst` 语义时，由 `W` 开启一条**释放序列**。
  - 这条序列包含 `W` 本身，以及在**同一原子变量**的修改顺序中紧跟在 `W` 后面的：
    1. **同一线程**对该变量的后续写操作；
    2. **任意线程**对该变量的原子**读-改-写（RMW）**操作（如 `fetch_sub`、`compare_exchange_*`），**无论这些 RMW 操作自身使用什么内存序（哪怕是 `memory_order_relaxed`）**。
- **同步效果**：只要某次 `acquire`（或 `seq_cst`）读操作读到了这条释放序列中**任何一个操作写入的值**，最初的发布操作 `W` 就依然与这次 `acquire` 同步（`W synchronizes-with R`）。
- **价值**：多个消费者只需要各自用 `acquire` 做 `fetch_sub`，就能各自直接与生产者的 `release` 同步，**不需要把 `fetch_sub` 升级成 `acq_rel`**，避免了消费者之间无意义的同步开销。

**示例/实践**

Williams 清单 5.11 用一个原子计数 `count` 让两个消费者线程并发消费生产者填好的 `queue_data`：

```cpp
#include <atomic>
#include <thread>
#include <vector>

std::vector<int> queue_data;
std::atomic<int> count;

void populate_queue()
{
    unsigned const number_of_items = 20;
    queue_data.clear();
    for (unsigned i = 0; i < number_of_items; ++i)
    {
        queue_data.push_back(i);
    }
    count.store(number_of_items, std::memory_order_release);  // 1：初始化存储，开启释放序列
}

void consume_queue_items()
{
    while (true)
    {
        int item_index;
        if ((item_index = count.fetch_sub(1, std::memory_order_acquire)) <= 0) // 2：RMW 延续释放序列
        {
            wait_for_more_items();                            // 3：等待更多元素
            continue;
        }
        process(queue_data[item_index - 1]);                  // 4：安全读取 queue_data
    }
}
```

- **同步链路拆解**：
  1. 线程 `a` 填完 `queue_data` 后执行 `count.store(20, release)`（1），开启以 `20` 为起点的释放序列。
  2. 消费者 `b` 执行 `count.fetch_sub(1, acquire)` 读到 `20` 并写入 `19`：它既与（1）同步，又因为它是原子 RMW，把 `19` 续接进了同一条释放序列。
  3. 消费者 `c` 执行 `count.fetch_sub(1, acquire)` 读到 `19` 并写入 `18`：虽然 `19` 是消费者 `b` 写入的，且 `b` 的 `fetch_sub` 没有 `release` 语义，但 `19` 仍在（1）的释放序列中，因此生产者 `a` 的 `store(20, release)` 依然直接与消费者 `c` 的 `fetch_sub` 同步！
  4. 消费者 `b` 和 `c` 之间**不需要**建立 `happens-before`，它们各自只同步于生产者 `a`，并各自读取不同的 `queue_data[item_index - 1]`，完全安全。

**注意点**

> ⚠️ **什么会打断释放序列？** 如果有**另一个线程**对 `count` 执行了一次普通的原子 `store()`（不是 RMW，也不是原发布线程的写），释放序列就会在那里中断；后续线程读到那个新 `store()` 写入的值时，不再自动与最初的 `release` 同步。

> 💡 面试里常考智能指针 `std::shared_ptr` 引用计数释放或批量任务分发，背后用 `fetch_sub` 延续同步链正是释放序列的经典应用。

---

<a id="id11"></a>
## ✅ 知识点11: 内存栅栏把同步点放在栅栏处，原子操作与栅栏都能安全发布非原子数据

前面都是把内存序标签直接贴在某一次原子操作上。能不能让所有原子操作都只用 `relaxed`，而在两段代码之间单独画一条“不修改任何数据的线”来规定顺序？更进一步，这些底层原子操作和栅栏，到底是怎么保护普通的**非原子变量**、并撑起 17.5 那把自旋锁的？

**理论**

- **内存栅栏（fence / memory barrier）**：调用 `std::atomic_thread_fence(memory_order)`，它**不读写任何变量**，只是在代码里画一道“禁止重排越过的红线”，常配合 `memory_order_relaxed` 使用。
- **双栅栏的“夹心”配对结构（一眼看懂同步点在哪）**：
  ```text
  线程 A：写普通数据 x   ──→  [ release 栅栏 ]  ──→  relaxed 写原子标志 y = true
                                      ║ (当线程 B 读到 y == true 时，两道栅栏同步)
  线程 B：relaxed 读 y == true ──→  [ acquire 栅栏 ]  ──→  安全读普通数据 x（必为新值）
  ```
  - 栅栏也可以单边配对（`release` 栅栏 ↔ `acquire` 读；`release` 写 ↔ `acquire` 栅栏）。
- **最容易踩的坑：同步点在栅栏本身，必须“夹在中间”！**
  - ✅ 正确：`写 x` → `release 栅栏` → `写 y`（栅栏把 `x` 和 `y` 隔开了）。
  - ❌ 错误：`release 栅栏` → `写 x` → `写 y`（栅栏放最前面，没有隔开 `x` 和 `y`，两者仍可重排）。
- **为什么原子操作/栅栏能安全保护普通（非原子）变量？**
  - 只要满足 `普通写 x` → `同步起点` ==同步==> `同步终点` → `普通读 x`，就建立了 `普通写 x happens-before 普通读 x`，所以 `x` 即使不是原子变量，也**完全没有数据竞争**。
  - **高阶锁的底层真相**（回收 17.5 [知识点3](./note_17_5_atomic_types_and_operations.md#id3)）：互斥量与自旋锁本质就是同一标志位上的 **`lock() = acquire`** 和 **`unlock() = release`**。线程 1 临界区改普通数据 → `unlock(release)` ==同步==> 线程 2 `lock(acquire)` → 线程 2 读写临界区普通数据，因此临界区内的普通变量全部安全。

**示例/实践**

**示例 1：用双栅栏发布普通的非原子变量 `x`（Williams 清单 5.13，由清单 5.12 演进）**

```cpp
#include <atomic>
#include <cassert>
#include <thread>

bool x = false;                                               // x 是普通的非原子变量！
std::atomic<bool> y;
std::atomic<int> z;

void write_x_then_y()
{
    x = true;                                                 // 1：在 release 栅栏前写非原子 x
    std::atomic_thread_fence(std::memory_order_release);      // 2：释放栅栏
    y.store(true, std::memory_order_relaxed);                 // 3：在栅栏后原子写 y
}

void read_y_then_x()
{
    while (!y.load(std::memory_order_relaxed));               // 4：在栅栏前原子读 y
    std::atomic_thread_fence(std::memory_order_acquire);      // 5：获取栅栏
    if (x)                                                    // 6：在栅栏后安全读非原子 x
        ++z;
}

int main()
{
    x = false;
    y = false;
    z = 0;
    std::thread a(write_x_then_y);
    std::thread b(read_y_then_x);
    a.join();
    b.join();
    assert(z.load() != 0);                                    // 7：绝不会触发
}
```

- `y` 必须是原子变量（否则（3）和（4）在 `y` 上构成数据竞争）；但一旦（4）读到了（3）写入的 `true`，栅栏（2）就与栅栏（5）同步，从而 `(1) 写 x` happens-before `(6) 读 x`，普通变量 `x` 既无数据竞争，又必然读到 `true`。
- **反例（栅栏放错位置，Williams PDF 150 页）**：如果把 `atomic_thread_fence(release)` 放在 `x = true` 和 `y.store(true, relaxed)` 的**前面**，栅栏没有夹在 `x` 和 `y` 之间，就无法阻止两者重排，断言可能触发甚至产生数据竞争。

**示例 2：回收 17.5 的自旋锁——`acquire` 与 `release` 如何保护临界区（Williams 清单 5.1 & §5.3.6）**

```cpp
class spinlock_mutex
{
    std::atomic_flag flag;
public:
    spinlock_mutex() : flag(ATOMIC_FLAG_INIT) {}
    void lock()
    {
        while (flag.test_and_set(std::memory_order_acquire)); // 获取：临界区读写不能提前到锁前
    }
    void unlock()
    {
        flag.clear(std::memory_order_release);                // 释放：临界区修改不能推迟到锁后
    }
};
```

- 线程 1 临界区修改数据 —序前→ `flag.clear(release)` ==同步==> 线程 2 拿到 `false` 退出 `flag.test_and_set(acquire)` —序前→ 线程 2 读写临界区数据。这就是一把锁不需要 `seq_cst` 也能保证临界区数据安全的根本原因。

**注意点**

> ⚠️ 栅栏必须成对（或与带同步标记的原子操作配对）且夹在“被保护的数据操作”与“充当信号的原子操作”之间；单边放一个栅栏建立不了跨线程同步。

> 🔄 对比栅栏与带序原子操作：在“大概率不走同步分支、只有少数时候才需要同步”的代码里（例如只有读到特定标志后才执行一次 `acquire` 栅栏），栅栏可以避免每次循环都承担同步代价。

---

<a id="id12"></a>
## ✅ 知识点12: 概念辨析：四种一致性模型与 C++ 内存序不是一回事

回顾旧笔记 17.3 时，你会看到另一组经常在并发与分布式面试中出现的术语：线性一致性、顺序一致性、因果一致性、最终一致性。它们和前面讲的 C++ 六种 `std::memory_order` 是同一个东西吗？各自处在什么层次？

**理论**

- **动机相同，层次不同**：
  - 把多核多线程系统在宏观上类比成分布式系统，每个线程像一个节点，线程间同步像节点间通信。强同步最容易推理，但通信开销大；**适度削弱同步条件以换取并发性能**，就衍生出了从强到弱的四种**一致性模型（consistency models）**。
  - 这四种一致性模型是**并发理论与分布式系统的通用分类**；而 C++11 的六种 `std::memory_order` 是**C++ 语言为原子操作提供的工程级内存序标签**。两者有思想上的对应，但不能画死等号。

- **四种一致性模型（由强到弱）**：

  | 一致性模型 | 核心要求 | 与真实物理时间的关系 | 一句话落地例子 |
  |---|---|---|---|
  | **1. 线性一致性（Linearizability）**（又称强一致性/原子一致性） | 任何读都能读到最近一次写，**且顺序必须与全局真实物理时钟完全一致** | **必须对齐真实时钟** | 10:00:01 写完 `x = 2`，则 10:00:02 任何线程读 `x` 都**必须**看到 `2`，实现代价最高 |
  | **2. 顺序一致性（Sequential Consistency）** | 所有线程看到**同一份统一的逻辑先后顺序**，且不打乱各线程内部代码顺序 | **不要求对齐真实时钟** | 就算线程 2 真实时间略晚才写 `x = 2`，只要全体线程一致把它排在前面且不违背各自线程内顺序，就合法 |
  | **3. 因果一致性（Causal Consistency）** | 只保证**有因果依赖**的操作按先后可见；毫无因果关系的操作可各自看到不同顺序 | 不要求 | `c = a + b` 依赖 `a`、`b`，必须看到它们的写入；无关变量 `x`、`y` 谁先变各线程看法可不同 |
  | **4. 最终一致性（Eventual Consistency）** | 最弱：只保证写操作在**未来的某个时刻**最终会被看到，不保证何时看到 | 不要求 | `x` 从 `0` 先后改成 `3`、`4`，另一线程连续读 4 次得到 `0 3 3 4`、`0 0 0 4` 甚至暂时 `0 0 0 0` 都合法 |

**示例/实践**

把旧笔记中的四种模型和 C++11 `memory_order` 放在一张表里对照，面试遇到追问时就不容易混淆：

| 理论一致性模型 | C++11 `memory_order` 近似对应 | 关键辨析 |
|---|---|---|
| **线性一致性** | 无独立标签 | 需要全局真实时间顺序，多核/分布式实现代价极高 |
| **顺序一致性** | `memory_order_seq_cst` | C++ 默认最强序只要求全局统一逻辑总序，**不依赖全局物理时钟** |
| **因果一致性** | `release` / `acquire`（含 `acq_rel`） | 通过成对同步与 `happens-before` 传递保证因果链有序，无关线程可见不同顺序 |
| **最终一致性（思想类比）** | `memory_order_relaxed` | `relaxed` 只保原子性与单变量修改顺序，不保跨线程即时因果顺序（注意：C++ `relaxed` 仍要求单线程读同一变量不倒退） |

**注意点**

> ⚠️ 面试时如果被问“C++ 的 `memory_order` 有哪几种”，应直接回答 **6 种选项（3 大模型：`seq_cst`、`acquire/release` 系列、`relaxed`）**；被问“分布式/并发中的四种一致性模型”时再回答**线性 > 顺序 > 因果 > 最终**，切勿把两套术语混成一套。

> 🔄 这一辨析承接旧笔记 [17.3 知识点5](./note_17_3_atomic_and_memory_model.md#id5)，帮助你把先前读过的四种一致性模型和本章 Williams 的 C++11 内存模型准确对齐。

---

## 🔑 核心要点总结

1. **内存位置与修改顺序是地基**：标量对象各自独占内存位置，相邻位域共享同一内存位置；每个对象有全线程认同的修改顺序（单线程读不倒退），但不同对象之间默认无跨线程顺序。
2. **因果链 = 单线程序前 + 跨线程同步发生**：`synchronizes-with` 只建立在同一原子变量的配对读写之间；把它和单线程 `sequenced-before` 拼在一起，就得到可传递的 `happens-before`，足以安全发布普通非原子数据。
3. **三种内存模型逐级放松**：`seq_cst`（默认，全局单一总序）> `acquire/release`（含 `acq_rel`/`consume`，成对同步无全局总序）> `relaxed`（仅原子性与单变量修改顺序，无跨线程同步）。
4. **高级同步机制的要点**：`consume` 仅保数据依赖链，实战常改用 `acquire`；释放序列让多个消费者的 RMW 共享同一次 `release` 发布；内存栅栏把同步点移到栅栏本身，必须夹在数据操作与信号原子操作之间。
5. **工程与面试底线**：互斥量和自旋锁本质是 `lock=acquire`、`unlock=release`；实际编码默认用 `seq_cst`，确有性能瓶颈再谨慎放松；同时区分“C++ 六种 `memory_order`”与“四种一致性模型”。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 结构体里两个线程并发改不同成员安全吗？ | 独立标量成员安全；**相邻位域**共享同一内存位置，并发写构成数据竞争（可用 `: 0` 分隔） |
| 原子性和内存序的区别？ | 原子性管单个操作**不可分割**；内存序管原子操作**周围其他读写**的重排限制与跨线程可见性 |
| `synchronizes-with` 和 `happens-before` 的关系？ | `synchronizes-with` 只发生在同原子变量的配对读写间；结合单线程序前与传递性构成 `happens-before` |
| `seq_cst` 和 `release/acquire` 的核心区别？ | `seq_cst` 保证所有 `seq_cst` 操作有**全局单一总序**；`release/acquire` 只有**成对同步**，不同线程写不同变量时读者可看到相反顺序（清单 5.4 vs 5.7） |
| `memory_order_relaxed` 保证了什么、没保证什么？ | 保证操作原子性与单变量修改顺序（同线程读不倒退）；不保证不同变量间的顺序与跨线程可见性，适合纯计数器 |
| CAS 省略第二个（失败）内存序参数会怎样？ | 失败序不能是 `release`/`acq_rel` 也不能强于成功序；省略时自动去掉成功序中的 `release` 部分（`acq_rel`→`acquire`，`release`→`relaxed`） |
| `release/consume` 和 `release/acquire` 的区别？ | `consume` 只保**数据依赖链**（如解引用读到的指针），不保无关变量；`acquire` 保发布前所有写操作，实战更常用 |
| 多消费者用 `fetch_sub(1, acquire)` 为什么不需要加 `release`？ | 因为 RMW 延续了生产者的**释放序列**，后续消费者读到链上值仍直接与生产者最初的 `release` 同步 |
| 内存栅栏的同步点在哪里？ | 在**栅栏本身**，必须夹在数据读写和信号原子读写之间，且两端配对才能同步（可用于发布普通非原子数据） |
| 线性一致性和顺序一致性的分水岭是什么？ | 是否要求与**全局物理时钟**一致：线性一致性要求，顺序一致性（及 C++ `seq_cst`）不要求 |

**记忆口诀**：相邻位域同位置，单变有序多变乱；序前同步串先行，默认全序最保险；宽松只管不丢数，释获成对能传递；消费只保依赖链，释放序列靠 RMW；栅栏画线保普通，线性全局顺序同。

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
