# 📘 17.5 原子类型与原子操作 (Atomic Types and Operations)

> 两个线程同时给一个计数器加一，怎样才能一次都不丢？本节从一个整数计数器讲起，说明原子操作保证了什么、没保证什么，再用自旋锁和“比较/交换”演示原子类型的常见用法。示例使用 C++11，全部采用默认内存序，内存序的选择留到 17.6。

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)

---

## 🧠 核心概念总览

1. [*知识点1: 普通变量的自增要分读、改、写三步，并发修改会构成数据竞争*](#id1)
2. [*知识点2: 原子操作保证不可分割，但不等于无锁，也不等于单条指令*](#id2)
3. [*知识点3: atomic_flag 只能设置和清除，足以实现自旋锁*](#id3)
4. [*知识点4: atomic\<bool\> 用 load、store、exchange 读写，原子对象不能拷贝*](#id4)
5. [*知识点5: 比较/交换只在当前值等于预期值时写入，失败时改写 expected*](#id5)
6. [*知识点6: weak 版本可能伪失败，要放进循环；strong 版本适合单次判断*](#id6)
7. [*知识点7: 指针和整型提供 fetch_ 系列，一个表达式里的多次原子操作合起来并不原子*](#id7)
8. [*知识点8: 自定义类型要满足按字节拷贝和比较才能原子化，另有非成员版本的原子函数*](#id8)
9. [*知识点9: volatile 用于特殊内存，不能用来做线程同步*](#id9)

---

<a id="id1"></a>
## ✅ 知识点1: 普通变量的自增要分读、改、写三步，并发修改会构成数据竞争

17.2 用互斥量保护共享数据，一次只让一个线程改。可如果共享的只是一个整数计数器，每次只加一，也要先加锁再解锁吗？要回答这个问题，先看清 `++count` 在多个线程中到底会出什么错。

**理论**

- 对普通 `int`，`++count` 包含三步：**读出**当前值、**加一**、**写回**。另一个线程可以插在这三步中间。
- 两个线程访问**同一个内存位置（memory location）**，只要其中有一个在写，又没有规定先后顺序，就构成**数据竞争（data race）**，属于**未定义行为（undefined behavior）**。
- **原子操作（atomic operation）** 是不可分割的操作：其他线程看到它时，它要么还没做，要么已经做完，看不到做了一半的状态。
- 原子操作把程序拉回有定义的范围，但它**不规定两个线程谁先谁后**。谁先加、谁后加仍然是竞态，只是结果不再是未定义的。

**示例/实践**

两个线程各给同一个计数器加一。若计数器是普通 `int`，下面这种交错就会丢掉一次更新：

| 步骤 | 线程 1 | 线程 2 | 内存中的值 |
|---|---|---|---|
| 1 | 读到 0 | | 0 |
| 2 | | 读到 0 | 0 |
| 3 | 加一后写回 1 | | 1 |
| 4 | | 加一后写回 1 | 1 |

加了两次，结果却是 1。这只是一种可能，标准规定数据竞争的程序行为未定义，结果无法预测。换成 C++11 的 `std::atomic<int>`（头文件 `<atomic>`），每次自增都是一个不可分割的读改写操作：

```cpp
#include <atomic>
#include <iostream>
#include <thread>

std::atomic<int> hits(0);

void add_hits() {
    for (int i = 0; i < 100000; ++i)
        ++hits;          // 每次自增都不可分割
}

int main() {
    std::thread a(add_hits);
    std::thread b(add_hits);
    a.join();
    b.join();
    std::cout << hits << '\n';   // 一定是 200000
}
```

**注意点**

> ⚠️ 只读不写的数据可以被多个线程同时读取，不需要保护。只要有一个线程写，所有访问就都需要同步，要么用互斥量，要么用原子操作。

> 🔄 17.2 [知识点1](./note_17_2_sharing_data_between_threads.md#id1) 区分了竞态条件与数据竞争。原子操作消除的是数据竞争，竞态条件仍要靠设计接口来处理。

---

<a id="id2"></a>
## ✅ 知识点2: 原子操作保证不可分割，但不等于无锁，也不等于单条指令

计数器换成 `std::atomic<int>` 就不再丢更新。那么它是不是总比加一把互斥量快？库在背后是怎样做到“不可分割”的？

**理论**

- 互斥量通过加锁让操作排队。原子类型则让程序直接使用硬件提供的底层同步操作，常规情况下只需要 **1～2 条 CPU 指令**。
- 但标准只规定原子类型上的操作是原子的，**没规定必须用原子指令实现**。库也可以在内部加锁来达到同样效果。
- 除 `std::atomic_flag` 外，原子类型都有成员函数 **`is_lock_free()`**：
  - 返回 `true`：这个对象的操作直接使用原子指令，称为**无锁（lock-free）**。
  - 返回 `false`：库在内部用锁实现。语义仍然正确，只是性能接近加锁。
- **`std::atomic_flag` 是唯一保证无锁的原子类型**。在常见平台上，`std::atomic<int>`、`std::atomic<void*>` 这类内置类型通常是无锁的，但标准不作保证。

**示例/实践**

下面检查三个原子对象是否无锁。结构体 `A` 来自旧笔记，`Big` 是一个更大的结构体。

```cpp
#include <atomic>
#include <iostream>

struct A {
    float x;
    int y;
    long long z;
};
struct Big { int data[16]; };

int main() {
    std::atomic<int> counter(0);
    std::atomic<A> a;
    std::atomic<Big> big;
    std::cout << std::boolalpha
              << counter.is_lock_free() << '\n'
              << a.is_lock_free() << '\n'
              << big.is_lock_free() << '\n';
}
```

- 结果取决于 **CPU 架构和类型的大小、对齐**。
- 在一台 Apple Silicon Mac 上用 Clang 编译，三行依次输出 `true`、`true`、`false`：16 字节的 `A` 仍可用原子指令处理，64 字节的 `Big` 只能由库加锁。

**注意点**

> ⚠️ 面试中常听到“原子操作就是一条 CPU 指令”。更准确的说法是：原子操作保证其他线程看不到中间状态；是否无锁要用 `is_lock_free()` 查，用几条指令取决于平台。

> 💡 “原子”回答的是“会不会被看到一半”，“无锁”回答的是“实现时有没有用锁”。两个问题要分开问。

---

<a id="id3"></a>
## ✅ 知识点3: atomic_flag 只能设置和清除，足以实现自旋锁

知道了原子类型可能无锁，也可能内部有锁，那么最简单、一定无锁的原子类型能做什么？它能不能反过来，用来实现一把锁？

**理论**

- **`std::atomic_flag`** 表示一个布尔标志，只有**设置**和**清除**两种状态。
- 它必须用 **`ATOMIC_FLAG_INIT`** 初始化，初始状态总是“清除”。
- 初始化以后只能做三件事：销毁、`clear()` 清除、`test_and_set()` 设置并**返回原来的值**。它甚至没有只读不改的查询操作。
- 用它做**自旋锁（spinlock）**：
  - 加锁：循环调用 `test_and_set()`，直到返回的旧值是 `false`，说明是本线程把标志从清除改成了设置。
  - 解锁：调用 `clear()`。
- **自旋锁**：当线程尝试获取锁失败时，它不会放弃 CPU 进入休眠，而是在原地死循环（“自旋”），不断检查锁是否被释放，直到拿到锁为止
- 用来保护执行时间极短的临界区，核心目的是省去线程上下文切换的开销

**示例/实践**

下面按 Williams 清单 5.1 改写，去掉了内存序参数，使用默认内存序。

```cpp
class spinlock_mutex
{
    std::atomic_flag flag;
public:
    spinlock_mutex():
        flag(ATOMIC_FLAG_INIT)
    {}
    void lock()
    {
        while(flag.test_and_set());
    }
    void unlock()
    {
        flag.clear();
    }
};
```

**执行过程拆解**：把 `flag` 看作“锁是否被占用”的牌子，`false`（清除）表示空闲，`true`（设置）表示已占用；构造时由 `ATOMIC_FLAG_INIT` 置为 `false`。`test_and_set()` 是不可分割的原子操作，一口气做两件事：**将 `flag` 设为 `true`，并返回修改之前的旧值**。

- **线程 1 先调用 `lock()`**：`flag` 原为 `false`，`test_and_set()` 将其改为 `true` 并返回旧值 `false`；`while (false);` 条件不成立，立即跳出循环并获得锁。
- **线程 2 此时调用 `lock()`**：`flag` 已是 `true`，`test_and_set()` 仍写入 `true` 并返回旧值 `true`；`while (true);` 条件为真，空循环体（末尾分号 `;`）原地反复调用 `test_and_set()` 空转等待（即“自旋”）。
- **线程 1 调用 `unlock()`**：`flag.clear()` 把 `flag` 改回 `false`；线程 2 下一次 `test_and_set()` 将其改为 `true` 并拿到旧值 `false`，跳出循环获得锁。
- 即使两个线程在同一瞬间调用 `test_and_set()`，原子性也保证只有一个线程能看到旧值 `false`，另一个必然看到 `true` 继续自旋，不会同时进入临界区。


```cpp
spinlock_mutex m;
int total = 0;

void add() {
    for (int i = 0; i < 100000; ++i) {
        std::lock_guard<spinlock_mutex> guard(m);
        ++total;
    }
}
```

- 如果有两个线程各调用一次 `add()`，`total` 最终为 `200000`。

- 它提供了 `lock()` 和 `unlock()`，满足 `std::lock_guard` 的接口要求，因此可以直接交给 17.2 的 `std::lock_guard`（构造时自动加锁，离开作用域析构时自动解锁）。

**注意点**

> ⚠️ 自旋锁拿不到锁时不会睡眠，而是一直循环检查，期间持续占用 CPU。临界区很短时它省去了线程挂起和唤醒；临界区较长时，17.2 的 `std::mutex` 或 17.3 的条件变量更合适。

> 🔄 书中原版的 `test_and_set` 和 `clear` 分别带有 `memory_order_acquire`、`memory_order_release` 参数。它们怎样保证锁内的读写不越过加锁和解锁，留到 17.6 讲。

---

<a id="id4"></a>
## ✅ 知识点4: atomic\<bool\> 用 load、store、exchange 读写，原子对象不能拷贝

`atomic_flag` 连“现在是不是设置状态”都不能只读地问一句。如果需要一个能正常读写的布尔标志，应该用什么？

**理论**

- **`std::atomic<bool>`** 可以用普通 `bool` 构造和赋值，也可以隐式转换成 `bool` 读取。三种基本操作：

    | 操作 | 类别 | 作用 |
    |---|---|---|
    | `load()` | 加载（load） | 读取当前值 |
    | `store(v)` | 存储（store） | 写入新值，可替代 `atomic_flag` 的 `clear()` |
    | `exchange(v)` | 读-改-写（read-modify-write） | 写入新值并返回旧值，可替代 `test_and_set()` |

- 原子类型的赋值运算符**返回写入的值，不返回引用**。
    - 如果返回引用，想知道赋值结果就得再读一次，而这时别的线程可能已经改了它。
- **所有原子类型都不能拷贝构造，也不能拷贝赋值**。
    - 拷贝要先读一个对象、再写另一个对象，这是两个对象上的两次独立操作，合在一起无法保证原子。

**示例/实践**

```cpp
std::atomic<bool> b(true);
b=false;

bool x=b.load();
b.store(true);
x=b.exchange(false);
```

用 `exchange` 也能写出自旋锁。旧笔记的原书习题“用 `std::atomic<bool>` 实现一个互斥锁”可以这样完成：

```cpp
class bool_spinlock {
    std::atomic<bool> locked;
public:
    bool_spinlock() : locked(false) {}
    void lock() {
        while (locked.exchange(true))   // 换出旧值；旧值为 true 说明别人持有锁
            ;
    }
    void unlock() {
        locked.store(false);
    }
};
```

**注意点**

> ⚠️ `std::atomic<int> y = x;` 这类从另一个原子对象拷贝的写法无法编译。要转移值，写成 `std::atomic<int> y(x.load());`。读 `x` 和初始化 `y` 是两个独立操作，整句并不原子。

> ⚠️ 在已有功能更完善的 `std::atomic<bool>` 的情况下，C++ 为什么还要专门设计 `std::atomic_flag`？
> - 因为 `std::atomic_flag` 是 C++ 标准**唯一保证在所有平台上都绝对无锁**的原子类型，它通过将接口裁剪到最基础的硬件能力，充当构建自旋锁和其他原子类型的最底层基石，而 `std::atomic<bool>` 并不提供这种标准级的无锁保证。

---

<a id="id5"></a>
## ✅ 知识点5: 比较/交换只在当前值等于预期值时写入，失败时改写 expected

`exchange` 不看当前值，总是直接写入。如果只想在“当前值还是我以为的那个值”时才写入，例如只有状态仍为空闲时才把它认领过来，该怎么办？

**理论**

- **比较/交换（compare/exchange，常称 CAS）** 是原子类型编程的基石，由 `compare_exchange_weak()` 和 `compare_exchange_strong()` 两个成员函数提供。
- **它是整个无锁编程（Lock-Free Programming）的核心基石**：让你在不加互斥锁的情况下，安全地完成“先读取、再计算、最后写回”的复合操作而不是简单加减
- 调用形式为 `obj.compare_exchange_strong(expected, desired)`，整体是一次原子的读-改-写：

    | 当前值与 `expected` 比较 | 对原子对象 | 对 `expected` | 返回值 |
    |---|---|---|---|
    | 相等 | 写入 `desired` | 不变 | `true` |
    | 不等 | 不变 | **被改写为当前值** | `false` |

- 函数返回值是 `bool`（只表示成功与否），而第一个参数 `expected` 是**按引用（`T&`）传入**的。
- 比较失败时，函数在返回 `false` 的同时，会**顺手把传入的 `expected` 变量原地改写成原子对象当前的实际值**
- 这样调用者无需再手动 `load()` 一次，直接用更新后的 `expected` 就能决定下一步或进入下一轮重试。

**示例/实践**

下面用 `0` 表示空闲、`1` 表示已被认领。两次尝试认领同一个状态：

```cpp
std::atomic<int> state(0);   // 0 表示空闲，1 表示已被认领
int expected = 0;
if (state.compare_exchange_strong(expected, 1))
    std::cout << "claimed\n";             // 原值是 0，已改成 1

expected = 0;
if (!state.compare_exchange_strong(expected, 1))
    std::cout << "seen " << expected << '\n';   // 原值不是 0，expected 被改成 1
```

- 第一次输出 `claimed`，第二次输出 `seen 1`。
- 如果多个线程各自持有初始值为 `0` 的局部 `expected`（不能共享同一个 `expected`，否则会产生数据竞争）。
- 同时去认领同一个 `state`，最终只有一个线程能成功，其余线程都会返回 `false` 并在各自的 `expected` 中看到 `1`。

**注意点**

> ⚠️ 失败后 `expected` 已经变了。若下一次仍想用原来的预期值，要先把它重新赋回去，否则会拿着新读到的值去比较。

---

<a id="id6"></a>
## ✅ 知识点6: weak 版本可能伪失败，要放进循环；strong 版本适合单次判断

比较/交换有 `weak` 和 `strong` 两个版本，它们的成败规则看起来一样。区别在哪里？什么时候该用哪一个？

**理论**

- **`compare_exchange_weak()` 可能伪失败（spurious failure）**：当前值明明等于 `expected`，却没有写入，返回 `false`，原子对象的值不变。
    - 这可能发生在没有单条比较交换指令的机器上，直接对应底层的 LL/SC 指令。
    - 发生例如中断或缓存行竞争时直接返回失败。
    - 失败的原因是时机，不是值不相等。
- **`compare_exchange_strong()` 只有在值确实不等时才返回 `false`**。在会伪失败的平台上，它内部自带一个循环。
    - 在 ARM 等架构上，编译器会自动包一层循环来消除伪失败
- 选择依据：
    - 只判断一次成败，用 `strong`，不必为伪失败写循环。
    - 本来就要在循环里重试时，若新值很容易计算，用 `weak`，避免外层循环再套一层内部循环。
    - 若新值计算代价很高，用 `strong`，避免值没变却因伪失败重算。

**示例/实践**

书中用循环处理伪失败：

```cpp
bool expected=false;
extern atomic<bool> b; // 设置些什么
while(!b.compare_exchange_weak(expected,true) && !expected);
```

- 伪失败时，`expected` 仍为 `false`，循环继续重试。
- 若别的线程已把 `b` 设成 `true`，`expected` 被改写为 `true`，`!expected` 为假，循环结束。

原子整数没有乘法操作，也可以用同样的循环实现“原子地翻倍”：

```cpp
std::atomic<int> value(1);

void double_it() {
    int expected = value.load();
    while (!value.compare_exchange_weak(expected, expected * 2))
        ;   // 失败时 expected 已是最新值，下一轮用它重新计算
}
```

十个线程各调用一次，`value` 最终为 `1024`，一次翻倍都不会丢。

**注意点**

> 💡 循环里用 `weak`，单次判断用 `strong`。

> 📋 比较/交换还可以分别为成功和失败指定两个内存序参数，这部分在 17.6 讲。

---

<a id="id7"></a>
## ✅ 知识点7: 指针和整型提供 fetch_ 系列，一个表达式里的多次原子操作合起来并不原子

除了比较/交换，原子指针和原子整数还能直接做加减吗？`n += 1` 和 `n = n + 1` 都是原子的吗？

**理论**

- **`std::atomic<T*>`** 除了 `load/store/exchange/compare_exchange_*`，还提供 `fetch_add()`、`fetch_sub()`，以及 `+=`、`-=`、`++`、`--`。
- **原子整型**（如 `std::atomic<int>`）在此之上还有 `fetch_and()`、`fetch_or()`、`fetch_xor()` 和 `&=`、`|=`、`^=`。**没有乘法、除法和移位**，需要时用比较/交换循环实现（见[知识点6](#id6)）。
- 返回值规律：

    | 写法 | 返回 |
    |---|---|
    | `fetch_add(k)`、`x++` | 旧值 |
    | `x += k`、`++x` | 新值 |
- 上面每个调用各自是一次原子操作，但 `n = n + 1` 先读 `n`、再写 `n`，是**两次**原子操作，两次之间别的线程可以修改 `n`，等价于：
    -  `int tmp = n.load(); `
    -  `int res = tmp + 1;`
    -   `n.store(res); `
- 同理，`std::cout << ai` 中原子的只有读取 `ai` 这一步。

**示例/实践**

书中用原子指针在数组上移动：

```cpp
class Foo{};
Foo some_array[5];
std::atomic<Foo*> p(some_array);
Foo* x=p.fetch_add(2); // p加2，并返回原始值
assert(x==some_array);
assert(p.load()==&some_array[2]);
x=(p-=1); // p减1，并返回新值
assert(x==&some_array[1]);
assert(p.load()==&some_array[1]);
```

整数的四种写法对照：

```cpp
std::atomic<int> n(5);
int a = n.fetch_add(1);  // a == 5，n 变成 6
int b = (n += 1);        // b == 7，n 变成 7
int c = n++;             // c == 7，n 变成 8
int d = ++n;             // d == 9，n 变成 9
```

**注意点**

> ⚠️ 要对原子整数加一，写 `++n`、`n += 1` 或 `n.fetch_add(1)`。写成 `n = n + 1` 会在多线程下丢更新。


---

<a id="id8"></a>
## ✅ 知识点8: 自定义类型要满足按字节拷贝和比较才能原子化，另有非成员版本的原子函数

内置类型都有对应的原子版本。自己定义的结构体也能放进 `std::atomic<>` 吗？`std::vector<int>` 呢？

**理论**

- **`std::atomic<UDT>`（UDT 指用户定义类型）** 的条件：
    1. 使用编译器生成的**拷贝赋值运算符，没有虚函数和虚基类**，**所有基类和非静态成员也满足这一条**——确保对象是一块纯粹的数据字节（不含隐藏虚表指针或自定义拷贝逻辑），库可以直接用 `memcpy` 按字节拷贝。
    2. **可以按字节比较（bitwise equality comparable）**——让比较/交换（CAS）可以直接用 `memcmp` 按位判断相等。
- **为什么必须有这些限制？**（两大根源）：
    1. **让编译器能直接用 CPU 原子指令（支持无锁）**：硬件原子指令只认识连续的原始字节，不可能在执行中途调用用户函数；只有把对象看作一组原始字节，大小合适的 `UDT` 才能直接编译为原子指令。
    2. **即便退化为内部锁，也绝不能在持锁期间调用用户代码**：较大的 `UDT` 通常无法无锁，库会在内部加一把隐藏锁来实现原子操作。如果允许调用用户手写的 `operator=` 或 `operator==`，就相当于在内部锁保护区里把数据引用交给用户函数（违背 17.2 的持锁准则），极易引发**隐蔽死锁**或阻塞其他线程。
        - CPU 的原子指令通常只能一次处理 4～16 字节。如果自定义结构体太大，标准库实现 `std::atomic<UDT>` 时，就会在内部偷偷藏一把互斥锁，伪代码大概像这样：
            ```cpp
            void store(const UDT& new_val) {
            internal_mutex.lock();      // 1. 库先锁住内部锁
            this->data = new_val;       // 2. 拷贝赋值
            internal_mutex.unlock();    // 3. 释放内部锁
            }
            ```
        - 假设 C++ 允许你在 UDT 里自己写拷贝赋值运算符 `operator=`，那上面第 2 行 `this->data = new_val` 就会在库还拿着 `internal_mutex` 的状态下，跳进你自己写的函数里执行
        - 情况 A（自己锁死自己）：你在 `operator=` 里如果顺手读取了同一个原子变量（或者另一个恰好共用同一把内部锁池的原子变量），就会再次去抢 `internal_mutex` → 当场死锁。
- 自定义类型的原子对象**只有**：
    - `load()`、`store()`、`exchange()`、`compare_exchange_weak/strong()`
    - 赋值和向 `T` 的转换，没有 `fetch_` 系列
- `std::atomic<std::vector<int>>` 不满足上述条件；而且复杂数据结构需要的操作远不止整块赋值和比较，应使用 `std::mutex` 保护。
- **非成员函数**：操作 `std::atomic` 除了常见的成员函数写法`（对象.函数()）`，标准库还额外配了一套`atomic_` 前缀的非成员版本全局普通函数`（std::atomic_函数(&对象)）`，两套功能完全等价，第一个参数是原子对象的指针。
    - 如 `std::atomic_load(&a)` 等价于 `a.load()`。这样设计是为了与 C 语言兼容。
- 标准库还为 `std::shared_ptr<>` 提供了 `load`、`store`、`exchange` 和比较/交换的非成员原子函数，尽管它本身不是原子类型。

**示例/实践**

```cpp
struct Point { int x; int y; };

std::atomic<Point> pt(Point{1, 2});
Point old = pt.exchange(Point{3, 4});   // 整个结构体一次换掉
```

书中用 `shared_ptr` 的原子函数让读线程和写线程交换全局数据：

```cpp
std::shared_ptr<my_data> p;
void process_global_data()
{
    std::shared_ptr<my_data> local=std::atomic_load(&p);
    process_data(local);
}
void update_global_data()
{
    std::shared_ptr<my_data> local(new my_data);
    std::atomic_store(&p,local);
}
```

**注意点**

> ⚠️ `std::atomic<float>`、`std::atomic<double>` 满足按字节拷贝和比较，但比较/交换可能出人意料：两个值在数值上相等，字节表示却可能不同，此时比较失败。

> 🔄 17.2 [知识点3](./note_17_2_sharing_data_between_threads.md#id3) 讲过 `shared_ptr` 的三层边界。这里的原子函数保护的是 `p` 这个指针变量本身的读写，不保护它所指对象的内容。

---

<a id="id9"></a>
## ✅ 知识点9: volatile 用于特殊内存，不能用来做线程同步

写多线程时，很多人遇到过 `while (!ready);` 被编译器优化成死循环的情况，加上 `volatile` 后循环好像就能退出了。那 `volatile` 在并发里到底能解决什么问题？为什么又说它是并发编程里的常见误区？

**理论**
- **`volatile` 在并发里能解决什么问题？**
  - **它唯一能起到的局部效果**：强迫编译器每次都真实读写内存，**不把变量缓存到寄存器、也不删掉“重复读”和“连续覆盖写”**。因此给 `while (!ready);` 加上 `volatile`，可以阻止编译器把它直接优化成 `while (true);` 死循环。
  - **但它在 C++ 并发里解决不了任何线程同步问题**：`volatile` 本来是为**特殊内存（如内存映射 I/O、硬件寄存器）**设计的，并非并发工具。在多线程代码中，它唯一合法的用武之地是**多线程同时访问硬件寄存器**时与原子类型合用：`volatile std::atomic<int>`（`std::atomic` 负责并发同步，`volatile` 负责禁止编译器优化掉冗余读写）。
- **把 `volatile` 用于并发的三大误区**：
  - **误区 1：以为它能保证原子性、消除数据竞争**——错。多线程并发读写 `volatile int` 依然构成**数据竞争（未定义行为）**，`++vc` 仍是“读-改-写”三步，会被交错丢更新。
  - **误区 2：以为它能防止指令重排、保证其他变量的可见性**——错。`volatile` 不提供任何内存序约束，编译器和 CPU 仍可把普通数据的赋值重排到 `volatile` 标志之后，别的线程可能先看到 `ready == true`，却读到旧数据（指令重排与内存序详见 [17.6 知识点2](./note_17_6_memory_model_and_memory_ordering.md#id2)、[知识点5](./note_17_6_memory_model_and_memory_ordering.md#id5)）。
  - **误区 3：以为 `std::atomic` 可以完全取代 `volatile`**——错。使用默认内存序时，`std::atomic` 既保原子性又防重排，但编译器仍允许合并原子变量上的冗余读写；因此它适合并发同步，却不能替代 `volatile` 访问特殊硬件内存。

    | | `std::atomic` | `volatile` |
    |---|---|---|
    | 用途 | 多线程并发同步 | 访问特殊内存（硬件寄存器 / 内存映射 I/O） |
    | 操作不可分割（原子性） | 保证 | 不保证 |
    | 限制指令重排（详见 [17.6](./note_17_6_memory_model_and_memory_ordering.md)） | 默认内存序下保证 | 不保证 |
    | 冗余读写可被优化 | 可以 | 不可以（每次必须真实读写） |

**示例/实践**

1. **并发传信号：加 `volatile` 只防住了“寄存器缓存死循环”，但依然是错的**

    ```cpp
    int data = 0;
    volatile bool ready = false;   // ❌ 只阻止编译器把 ready 缓存进寄存器

    // 线程 1（写）                 // 线程 2（读）
    data = 42;                     while (!ready);   // 不会优化成死循环，但仍是数据竞争(UB)
    ready = true;                  int x = data;     // 编译器/CPU 仍可能重排，x 可能读到 0！
    ```
    把 `ready` 换成 `std::atomic<bool> ready(false);`（默认内存序），才能同时做到：不优化成死循环、消除数据竞争，且保证 `data = 42` 不会被重排到 `ready = true` 之后（详见 [17.6 知识点2](./note_17_6_memory_model_and_memory_ordering.md#id2)–[4](./note_17_6_memory_model_and_memory_ordering.md#id4)）。

2. **并发计数器：`volatile` 不保证原子性（Meyers）**

    ```cpp
    std::atomic<int> ac(0); // "atomic counter"
    volatile int vc(0);     // "volatile counter"

    /*----- Thread 1 ----- */ /*------- Thread 2 ------- */
            ++ac;                       ++ac;
            ++vc;                       ++vc;
    ```
    结束后 `ac` 一定是 2；`vc` 不一定是 2，它涉及数据竞争，结果不可预测。

3. **并发中唯一合法用到 `volatile` 的场景（Meyers）**

    ```cpp
    // 多个线程同时读写同一块内存映射 I/O（如硬件设备端口）
    volatile std::atomic<int> hw_port;  // atomic 负责并发同步，volatile 防止删掉冗余读写
    ```

**注意点**

> ⚠️ **面试一句话区分**：`volatile` 在并发里只管“别让编译器把读写优化掉”，不管“原子性”和“重排”；旧笔记的 `volatile int flag` 正是踩了这两条坑。多线程共享状态应使用 `std::atomic` 或 `std::mutex`。

> 📋 Meyers 说明，上面 `std::atomic` 的防重排保证针对默认的 **顺序一致（sequential consistency）** 内存序。指令重排原理以及更弱的内存序允许哪些重排，均在 17.6 详细展开。

---

## 🔑 核心要点总结

1. 普通变量的读改写可以被其他线程打断，并发写入构成数据竞争；原子操作不可分割，消除了数据竞争，但不决定线程间谁先谁后。
2. 原子不等于无锁，也不等于单条指令。只有 `atomic_flag` 保证无锁，其他类型用 `is_lock_free()` 查询。
3. `atomic_flag` 和 `atomic<bool>` 都能实现自旋锁；原子对象不能拷贝，要通过 `load` 和 `store` 转移值。
4. 比较/交换在相等时写入，不等时把当前值带回 `expected`。循环里用 `weak`，单次判断用 `strong`。
5. 一个表达式里的多次原子操作合起来并不原子；`volatile` 管的是特殊内存，不是线程同步。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 两个线程对普通 `int` 各 `++` 一次，结果一定是 2 吗？ | 不一定。这是数据竞争，属于未定义行为 |
| 原子操作就是一条 CPU 指令吗？ | 不一定。标准只保证不可分割；是否无锁看 `is_lock_free()`，只有 `atomic_flag` 保证无锁 |
| 怎样用原子变量实现一把锁？ | `atomic_flag::test_and_set()` 或 `atomic<bool>::exchange(true)` 循环到旧值为 `false`，解锁时清除 |
| 原子对象为什么不能拷贝？ | 拷贝要读一个对象再写另一个，两次操作无法合成一次原子操作 |
| CAS 失败时发生了什么？ | 对象不变，`expected` 被改写为当前值，返回 `false` |
| `weak` 和 `strong` 的区别？ | `weak` 可能伪失败，须配循环；`strong` 只在值不等时失败 |
| `fetch_add` 和 `+=` 返回什么？ | `fetch_add` 返回旧值，`+=` 返回新值 |
| `n = n + 1` 是原子的吗？ | 不是，它是一次读加一次写 |
| 能用 `volatile` 做线程同步吗？ | 不能。它不保证原子性，也不限制重排；它用于特殊内存 |

**记忆口诀**：读改写会被打断，原子操作不分半；无锁要查不要猜，CAS 失败带回值；循环 weak 单次 strong，volatile 只管硬件内存。

---

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)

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
