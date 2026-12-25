# 📘 17.9 线程池与线程中断 (Thread Pools and Thread Interruption)

> 本节承接 17.8 的并发设计思想，聚焦两个高级线程管理主题（基于 C++11/14，覆盖《现代 C++ 教程》第 7 章线程池习题）：
> ① 用**线程池（thread pool）**复用线程、避免依赖死锁并用**工作窃取（work stealing）**榨干多核性能；② 用**协作式中断（cooperative interruption）**安全叫停运行中或阻塞沉睡的线程。

---

## 🧠 核心概念总览

1. [*知识点1: 最简单的线程池：固定线程、任务队列与成员声明顺序铁律*](#id1)
2. [*知识点2: 提交任务返回 future：为什么 std::function 装不下 packaged\_task，必须自写 function\_wrapper*](#id2)
3. [*知识点3: 面试手写通用线程池：变参 enqueue、shared\_ptr 适配与条件变量优雅关池*](#id3)
4. [*知识点4: 等待依赖任务的致命陷阱：线程池死锁与 run\_pending\_task() 解法*](#id4)
5. [*知识点5: 告别单全局队列热点：用 thread\_local 本地队列消灭锁竞争与缓存乒乓*](#id5)
6. [*知识点6: 工作窃取 (Work Stealing)：自己队头 LIFO 吃热缓存，空闲线程队尾 FIFO 偷大块*](#id6)
7. [*知识点7: 协作式线程中断：为什么不能强杀线程，以及 interruptible\_thread 安全退出链路*](#id7)
8. [*知识点8: 中断沉睡中的阻塞等待：条件变量的竞态缝隙与 condition\_variable\_any 根治方案*](#id8)

---

<a id="id1"></a>
## ✅ 知识点1: 最简单的线程池：固定线程、任务队列与成员声明顺序铁律

前几节一有并发活就 `std::thread` 现建一个线程，干完再销毁。如果每秒涌来几千个短任务，每次现建线程会把系统拖垮——怎样预先备好固定数量的线程循环领活，又不在析构或构造抛异常时崩溃？

**理论**

- **一句话结论**：**线程池（thread pool）** 像公司公务车池一样预建固定数量的工作线程，从共享队列循环领活。
  - 其中**成员声明顺序**与**构造异常兜底**是两条生命线，写错就会析构崩溃或永久死等。
- **为什么不能每个任务都现建 `std::thread`？（Williams §9.1，Meyers Item 35）**
  - 创建/销毁系统线程开销高，短任务还没算完，时间全耗在建线程上。
  - 任务一多会开爆线程数，触发 `std::system_error` 或严重**超额认购**（见 [17.8 知识点2](./note_17_8_designing_concurrent_code_and_performance.md#id2)）。
  - C++11 标准库未强制提供线程池，自行封装线程池正是直接使用 `std::thread` 的经典正当场景（Meyers Item 35）。
- **最简线程池由哪 4 个核心零件组成？（先认零件，再看顺序）**
  - `done`：退出开关（`std::atomic_bool`，初值 `false`）；工作线程一直跑 `while (!done)`，只有它变 `true` 线程才停。
  - `work_queue`：线程安全任务队列（来自 [17.3 知识点6](./note_17_3_condition_variables.md#id6)、[17.7 知识点2](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id2)），外部往里塞任务，工作线程非阻塞 `try_pop` 领活。
  - `threads`：存放工作线程的容器（`std::vector<std::thread>`）。
  - `joiner`：批量线程 RAII 守卫（`join_threads`，来自 [17.8 知识点6](./note_17_8_designing_concurrent_code_and_performance.md#id6)）；只保存 `threads` 的引用，**析构时自动把 `threads` 里所有可汇合线程挨个 `join()` 停稳**。
- **四件套成员的声明顺序铁律（Williams §9.1.1，Meyers Item 37）**
  - C++ 类成员**按声明顺序构造，按严格逆序析构**，顺序绝不能颠倒：
    - **声明 / 构造顺序（从上到下）**：1. `done` → 2. `work_queue` → 3. `threads` → 4. `joiner`（必须放最后）。
    - **正常析构顺序（严格逆序）**：`~thread_pool()` 先设 `done = true` → `~joiner()` 等全部线程停稳 → 毁 `threads` → 最后毁 `work_queue` 和 `done`。
  - **写反的后果**：若 `joiner` 排在 `work_queue` 或 `done` 前面，析构会**先删队列和标志再停线程**。
    - 仍在跑 `while (!done)` 和 `try_pop()` 的工作线程直接踩悬空内存，触发未定义行为崩溃！
- **构造函数里为什么必须包 `try/catch(...)`？**
  - **先看构造的两个阶段**：
    1. **初始化列表**：`threads` 先默认建成一个**空 `vector`**（0 个线程），紧接着 **`joiner(threads)` 就已构造完成**。
    2. **构造函数体 `{ }`** 里的 `for` 循环：这时才真正 `push_back` 逐个启动工作线程。
  - **中途启动失败的死锁链**（比如建到第 3 个线程抛异常）：
    1. 构造函数没跑完不会调 `~thread_pool()` → 析构里的 `done = true` 没人执行（`done` 仍是 `false`）。
    2. 但阶段 1 已建好的 `joiner` 会**立刻逆序析构**，卡在 `join()` 死等前 2 个已启动的线程结束。
    3. 前 2 个线程见 `done == false` 死活不退，`joiner` 又死等它们退 → 程序永久挂死！
  - **解法**：用 `try/catch(...)` 包住启动循环，一旦抛异常先在 `catch` 里手动设 `done = true;`，再 `throw;` 往外抛，让紧接着析构的 `joiner` 顺利等停前 `k-1` 个线程。
- **最简版的三大短板（推动后续逐级演进）**
  - `submit()` 返回 `void`：拿不到结果，也无法等待单个任务完成（见 [知识点2](#id2)）。
  - 队列空时 `yield()` 忙轮询：没活干也在反复抢锁空查，白白烧 CPU（见 [知识点3](#id3)）。
  - 析构直接丢弃未领出任务，且遇到“任务互等”会死锁（见 [知识点4](#id4)）。

**示例/实践**

最简线程池的成员声明顺序、异常安全构造与工作循环（由 Williams 清单 9.1 简化，补足核数返 0 兜底）：

```cpp
class thread_pool {
    std::atomic_bool done;
    threadsafe_queue<std::function<void()>> work_queue;
    std::vector<std::thread> threads;
    join_threads joiner;

    void worker_thread() {
        while (!done) {
            std::function<void()> task;
            if (work_queue.try_pop(task)) task();
            else std::this_thread::yield();
        }
    }
public:
    thread_pool() : done(false), joiner(threads) {
        unsigned const hc = std::thread::hardware_concurrency();
        unsigned const count = hc ? hc : 2;
        try {
            for (unsigned i = 0; i < count; ++i)
                threads.push_back(std::thread(&thread_pool::worker_thread, this));
        } catch (...) { done = true; throw; }
    }
    ~thread_pool() { done = true; }
    template<typename F>
    void submit(F f) { work_queue.push(std::function<void()>(f)); }
};
```

- **代码中其余关键写法拆解**：
  - `task` / `F f`：`F` 为外部传入的无参可调用类型，`submit(f)` 将其装入 `std::function<void()>` 入队，工作线程取出到局部 `task` 后调用 `task()`。
  - `hc ? hc : 2`：`hardware_concurrency()` 无法探测核数时可能返回 `0`，用保底值 `2` 避免启 0 个线程。
  - `std::thread(&thread_pool::worker_thread, this)`：以成员函数指针和当前 `this` 启动线程；此时 `done`、`work_queue`、`joiner` 已在初始化列表构造完成。
  - `std::this_thread::yield()`：队列空时主动让出 CPU 时间片，给其他线程推任务的机会。

**注意点**

> ⚠️ **面试常考原题：“线程池成员顺序随便换会怎样？”**
> - **`std::thread` 组和 `joiner` 永远排在最后**（Meyers Item 37 同步强调）。
> - 只要有线程访问的数据成员排在 `joiner` 后，析构就会先毁数据再停线程，触发悬空崩溃！

---

<a id="id2"></a>
## ✅ 知识点2: 提交任务返回 future：为什么 std::function 装不下 packaged\_task，必须自写 function\_wrapper

上一节的最简线程池把任务扔进去就不管了（`submit` 返回 `void`）。现在我想让 `submit(f)` 返回 `std::future<R>`，好在主线程等它算完并取回结果或异常——把任务包成 `std::packaged_task` 塞进原来的 `work_queue`，为什么连编译都过不了？

**理论**

- **一句话结论**：`std::packaged_task` 独占结果写端，**只移动不可拷贝**；而 C++11/14 的 `std::function<void()>` 硬性要求目标**可拷贝构造**。
  - 解决办法是手写一个只可移动的类型擦除包装器 **`function_wrapper`** 替代 `std::function<void()>`。
- **为什么塞进 `std::function` 会编译失败？（Williams §9.1.2）**
  - `std::packaged_task<R()>`（见 [17.4 知识点4](./note_17_4_asynchronous_tasks_and_futures.md#id4)）重载了 `operator()`，像函数一样能加 `()` 调用；但它**禁用了拷贝**（防止两份副本往同一 `future` 写两次结果）。
  - `std::function<void()>` 虽然是“装任意可调用对象”的万能盒子，但它本身支持拷贝（允许 `auto fn2 = fn;`），因此编译期硬性要求塞进去的对象**必须能拷贝**——就算写 `std::move` 也会当场报错：

  ```cpp
  std::packaged_task<int()> task([] { return 1 + 2; }); // 只能 move，不能拷贝
  std::future<int> res = task.get_future();
  std::function<void()> fn(std::move(task));            // ❌ 编译报错：要求目标可拷贝！
  ```
  
- **解法：`function_wrapper` 类型擦除（Williams 清单 9.2）——本质就是“父类指针指向不同子类”**
  - 先想一个熟悉的多态问题：怎么把 `Dog` 和 `Cat` 放进同一个队列？建一个父类 `Animal`（有虚函数 `speak()`），让 `Dog`、`Cat` 继承它，队列存父类指针 `queue<Animal*>`——取出来一律调 `p->speak()`，不用管它原来是猫还是狗。
  - `function_wrapper` 干的跟这一模一样，只是把 `Dog / Cat` 换成了不同类型的任务：

    | 熟悉的多态写法 | `function_wrapper` 里的零件 | 作用 |
    |---|---|---|
    | 父类 `Animal`（`virtual void speak() = 0`） | 父类 `impl_base`（`virtual void call() = 0`） | 统一执行接口 |
    | 子类 `Dog` / `Cat`（各自重写 `speak()`） | 模板子类 `impl_type<F>`（重写 `call()` 调 `f()`） | 装不同任务的小盒子；写成模板，传什么任务编译器自动生成对应子类 |
    | 父类指针 `Animal*` | `std::unique_ptr<impl_base>`（藏在 `function_wrapper` 里面） | 指向任意子类，对外统称 `function_wrapper`（**类型擦除**），且天然**只移动不拷贝** |

  - **为什么非要 `impl_base`？（把 `<F>` 一刀切断）**：如果不建无模板父类，成员写成 `unique_ptr<impl_type<F>>`，`<F>` 会一路传染成 `function_wrapper<F>` → `queue<function_wrapper<F>>` → `thread_pool<F>`，一个池子就只能跑一种任务；转成父类指针 `unique_ptr<impl_base>` 就是把 `<F>` 截断在类内部。
  - **为什么 `impl_type` 能装下不可拷贝的 `packaged_task`？（并非变可拷贝，而是全程只移动）**：`std::function` 因为**自己支持拷贝**，硬性要求目标可拷贝；而 `function_wrapper` **自己也禁用了拷贝**，装进 `impl_type` 时靠 `std::move(f_)` 移动，出入队列时只移动外层的 `unique_ptr` 指针，堆上的 `packaged_task` 全程零拷贝。
  - 外面再套一层 `function_wrapper` 只图用着顺手：把 `new` 和 `unique_ptr<impl_base>` 藏起来，入队直接 `work_queue.push(std::move(task))`，执行直接写 `task()`。
  - （细节注：禁拷贝时必须同时删 `const function_wrapper&` 和 `function_wrapper&`，防止非 `const` 左值绕过 `const&` 去匹配模板构造函数 `function_wrapper(F&&)` 导致编译炸裂。）
- **任务粒度权衡与异常安全（Williams 清单 9.3）**
  - 用线程池跑 `parallel_accumulate` 时应按 **固定小块（`block_size`）** 切分而非按线程数切，核心越多自动扩展越快。
  - 但任务不能切太碎：每次 `submit` 都有堆分配 `impl_type`、建共享状态和入队同步开销，**过碎反而慢于单线程**。
  - 任务内抛出的异常会自动进入 `future`，在调用者 `res.get()` 时重抛（见 [17.4 知识点6](./note_17_4_asynchronous_tasks_and_futures.md#id6)）。

**示例/实践**

1. **核心代码：`function_wrapper` 与 `submit()`（Williams 清单 9.2 简化）**

    ```cpp
    class function_wrapper {
        // 1. 统一父类（相当于 Animal）
        struct impl_base {
            virtual void call() = 0;
            virtual ~impl_base() {}
        };
        // 2. 模板子类（编译器自动为每种任务 F 生成对应的 Dog / Cat）
        template<typename F>
        struct impl_type : impl_base {
            F f;
            impl_type(F&& f_) : f(std::move(f_)) {}
            void call() override { f(); }
        };
        // 3. 父类指针（只移动不拷贝）
        std::unique_ptr<impl_base> impl;

    public:
        template<typename F>
        function_wrapper(F&& f) : impl(new impl_type<F>(std::move(f))) {}

        void operator()() { impl->call(); }

        function_wrapper() = default;
        function_wrapper(function_wrapper&&) = default;
        function_wrapper& operator=(function_wrapper&&) = default;

        function_wrapper(const function_wrapper&) = delete;
        function_wrapper(function_wrapper&) = delete;
        function_wrapper& operator=(const function_wrapper&) = delete;
    };
    ```

    ```cpp
    template<typename F>
    auto submit(F f) -> std::future<typename std::result_of<F()>::type> {
        using R = typename std::result_of<F()>::type; // 算出 f() 的返回类型 R
        std::packaged_task<R()> task(std::move(f));
        std::future<R> res = task.get_future();       // 必须先拿 future
        work_queue.push(std::move(task));             // 再隐式装箱入队
        return res;
    }
    ```

- **生僻写法速解**：`typename std::result_of<F(参数类型...)>::type`（`<type_traits>`）是 C++11 的编译期类型查询，意思是“**假装用括号里的参数类型调用 `F`，算出返回值类型 `R`**”（只算类型，不真执行）；前面加 `typename` 是告诉编译器 `::type` 是个类型名。它**不限于无参**（如带参可写 `std::result_of<F(int, double)>::type`），这里写空的 `F()` 只是因为本节的 `submit(F f)` 只收无参任务（下一节变参 `enqueue` 就会写成 `F(Args...)`）。

2. **完整链路走查：拿 `pool.submit([] { return 1 + 2; })` 把上面两段代码串起来**

- **第 1 步（主线程提交任务）**：
  ```cpp
  std::future<int> res = pool.submit([] { return 1 + 2; });
  ```
- **第 2 步（`submit()` 打包，并“自动套壳”塞进队列）**：
  - 编译期算出返回类型 `R = int`，包成 `packaged_task<int()> task`，**先**拿到 `res = task.get_future()`（结果凭据）。
  - **再**执行 `work_queue.push(std::move(task));` —— **关键就卡在这句！**
    - 队列 `work_queue` 的类型是 `threadsafe_queue<function_wrapper>`，只收 `function_wrapper`；传进去的是 `task`，类型对不上 → **C++ 自动（隐式）调用 `function_wrapper(F&& f)` 构造函数**！
    - 构造函数里 `new` 出 `impl_type` 子类把 `task` 装进去，交给父类指针 `impl`，最后把包好的 `function_wrapper` 放进队列。
  - `submit()` 把 `res` 返回给主线程，主线程可以先去忙别的。
  - ⚠️ **顺序红线**：绝不能先 `push(std::move(task))` 再 `get_future()`！`move` 后 `task` 已被掏空，再调 `get_future()` 直接抛 `std::future_error`。
- **第 3 步（工作线程取出任务，按下统一开关）**：
  ```cpp
  function_wrapper w;
  if (work_queue.try_pop(w)) {
      w();   // ← 触发执行！
  }
  ```
  - 工作线程不管 `w` 里原来是 `int` 还是 `string` 任务，只管调 `w()`，立刻触发链式调用：**`w()` → `operator()()` → `impl->call()` → 多态找到子类里藏着的 `f()` → 真正执行 `task()`（算出 `1 + 2 = 3`）**。
- **第 4 步（结果自动交回主线程）**：
  - `packaged_task` 算完 `3` 自动写进共享状态；主线程调 `res.get()` 直接拿到 `3`。

**注意点**

> 💡 如果任务需要带参数怎么办？`submit()` 只收无参 `f`，外部可用 lambda 捕获或 `std::bind` 绑定；想直接支持 `enqueue(f, arg1, arg2...)` 变参提交，看下一节面试通用版。

---

<a id="id3"></a>
## ✅ 知识点3: 面试手写通用线程池：变参 enqueue、shared\_ptr 适配与条件变量优雅关池

上一节 Williams 的线程池虽然能返回 `future`，但日常写起来有三块短板：① `submit(f)` **只能传无参函数**，带参还得自己套 lambda；② 要手写几十行 `function_wrapper`；③ 没任务时靠 `yield()` 空转烧 CPU，析构还会丢弃队列里没领出的任务。实际工程写轻量线程池（也是 C++ 面试手写题与《现代 C++ 教程》第 7 章线程池习题的经典考法）通常把提交函数改叫 **`enqueue(f, args...)`**（英文意为“入队”，就是支持直接传任意参数的升级版 `submit`），并用更精简的写法一次性补齐这三块短板——怎样 40 行写出既支持 `ThreadPool pool(4)` 变参入队、空闲又真正睡眠零 CPU 占用的通用版？

**理论**

- **一句话结论**：通用精简版线程池靠三板斧收口——变参 `enqueue` + `std::bind` 接任意参数、`shared_ptr` 绕开手写 `function_wrapper`、条件变量取代 `yield()` 空转。
  - 这样约 40 行就能写出零 CPU 忙轮询、且析构排空剩余任务的完整实现。
- **三项关键工程升级（结合《现代 C++ 教程》第 7 章习题 1、Meyers Item 36 与 Williams §4.1/§9.1）**
  1. **支持指定线程数 + 变参入队 `enqueue(F&& f, Args&&... args)`**
     - 构造函数接收 `size_t n`（如 `ThreadPool pool(4)`），按业务场景灵活指定线程数，不再写死核数。
     - `enqueue` 是升级版的 `submit`：用 C++11 尾置返回 **`-> std::future<typename std::result_of<F(Args...)>::type>`** 推导带参调用后的返回值（Meyers Item 36）。
     - 用 `std::bind(std::forward<F>(f), std::forward<Args>(args)...)` 把函数和实参提前绑成 0 参对象，再装进 `packaged_task<R()>`——因为任务队列 `std::function<void()>` 和工作线程只认无参调用 `task()`，并不知道每个任务该传几个参数，所以入队前必须提前 `bind` 打包好参数。
  2. **为什么套一层 `std::shared_ptr` 就能塞进 `std::function<void()>`？**
     - `packaged_task` 不可拷贝，但指向它的 **`std::shared_ptr` 可以拷贝**！
     - 用 `std::make_shared` 把 `packaged_task` 放堆上，lambda 捕获 `[task]{ (*task)(); }` 即可直接塞进 `std::function<void()>`，彻底省掉手写 `function_wrapper` 来抹去类型！
  3. **用 `std::condition_variable` 取代 `yield()` 空转，并优雅排空关闭**
     - 没活时，工作线程调 `cv.wait(lk, [this]{ return stop || !tasks.empty(); })` **真正睡眠，零 CPU 占用**（见 [17.3 知识点3](./note_17_3_condition_variables.md#id3)）。
     - 仅当 `stop && tasks.empty()` 才退出循环——析构时会**把队列里已提交的剩余任务跑完**再关池（见 [17.3 知识点9](./note_17_3_condition_variables.md#id9)）。
     - **关池铁律**：`~ThreadPool()` 改 `stop = true` **必须先持锁 `mtx`**，解锁后再 `cv.notify_all()`。
       - 否则可能正好撞在“工作线程查完谓词、尚未入睡”的空隙里错过通知，导致线程永久睡死（见 [17.3 知识点4](./note_17_3_condition_variables.md#id4)）！
- **双路线对照：Williams 书版 vs 40 行通用精简版**

  | 对比维度 | Williams `function_wrapper` + `yield`（§9.1.2） | 40 行通用 `shared_ptr` + CV 版（经典面试 / 习题版） |
  |---|---|---|
  | 代码量 | 偏长（需手写类型擦除类与并发队列） | **极精简（40 行内手写完毕）** |
  | 任务装箱开销 | 1 次 `new impl_type`，无原子引用计数 | 1 次 `make_shared`（带原子引用计数）+ `std::function` |
  | 队列为空时 CPU | `yield()` 持续忙轮询，烧 CPU | **`cv.wait()` 真正睡眠，零 CPU 占用** |
  | 析构剩余任务 | 设 `done = true` 立刻退出，**丢弃未领出任务** | 设 `stop = true` 广播唤醒，**排空剩余任务再退出** |

**示例/实践**

通用精简线程池的 `enqueue`、工作循环与优雅关池核心代码：

```cpp
// 核心成员按顺序声明：mtx -> cv -> tasks -> stop -> workers（线程组放最后）
template<class F, class... Args>
auto enqueue(F&& f, Args&&... args)
    -> std::future<typename std::result_of<F(Args...)>::type> {
    using R = typename std::result_of<F(Args...)>::type;
    auto task = std::make_shared<std::packaged_task<R()>>(
        std::bind(std::forward<F>(f), std::forward<Args>(args)...));
    std::future<R> res = task->get_future();
    {
        std::lock_guard<std::mutex> lk(mtx);
        tasks.emplace([task] { (*task)(); });
    }
    cv.notify_one();
    return res;
}
```

工作线程睡眠领活与析构优雅关池核心片段：

```cpp
// 工作线程主循环（置于构造函数 workers.emplace_back([this]{ ... }) 内）
for (;;) {
    std::function<void()> task;
    {
        std::unique_lock<std::mutex> lk(mtx);
        cv.wait(lk, [this] { return stop || !tasks.empty(); });
        if (stop && tasks.empty()) return;
        task = std::move(tasks.front());
        tasks.pop();
    }
    task();
}
// 析构函数：先持锁改 stop，再广播唤醒并逐个 join
~ThreadPool() {
    { std::lock_guard<std::mutex> lk(mtx); stop = true; }
    cv.notify_all();
    for (auto& w : workers) w.join();
}
```

标准调用方式（《现代 C++ 教程》第 7 章习题 1 要求的接口，原题示例代码中的笔误已修正）：

```cpp
ThreadPool pool(4);
auto f = pool.enqueue([](int life) { return life; }, 42);
std::cout << f.get() << std::endl;   // 输出 42
```

- **成员变量与符号说明**：
  - `mtx` / `cv` / `tasks`：
    - 线程池私有互斥锁
    - 条件变量
    - `std::queue<std::function<void()>>` 任务队列
    - **`mtx` 只保护 `tasks` 与 `stop` 两个共享状态，只锁“放活 / 领活 / 关池”的瞬间动作，不锁任务执行本身**。
  - `stop` / `workers` / `w`：
    - `bool stop = false` 为关池标志
    - `workers` 是排在最后的 `std::vector<std::thread>`
    - `w` 为其中单个工作线程。
  - `F` / `Args` / `R` / `task` / `res`：
    - 变参任务类型
    - 返回值别名
    - `shared_ptr<packaged_task<R()>>` 
    - 对应的 `std::future<R>`。
  - 调用示例里 `pool` 是 4 线程池实例，`life` 接收实参 `42`，`f` 为 `std::future<int>`。
- **关键执行细节拆解**：
  - **为什么 `task()` 放在 `{ ... }` 锁外执行？** 只在出队瞬间持锁，执行放锁外，避免单个长任务卡死全部入队与领活（见 [17.2 知识点6](./note_17_2_sharing_data_between_threads.md#id6)）。
  - **为什么 `cv.notify_one()` 放在解锁之后？** 先释放 `mtx` 再唤醒，防止工作线程醒来立刻撞上未释放的锁再次阻塞。
  - **为什么要 `shared_ptr` 又要套一层 lambda `[task] { (*task)(); }`？** 
    - 两者各干一半活：`shared_ptr` 把不可拷贝的 `packaged_task` 放堆上变成**可拷贝指针**（防悬空、可拷贝）
    - 外层 lambda 按值捕获这个可拷贝指针，把它包成一个无参 `void()` 可调用对象，才能顺利塞进 `std::function<void()>`

**注意点**

> ⚠️ **生产落地补齐两道防线**：
> - 关池后若仍可能并发调 `enqueue()`，须在持锁处检查 `if (stop) throw std::runtime_error(...)`。
> - 构造函数启线程同样建议参照 [知识点1](#id1) 包上 `try/catch` 异常兜底。

---

<a id="id4"></a>
## ✅ 知识点4: 等待依赖任务的致命陷阱：线程池死锁与 run\_pending\_task() 解法

前面的线程池跑彼此独立的任务顺风顺水。但如果任务之间有了**父等子依赖**——比如用线程池做**并行快速排序**时：每一层都要把数据按基准值劈成两半，当前线程**自己排右半段（较大的那一半）**，把**左半段（较小的那一半）**再次 `submit()` 给**同一个线程池**当子任务，最后调 `future.get()` 等左半段排完拼到一起——为什么程序会毫无征兆地彻底卡死？

**理论**

- **一句话结论**：固定线程池里，若所有工作线程都作为父任务阻塞在 `future.get()` 上等子任务，队列里的子任务就无人执行，酿成**线程池死锁（线程饥饿死锁）**。
  - 解法是让等待中的线程不断调用 **`run_pending_task()`** 下场帮跑队列里的积压任务！
- **推演崩溃现场：为什么 4 个线程会活活等死？（Williams §9.1.3）**
  - 假设线程池只有 4 个工作线程；每个工作线程在跑并行快排时，都会把“排左半段”当成新子任务不断往**同一个** `work_queue` 里 `submit()`，自己排完右半段就调 `new_lower.get()` 等左半段结果。
  - 很快，4 个工作线程**全部**卡在各自的 `new_lower.get()` 上干等子任务算完。
  - 而那些待排的左半段子任务全排在 `work_queue` 里，**池子里已没有第 5 个空闲线程去取它们运行**！
  - 结果：线程等子任务出结果，子任务等线程来执行，形成闭环**永久死锁**！
- **为什么之前用 `std::async` 跑并行快排没死锁？**
  - `std::async` 默认策略允许标准库按需增开线程，或在 `get()` 时把延迟任务（`deferred`）就地直接跑掉（见 [17.4 知识点2](./note_17_4_asynchronous_tasks_and_futures.md#id2)）。
  - 固定线程池把线程上限封死了，一旦全员阻塞在 `get()` 就谁也动弹不得。
- **解法：与其干占着线程空等，不如自己下场帮忙：`run_pending_task()`（Williams 清单 9.4–9.5）**
  - 把工作线程原本的 “弹一个任务跑，没活就 `yield()`” 抽成公开成员函数 `pool.run_pending_task()`。
  - 等待 `new_lower` 时不再死堵 `get()`，而是用 0 超时非阻塞探测 `new_lower.wait_for(0s) == timeout`：
    - 只要子任务还没完，当前线程就循环调 `pool.run_pending_task()` 消费队列里的其他待跑任务。
  - **效果**：等待中的线程主动把积压子任务一个个消化推进，直到 `new_lower` 就绪、死锁自然打破！

**示例/实践**

对比“直接死等 `get()` 酿成线程池死锁”与“`run_pending_task()` 边等边干活打破死锁”：

```mermaid
flowchart LR
    subgraph Deadlock["直接 future.get() -> 线程池死锁"]
        D1["4 个工作线程全部阻塞在 get()"] -->|"死等结果"| D2["work_queue 积压子任务"]
        D2 -->|"0 个空闲线程来取"| D1
    end
    subgraph Solved["wait_for(0s) + run_pending_task() -> 打破死锁"]
        S1["等待中的工作线程探测 timeout"] -->|"下场调 run_pending_task()"| S2["从 work_queue 取出子任务执行"]
        S2 -->|"推进积压任务"| S3["new_lower 就绪 -> 安全 get()"]
    end
```

`run_pending_task()`、并行快排递归函数 `do_sort()` 与入口函数 `parallel_quick_sort()`（由 Williams 清单 9.4、9.5 简化，已修正原中文版清单 9.5 误多 `!` 的印刷错误）：

```cpp
void thread_pool::run_pending_task() {
    function_wrapper task;
    if (work_queue.try_pop(task)) task();
    else std::this_thread::yield();
}

template<typename T>
std::list<T> sorter<T>::do_sort(std::list<T>& chunk_data) {
    // 略去空表判断与基准值划分：划分后 result 暂存基准值，new_lower_chunk 为左半段，chunk_data 剩右半段
    std::future<std::list<T>> new_lower =
        pool.submit(std::bind(&sorter::do_sort, this, std::move(new_lower_chunk)));
    std::list<T> new_higher(do_sort(chunk_data));
    result.splice(result.end(), new_higher);
    while (new_lower.wait_for(std::chrono::seconds(0)) == std::future_status::timeout) {
        pool.run_pending_task();
    }
    result.splice(result.begin(), new_lower.get());
    return result;
}

template<typename T>
std::list<T> parallel_quick_sort(std::list<T> input) {
    if (input.empty()) return input;
    sorter<T> s;               // 内部建好线程池 pool
    return s.do_sort(input);   // 外部线程（如 main()）亲自跑第 1 层 do_sort()，不干等而是顺手进 run_pending_task() 一起干活
}
```

- **外部符号与参数说明**：
  - `work_queue` / `task`：线程池的 `threadsafe_queue<function_wrapper>` 成员与临时出队变量。
  - `T` / `sorter<T>` / `do_sort` / `this` / `pool`：待排元素类型、快排器结构体 `sorter<T>` 及其递归成员函数、当前对象指针与内部持有的 `thread_pool`。
  - `chunk_data` / `new_lower_chunk` / `result`：传入 `do_sort()` 的待排链表；按基准值划分后，`result` 先放基准值，`new_lower_chunk` 作为左半段移交给线程池（免拷贝），`chunk_data` 剩下右半段留给当前线程自己递归。
  - `new_lower` / `new_higher`：左半段异步排序返回的 `std::future<std::list<T>>`，以及当前线程同步排好的右半段链表。
  - `parallel_quick_sort` / `input` / `s`：对外排序入口函数、传入的原始待排链表，以及内部建好线程池的局部 `sorter<T>` 对象。
- **核心调用链与等待循环拆解**：
  - **左半段子任务怎么进线程池？** `pool.submit(std::bind(&sorter::do_sort, this, std::move(new_lower_chunk)))` 把“递归排左半段”包装成子任务丢进线程池，当前线程紧接着自己同步跑右半段 `do_sort(chunk_data)`。
  - **为什么外部线程（如 `main()`）也会调 `run_pending_task()`？** 看入口函数 `parallel_quick_sort()`：外部线程并不是丢完任务就站在一旁干等，而是直接调用 `s.do_sort(input)` 亲自跑第 1 层递归；等它在 `while` 循环里等左半段结果时，也会顺手进 `pool.run_pending_task()` 帮线程池一起干活（这一细节正是 [知识点6](#id6) 解释窃取循环次数的关键前提）。
  - `new_lower.wait_for(std::chrono::seconds(0)) == std::future_status::timeout`：0 秒等待只做瞬时探查，不睡眠；超时就帮跑一个任务。
    - 切记：**绝不能**在 `new_lower` 前多加 `!`，否则既编译失败又逻辑反转。
  - 循环退出说明 `new_lower` 已就绪，立刻 `new_lower.get()` 取回左半段并 `splice` 拼到 `result` 头部，最后 `return result`。

**注意点**

> ⚠️ **留心 `run_pending_task()` 的三个代价**：
> - **依赖等待强耦合在用户任务代码里**：标准库 `std::future::get()` 无法修改，必须由调用方手写 `while (wait_for(0s)) pool.run_pending_task()`，漏写照样死锁（Williams §9.1.3 指出，高级线程池通常会封装自定义等待函数/`future` 把这套逻辑藏进去，对用户无感）。
> - `run_pending_task()` 在当前调用栈上嵌套执行其他任务，依赖链过深会增大**调用栈深度**风险。
> - 每次子任务 `submit()` 与 `run_pending_task()` 都在猛戳同一把全局队列，多核一多会堵成单车道——下一节拆掉它。

---

<a id="id5"></a>
## ✅ 知识点5: 告别单全局队列热点：用 thread\_local 本地队列消灭锁竞争与缓存乒乓

`run_pending_task()` 解决了依赖死锁，但把核心从 4 核加到 16 核时，性能反而越加核越慢——就像 16 个收银员共用 **1 台收银机**，所有线程的 `submit()` 和 `run_pending_task()` 全挤在同一个全局队列前排队抢锁、疯狂触发缓存乒乓，花在“抢队列”上的时间甚至超过算任务本身！怎样给每个工作线程配一台“专属收银机”把大家彻底分流？

**理论**

- **一句话结论**：给每个工作线程配一条专属 **`thread_local` 本地普通队列**，工作线程拆出的子任务优先自产自销、**完全不加锁**，大幅消灭全局队列的锁竞争与**缓存乒乓（cache ping-pong）**。
- **为什么单全局队列撑不起多核，甚至越加核越慢？（Williams §9.1.4）**
  - 外部线程（如 `main()` 主线程）提交任务、工作线程提交子任务、所有工作线程领活，全部挤在同一个全局 `pool_work_queue`。
  - **串行排队**：全局队列只有一把锁，16 个核同时抢 `push` / `try_pop`，1 个核干活、15 个核在门外死等，多核被迫退化成单车道。
  - **关键追问：换成无锁全局队列不就行了吗？**
    - 还是不够！即便摘掉锁，16 个核仍要高频原子改写同一队头/队尾所在的 64 字节缓存行，1 个核一改另 15 个核缓存全作废、反复跨总线搬运与 CAS 重试（**缓存乒乓**，见 [17.8 知识点3](./note_17_8_designing_concurrent_code_and_performance.md#id3)）；核越多单次争抢越贵，耗时甚至压过任务计算本身，导致总吞吐量不升反降！
- **设计精要：用 `thread_local std::unique_ptr<std::queue<function_wrapper>>` 分流（Williams 清单 9.6）**
  - **疑问 1：为什么本地队列用普通 `std::queue`，一把锁都不用加？**
    - 因为此刻这条队列**只被所属工作线程自己读写**，不存在跨线程并发，做到零锁开销、零缓存乒乓！
  - **疑问 2：为什么外面套 `std::unique_ptr`，而不直接声明 `thread_local std::queue`？**
    - `local_work_queue` 是 `thread_pool` 的 **`static thread_local` 成员**，按 `thread_local` 规则，程序里**每个线程（包括工作线程和外部线程）都会自动分到一份**（见 [17.1 知识点8](./note_17_1_thread_management.md#id8)）。
    - **精准区分工作线程 vs 外部线程**：
      - 套上 `unique_ptr` 后所有线程默认都是 `nullptr`；
      - 只有工作线程在 `worker_thread()` 启动时才 `reset(new local_queue_type)` 建真队列；
      - 外部线程的指针始终为空，既不白建队列，也能靠 `if (local_work_queue)` 防止外部线程误把任务塞进没人消费的本地队列！
    - **自动清理**：工作线程退出时，`unique_ptr` 随 `thread_local` 析构自动释放内存。
  - **两级分流规则**：
    - `submit()`：查 `if (local_work_queue)` —— 工作线程把子任务推进**自己本地队列**；外部线程推进**全局队列**。
    - `run_pending_task()`：先看**本地队列**，本地空了再从**全局队列** `try_pop`，都空再 `yield()`。
- **新痛点立刻暴露（负载不均，引出下一节工作窃取）**
  - 比如外部线程只往全局队列丢了 **1 个**初始大任务（像并行快排提交给线程池的第一大块子任务）。
  - 1 号工作线程领走后，递归拆出的所有子任务统统塞进了 **1 号工作线程自己的本地队列**！
  - 结果：**1 号工作线程本地队列堆成山、单核干完全部活，其余工作线程本地和全局全空，集体围观摸鱼！**

**示例/实践**

本地队列声明、提交分流与两级取任务核心实现（由 Williams 清单 9.6 简化，补全原书漏掉的 `std::move(f)`）：

```cpp
typedef std::queue<function_wrapper> local_queue_type;
static thread_local std::unique_ptr<local_queue_type> local_work_queue;

// 1. submit()：工作线程进本地队列，外部线程进全局队列
template<typename F>
std::future<typename std::result_of<F()>::type> submit(F f) {
    typedef typename std::result_of<F()>::type result_type;
    std::packaged_task<result_type()> task(std::move(f));
    std::future<result_type> res(task.get_future());
    if (local_work_queue) local_work_queue->push(std::move(task));
    else pool_work_queue.push(std::move(task));
    return res;
}

// 2. run_pending_task()：先本地后全局
void thread_pool::run_pending_task() {
    function_wrapper task;
    if (local_work_queue && !local_work_queue->empty()) {
        task = std::move(local_work_queue->front());
        local_work_queue->pop();
        task();
    } else if (pool_work_queue.try_pop(task)) {
        task();
    } else {
        std::this_thread::yield();
    }
}
```

- **外部上下文与符号说明**：
  - `local_queue_type` / `local_work_queue`：本地普通队列别名与类的静态线程局部指针，仅在 `worker_thread()` 入口 `reset(new local_queue_type)` 后非空。
  - `pool_work_queue`：全局 `threadsafe_queue<function_wrapper>`，专门承接外部线程提交的任务。
  - `F` / `f` / `result_type` / `res`：第 1 段里的无参任务类型、返回值别名与返回给调用者的 `std::future<result_type>`。
  - `task`：第 1 段是待入队的 `packaged_task`，第 2 段是 `run_pending_task()` 出队承接用的局部 `function_wrapper`。
- **核心细节拆解**：
  - `if (local_work_queue)`：一举两得——既防空指针解引用，又精准识别当前是不是工作线程。
  - `std::move(local_work_queue->front())`：`function_wrapper` 不可拷贝，出队时必须先移动走再 `pop()`。

**注意点**

> ⚠️ **两个 C++11 工程细节**：
> - **为什么类的 `thread_local` 成员必须加 `static`（且须类外定义）？** `static` 把变量从单个对象内存里摘出来（脱离对象生命周期），`thread_local` 把它绑定到每个线程（线程生它生、线程死它死），否则会与对象生命周期冲突而编译报错；同时作为类静态成员，必须在类外单独定义，否则链接报错。
> - `static` 成员属于整个类而非单个实例，多实例共存时会串用本地队列——实战常用于单例池或改由对象持有。

---

<a id="id6"></a>
## ✅ 知识点6: 工作窃取 (Work Stealing)：自己队头 LIFO 吃热缓存，空闲线程队尾 FIFO 偷大块

上一节给每个工作线程配了本地队列，却酿成“1 号工作线程累死、其余工作线程摸鱼”的负载不均。既然 1 号工作线程手里攒着一堆子任务，怎么让空闲线程安全地**过来偷活干**，还能保住热缓存、少偷几次、尽量不撞车？

**理论**

- **一句话结论**：把各线程本地队列升级为线程池统一登记的双端队列（`work_stealing_queue`），遵循 **“自己队头 LIFO 推/取、空闲线程队尾 FIFO 偷”**。
  - 配合**三级取任务 + 环状偏移扫描**，同时吃满本地热缓存、降低冲突并均衡多核负载。
- **架构升级：为什么改由线程池统一持有 `deque` + `mutex`？（Williams §9.1.5）**
  - **为什么从 `thread_local unique_ptr` 移到线程池 `vector`？**
    - 上一节的本地队列藏在各工作线程私有的 `thread_local unique_ptr` 里，别的线程拿不到指针，根本没法偷！
    - 改由线程池统一持有 `std::vector<std::unique_ptr<work_stealing_queue>> queues;` 集中登记（例如 4 个工作线程就对应 `queues[0]`～`queues[3]`）。
    - 每个工作线程启动时领自己的编号 `my_index`（`static thread_local unsigned`），并在 `local_work_queue` 缓存 `queues[my_index].get()`。
    - 而外部线程（如 `main()` 主线程）**不在 `queues` 里**，没有专属队列：它的 `local_work_queue`（`static thread_local work_stealing_queue*`）默认是 `nullptr`，`my_index` 只是静态变量默认零初始化成 `0`，**并不拥有 `queues[0]`**（`queues[0]` 属于 0 号工作线程）。
  - **为什么底层换成 `std::deque` 并加回 `std::mutex`？**
    - 换 `std::deque`：普通 `std::queue` 只能尾进头出，而工作窃取要求**头尾两端都 $O(1)$ 进出**（自己动队头、窃贼动队尾）。
    - 加 `std::mutex`：允许跨线程窃取后，必须同步保护双端队列，防止头尾并发改坏内部指针与元素计数导致崩溃。
    - **加回锁岂不是又退化成锁竞争？** 不会！平时几乎仅本线程独享，窃取属**低频事件**，单队列独立锁远轻于全局锁。
      - 工业级调度器还可换细粒度锁或无锁双端队列（见 [17.7 知识点2](./note_17_7_concurrent_data_structures_from_locks_to_lock_free.md#id2)，Meyers Item 35 亦指工业运行时普遍用工作窃取）。
- **面试核心必答：为什么自己队头 LIFO，别人队尾 FIFO 偷？**
  - **先看分治场景**：以并行快排为例，1 号工作线程领到大数组后不断一分为二把子任务压进自己队头——因此**最早压入的大块任务（如下图的 `T1`）沉在队尾，刚切出的最新小块（`T4`）顶在队头**。
  - **两端操作分工**：
    - **本线程（队头 LIFO）**：`push()` 调 `push_front()`、`try_pop()` 调 `front()/pop_front()`，像栈一样后进先出。
    - **空闲窃贼（队尾 FIFO）**：`try_steal()` 调 `back()/pop_back()`，专从队列尾巴偷走最早压入的任务。
  - **四大赢面（条条直击多核性能本质）**：
    1. **吃透本核 L1/L2 热缓存**：刚拆出的最新小块 `T4` 数据还热乎地躺在本核缓存里，自己立刻从队头弹出运算，命中率最高。
    2. **头尾分离降低冲突**：自己动队头、窃贼动队尾；本节教学版虽共用一把队列互斥锁简化实现，但头尾分离接口已为无锁/细粒度升级留好口子——升级后元素 ≥ 2 个时甚至可**零冲突并发**。
    3. **一偷就偷大块，少偷几次**：沉在队尾的 `T1` 粒度最大，空闲线程偷走一大块回去又能自己拆出一串子任务，无需频频来抢。
    4. **减少活跃任务数与栈深**：分治递归每层压入子任务后紧接着就等它完成；LIFO 先消化最新小块，能第一时间让直属父调用收尾出栈，避免大量半成品父任务积压并拉深调用栈（Williams §9.1.5）。
- **三级取任务优先级 + 环状偏移防扎堆（Williams 清单 9.8）**
  - 线程池领活函数 `run_pending_task()` 按成本由低到高依次找活（全空才 `yield()` 让出时间片）：
    - **① 自己本地队头**（最快且缓存最热）→ **② 全局队列 `pool_work_queue`**（接外部线程新活、免打扰队友）→ **③ 偷其他线程队尾**。
  - **环状偏移扫描**：第 ③ 步循环 `i` 从 `0` 到 `queues.size() - 1` 逐个试偷。
    - 若全员都从 `queues[0]` 扫起，所有空闲线程会第一时间扎堆撞碎 `0` 号队列的锁！
    - 解法是从**下一号邻居**起步绕圈扫，目标下标 **`(my_index + i + 1) % queues.size()`**（如 4 线程池里 **2 号工作线程**依次扫 `3 → 0 → 1 → 2`），把窃取请求均匀打散。
    - **为什么 `for` 循环扫满 4 次（`queues.size()`），而不是少扫 1 次跳过自己？**
      - 因为像 [知识点4](#id4) 的并行快排那样，外部线程（如 `main()`）也会调 `run_pending_task()` 一起帮跑。
      - 它并不拥有 `queues[0]`，只是 `my_index` 默认是 `0`——如果为了跳过自己只扫 3 次，它只会扫 `1 → 2 → 3` 而把 0 号工作线程的队列漏掉；扫满 4 次就能一套循环通吃工作线程和外部线程，一个队列也不漏。

**示例/实践**

高清对比图：单全局队列锁竞争/缓存乒乓瓶颈 vs 全局队列 + 本地双端队列 + 工作窃取（注意 Worker 1 队头 LIFO 弹最新 `T4`，空闲 Worker 3 从队尾 FIFO 偷走最早大块 `T1`）：

![线程池任务队列演进：单全局队列抢锁 vs 本地双端队列 + 工作窃取](images/thread_pool_work_stealing.png)

基于 `std::deque` 的可窃取队列核心实现（由 Williams 清单 9.7 简化）：

```cpp
class work_stealing_queue {
    std::deque<function_wrapper> the_queue;
    std::mutex the_mutex;
public:
    void push(function_wrapper data) {
        std::lock_guard<std::mutex> lk(the_mutex);
        the_queue.push_front(std::move(data));
    }
    bool try_pop(function_wrapper& res) {
        std::lock_guard<std::mutex> lk(the_mutex);
        if (the_queue.empty()) return false;
        res = std::move(the_queue.front());
        the_queue.pop_front();
        return true;
    }
    bool try_steal(function_wrapper& res) {
        std::lock_guard<std::mutex> lk(the_mutex);
        if (the_queue.empty()) return false;
        res = std::move(the_queue.back());
        the_queue.pop_back();
        return true;
    }
};
```

线程池三级取任务与环状偏移窃取核心片段（由 Williams 清单 9.8 简化）：

```cpp
bool thread_pool::pop_task_from_other_thread_queue(function_wrapper& task) {
    for (unsigned i = 0; i < queues.size(); ++i) {
        unsigned const index = (my_index + i + 1) % queues.size();
        if (queues[index]->try_steal(task)) return true;
    }
    return false;
}

void thread_pool::run_pending_task() {
    function_wrapper task;
    if (pop_task_from_local_queue(task) ||
        pop_task_from_pool_queue(task) ||
        pop_task_from_other_thread_queue(task)) {
        task();
    } else {
        std::this_thread::yield();
    }
}
```

- **外部符号与成员说明**：
  - `function_wrapper`：[知识点2](#id2) 自写的只移动任务包装器（装不可拷贝的 `packaged_task`），因此入队与出队全程必须 `std::move`。
  - `the_queue` / `the_mutex` / `lk`：单个工作线程的双端队列、保护锁（内含 `mutex` 使类天然不可拷贝）及 RAII 锁守卫。
  - `data` / `res` / `task`：分别为待压入的新任务、`try_pop`/`try_steal` 的输出承接引用、以及 `run_pending_task()` 中的局部任务变量。
  - `queues` / `my_index` / `index`：线程池统一持有的队列数组、当前线程 `thread_local` 下标（工作线程领各自编号，外部线程默认 `0` 且不拥有 `queues[0]`）与环状扫描目标下标。
  - `pop_task_from_local_queue(task)`：先判 `local_work_queue` 非空，再从本线程本地队头 `try_pop(task)`。
  - `pop_task_from_pool_queue(task)`：从全局 `pool_work_queue` 尝试弹出外部线程提交的任务；`||` 短路求值保证按 ①→②→③ 命中即停。

**注意点**

> ⚠️ **避坑（原书清单 9.8 著名并发 BUG！）**：线程池构造函数**绝对不能**在同一个 `for` 循环里边 `queues.push_back(...)` 边 `threads.push_back(...)`！
> - 原因：早启动的工作线程会立刻读 `queues`，此时构造线程池的外部线程继续 `push_back` 可能触发 `vector` 扩容重分配，酿成数据竞争崩溃！
> - **正确做法**：拆成**两个 `for` 循环**——先建满全部 `queues`，再启动全部 `threads`！
>
> 💡 **工作窃取的代价与落地边界**：
> - **运行时代价**：空池时多线程循环扫队列、试锁加 `yield()` 仍有空转与锁探测开销；跨核偷走任务后，任务数据也需从原核缓存迁移到窃贼核。
> - **调用方耦合代价**：
>   - 任务可能被任意线程偷走且本线程按 LIFO 执行，用户代码**不能依赖线程亲和性（如跨任务共享 `thread_local`）或严格 FIFO 顺序**。
>   - 父子依赖任务仍需调用方配合 `run_pending_task()` 防死锁（见 [知识点4](#id4)）。
> - **阻塞型任务局限**：若任务常阻塞在 I/O 或锁上，固定线程数仍会让 CPU 闲置，生产级线程池还需支持**动态扩缩容**（Williams §9.1.5 尾注）。

---

<a id="id7"></a>
## ✅ 知识点7: 协作式线程中断：为什么不能强杀线程，以及 interruptible\_thread 安全退出链路

前面六节讲透了怎么用线程池管好任务；现在看另一大需求——一个后台线程要跑很久（比如扫描磁盘），用户点“取消”或程序要退出，为什么 C++ 不直接提供 `t.kill()` 一刀干掉它，而是必须搭一套“协作式中断”？

**理论**

- **一句话结论**：强杀线程会跳过**栈回溯（stack unwinding，异常逐层退出栈帧时自动逆序调用局部对象析构函数的清理机制）**，把锁永远锁死、资源泄露并破坏共享数据。
  - 因此 C++ 坚持**协作式中断（cooperative interruption）**：外部只举停止旗，目标线程在安全断点自查并抛专用异常优雅收尾。
- **为什么 C++11 坚决不提供强杀线程 API？（Williams §9.2，Meyers Item 37）**
  - 一刀强杀会让线程在任意指令处戛然而止，**所有局部对象的析构函数都不执行**，直接酿成三重灾难：
    1. 正持有的 `std::mutex` 永远不解锁 → 其他线程瞬间永久死锁；
    2. 局部文件句柄、堆内存全部泄露；
    3. 改到一半的共享数据处于半成品状态（如链表指针改到一半断链、账户扣款后未入账），**数据不变量彻底破坏**！
  - Meyers Item 37 同样明确指出 C++11 无内置可中断线程，须靠协作信号让后台线程提前返回，并直接指向 Williams §9.2。
- **先认清协作式中断的 3 个核心角色（Williams §9.2.1–§9.2.2）**
  - **`interrupt_flag`**：中断标志类，最简版封装一个 `std::atomic<bool>`，对外提供 `set()`（置位）与 `is_set()`（读取）。
  - **`interruptible_thread`**：可中断线程包装类，内部用 `std::thread` 跑任务 `f`、存新线程标志指针 `flag`，对外提供 `interrupt()`（**叫停开关**：不强杀，只通过 `flag->set()` 把目标线程的中断标志置 `true`）与 `join()`。
  - **`interruption_point()`**：自查断点函数，由业务代码在安全位置手动调用；一旦查到标志已置位就抛专用异常 `thread_interrupted`。
- **三步协作链路与反直觉设计拆解（Williams §9.2.1–§9.2.2、§9.2.6，清单 9.9）**
  1. **为什么不把 `atomic<bool>` 直接放 `interruptible_thread` 成员里，非要 `thread_local`？**
     - 若放成对象成员，深达 5 层的业务调用链每层都得额外把标志指针作为参数一路透传，极度污染接口。
     - 改为 **`thread_local interrupt_flag this_thread_interrupt_flag;`**，每个线程独享一份，任何调用深度都能无参直调 `interruption_point()` 自查！
  2. **怎么把新后台线程里的 `thread_local` 地址传回外部线程？（`std::promise` 启动握手）**
     - **直觉难题**：外部线程（如主线程）调 `interrupt()` 必须握住新后台线程那份 `this_thread_interrupt_flag` 的地址，可线程启动前这个地址根本不存在！
     - **解法**：构造函数建局部 `std::promise<interrupt_flag*> p`，新后台线程先 `p.set_value(&this_thread_interrupt_flag)` 再跑 `f()`。
       - 外部线程在构造函数末尾 `flag = p.get_future().get()` 等拿稳地址再返回（见 [17.4 知识点5](./note_17_4_asynchronous_tasks_and_futures.md#id5)）。
     - **按引用捕获局部 `&p` 会悬空吗？** 不会！构造函数必等新线程做完 `set_value`、`get()` 返回后才退出，此后新线程不再碰 `p`。
  3. **为什么靠抛 `thread_interrupted` 退出而非 `return`，又为何必须顶层 `catch`？**
     - `return` 只能退一层，深层嵌套每层都得手写 `if (cancelled) return;`，漏一层就收不回来；抛专用异常能借**栈回溯**一键穿透任意多层，沿途自动解锁并析构全部 RAII 资源！
     - **致命防线（Williams §9.2.6）**：任何未捕获异常逃出 `std::thread` 入口函数，都会触发 **`std::terminate()`** 杀掉整个进程（见 [17.1 知识点6](./note_17_1_thread_management.md#id6)）。
     - 因此入口 lambda 必须包一层 `try { f(); } catch (thread_interrupted const&) {}` 安静吞掉中断异常，让线程体面结束。
     - 业务代码也可在中间层 `catch (thread_interrupted&)` 做专项清理；若要“放弃当前子任务后继续跑下一项”（Williams §9.2.6），须同步清零中断标志，否则下次碰到断点会立刻再次抛异常。
- **同时关停多个后台线程的提速技巧（Williams §9.2.7，清单 9.13）**
  - 前面讲的是单个线程怎么安全停工——收到 `interrupt()` 后不会瞬间消失，还得跑到断点抛 `thread_interrupted` 并做完资源清理（假设每个线程收尾要花 **2 秒**）。当程序退出要同时关 **4 个**这样的后台线程时：
  - ❌ **写在一个循环里（关一个、等一个）**：叫停 1 号后直接 `join()` 干等 2 秒，这时 2/3/4 号根本不知道要下班还在傻干活 → 4 个线程排队收尾，**总耗时 2 + 2 + 2 + 2 = 8 秒**。
  - ✅ **拆成两个循环（先全员喊下班，再逐个等收工）**：4 个线程**同时**跑向断点并发清理，**总耗时只要 2 秒**：
    ```cpp
    for (auto& t : threads) t.interrupt(); // 瞬间通知 4 个线程同时开始收尾
    for (auto& t : threads) t.join();      // 4 个线程并发清理，一起收工
    ```

**示例/实践**

协作式线程中断的完整握手与安全退出时序：

```mermaid
sequenceDiagram
    participant M as 外部线程（如主线程）
    participant W as 新后台线程
    M->>W: 构造时建 promise p 并启动线程
    W->>M: p.set_value(&this_thread_interrupt_flag)
    M->>M: flag = p.get_future().get() 拿稳地址
    M->>W: 运行中调用 interrupt() -> flag->set()
    W->>W: 跑到 interruption_point() 抛 thread_interrupted
    W->>W: 栈回溯自动解锁与析构局部 RAII 资源
    W->>W: 顶层 catch(thread_interrupted const&) 安静退出
```

`interrupt_flag`、`interruption_point()` 与 `interruptible_thread` 核心实现（由 Williams 清单 9.9 与 §9.2.2/§9.2.6 整合）：

```cpp
struct thread_interrupted : std::exception {};

class interrupt_flag {
    std::atomic<bool> flag;
public:
    interrupt_flag() : flag(false) {}
    void set() { flag.store(true, std::memory_order_relaxed); }
    bool is_set() const { return flag.load(std::memory_order_relaxed); }
};
thread_local interrupt_flag this_thread_interrupt_flag;

void interruption_point() {
    if (this_thread_interrupt_flag.is_set()) throw thread_interrupted();
}

class interruptible_thread {
    std::thread internal_thread;
    interrupt_flag* flag;
public:
    template<typename FunctionType>
    explicit interruptible_thread(FunctionType f) : flag(nullptr) {
        std::promise<interrupt_flag*> p;
        internal_thread = std::thread([f, &p] {
            p.set_value(&this_thread_interrupt_flag);
            try { f(); } catch (thread_interrupted const&) {}
        });
        flag = p.get_future().get();
    }
    void join() { internal_thread.join(); }  // 省略 detach()/joinable() 等转发接口
    void interrupt() { if (flag) flag->set(); }
};
```

- **成员与符号说明**：
  - `thread_interrupted`：继承自 `std::exception` 的轻量空异常，专用于触发栈回溯并区分业务异常。
  - `interrupt_flag` / `this_thread_interrupt_flag`：封装 `atomic<bool>` 的标志类（`relaxed` 读写）及每线程独享的 `thread_local` 实例。
  - `internal_thread` / `flag` / `p`：底层 `std::thread`、指向新线程标志的指针，及构造内回传地址的局部 `promise`。
  - `FunctionType` / `f`：用户传入的后台无参可调用对象；业务循环在安全位置插一行 `interruption_point();` 即可响应中断。
- **关键执行细节拆解**：
  - `try { f(); } catch (thread_interrupted const&) {}`：只吞主动中断；若 `f()` 抛其他未捕获异常，仍触发 `std::terminate()` 暴露 Bug。

**注意点**

> ⚠️ **悬空指针隐患（Williams §9.2.1）**：
> - **线程自然结束**：后台线程一旦退出，它的 `thread_local` 就会随之销毁，外部线程手里的 `flag` 立刻变成悬空指针。
> - **线程被 `detach()`**：`detach()` **不会**立刻销毁线程或 `thread_local`，但线程从此脱离掌控在后台自行运行，外部无法知道它何时跑完退出、销毁 `thread_local`，若继续保留 `flag` 指针随时会踩到悬空内存。
> - 因此单靠“只在 `join()` 前调 `interrupt()`”仍有竞态（线程可能在 `join()` 前就已自然结束）；工程落地必须在**线程退出前**以及 **`detach()` 时**，都在同步保护下把 `flag` 清空为 `nullptr`。
>
> 💡 **协作式中断的代价与落地边界**：
> - **运行时代价**：构造时 `promise/future` 握手会同步阻塞等待新线程就绪；断点密度需权衡（太密增加原子读开销，太疏导致响应迟缓）。
> - **调用方耦合代价**：
>   - **侵入式埋点**：业务循环必须手动插入 `interruption_point()`，漏埋或线程卡在无法改写的第三方库调用里就根本停不下来。
>   - **异常安全与禁吞异常**：业务代码须严守 RAII，且中间层切忌用裸 `catch (...) {}` 把 `thread_interrupted` 误吞掉。

---

<a id="id8"></a>
## ✅ 知识点8: 中断沉睡中的阻塞等待：条件变量的竞态缝隙与 condition\_variable\_any 根治方案

上一节的 `interruption_point()` 只有线程**正在运行**时才会执行到。可后台线程大多沉睡在 `cv.wait()` 里等新活——它压根醒不过来，怎么把睡死在条件变量里的线程安全叫醒并中断？

**理论**

- **一句话结论**：唤醒沉睡线程须让 `interrupt_flag` 记下它正等的条件变量并调 **`notify_all()`**。
  - 普通 `std::condition_variable` 存在“查标志到入睡间**错过通知**”的竞态缝隙，只能靠短超时轮询妥协；换 **`std::condition_variable_any` 配自定义锁**才能把缝隙彻底焊死。
- **先认清升级后的 `interrupt_flag` 零件与调用分工（Williams §9.2.3–§9.2.4）**
  - **登记指针**：在 `interrupt_flag` 中新增指向等待中条件变量的指针（`thread_cond` 或 `thread_cond_any`），未等待时为 `nullptr`。
  - **内部门闩锁 `set_clear_mutex`**：`interrupt_flag` 自带的 `std::mutex`，保护登记指针的读写，防通知方读到正在清空或已销毁的野指针。
  - **等待方入口 `interruptible_wait(cv, lk)`**：替代裸 `cv.wait(lk)`（`lk` 为调用方已锁好的业务互斥锁），完成 **登记 `&cv` → 睡眠等待 → 醒后清空指针** 并检查中断。
  - **中断方 `interrupt_flag::set()`**：外部调 `interrupt()` 时触发——先置 `flag = true`，再锁 `set_clear_mutex`，指针非空就 **`notify_all()`**。
  - **为什么必须 `notify_all()` 而非 `notify_one()`？** 同一个 `cv` 可能睡着多个线程，`notify_one()` 可能叫错队友让目标继续长睡。
    - 广播唤醒后，无关线程按谓词循环当成**虚假唤醒**继续睡即可（见 [17.3 知识点5](./note_17_3_condition_variables.md#id5)、[知识点7](./note_17_3_condition_variables.md#id7)）。
- **朴素实现的两大致命坑（Williams 清单 9.10）**
  1. **异常泄露野指针**：若 `cv.wait(lk)` 抛异常，后面的 `clear_condition_variable()`（清空登记指针）会被跳过。
     - `thread_cond` 残留野指针后，下次 `set()` 会对已销毁的 `cv` 调 `notify_all()`，直接触发未定义行为崩溃！
     - 解法：用 **RAII 守卫 `clear_cv_on_destruct`**，在其析构函数里自动调用 `clear_condition_variable()` 清零，异常栈回溯必然执行。
  2. **最隐蔽的竞态缝隙（错过中断通知）**：
     - 等待线程依次做：① 查 `interruption_point()`（`false`）→ ② 登记 `thread_cond = &cv` → **[致命缝隙]** → ③ 进 `cv.wait(lk)` 睡觉。
     - 若 `set()` 撞在 ①② 间（指针未登记，根本不发通知）或 ②③ 间（条件变量不保存历史通知，先发后睡直接丢），唤醒都会落空！
     - 等待线程随后踏进 `cv.wait(lk)`，**顶着 `flag == true` 永远睡死**！
     - **反问 1：进 `wait` 前再查一次 `interruption_point()` 行吗？** 不行！两行之间依然不原子，缝隙变窄但永远存在。
     - **反问 2：平时防条件变量丢通知靠同一把用户锁 `lk`，让 `set()` 也先锁 `lk` 再改标志行吗？** 绝对不行！中断线程既不知用户的加锁顺序（极易**死锁**），也不知用户互斥量的生命周期（可能访问已销毁的锁）。
- **两条真正可用的解法对照（Williams 清单 9.11–9.12，§9.2.5）**

| 方案 | 核心做法 | 优点 | 代价 / 适用边界 |
|---|---|---|---|
| **方案 A：`condition_variable` + 短超时（清单 9.11）** | 用 `set_clear_mutex` 防 `thread_cond` 读写竞态；在 `while (!is_set() && !pred())`（`pred` 为业务等待条件谓词）里改用 **`cv.wait_for(lk, 1ms)`** | 即使通知打空，最多等 1 个超时周期也能醒来发现中断；**同样是 `future::wait_for` 等无锁阻塞调用的通用兜底（§9.2.5）** | 周期性定时唤醒带来额外谓词检查与切换开销，且实际最短延时受 OS 时钟滴答精度限制（如 15ms） |
| **方案 B：`condition_variable_any` + `custom_lock`（清单 9.12，根治！）** | `condition_variable_any` 支持任意锁类型 → 自定义 `custom_lock` **同时协同内部 `set_clear_mutex` 与用户锁 `lk`**，持内部锁查完中断再进 `cv.wait(cl)` | **彻底焊死竞态缝隙！100% 零错过通知、零无效定时轮询** | 运行时略重（两把锁管理），且业务代码须全量改用 `condition_variable_any` + `interruptible_wait` |

- **拆透 `custom_lock` 为什么能把缝隙 100% 焊死？（协议 + 锁契约 + 两步铁证）**
  - **底层协议**：`std::condition_variable_any::wait(cl)` 接受任意提供 `lock()/unlock()` 的锁对象。
    - 它**先把线程安全挂入等待队列后**再自动调 `cl.unlock()`，唤醒返回前自动调 `cl.lock()`。
  - **锁所有权契约**：调用方进 `wait` 时**已持有用户锁 `lk`**，故 `custom_lock` 构造只补锁 `set_clear_mutex`。
    - 退出时 `~custom_lock()` 也**只解锁 `set_clear_mutex`**，把重锁好的 `lk` 完整还给调用方（严守 `cv.wait(lk)` 进出均持锁的契约）。
  - **两步铁证焊死缝隙**：
    1. `custom_lock` 构造锁住 `set_clear_mutex` 并登记 `thread_cond_any = &cv`，**仍持锁调 `interruption_point()`**。
    2. 此时外部 `set()` 只有两种可能：
       - **情况 1：`set()` 早一步拿过 `set_clear_mutex`** → 互斥锁同步保证它解锁前写的 `flag = true` 必可见 → 立刻抛异常不睡！
       - **情况 2：`set()` 后到** → 被挡在 `set_clear_mutex` 门外，直到 `cv.wait(cl)` 挂队并 `cl.unlock()` 放锁后才冲进来 `notify_all()`！
  - **唤醒重锁与异常收尾**：唤醒前 `cl.lock()` 用 **`std::lock(self->set_clear_mutex, lk)`** 防死锁重拿两锁（见 [17.2 知识点5](./note_17_2_sharing_data_between_threads.md#id5)）。
    - 无论正常返回还是抛异常，`~custom_lock()` 都会自动清零指针并解内部锁。

**示例/实践**

对比“朴素 `cv.wait` 竞态缝隙打空通知”与“`custom_lock` 持 `set_clear_mutex` 焊死缝隙”：

```mermaid
sequenceDiagram
    participant W as 等待线程
    participant I as 中断线程 set()
    Note over W,I: 朴素 cv.wait：存在竞态缝隙
    W->>W: 1. 查 flag==false，登记 thread_cond
    I->>W: 2. 缝隙内设 flag=true 并 notify_all（打空！）
    W->>W: 3. 进入 cv.wait(lk) 带着 flag=true 永久睡死
    Note over W,I: custom_lock + condition_variable_any：焊死缝隙
    W->>W: 1. 锁 set_clear_mutex，登记 thread_cond_any
    W->>W: 2. 持锁查 interruption_point() 为 false
    I->>I: 3. set() 设 flag=true，但被挡在 set_clear_mutex 门外
    W->>W: 4. cv.wait(cl) 挂入等待队列并 unlock 两把锁
    I->>W: 5. 拿到 set_clear_mutex 立刻 notify_all（精准唤醒！）
```

`interrupt_flag::set()`、`custom_lock` 与 `interruptible_wait` 核心实现（Williams 清单 9.12 简化，省方案 A 的 `thread_cond` 分支）：

```cpp
class interrupt_flag {
    std::atomic<bool> flag;
    std::condition_variable_any* thread_cond_any;
    std::mutex set_clear_mutex;
public:
    interrupt_flag() : flag(false), thread_cond_any(nullptr) {}
    bool is_set() const { return flag.load(std::memory_order_relaxed); }
    void set() {
        flag.store(true, std::memory_order_relaxed);
        std::lock_guard<std::mutex> lk(set_clear_mutex);
        if (thread_cond_any) thread_cond_any->notify_all();
    }
    template<typename Lockable>
    void wait(std::condition_variable_any& cv, Lockable& lk) {
        struct custom_lock {
            interrupt_flag* self;
            Lockable& lk;
            custom_lock(interrupt_flag* s, std::condition_variable_any& c, Lockable& l)
                : self(s), lk(l) {
                self->set_clear_mutex.lock();
                self->thread_cond_any = &c;
            }
            void unlock() { lk.unlock(); self->set_clear_mutex.unlock(); }
            void lock() { std::lock(self->set_clear_mutex, lk); }
            ~custom_lock() { self->thread_cond_any = nullptr; self->set_clear_mutex.unlock(); }
        };
        custom_lock cl(this, cv, lk);
        interruption_point();
        cv.wait(cl);
        interruption_point();
    }
};

template<typename Lockable>
void interruptible_wait(std::condition_variable_any& cv, Lockable& lk) {
    this_thread_interrupt_flag.wait(cv, lk);
}
```

- **成员与符号说明**：
  - `flag` / `thread_cond_any` / `set_clear_mutex`：中断标志位、登记中的条件变量指针、以及串行化 `set()` 与等待登记/清空的内部门闩锁。
  - `cv` / `Lockable` / `lk`（构造形参 `c` / `l`）：用户等待的 `condition_variable_any` 与任意已锁对象（如 `unique_lock<mutex>`）。
  - `self`（`s` 传入 `this`）与 `cl`：当前 `interrupt_flag` 指针，及捆绑 `lk` 与 `set_clear_mutex` 的联合锁对象。
  - `this_thread_interrupt_flag` / `interruption_point()`：复用 [知识点7](#id7) 的线程局部标志实例与断点检查函数。
- **关键执行细节拆解**：
  - `set()` 先 `store(true)` 再锁 `set_clear_mutex`：早到时借锁同步让 `interruption_point()` 必见 `true`；后到时必等 `cl.unlock()` 后才通知。
  - 末尾 `interruption_point()`：醒来即查中断；若抛 `thread_interrupted`，`~custom_lock()` 自动清零解内锁，并保持 `lk` 已锁还给调用方。

**注意点**

> ⚠️ **可中断等待的代价与落地边界**：
> - **运行时代价**：方案 A 短超时有周期性唤醒切换开销且受 OS 时钟滴答精度限制；方案 B 的 `condition_variable_any` 体积与内部同步略重，且每次等/醒需协同管理两把锁。
> - **调用方 / API 耦合代价**：
>   - 业务代码须放弃标准 `condition_variable` 与裸 `cv.wait(lk)`，全量改用 `condition_variable_any` + `interruptible_wait`（漏改仍睡死）。
>   - 仍须保留 `while (!pred())` 谓词循环防虚假唤醒——其他线程被中断触发的 `notify_all()` 同样会叫醒无关队友。
>   - 无法改写的第三方 `std::condition_variable` 或 `future::wait()` 等无锁阻塞接口，只能退回方案 A 短超时兜底。
>
> 💡 **如何中断 `std::future::wait()` 等无法接管内部锁的阻塞调用？（Williams §9.2.5）**
> - 只能退回方案 A 的短超时循环兜底（`uf` 为待等待的 `std::future<T>&`）：
>   ```cpp
>   template<typename T>
>   void interruptible_wait(std::future<T>& uf) {
>       while (!this_thread_interrupt_flag.is_set()) {
>           if (uf.wait_for(std::chrono::milliseconds(1)) == std::future_status::ready)
>               break;
>       }
>       interruption_point();
>   }
>   ```
> - 注意 `future::wait_for` **不接收锁参数**，只传时长；每次最多等 1 个超时周期（或 1 个 OS 时钟滴答）即可响应中断。

---

## 🔑 核心要点总结

1. **线程池基础防线**：成员严守 `done → work_queue → threads → joiner` 顺序防析构崩溃；构造启线程须 `try/catch` 置 `done = true` 防异常死等。
2. **返回 `future` 双路线**：`packaged_task` 不可拷贝，可用只移动 **`function_wrapper`**，或面试通用 **`shared_ptr` + 变参 `bind` + CV 睡眠关池**。
3. **打破线程池死锁**：固定池中父任务直调 `future.get()` 等子任务会饿死全部线程；改用 **`wait_for(0s)` + `run_pending_task()`** 下场帮跑。
4. **多核高并发演进**：全局队列易**缓存乒乓**；先用 **`thread_local` 本地队列**降竞争，再上**工作窃取**（头 LIFO 吃热缓存、尾 FIFO 偷大块、先建满队列再启线程）。
5. **协作式中断与唤醒阻塞**：严禁强杀线程；靠 `promise` 握手传标志 + 抛异常顶层接安全退出，靠 **`condition_variable_any` 联锁**焊死唤醒缝隙。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 线程池成员声明顺序有什么铁律？写反会怎样？ | **`done` → `work_queue` → `threads` → `joiner`**（线程与汇合守卫放最后）；析构逆序执行，写反会先毁队列再停线程导致悬空崩溃 |
| 线程池构造函数启线程抛异常为什么也要 `try/catch` 设 `done = true`？ | 构造抛异常时**析构函数不会运行**，但已构造的 `joiner` 仍会析构去 `join()`；不设 `done = true` 会死等已启动线程永远不退出 |
| 为什么不能直接把 `std::packaged_task` 放进 `std::function<void()>` 队列？怎么解决？ | `packaged_task` **只移动不可拷贝**，而 `std::function` 要求可拷贝构造；解法：① 自写基于 `unique_ptr<impl_base>` 的只移动 **`function_wrapper`**；② 用 **`shared_ptr<packaged_task>`** 包一层再被 lambda 捕获 |
| `submit()` 里 `get_future()` 和 `push(std::move(task))` 顺序能反吗？ | **不能！** `std::move(task)` 后对象已被掏空，再调 `get_future()` 直接抛异常 |
| 什么是线程池死锁？怎么解决？ | 池内任务向**同一个线程池**提交子任务并阻塞在 `future.get()`，所有工作线程全占满干等、无人消费队列子任务；解法：用 `wait_for(0s)` 轮询 + **`run_pending_task()`** 下场帮跑其他任务 |
| 单全局队列换成无锁队列就能解决多核扩展问题吗？ | **不能！** 虽无锁阻塞，但多核高频抢改同一队头/队尾仍会触发剧烈**缓存乒乓**；需给每线程配本地队列 |
| 为什么工作窃取要“自己队头 LIFO、别人队尾 FIFO 偷”？ | ① 自己弹最新任务吃透 **L1/L2 热缓存**且降活跃任务数；② **头尾分离**降低与窃贼冲突；③ 队尾是最早压入的**大块任务**，偷一次够干很久；④ 环状偏移 `(my_index+i+1)%N` 防止全冲向 0 号队列 |
| 为什么 C++11 不提供强杀线程 API？协作式中断怎么做？ | 强杀跳过**栈回溯**，导致锁永不释放、资源泄露、数据破坏；协作式用 `thread_local interrupt_flag` + `promise` 握手传地址 + `interruption_point()` 抛 `thread_interrupted` 借栈回溯清理 + 线程入口顶层 `catch` 防 `std::terminate()` |
| 关闭多个可中断后台线程怎么更快？ | **先循环对全部线程调 `interrupt()`，再第二个循环全部 `join()`**，让各线程并发跑到断点同时清理 |
| 中断条件变量等待为什么必须 `notify_all()`？普通 `cv` 为什么会有竞态缝隙？ | 同一个 `cv` 可能睡着多个线程，`notify_one()` 可能叫错人；普通 `cv` 在“查中断标志”和“进 `wait()` 睡眠”之间无法原子加锁，通知可能打空导致永久睡死 |
| 怎么解决条件变量中断的错过通知缝隙？ | ① `std::condition_variable` 妥协用 **`wait_for(1ms)` 短超时循环**（`future` 等阻塞调用同法兜底）；② 换 **`std::condition_variable_any` + `custom_lock`**，持内部 `set_clear_mutex` 查中断，等进入 `wait` 后才释放，彻底焊死缝隙 |

**记忆口诀**：成员声明守卫压轴，构造异常先置停旗；`packaged_task` 只移不拷，擦除包装或套共享；父等子活防饿死，边等边跑救场忙；本地无锁去乒乓，头热自取尾偷大块；强杀毁栈绝不可，握手抛异顶层接；叫醒沉睡广播全，`cv_any` 联锁焊死缝。

<!-- License for the accompanying book code excerpts by Anthony Williams.
Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization
obtaining a copy of the software and accompanying documentation covered by
this license (the "Software") to use, reproduce, display, distribute,
execute, and transmit the Software, and to prepare derivative works of
the Software, and to permit third-parties to whom the Software is furnished to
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
