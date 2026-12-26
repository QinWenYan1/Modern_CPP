# 📘 17.4 异步任务与结果传递 (Asynchronous Tasks and Futures)

> 主线程把工作交出去，继续做别的事，需要答案时再来取。本节用 C++11 的 `<future>` 讲清三个问题：谁执行任务，谁交付值或异常，谁在等什么。

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)

---

## 🧠 核心概念总览

1. [*知识点1: 用 future 接收一次任务的结果*](#id1)
2. [*知识点2: async 提交函数，执行策略决定函数何时运行*](#id2)
3. [*知识点3: wait 等就绪，get 取结果，限时等待还要识别延迟任务*](#id3)
4. [*知识点4: 用 packaged_task 把任务交给指定线程，提交者用 future 取回结果*](#id4)
5. [*知识点5: 用 promise 写入结果，用 future 取回结果*](#id5)
6. [*知识点6: 计算失败也能交付，调用者在 get 处收到异常*](#id6)
7. [*知识点7: 多个线程读取同一结果时，各持一份 shared_future 副本*](#id7)
8. [*知识点8: 最后一个 future 析构时，可能要等 async 启动的线程结束*](#id8)
9. [*知识点9: 只需通知一次完成时，用 `promise<void>` 和 `future<void>`*](#id9)

---

<a id="id1"></a>
## ✅ 知识点1: 用 future 接收一次任务的结果

17.3 里，生产者把任务放进队列，消费者醒来取走任务。现在消费者算完了，主线程还想拿到那个数。`join()` 可以等线程结束，条件变量可以通知主线程来检查状态。那这个数放在哪里？如果计算失败，主线程又从哪里知道？

**理论**

- **一次任务的值或异常可以存入共享状态（shared state），调用者先拿到关联它的 `std::future<T>`，需要结果时再调用 `get()`。** 
- 例如 `future<int>` 表示将来要取一个整数。任务还在算时，主线程可以先做其他工作。等到 `get()` 需要这个数时，如果结果还没准备好，就得等。

```mermaid
flowchart LR
    W["执行计算的一方"] -->|交付值或异常| S["共享状态"]
    S -->|就绪后通过 get 读取| A["持有 future 的调用者"]
```

**示例/实践**

下面的计算函数返回一个整数。主线程提交计算、做自己的事，最后才打印答案。

```cpp
#include <future>
#include <iostream>

int find_the_answer_to_ltuae();
void do_other_stuff();
int main()
{
    std::future<int> the_answer=std::async(find_the_answer_to_ltuae);
    do_other_stuff();
    std::cout<<"The answer is "<<the_answer.get()<<std::endl;
}
```

第一行拿到 `the_answer` 时，主线程已经有了日后取结果的途径。它可以先做 `do_other_stuff()`，直到打印答案这一行才需要那个整数。计算有没有和这段工作同时进行，取决于提交时的执行策略。

**`std::future` vs `std::optional` 区别**
- `std::optional<Value>`：查询已经结束，找到就返回 `Value`，没找到就返回 `std::nullopt`。
- `std::future<Value>`：调用者先拿到一个 `future`。调用 `.get()` 时，如果结果还没准备好就等待，准备好后取出值；如果任务抛了异常，`.get()` 会把异常抛出来

**注意点**

> 📋 旧笔记把 `future` 译作“期物”，中文版书中也称“期望”。阅读代码时，可以直接把它理解成“我稍后凭它取得这一次结果”。

---

<a id="id2"></a>
## ✅ 知识点2: async 提交函数，执行策略决定函数何时运行

主线程已经拿到了 `future`。这是否说明计算已经在另一条线程上运行？如果主线程一直忙自己的事，从未索取结果，那个函数还会执行吗？

**理论**

- **`std::async` 同时提交函数并返回它的 `future`。执行策略（launch policy）决定谁来运行这个函数。**

    | 提交方式 | 函数在哪里、何时执行 |
    |---|---|
    | `std::launch::async` | 成功提交后，函数在另一条线程上执行，调用者可与它并发工作 |
    | `std::launch::deferred` | 提交时只把函数和参数存起来。之后，哪个线程先调用这个 `future` 的 `wait()` 或 `get()`，哪个线程就亲自运行这个函数。 |
    | 省略策略 | 允许库在上述两种方式中选择。调用者若要求在另一条线程上执行，就显式指定 `std::launch::async` |

**示例/实践**

沿用上一例，只把策略指定为延迟执行。

```cpp
auto answer = std::async(std::launch::deferred, find_the_answer_to_ltuae);
do_other_stuff();
int value = answer.get();
```

这次可以判断先后顺序：主线程先做完 `do_other_stuff()`，到 `get()` 这一行才亲自执行计算。如果这份延迟任务从未被触发，最后一个关联句柄也被销毁，函数就不会执行。

**注意点**

> ⚠️ `async` 是接口名。看见它就断言“程序一定新开了一条线程”，会误判默认策略和 `deferred` 的行为。

---

<a id="id3"></a>
## ✅ 知识点3: wait 等就绪，get 取结果，限时等待还要识别延迟任务

延迟任务可以由 `wait()` 或 `get()` 启动，那为什么有的代码先 `wait()` 再 `get()`，有的却直接 `get()`？如果主线程现在只愿意等一小会儿，又该用什么？

**理论**

- **愿意等到就绪、暂时不取值时，用 `wait()`。现在就要取结果，直接用 `get()`。** 
- 对同一个有效的 `std::future<int>`，区别如下。

    | 操作 | 回答的问题 | 调用后的结果 |
    |---|---|---|
    | `valid()` | 这个句柄还关联共享状态吗？ | 不等待。返回 `true` 时，任务仍可能没做完 |
    | `wait()` | 这次结果准备好了吗？ | 等到就绪，保留取值机会。状态里也可能存着异常 |
    | `get()` | 这次结果到底是什么？ | 等到就绪后返回整数或重新抛出已存的异常。这份普通 `future` 的取值机会随之用掉，不能再取第二次 |
    | `wait_for(d)` / `wait_until(t)` | 等一段时长 / 等到某个时刻，现在是什么状态？ | 返回等待状态，不取走结果，也不会启动尚未执行的延迟任务 |

**示例/实践**

下面检查 35 毫秒内能否拿到结果。只有在检查到结果已就绪的分支里，才调用 `get()`。

```cpp
std::future<int> f=std::async(some_task);
if(f.wait_for(std::chrono::milliseconds(35))==std::future_status::ready)
    do_something_with(f.get());
```

- **`ready`（就绪）**：可以取结果。若里面存着异常，取值时会抛出。
- **`timeout`（超时）**：这次等待到期。任务可以继续执行，调用者稍后仍可等待或取值。
- **`deferred`（延迟）**：这项延迟任务还没有启动。如果循环只检查“是不是 `ready`”，它可能始终等不到。要运行它，可以调用 `wait()` 或 `get()`。

**注意点**

> 💡 本例中，`f` 是 `std::async` 返回的 `std::future<int>` 对象。只想等结果就绪，可以调用 `f.wait()`，这就是旧稿把 `wait()` 称为“屏障”的意思。要取结果则直接调用 `f.get()`，它会等到结果就绪。`join()` 是 `std::thread` 的成员函数，本例没有可供调用者 `join()` 的线程对象。

---

<a id="id4"></a>
## ✅ 知识点4: 用 packaged_task 把任务交给指定线程，提交者用 future 取回结果

前面用 `std::async` 提交函数，主线程拿到一个 `future`，稍后就能取结果。现在程序里已经有一条专门从队列里领任务的线程。**如果想让这条已有的线程来执行函数，主线程还能提前拿到取结果的 `future` 吗？**

**理论**

**可以。主线程用 `std::packaged_task` 保存要做的工作，把取结果的 `future` 留给自己，再把任务交给另一条线程。哪条线程调用任务对象，函数就在哪条线程上运行。**

比如，`std::packaged_task<int()>` 中的 `int()` 是函数类型，表示“不需要参数，返回一个整数”。假设保存的函数是 `[]{ return 7; }`。创建任务时还没有算出这个整数。以后调用 `task()` 时，函数才运行，返回的 `7` 会被存入任务和 `future` 共用的那份状态。

**示例/实践**

**① 新建一条线程来执行任务**

```cpp
#include <iostream>
#include <future>
#include <thread>

int main() {
    // 将一个返回值为7的 lambda 表达式封装到 task 中
    // std::packaged_task 的模板参数为要封装函数的类型
    std::packaged_task<int()> task([](){return 7;});
    // 获得 task 的期物
    std::future<int> result = task.get_future(); // 在一个线程中执行 task
    std::thread(std::move(task)).detach();
    std::cout << "waiting...";
    result.wait(); // 在此设置屏障，阻塞到期物的完成
    // 输出执行结果
    std::cout << "done!" << std:: endl << "future result is "
              << result.get() << std::endl;
    return 0;
}
```

顺着这段代码看，主线程做了三件事：

1. **留下取结果的方式。** `result = task.get_future()` 让 `result` 关联这个任务的结果。执行到这里时，主线程还没创建新线程，lambda 也还没运行。
2. **把任务交出去。** `packaged_task` 可以移动、不能复制，所以这里用了 `<utility>` 里的 `std::move`。虽然这行没写 `task()`，但 `std::thread` 会在新线程里调用移进去的任务，lambda 就在那时返回 `7`。末尾的 `detach()` 解除了线程对象和执行线程的关联，主线程手里的 `result` 仍然有效。
3. **取回整数。** `result.wait()` 等到结果就绪，`result.get()` 取出 `7`。如果主线程现在就要打印答案，也可以直接调用 `get()`。

**② 同样的逻辑，我们可以搭建一个任务队列**

假设线程 B 已经在运行，它的工作就是从队列中取任务并执行。主线程 A 仍然先取得 `result`，这次把 `task` 移进队列就可以继续做别的事。**入队时函数还没执行。B 取出任务后，才会调用它。**

```mermaid
sequenceDiagram
    participant A as 主线程 A
    participant Q as 任务队列
    participant B as 工作线程 B
    participant S as 共享状态
    A->>A: result = task.get_future()
    A->>Q: 持锁把 task 移入队列，然后解锁
    B->>Q: 持锁取出任务，然后解锁
    B->>B: 调用取出的任务 task()，执行 lambda
    B->>S: 存入返回值 7
    A->>S: result.get()
    S-->>A: 取到 7
```

B 取完就释放队列锁，是因为任务已经在 B 自己手里了。即使函数要算很久，A 也能继续往队列里放任务。如果 A 比图中更早调用 `result.get()`，它会等 B 算完，拿到的仍然是这次任务的 `7`。

书里的界面更新就是这种用法：后台线程把“更新界面”打包入队，由界面线程取出并调用 `task()`。这个操作没有整数要返回，所以书中用的是 `packaged_task<void()>`，提交者可以通过配对的 `future` 得知更新何时完成。

**注意点**

> ⚠️ `result.get()` 只负责等并取回这份 `packaged_task` 的结果，不会替工作线程执行任务。如果主线程把任务留在自己手里就开始等待，同时又没有任何线程会调用它，程序就会停在这里。

---

<a id="id5"></a>
## ✅ 知识点5: 用 promise 写入结果，用 future 取回结果

上一点的 `packaged_task` 会自动保存函数的返回值。主线程可以先用 `join()` 等执行任务的线程结束，再从任务的 `future` 里取出这个值。那如果工作函数还要继续运行，却已经有一个结果可以交给主线程了，怎样让主线程提前拿到它？

**理论**

- **用 `promise`，工作线程可以在结果准备好的那一行调用 `set_value()`，把值交给主线程，然后继续工作。** 
- 主线程事先用这个 `promise` 的 `get_future()` 拿到配对的 `future`。两者共用一个存放结果的位置，叫**共享状态（shared state）**。
- 工作线程一旦填好，主线程的 `get()` 就能取到这个值。

**示例/实践**

同样是计算 `3 + 4`，先看沿用上一点的 `packaged_task` 时，主线程在 `main()` 里怎么取结果。

```cpp
std::packaged_task<int()> task([] { return 3 + 4; });
auto result = task.get_future();       // 主线程先留下取结果的 future
std::thread worker(std::move(task));
worker.join();                         // 等执行任务的线程结束
int sum = result.get();                // 取出任务已经保存的 7
```

- 也可以直接把普通的 lambda 交给 `std::thread`。
- 如果里面只写 `return 3 + 4;`，`std::thread` 会丢弃这个返回值，`join()` 本身也返回 `void`。
- 下面让这个 lambda 用 `sum_promise` 把同一个答案传给主线程。

```cpp
int main() {
    std::promise<int> sum_promise;
    std::future<int> sum_future = sum_promise.get_future();

    std::thread worker([&sum_promise] {
        sum_promise.set_value(3 + 4);  // 工作线程写入 7
    });

    int sum = sum_future.get();        // 主线程取出这个 7
    std::cout << sum << '\n';
    worker.join();
}
```

- 如果主线程先走到 `sum_future.get()`，它会在这一行等。
- 工作线程一调用 `sum_promise.set_value(3 + 4)`，主线程就能取到 `7`。如果工作线程先写好，`get()` 就直接返回 `7`。
- 最后的 `join()` 负责等工作线程退出，这时主线程已经打印了答案。


**`async`、`packaged_task` 和 `promise` 对照表**

| 结果从哪里来 | 谁决定何时执行或交付 | 调用者怎样取 |
|---|---|---|
| `async` 提交的函数 | 执行策略决定函数的执行方式，只能由函数返回后自动交付 | 从 `async` 返回的 `future` 取 |
| `packaged_task` 打包的函数 | 程序安排谁调用任务，只能由函数返回后自动交付 | 提前用 `task.get_future()` 取得接收端 |
| `promise` 交付的值 | 程序安排谁调用任务，手动设定`set_value()`决定交付结果 | 提前用 `p.get_future()` 取得接收端 |

**注意点**

> 💡 发包线程要连续处理很多个包。如果用一个 `packaged_task` 包装整个发包循环，它会在循环返回时才保存结果。给每个包配一个 `promise`，线程就可以在第一个包本地发送完成时对它调用 `set_value(true)`，随后继续发第二个包。此时等待第一个包的主线程就能读到 `true`。要确认对端收到，还需要对端回复。

> ⚠️ 同一个 `promise` 只能成功调用一次 `get_future()`，也只能成功填入一次结果。下一次计算要单独传回结果，就为它创建新的一对。

---

<a id="id6"></a>
## ✅ 知识点6: 计算失败也能交付，调用者在 get 处收到异常

上一点的工作线程算出了 `7`，主线程用 `get()` 读到了结果。如果换成一次可能抛出异常的计算，工作线程还没算出值就遇到了错误，怎样把这个错误也传给正在等结果的主线程？

**理论**

- **共享状态可以保存一个值，也可以保存一个异常。两种情况都算就绪。** 
- 调用者等到的是“这次已经有结果了”，至于成功还是失败，由 `get()` 告诉它。

**示例/实践**

假设 `square_root` 遇到负数会抛出 `std::out_of_range`。下面两行里，调用者会在哪一行收到这个函数抛出的异常？

```cpp
std::future<double> f=std::async(square_root,-1);
double y=f.get();
```

- 是第二行，任务函数抛出的异常由 `async` 保存，调用者可在 `f.get()` 外用 `try/catch` 处理。
- 对于 `packaged_task`，调用任务时，包装器也会自动保存被包装函数抛出的异常。

换成手动交付的 `promise`，则要由负责计算的一方捕获异常并填入状态：

```cpp
extern std::promise<double> some_promise;
try
{
    some_promise.set_value(calculate_value());
}
catch(...)
{
    some_promise.set_exception(std::current_exception());
}
```

- `std::current_exception()` 取出当前正在处理的异常。
- 接收方的 `get()` 会重新抛出它。单独调用 `wait()` 可以等到异常已经存好，但不会替调用者取出并抛出这份异常。

**注意点**

> ⚠️ 如果负责给结果的 `promise` 已经销毁了，却一直没给结果，关联状态会就绪，并记录错误 `broken_promise`。接收方的 `get()` 抛出带这个错误码的 `std::future_error`。同样的问题也可能发生在尚未调用的 `packaged_task` 被销毁时。

---

<a id="id7"></a>
## ✅ 知识点7: 多个线程读取同一结果时，各持一份 shared_future 副本

现在，一个调用者可以在 `get()` 处收到结果或异常。但普通 `future` 只有一次取值机会。如果计算只做一遍，两个线程却都需要同一个答案，该把什么交给它们？

**理论**

- **用 `share()` 把接收权交给可复制的 `std::shared_future<T>`，再让每个线程持有一份副本。** 
- 副本关联同一份共享状态，哪位读者先取都不消耗其他读者的机会。

**示例/实践**

```cpp
std::promise<int> result;
auto only_reader = result.get_future();
auto reader_a = only_reader.share();
auto reader_b = reader_a;

result.set_value(7);
int a = reader_a.get();
int b = reader_b.get();
```

- `share()` 后，`only_reader.valid()` 为 `false`。
- 上例把两位读者的调用写在一起。实际放到两个线程中时，可以把 `reader_a`、`reader_b` 分别按值交给各自的线程。
- 它们读到的都是 `7`，同一个副本也可以再次调用 `get()`。

```mermaid
flowchart LR
    P["promise 交付一次 7"] --> S["一份已就绪的共享状态"]
    S -->|get| A["线程 A 持有的 shared_future 副本"]
    S -->|get| B["线程 B 持有的 shared_future 副本"]
```

**注意点**

> 📋 **`shared_future<T>::get()` 使用注意（针对普通值类型 `T`）：**
>* **返回常引用**：`get()` 返回共享状态中结果的 `const T&`。上例用 `int` 接收会触发拷贝，各线程拿到的是独立副本。
>* **防悬空引用**：若直接保留返回的引用，使用期间必须确保共享状态存活（至少有一个 `shared_future` 对象未销毁）。
>* **指针数据仍需同步**：`const` 只限制顶层修改；若结果包含指向可变数据的指针，多线程并发修改其指向的数据时仍需手动同步。

---

<a id="id8"></a>
## ✅ 知识点8: 最后一个 future 析构时，可能要等 async 启动的线程结束
 
即使没有调用 `wait()` 或 `get()`，当最后一个持有结果的读者离开作用域时，后台任务是继续独立运行，还是会卡住当前线程直到它结束？

**理论**

* **析构是否阻塞，取决于共享状态的来源、实际执行策略，以及当前释放的是不是最后一个句柄。**
* 只有以下三个条件**同时成立**，析构时才会阻塞等待：
    1. 共享状态由 `std::async` 创建。
    2. 任务实际以 `std::launch::async` 策略执行（显式指定，或由默认策略选中均算）。
    3. 正在析构的是**最后一个**关联该状态的 `future` 句柄（若仍有其他 `shared_future` 副本存活，则不触发）。
* 满足上述条件时，若后台线程尚未结束，释放最后一个句柄会阻塞当前线程直至其完成；若后台线程已结束，则直接通过，不会等待。
* 其他情况下离开作用域时不会阻塞，主线程直接往下走，future 正常析构。
    * 后台线程会继续独立跑完任务；等它算完把结果写进共享状态时，发现已经没有 future 关心结果了，共享状态随之销毁



**示例/实践**

```cpp
{
    auto last = std::async(std::launch::async, write_report);
    update_status();
} // last 在此析构：满足全部 3 个条件，若 write_report 未跑完，会阻塞在这里等它结束
show_finished();
```
- 假设 `update_status()` 先做完，`write_report()` 还在运行。这里没有其他句柄，走到右大括号时要等写报告的线程结束，才会往下调用 `show_finished()`。如果把任务换成 `deferred`，而代码从未触发它，离开作用域时也不会为了析构而执行 `write_report()`。

**注意点**

> 🔄 回看[知识点4](#id4)：那里的 `result` 从 `packaged_task` 取得，执行线程由程序自己创建。销毁这个 `future` 不会帮你等待那条线程结束。`promise` 交出的 `future` 也没有上述 `async` 析构等待规则。

---

<a id="id9"></a>
## ✅ 知识点9: 只需通知一次完成时，用 `promise<void>` 和 `future<void>`

前面的 `promise<T>` 和 `future<T>` 都是用来“传一个结果值”的。但有些时候，主线程并不需要从工作线程拿回某个返回值，也不必等到工作线程彻底退出，只是想等一个**一次性的“准备好了”信号**。

**理论**

- **用 `std::promise<void>` 和 `std::future<void>` 传递一次性完成信号**：模板参数填 `void`，表示共享状态里不存放具体数据，只记录“事件是否已经发生”。
    - **发信号（通知方）**：调用无参数的 `set_value()`，把共享状态置为就绪；若初始化失败，同样可以调用 `set_exception(...)` 传递异常。
    - **等信号（接收方）**：调用 `get()` 或 `wait()` 阻塞等待。对方调用 `set_value()` 后，`get()` 返回 `void` 并继续往下执行；若存的是异常，`get()` 会把异常重新抛出。
- **不会丢失通知，也无需手写互斥量与循环检查**：即使通知方先调用了 `set_value()`，共享状态也会一直保持就绪；接收方之后再调用 `get()` 会直接通过，不会死等。
- **一对多通知**：如果有多个线程都在等这同一个完成信号，可先对接收端调用 `share()` 得到 `std::shared_future<void>`，再给每个等待线程各发一份副本。

**示例/实践**

假设工作线程在进入主循环前，先负责初始化服务配置（这里简化为写入 `port`），初始化完毕就立刻通知主线程放行；主线程只需收到“配置已就绪”这个信号，不需要等 `worker` 线程退出，也不通过 `future` 单独传回数据：

```cpp
int port = 0;
std::promise<void> initialized;
auto ready = initialized.get_future();

std::thread worker([&] {
    port = 8080;               // 1. 先完成共享配置的写入
    initialized.set_value();   // 2. 发出“已就绪”信号（不传值，只通知）
    // 之后 worker 还可以继续做其他后台工作
});

ready.get();                   // 3. 阻塞直到收到完成信号（若提前发完则直接通过）
std::cout << port << '\n';     // 4. 此时可以安全读取 port
worker.join();                 // 5. 最后负责回收线程
```

- 工作线程在 `set_value()` 之前完成写入，主线程在 `get()` 返回之后再读取，这次信号交付就在两者之间建立了先后同步关系。
- 末尾的 `worker.join()` 只负责等线程结束并回收资源，和前面“等配置就绪”是两件事。

**注意点**

> 💡 **什么时候用 `future<void>`，什么时候用条件变量？**
> - **一次性事件**（如初始化完成、发令启动）：状态只会从“未完成”变成“已完成”一次，用 `promise<void>` / `future<void>` 最干净——无需配合 `mutex`，没有虚假唤醒，也不怕通知先到。
> - **反复发生的事件**（如 17.3 的任务队列反复在“空”和“非空”之间切换）：`promise` 只能 `set_value()` 一次，无法重复通知，此时应使用条件变量配合共享状态。

---

## 🔑 核心要点总结

1. 提交任务、执行函数、接收结果是三件事。`async` 安排执行，`packaged_task` 让程序决定谁来执行，`promise` 让掌握结果的代码决定何时交付。
2. `future` 把一次值或异常交给调用者。`wait()` 等就绪，`get()` 取结果，`valid()` 检查句柄是否还关联状态。
3. 一份结果要供多位读者使用，就在普通 `future` 被消费前取得 `shared_future`，给每个读者一份副本。
4. 需要主动等待时写清楚等什么。只有实际异步执行的 `async` 任务具有上述最后句柄析构等待规则。`future<void>` 则可以明确表达一次性完成通知。

## 📌 考试速记版

| 常见提问 | 回答要点 |
|---|---|
| 默认调用 `async` 就一定并发吗？ | 默认允许异步或延迟。要求另一条线程执行时，显式指定 `launch::async` |
| 为什么一直用 `wait_for` 等 `ready` 可能等不来？ | 如果状态是 `deferred`，限时检查不会启动函数，可用 `wait()` 或 `get()` 触发执行 |
| 普通 `future` 必须先 `wait()` 再 `get()` 吗？ | 可以直接 `get()`。它自行等待，然后取值或抛出任务异常 |
| 构造了 `packaged_task`，结果为什么还没有？ | 还要有人调用任务对象。构造任务、取得接收端和启动线程分别是不同操作 |
| 交付者销毁前没有填写结果，会怎样？ | 未兑现的 `promise` 留下 `broken_promise`，等待者可在 `get()` 处收到错误 |
| 多个线程要读同一结果，该复制什么？ | 复制 `shared_future`。若只关心完成信号，同一做法也适用于 `shared_future<void>` |
| 离开作用域会等线程吗？ | 查看状态是否来自 `async`、任务是否实际异步执行，以及是否正在释放最后一个关联句柄 |

**记忆口诀**：等就绪用 wait，取结果用 get。一次交付，多人读就先 share。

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
