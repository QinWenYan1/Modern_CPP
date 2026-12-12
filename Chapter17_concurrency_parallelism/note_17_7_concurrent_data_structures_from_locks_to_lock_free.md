# 📘 17.7 并发数据结构：从加锁到无锁 (Concurrent Data Structures: From Locks to Lock-Free)

> 17.2–17.6 讲完了锁、条件变量、原子操作和内存序，这些工具怎么真正组装成并发容器？本节分两半展开：前半部分把“单锁容器”拆成**细粒度锁**（虚拟节点队列、哈希分桶、手递手锁链表）；后半部分摘掉锁，用 CAS 与内存序讲清**无锁数据结构**的核心原理、内存回收难题、ABA 问题与线程互助思路。示例均基于 C++11，只摘面试核心片段。

## 🧠 核心概念总览

1. [*知识点1: 并发数据结构设计的两大目标：既要线程安全，又要尽量减少串行化*](#id1)
2. [*知识点2: 细粒度锁队列用虚拟节点分离头尾，让入队和出队真正并发*](#id2)
3. [*知识点3: 查询表靠哈希分桶加读写锁扩容并发，链表靠手递手加锁按节点并发*](#id3)
4. [*知识点4: 阻塞、非阻塞有锁、无锁与无等待：分清不同进度保证的强弱*](#id4)
5. [*知识点5: 无锁结构的利与弊：容忍线程挂起、无死锁，但实现复杂且吞吐未必更高*](#id5)
6. [*知识点6: 无锁栈靠 CAS 循环原子更新栈顶，用 shared\_ptr 避开出栈拷贝异常*](#id6)
7. [*知识点7: 无锁结构最大的拦路虎：出栈节点不能直接 delete，否则触发悬空指针*](#id7)
8. [*知识点8: 风险指针让线程访问节点前先占座，没人指着时再安全删除*](#id8)
9. [*知识点9: 引用计数回收不能盲信 shared\_ptr，手写需拆成外部计数和内部计数*](#id9)
10. [*知识点10: 无锁内存序优化铁律：先用 seq\_cst 写对，再按依赖放宽并借力释放序列*](#id10)
11. [*知识点11: 无锁最后两大关卡：用版本号防 ABA，用线程互助消灭忙等待*](#id11)

---

<a id="id1"></a>
## ✅ 知识点1: 并发数据结构设计的两大目标：既要线程安全，又要尽量减少串行化

给普通容器套上一把全局 `std::mutex` 确实线程安全，可所有线程只能排队一个一个用，并发变成了串行。设计真正的并发数据结构时，应该沿着哪几条准则思考？

**理论**

- **一句话结论**：并发数据结构同时追求两件事——**安全（不破坏不变量、无竞态/死锁）** 和 **高并发（把必须排队串行化的区域压到最小）**。
- **第一面：保证线程安全的 4 条底线**
  1. **守住不变量**：不让任何线程看到数据结构改到一半的破坏状态。
  2. **接口避免固有竞态**：提供完整操作（如把判空 `empty` 和出栈 `pop` 合成一次 `try_pop`），不拆分步骤。
  3. **异常安全**：构造或拷贝抛异常时，不变量不被破坏、数据不丢。
  4. **最小化死锁风险**：缩小持锁范围，避免嵌套锁；不要在持锁期间把内部引用交给用户代码。
- **第二面：减少串行化（serialization）的 4 个追问**
  1. 锁里面的耗时操作（如堆内存分配 `new` / `make_shared`）能不能**搬到锁外**？
  2. 容器不同区域能不能用**多把细粒度锁**分开保护？
  3. 读多写少时，能不能把独占锁换成**读写锁**允许并发读？
  4. 稍微改一下内部结构（如加虚拟节点），能不能让不同操作互不抢同一把锁？

**示例/实践**

单锁容器的基准实现前面已经学过，这里列出它们的大致结构与瓶颈（对照回链）：

| 容器 | 内部结构与核心接口 | 锁策略与并发瓶颈 | 详见前文 |
|---|---|---|---|
| 单锁线程安全栈 | 内部封装 `std::stack<T>`；提供 `push` 与合并后的 `pop`（返回 `shared_ptr` 或写入引用，避开 `empty/top/pop` 竞态） | 1 把全局 `mutex`；`push` 和 `pop` 都操作栈顶，必然串行 | 17.2 [知识点4](./note_17_2_sharing_data_between_threads.md#id4) |
| 单锁线程安全队列 | 内部封装 `std::queue<T>` + `std::condition_variable`；提供 `push`、`try_pop`、`wait_and_pop`（队空时睡眠等通知） | 1 把全局 `mutex`；队头出队和队尾入队明明在两端，却被同一把锁卡死 | 17.3 [知识点6](./note_17_3_condition_variables.md#id6) |

**注意点**

> ⚠️ 构造函数和析构函数默认要求独占访问：绝不能在对象构造完成前、或析构开始后，让其他线程访问这个容器。

---

<a id="id2"></a>
## ✅ 知识点2: 细粒度锁队列用虚拟节点分离头尾，让入队和出队真正并发

单锁队列里，队头出队和队尾入队抢同一把锁。如果拆成 `head_mutex` 和 `tail_mutex` 两把锁，为什么直接套在普通单链表上还是会撞车？

**理论**

- **一句话结论**：普通链表在空队列或只有 1 个元素时，`head` 和 `tail` 会指向同一个节点导致抢同一把锁；**在队尾永远保留一个不存数据的虚拟节点（dummy node）**，就能把头尾彻底分开。
- **为什么普通单链表分两把锁会撞车？**
  - 空队列入队：`push()` 同时改 `head` 和 `tail`，必须同时锁两把锁。
  - **单元素队列**：`head == tail`，`push()` 写 `tail->next`，同时 `try_pop()` 读 `head->next`——访问的是**同一个节点成员**，两把锁保护不了同一块内存！
- **虚拟节点（dummy node）的妙招**：
  - 队列构造时先 `new` 一个空节点，`head` 和 `tail` 都指向它（判断空队列：`head.get() == tail`）。
  - 入队时把数据填进**当前虚拟节点**，再把新 `new` 的空节点挂到后面当新的虚拟节点。
  - 这样有元素时 `head != tail`：**`push()` 只碰 `tail`（只锁 `tail_mutex`）**，**`try_pop()` 主要锁 `head_mutex`**（仅瞬间拿一次 `tail_mutex` 读 `tail` 指针判空）。
  - 额外收益：`make_shared<T>` 和 `new node` 全在**锁外**完成，锁内只做几条指针赋值！

**示例/实践**

```mermaid
flowchart LR
    subgraph Bad["普通链表（仅 1 个元素：head == tail）"]
        N1["节点 A (data=10)"]
        H1["head"] --> N1
        T1["tail"] --> N1
    end
    subgraph Good["虚拟节点队列（1 个元素：head != tail）"]
        G1["节点 A (data=10)"] --> G2["虚拟节点 (data=null)"]
        H2["head (head_mutex)"] --> G1
        T2["tail (tail_mutex)"] --> G2
    end
```

Williams 清单 6.6 的 `push` 与 `pop_head` 核心代码（省去类外壳）：

```cpp
void push(T new_value) {
    auto new_data = std::make_shared<T>(std::move(new_value)); // 堆分配放锁外！
    std::unique_ptr<node> p(new node);                         // 新虚拟节点也在锁外建！
    node* const new_tail = p.get();
    std::lock_guard<std::mutex> tail_lock(tail_mutex);         // 只锁队尾
    tail->data = new_data;                                     // 填入旧虚拟节点
    tail->next = std::move(p);
    tail = new_tail;
}

std::unique_ptr<node> pop_head() {
    std::lock_guard<std::mutex> head_lock(head_mutex);         // 先锁队头
    if (head.get() == get_tail()) return nullptr;              // get_tail() 内部短暂锁 tail_mutex
    std::unique_ptr<node> old_head = std::move(head);
    head = std::move(old_head->next);
    return old_head;
}
```
- `push()` 这 3 帧变化：

    ```text
    执行前：    [老尾]          [新尾]
                ▲
                tail

    第 97 行：  [老尾] ──next──► [新尾]    （先连线）
                ▲
                tail

    第 98 行：  [老尾] ──next──► [新尾]    （再把 tail 挪过去）
                                ▲
                                tail
    ```
    - 它们都指向 `[新尾]`，但一个是 **`[老尾]` 的 `next`**，一个是 **`tail` 自己**。
- `pop_head()` 的 3 帧变化：

    ```text
    执行前：   head ──► [老头 A] ──next──► [新头 B] ──next──► [虚拟尾]
                                                                ▲
                                                            tail

    第 104 行：old_head = std::move(head)      （把 A 移交给 old_head，head 暂时为空）
            old_head ──► [老头 A] ──next──► [新头 B] ──next──► [虚拟尾]

    第 105 行：head = std::move(old_head->next)（把 B 移交给 head，断开 A 和 B）
            old_head ──► [老头 A]     head ──► [新头 B] ──next──► [虚拟尾]
    ```

    - 最后返回 `old_head`；调用方取出 `old_head->data` 后，`old_head` 离开作用域自动 `delete [老头 A]`。


**注意点**

> ⚠️ `pop_head()` 中调用 `get_tail()` 时，是**先持 `head_mutex`、再短持 `tail_mutex`**。务必保证所有同时拿两把锁的地方顺序一致（且 `push()` 从不拿 `head_mutex`），杜绝死锁。

> 💡 不仅 `get_tail()` 保护了 `tail` 指针本身，它与 `push()` 共用 `tail_mutex` 还建立了 `happens-before`，确保 `pop_head()` 读到 `head->data` 和 `head->next` 时不会发生数据竞争。

---

<a id="id3"></a>
## ✅ 知识点3: 查询表靠哈希分桶加读写锁扩容并发，链表靠手递手加锁按节点并发

队列只操作头尾两端，用两把锁就能拆开并发；但像键值对字典（查询表，如 `map`/`unordered_map`）和链表这类要在中间任意位置查改删的容器，怎么拆细粒度锁？

**理论**

- **一句话结论**：线程安全容器必须先**砍掉易失效的 STL 迭代器**；查询表用 **固定桶数哈希表 + 每桶一把读写锁**，链表用 **每节点一把锁 + 手递手加锁（hand-over-hand locking）**。
- **为什么砍掉 STL 迭代器？**
  - STL 迭代器脱离容器控制、长期指向内部节点；多线程下另一线程随时可能删掉该节点，迭代器立刻悬空。替代方案是提供完整业务接口（如 `value_for`、`add_or_update`、`for_each`、`remove_if`）。
- **查询表（Key→Value 字典）底层结构怎么选：为什么只选哈希表？**

  | 底层结构 | 细粒度锁并发效果 | 原因 |
  |---|---|---|
  | 二叉树（红黑树） | 差 | 每次查找/修改都要从根节点进入，根节点锁成为瓶颈 |
  | 有序数组 | 最差 | 无法局部隔离，基本只能锁整个数组 |
  | **固定桶数哈希表** | **极好（并发度 × N 桶）** | 哈希函数把键分到 N 个独立桶，**每桶配一把读写锁**（写独占、读共享） |

- **链表细粒度锁：手递手加锁（hand-over-hand locking）**
  - 每个节点自带一把 `std::mutex`，遍历时：**先锁住下一个节点 `next->m`，再解锁当前节点 `current->m`**。
  - 所有线程都严格从 `head` 往后**同向加锁**，因此**绝不会死锁**，且不同线程可以同时停在链表的不同节点上干活！

**示例/实践**

```mermaid
flowchart LR
    H["head (已解锁)"] --> C["current (准备解锁)"] --> N["next (刚锁住)"] --> N2["后续节点"]
```

Williams 清单 6.13 `for_each` 的手递手加锁核心循环：

```cpp
node* current = &head;
std::unique_lock<std::mutex> lk(head.m);       // 1. 先锁头节点
while (node* const next = current->next.get()) {
    std::unique_lock<std::mutex> next_lk(next->m); // 2. 先锁住下一个节点
    lk.unlock();                               // 3. 再释放当前节点的锁
    f(*next->data);                            // 4. 在锁保护下处理数据
    current = next;
    lk = std::move(next_lk);                   // 5. 接力移交锁所有权
}
```

**注意点**

> ⚠️ 链表 `for_each` / `find_first_if` 必须在持锁状态下调用用户回调 `f`，因此**由调用者负责避免在 `f` 里再反向加锁引发死锁**（或把元素引用保存到锁外）。

> 💡 链表虽允许不同线程在不同节点并发，但因必须顺序“手递手”加锁，后方线程无法超车：如果前一个线程在某个节点上耗时很久，后面追上来的线程会被挡在它身后。

---

<a id="id4"></a>
## ✅ 知识点4: 阻塞、非阻塞有锁、无锁与无等待：分清不同进度保证的强弱

前面都在用锁；接下来要进入无锁世界了。平时常听人把“自旋锁”“非阻塞”“无锁”“无等待”混为一谈——用 `std::atomic_flag` 写的自旋锁算不算无锁数据结构？

**理论**

- **一句话结论**：**不算！** 自旋锁只是**非阻塞（不调用 OS 挂起线程）**，但它依然是一把锁。并发进度保证从弱到强分四档：

| 级别 | 是否调用 OS 阻塞挂起 | 核心定义（面试必背） | 典型代表 |
|---|---|---|---|
| **1. 阻塞（Blocking）** | 会（线程挂起让出 CPU） | 等锁或等事件时，操作系统把线程挂起 | `std::mutex`、`condition_variable` |
| **2. 非阻塞有锁（Non-blocking, Lock-based）** | 不会（原地自旋） | 不调阻塞库，但**持锁线程若被挂起，其他线程全得干等** | 17.5 的 `atomic_flag` 自旋锁 |
| **3. 无锁（Lock-Free）** | 不会 | **任意一个线程中途被挂起，其余线程中至少有一个能继续完成操作** | CAS 循环实现的无锁栈 / 无锁队列 |
| **4. 无等待（Wait-Free）** | 不会 | 无锁的加强版：**无论其他线程怎么跑，每个线程都能在有限步数内完成操作** | 极难实现，几乎不出现无限重试循环 |

- **一招区分“自旋锁”和“无锁 CAS 循环”**：
  - 两者代码里都有 `while` 循环。假设线程 A 跑在半路突然被操作系统挂起：
  - **自旋锁**：线程 A 拿着锁睡着了，线程 B 的 `while` 永远出不去 → **不是无锁**。
  - **无锁 CAS**：线程 A 还没改 `head` 就睡着了，线程 B 的 CAS 一把就成功推进了 → **是无锁**（但高竞争下某个倒霉线程可能一直 CAS 失败而**饥饿**，所以它只是无锁，**不是无等待**）。

**示例/实践**

对比 17.5 [知识点3](./note_17_5_atomic_types_and_operations.md#id3) 的自旋锁（Williams 清单 7.1）：

```cpp
void lock()   { while (flag.test_and_set(std::memory_order_acquire)); } // 非阻塞，但有锁！
void unlock() { flag.clear(std::memory_order_release); }
```

- 它没调用任何阻塞库函数，属于**非阻塞**；但只要持锁线程被调度器挂起，其他所有线程都被卡死在 `while` 里，所以**绝不是无锁**。

**注意点**

> ⚠️ **包含关系**：**无等待 ⊂ 无锁 ⊂ 非阻塞**。所有无锁结构都是非阻塞的，但非阻塞结构未必无锁（如自旋锁）；所有无等待结构都是无锁的，但带 CAS 重试循环的无锁结构通常不是无等待的。

---

<a id="id5"></a>
## ✅ 知识点5: 无锁结构的利与弊：容忍线程挂起、无死锁，但实现复杂且吞吐未必更高

既然无锁数据结构听起来这么高级，实际工程里是不是应该把所有带锁容器全都换成无锁的？

**理论**

- **一句话结论**：**绝非如此！** 无锁结构的优势是**高并发潜力、无死锁、鲁棒性强**，但代价是**实现极难、可能活锁，而且在多核高竞争下整体性能反而可能比加锁更慢**。

    | 维度 | 无锁结构的优势（利） | 无锁结构的代价（弊） |
    |---|---|---|
    | **并发与死锁** | 线程互不阻塞、**彻底无死锁** | 可能出现**活锁（livelock）**：两线程互相改坏对方的 CAS 导致反复重试（如独木桥避让） |
    | **鲁棒性** | 某线程执行到一半崩溃或被杀，**数据结构不损毁**，其他线程照常运行（持锁崩溃会永久死锁） | 实现复杂度暴增，Bug 极难复现（内存回收、内存序、ABA 全要手动管） |
    | **性能真相** | 减少了线程阻塞挂起和上下文切换 | 原子指令本身比普通指令慢；多线程高频抢同一原子变量会引发**缓存乒乓（cache ping-pong）**，整体吞吐未必赢过细粒度锁 |

- **什么是缓存乒乓（cache ping-pong）？** 多核 CPU 每个核心有自己的本地缓存，同一时刻只允许一个核心修改某块缓存行；多个线程高频争抢修改同一个原子变量（如栈顶 `head`）时，这块缓存行会像乒乓球一样在各核缓存间来回失效、搬运，把 CPU 时间大量耗在等缓存同步上（详见 17.8）。
- **特别注意平台陷阱**：如果某个原子对象（如大结构体或 `shared_ptr`）在当前平台上 `is_lock_free() == false`，库会在内部用锁实现——代码写得像无锁，实际跑起来还是有锁。

**示例/实践**

选型决策速查（无额外代码）：
- **默认首选**：简单单锁或细粒度锁（易写、易维护、很多场景吞吐足够高）。
- **考虑无锁**：实测锁竞争 / 线程挂起确实成为瓶颈，且团队能承担无锁的复杂验证成本；**上线前后必须压测对比**（平均延迟、最坏延迟、总吞吐）。

**注意点**

> 💡 活锁虽然不像死锁那样永久卡死（依赖线程调度迟早会打破），但高负载下反复重试会严重空耗 CPU；只有**无等待**算法才从定义上彻底免疫活锁，代价是单线程步骤更多、更复杂。

---

<a id="id6"></a>
## ✅ 知识点6: 无锁栈靠 CAS 循环原子更新栈顶，用 shared\_ptr 避开出栈拷贝异常

理解了无锁的利弊后，动手看第一个真正的无锁容器：无锁栈（LIFO）。没有锁保护 `head` 指针，多个线程同时 `push` 和 `pop` 怎么保证不丢节点、且异常安全？

**理论**

- **一句话结论**：用 **`std::atomic<node*> head`** 存栈顶，入栈和出栈都靠 **`compare_exchange_weak` 循环**抢栈顶；节点里用 **`std::shared_ptr<T>`** 存数据，把可能抛异常的拷贝搬到 `push` 阶段，确保 `pop` 绝不丢数据。
- **为什么 `push` 和 `pop` 都要放进 CAS 循环？**
  - **入栈 3 步**：
    - ① 在堆上建好新节点 `new_node`；
    - ② 让 `new_node->next = head.load()`；
    - ③ CAS 把 `head` 从 `new_node->next` 换成 `new_node`。如果中途别人改了 `head`，CAS 失败并**自动把最新 `head` 写回 `new_node->next`**，下一轮直接重试！
  - **出栈 3 步**：
    - ① 读 `old_head = head.load()`；
    - ② 先判 `old_head != nullptr`（防空栈解引用崩溃）；
    - ③ CAS 把 `head` 从 `old_head` 换成 `old_head->next`。成功的那唯一一个线程独占该节点！
- **为什么节点里存 `std::shared_ptr<T>` 而不是直接存 `T`？**

    1. **直接返回 `T`（会丢数据 ❌）**：
        - 节点已经通过 CAS **从栈里摘掉了**（回不去了）；
        - 执行 `return old_head->data;` 时，会调用 **`T` 的拷贝构造函数**（比如 `T` 是个大 `std::vector`，需要申请大块内存）；
        - 💥 一旦内存不够抛出 `bad_alloc` 异常：调用方没拿到结果，栈里也没了它 → **数据永久丢失**！

    2. **返回 `std::shared_ptr<T>`（绝不抛异常 ✅）**：
        - 真正可能抛异常的内存分配和拷贝 `T`，**全提前搬到了 `push()` 里**（那时抛异常节点还没入栈，栈完好无损）；
        - 到了 `pop()` 摘下节点后，`return old_head->data;` **拷贝的只是 `shared_ptr` 本身**——只做“复制地址 + 引用计数加 1”，**不分配内存、不拷贝 `T`，C++ 标准保证 `noexcept`（绝不会抛异常）**，数据绝不会丢。

        一句话：**拷贝大对象 `T` 可能内存不足抛异常；拷贝 `shared_ptr` 只是复制指针+加计数，永远不抛异常。**

**示例/实践**

Williams 清单 7.3 的无锁栈核心代码（**注意：本版故意未 `delete old_head`，会内存泄漏，下一节专门解决！**）：

```cpp
struct node {
    std::shared_ptr<T> data;
    node* next;
    explicit node(T const& d) : data(std::make_shared<T>(d)) {}
};
std::atomic<node*> head;

void push(T const& data) {
    node* const new_node = new node(data);                    // 1. 先完整构造节点
    new_node->next = head.load();                             // 2. 指向当前栈顶
    while (!head.compare_exchange_weak(new_node->next, new_node)); // 3. CAS 抢栈顶
}

std::shared_ptr<T> pop() {
    node* old_head = head.load();
    while (old_head &&                                        // 判空再解引用！
           !head.compare_exchange_weak(old_head, old_head->next));
    return old_head ? old_head->data : std::shared_ptr<T>();  // 未 delete old_head！
}
```

**注意点**

> ⚠️ 这个栈是**无锁的，但不是无等待的**：因为 `push` 和 `pop` 都有 `while` CAS 循环，极端竞争下某线程可能不断失败重试。

> 🔄 回扣 17.5 [知识点6](./note_17_5_atomic_types_and_operations.md#id6)：循环里优先用 `compare_exchange_weak`；且 CAS 失败会自动把最新 `head` 刷新到第一个参数（`new_node->next` 或 `old_head`）里，无需手动重新 `load()`。

---

<a id="id7"></a>
## ✅ 知识点7: 无锁结构最大的拦路虎：出栈节点不能直接 delete，否则触发悬空指针

知识点 6 的 `pop()` 摘下 `old_head` 后没有 `delete`，造成了内存泄漏。直接补上一句 `delete old_head;` 不就行了吗？为什么无锁编程里“安全删内存”反而是最头疼的难题？

**理论**

- **一句话结论**：因为**没有锁拦住其他线程**——线程 A 刚把 `old_head` 摘下来并 `delete`，线程 B 手里可能还握着同一个 `old_head` 指针，正准备读 `old_head->next`，一解引用就是**悬空指针（未定义行为 / 崩溃）**！
- **最朴素的延迟回收思路（Williams 清单 7.4–7.5）**：
  - 用一个原子计数器 `threads_in_pop` 记录当前有多少线程正在执行 `pop()`，再维护一条原子待删链表 `to_be_deleted`。
  - 每次 `pop()` 摘下节点时先 `res.swap(old_head->data)` 把数据拿走，节点本身不立刻删：
    - 若 `threads_in_pop == 1`（此刻只有我自己在 `pop()`）→ 安全 `delete old_head`，顺手把 `to_be_deleted` 整条摘下来删掉（删前再确认 `--threads_in_pop == 0`，若中途又进来新人就挂回去）。
    - 否则 → 把 `old_head` 挂进 `to_be_deleted` 等以后删。
- **致命短板**：低并发时能找到 `threads_in_pop == 0` 的“安静瞬间”；**高负荷下永远有线程在 `pop()`，`threads_in_pop` 永远归不了零，`to_be_deleted` 链表无限膨胀，变相内存泄漏！**

**示例/实践**

直接 `delete old_head` 引发悬空指针的竞态时间线：

```mermaid
flowchart LR
    subgraph TA["线程 A (pop)"]
        A1["读 old_head = 节点 X"] --> A2["CAS 成功摘下节点 X"] --> A3["delete 节点 X"]
    end
    subgraph TB["线程 B (pop)"]
        B1["读 old_head = 节点 X"] --> B2["正准备读 X->next 传入 CAS"] --> B3["悬空指针崩溃 (UB)!"]
    end

    A3 -.->|"X 已被释放"| B2
```

延迟回收的入口核心（Williams 清单 7.4–7.5 简化）：

```cpp
++threads_in_pop;                     // 进入 pop 先登记人数
// ... CAS 摘下 old_head 并 res.swap(old_head->data) ...
if (threads_in_pop == 1) {            // 只有自己在 pop 时尝试回收
    node* nodes = to_be_deleted.exchange(nullptr);
    if (!--threads_in_pop) delete_nodes(nodes); // 确认减完归 0 才真删
    else if (nodes) chain_pending_nodes(nodes); // 中途来了新人，挂回去
    delete old_head;
} else {
    chain_pending_node(old_head);     // 还有别人在 pop，先挂待删链表
    --threads_in_pop;
}
```

**注意点**

> ⚠️ 为什么必须用 `res.swap(old_head->data)` 而不是直接拷贝指针？因为 `old_head` 可能在待删链表里躺很久，`swap` 把 `old_head->data` 置空后，业务对象 `T` 能在调用者用完 `res` 时立刻释放，不必陪着 `node` 外壳一起等。

---

<a id="id8"></a>
## ✅ 知识点8: 风险指针让线程访问节点前先占座，没人指着时再安全删除

既然高负荷下 `threads_in_pop` 永远不会归零，我们不能再等“所有线程都退出 `pop()`”，而必须精确知道：**具体哪几个节点现在正被别的线程盯着看？** 风险指针怎么做到这一点？

**理论**

- **一句话结论**：**风险指针（Hazard Pointer）** 就是给每个线程发一块公共可见的“告示牌”——解引用某个节点前，先把节点地址写到自己的告示牌上（**举手占座：“我正在看它，别删！”**）；删节点前扫一遍所有线程的告示牌，**没人指着才删，有人指着就先挂待删表**。
- **最关键的一步：为什么设完风险指针必须再读一次 `head` 核对？**
  - 如果线程刚 `old_head = head.load()`，**还没来得及把 `old_head` 写进告示牌**，别的线程就把 `old_head` 摘下并删了怎么办？
  - 破解法（**二次核对循环**）：先把 `old_head` 写进风险指针 `hp`，**再重新读一次 `head`**！
    - ✅ `head` 没变 → 说明在我举好牌子那一刻，节点还在栈顶、肯定没被删，下面解引用 `old_head->next` **100% 安全**！
    - ❌ `head` 变了 → 说明节点可能被别人摘走了，立刻用新 `head` 重来！
- **优缺点**：
  - ✅ 高负荷下不会无限泄漏（每个线程最多只占 1~2 个风险指针，待删节点数有上界）。
  - ❌ 每次 `pop` 都要额外写入原子风险指针，且删除前要扫描所有线程的风险指针数组，有遍历开销。

**示例/实践**

```mermaid
flowchart LR
    S1["1. 读 old_head = head"] --> S2["2. 写入风险指针 hp = old_head"]
    S2 --> S3["3. 再读 head 核对是否变化"]
    S3 -->|"变了：重来"| S2
    S3 -->|"没变：安全解引用"| S4["4. CAS 摘下 old_head 并清空 hp"]
    S4 --> S5["5. 扫全部线程 hp：无人指着就 delete，否则延后删"]
```

Williams 清单 7.6 风险指针保护 `pop()` 的核心片段：

```cpp
std::atomic<void*>& hp = get_hazard_pointer_for_current_thread();
node* old_head = head.load();
do {
    node* temp;
    do {                                           // 反复占座 + 二次核对
        temp = old_head;
        hp.store(old_head);                        // 举手占座：我正在看 old_head
        old_head = head.load();                    // 重新核对 head 有没有变
    } while (old_head != temp);
} while (old_head && !head.compare_exchange_strong(old_head, old_head->next));

hp.store(nullptr);                                 // 摘下后立刻放下手
if (old_head) {
    if (outstanding_hazard_pointers_for(old_head)) reclaim_later(old_head);
    else delete old_head;                          // 没人指着，当场安全删除
    delete_nodes_with_no_hazards();                // 顺手清理之前可删的旧节点
}
```

**注意点**

> 💡 为什么外层 CAS 这里用 `compare_exchange_strong` 而不用 `weak`？因为循环体里要重做整个风险指针设置（代价高），用 `strong` 可以避免伪失败白白重做一遍占座（呼应 17.5 [知识点6](./note_17_5_atomic_types_and_operations.md#id6)）。

---

<a id="id9"></a>
## ✅ 知识点9: 引用计数回收不能盲信 shared\_ptr，手写需拆成外部计数和内部计数

除了“举手占座”的风险指针，另一种直觉思路是**引用计数**：统计有多少线程正在看这个节点，计数归零就删。直接用 `std::shared_ptr<node>` 不就完事了吗？为什么手写无锁引用计数时，还得把一个计数拆成“外部 + 内部”两个？

**理论**

- **一句话结论**：`std::shared_ptr` 的原子自由函数在很多平台上**内部是用锁实现的**（并非真无锁）；而手写无锁引用计数时，因为**不能在加计数前解引用节点**，所以必须拆成**外部计数 + 内部计数**两个数。
- **为什么不能直接用 `std::shared_ptr<node>`？**
  - 虽然 17.5 讲过 `std::atomic_load(&head)` / `std::atomic_compare_exchange_weak(&head, ...)` 可以直接写出极简无锁栈（Williams 清单 7.9），但标准**不保证它无锁**——必须先用 `std::atomic_is_lock_free(&head)` 检查；如果返回 `false`，底层其实就是锁！
- **手写无锁引用计数的核心死结：为什么要拆成“两个计数”？**
  - **如果只把计数放在 `node` 内部**：线程 A 刚读出 `node* p = head.load()`，正准备执行 `p->ref_count++`，就在这一瞬间线程 B 把节点摘走并 `delete p` 了 → 线程 A 去改 `p->ref_count` 直接崩溃！
  - **解法（分离引用计数，Williams 清单 7.10–7.11）**：总引用数 = `external_count + internal_count`：
    1. **外部计数（`external_count`）**：和指针打包在一起存进 `std::atomic<counted_node_ptr> head` 里。线程访问前，直接通过 CAS 把 `head` 里的 `external_count` 加 1——**根本不解引用 `ptr` 就能安全登记“我正在看它”**！
    2. **内部计数（`internal_count`）**：存在 `node` 里面（初始 `0`）。线程用完节点退出时，把 `internal_count` 减 1；而成功把节点从栈顶摘走的那个线程，把剩下的外部计数（`external_count - 2`，减掉栈顶本身和自己这 2 份）一次性加进 `internal_count`。
    3. **谁把总计数归零，谁负责 `delete ptr`**！

**示例/实践**

分离引用计数的结构与分工（Williams 清单 7.10–7.11 提炼）：

```cpp
struct counted_node_ptr {
    int external_count;          // 外部计数：跟着指针一起放进 atomic<counted_node_ptr>
    node* ptr;
};

struct node {
    std::shared_ptr<T> data;
    std::atomic<int> internal_count; // 内部计数：存在节点里，初始为 0
    counted_node_ptr next;
};

std::atomic<counted_node_ptr> head;  // 指针 + 外部计数打包原子更新（依赖平台 DWCAS）
```

```mermaid
flowchart LR
    A["1. CAS 递增 head.external_count (不解引用 ptr)"] --> B["2. 安全解引用 ptr 读取 ptr->next"]
    B --> C["3. CAS 尝试把 head 换成 ptr->next"]
    C -->|"成功摘下节点"| D["internal_count += external_count - 2，归零则 delete"]
    C -->|"CAS 失败"| E["internal_count -= 1，归零则 delete，循环重试"]
```

**注意点**

> ⚠️ 把 `external_count` 和 `node*` 打包成 `std::atomic<counted_node_ptr>`，通常需要 CPU 支持**双字比较交换指令（DWCAS，如 128 位 CAS）** 才真正无锁；若平台不支持，`head.is_lock_free()` 会返回 `false`。

---

<a id="id10"></a>
## ✅ 知识点10: 无锁内存序优化铁律：先用 seq\_cst 写对，再按依赖放宽并借力释放序列

前面无锁栈的所有原子操作都默认用了最强的 `memory_order_seq_cst`。在性能敏感的无锁容器里，怎么安全地把内存序放宽到 `release` / `acquire` / `relaxed`？

**理论**

- **一句话结论**：**永远先用默认 `seq_cst` 把无锁原型写对、跑通**；确认有瓶颈后再逐条画出 `happens-before` 依赖，只给真正需要同步的边保留 `release` / `acquire`，其余降级为 `relaxed`。
- **把 17.6 知识直接套进无锁栈（Williams §7.2.5 清单 7.12）**：
  1. **`push()` 里的初始化 `head.load()`**：只为填 `next` 初值，之后还要 CAS 校验 → 用 **`relaxed`**。
  2. **`push()` 里的 CAS**：要保证新节点的 `data` 和 `next` 在被 `pop()` 看到前写完 → 成功用 **`release`**，失败啥也没改用 **`relaxed`**。
  3. **`pop()` 里递增外部计数的 CAS**：拿完外部计数后马上要解引用 `ptr->next` 和 `ptr->data` → 成功用 **`acquire`**（与 `push` 的 `release` 同步！），失败用 **`relaxed`**。
  4. **多线程同时修改 `head` 怎么保证 `push` 和后来的 `pop` 依然同步？** → 全靠 17.6 [知识点10](./note_17_6_memory_model_and_memory_ordering.md#id10) 的**释放序列（release sequence）**！因为所有修改 `head` 的操作都是原子 CAS（RMW），始终延续着 `push` 开启的释放序列。
  5. **回收节点 `delete ptr` 前的同步**：摘走节点的线程执行完 `res.swap(ptr->data)` 后，对 `internal_count` 做 `fetch_add(..., release)`；其他线程减到 0 准备 `delete ptr` 前只需做一次 `load(acquire)`，确保 `swap` `happens-before` `delete`！

**示例/实践**

无锁栈 `push` 与递增外部计数的内存序优化对比（Williams §7.2.5）：

```cpp
// push：成功 release 发布节点数据，失败 relaxed 重试
new_node.ptr->next = head.load(std::memory_order_relaxed);
while (!head.compare_exchange_weak(new_node.ptr->next, new_node,
                                   std::memory_order_release,
                                   std::memory_order_relaxed));

// pop 占座：成功 acquire 同步节点数据，失败 relaxed 重试
while (!head.compare_exchange_strong(old_counter, new_counter,
                                     std::memory_order_acquire,
                                     std::memory_order_relaxed));
```

**注意点**

> ⚠️ **Williams §7.3.1 警告**：仅靠跑单元测试**绝对无法证明**你放宽后的内存序是正确的！因为并发错误只在极端罕见的线程交错下才触发；没有严格推导 `happens-before` 或专用模型检查器，宁可坚持默认 `seq_cst`。

---

<a id="id11"></a>
## ✅ 知识点11: 无锁最后两大关卡：用版本号防 ABA，用线程互助消灭忙等待

把内存回收和内存序都搞定之后，面试和实战中设计无锁数据结构还有哪两个经典“终极陷阱”——**ABA 问题**和**无锁队列里的忙等待**？

**理论**

- **一句话结论**：**ABA 问题**靠“指针 + 递增版本号”打包 CAS 破解；**无锁结构里的忙等待**等价于变相的锁，要通过让等待线程**帮卡住的线程把活干完（helping）**来恢复真正无锁。
- **关卡 1：ABA 问题（Williams §7.3.3）**
  - **什么叫 ABA？**：线程 1 读到栈顶 `head == A`（记下 `A->next`）后被挂起；期间其他线程把 `A` 弹出、又把 `B` 弹出、再把**复用同一块内存地址的新节点 `A`** 压回栈顶；线程 1 醒来执行 CAS，发现 `head` 依然等于 `A`，**误以为栈从未变过而 CAS 成功**，把早已失效的旧 `A->next` 写回 `head`，直接破坏整个链表！
  - **高发场景**：自己维护空闲链表、**循环复用节点内存**的无锁结构最容易中招。
  - **经典解法**：把地址和**单调递增的版本号（ABA 计数器）**打包成 `{ptr, tag}` 一起做 CAS——每次修改 `tag` 必加 1，就算地址复用回了 `A`，`{A, 3} != {A, 1}`，CAS 必然失败重试！
- **关卡 2：识别忙等待循环与“帮助其他线程”（Williams §7.2.6、§7.3.4）**
  - **问题**：在多生产者无锁队列里，如果 `push()` 分两步——① 填当前尾节点的 `data`，② 把 `tail` 往后挪到新虚拟节点——若线程 1 干完 ① 就被挂起，线程 2 发现 `tail` 还没挪完只能原地 `while` 空转等线程 1。**只要一个线程必须等另一个线程完成才能推进，就退化成了变相的自旋锁，不再是无锁！**
  - **解法（互助 helping）**：把节点的 `next` 也做成原子变量；线程 2 发现线程 1 卡在半路（`data` 已被填好但 `tail` 还没挪），就**顺手帮线程 1 把 `tail->next` 挂上新虚拟节点并把 `tail` 往前推一步**，然后再做自己的入队——这样就算线程 1 彻底挂起，队列依然无锁推进！

**示例/实践**

ABA 问题发生过程与版本号解法：

```mermaid
flowchart LR
    subgraph T1["线程 1"]
        A1["1. 读 head == A, next == B"] --> A2["(被挂起)"] --> A3["4. 醒来 CAS(A -> B)：误判成功，破坏栈！"]
    end
    subgraph T2["线程 2"]
        B1["2. 弹出 A、弹出 B"] --> B2["3. 复用内存，把新 A 压回栈顶"]
    end

    A1 -.-> B1
    B2 -.->|"地址仍是 A，但已是新节点"| A3
```

版本号结构体示意（防 ABA）：

```cpp
struct TaggedPtr {
    node* ptr;
    std::uint64_t tag;     // 每次 CAS 修改都递增 tag，地址复用也能识别变化
};
std::atomic<TaggedPtr> head;
```

**注意点**

> 💡 回看知识点 9 的分离引用计数：由于 `external_count` 随指针一起放进 `atomic<counted_node_ptr>`，每次变更计数都在变，客观上也顺带起到了类似版本号防 ABA 的效果。

> 🔄 对比基于锁 vs 无锁的完整演进路线：**单锁容器（17.2–17.3） → 细粒度锁（虚拟节点 / 分桶读写锁 / 手递手锁） → 无锁 CAS（攻克内存回收 + 内存序 + ABA + 线程互助）**。

---

## 🔑 核心要点总结

1. **并发设计先求安全、再减串行化**：把内存分配移出锁外、拆分细粒度锁（队列加**虚拟节点**分头尾、查询表用**哈希分桶 + 读写锁**、链表用**同向手递手加锁**），并砍掉易悬空的 STL 迭代器。
2. **分清四档进度保证**：阻塞（OS 挂起）< 非阻塞有锁（自旋锁，持锁挂起会卡死别人）< 无锁（至少一线程推进，防死锁但不防活锁/饥饿）< 无等待（有限步内全部完成）。无锁未必整体更快，上线必压测。
3. **无锁编程第一大难关是内存回收**：出栈节点不能直接 `delete`（悬空指针）。三种主流策略：**无人在 `pop` 时延迟删**（高负荷泄漏）、**风险指针**（举手占座 + 二次核对 `head`）、**分离引用计数**（外部计数随指针原子改，内部计数在节点内归零删）。
4. **内存序优化铁律**：先用默认 `seq_cst` 写对原型，再按 `happens-before` 精准降级（如 `push` 用 `release/relaxed`、`pop` 占座用 `acquire/relaxed`，借释放序列维持同步）。
5. **收尾两大陷阱**：节点复用易触发 **ABA 问题**，用 `{ptr, tag}` 版本号打包 CAS 解决；多步无锁操作若出现“等别人完成”的忙等待，会退化为锁，需用**线程互助（helping）**帮卡住的线程推进。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 细粒度锁队列为什么要加虚拟节点（dummy node）？ | 分离 `head` 和 `tail`：单元素时不再 `head == tail`，避免 `push` 和 `pop` 争同一节点的 `next`，同时把堆分配移到锁外 |
| 线程安全哈希表为什么比红黑树更适合细粒度锁？ | 红黑树每次都必须锁根节点成瓶颈；固定桶数哈希表可每桶一把读写锁，并发度提升 N 倍 |
| 链表“手递手加锁”为什么不会死锁？ | 所有线程严格从 `head` 往后**同向**先锁 `next` 再解锁 `current`，不存在反向加锁环 |
| 自旋锁算不算无锁数据结构？ | **不算**。它是“非阻塞有锁”：持锁线程一旦被挂起，其他线程全得干等；无锁要求任意线程挂起时其余线程仍能推进 |
| 无锁数据结构一定比加锁快吗？ | 不一定。原子操作开销高，高竞争下易引发**缓存乒乓**和**活锁**，整体吞吐未必赢过细粒度锁 |
| 无锁栈 `pop()` 为什么不能直接 `delete old_head`？ | 另一线程可能正握着同一 `old_head` 准备读 `old_head->next`，直接 `delete` 导致悬空指针（UB） |
| 风险指针（Hazard Pointer）为什么设完还要再读一次 `head`？ | 防止在“刚读完 `head`、还没写进风险指针”的缝隙里节点已被别人删掉；`head` 没变才安全 |
| 无锁引用计数为什么要拆成外部计数和内部计数？ | 不能在增加计数前解引用 `node*`（可能已悬空）；把外部计数和指针打包原子递增，无需解引用就能安全占座 |
| 什么是 ABA 问题？怎么解决？ | `head` 从 `A → B → A`（内存复用），CAS 误以为没变导致破坏结构；把指针和递增版本号 `{ptr, tag}` 打包 CAS 解决 |
| 无锁队列里为什么需要“帮助其他线程（helping）”？ | 若线程 B 只能忙等线程 A 完成两步 `push` 的后半步，就退化成了锁；让 B 帮 A 把 `tail` 往前推一步才能保持真无锁 |

**记忆口诀**：并发设计减串行，队列虚节点分头尾；哈希分桶配读写，链表手递手同向锁。自旋非阻不算无锁，无锁容挂不保更快；无锁出栈难删内存，风险占座双计数拆；先全序再放宽，版本防 ABA 互助去忙等。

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
