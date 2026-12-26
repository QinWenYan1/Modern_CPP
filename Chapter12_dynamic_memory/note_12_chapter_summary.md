# **C++ 动态内存管理 | 章节知识表**

> 根据《C++ Primer》动态内存章节内容整理，并纳入 12.1 新增的原始指针知识点；详细说明与来源见 [12.1 动态内存与智能指针](./note_12_1_dynamic_memory_and_smart_pointers.md)。

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)

---

| 类别 | 概念 | 定义 | 关键点 |
| :--- | :--- | :--- | :--- |
| **🔗 原始指针基础** | **[原始指针 (Raw Pointer)](./note_12_1_dynamic_memory_and_smart_pointers.md#id1)** | 用于间接访问对象或调用函数的内置指针。 | • 指针自身与所指对象不同 <br>• 不自动管理所指对象生命周期 |
| | **[指针大小](./note_12_1_dynamic_memory_and_smart_pointers.md#id1)** | `sizeof(p)` 返回指针类型的大小。 | • 与 `sizeof(*p)` 查询目标类型大小区分 <br>• 大小依赖实现，不能统一认定为 8 字节 |
| | **[指向常量的指针 (Pointer to const)](./note_12_1_dynamic_memory_and_smart_pointers.md#id2)** | `const T*` 限制通过指针修改对象。 | • 可指向非常量对象 <br>• 与限制指针自身变化的 `T* const` 区分 |
| | **[函数指针 (Function Pointer)](./note_12_1_dynamic_memory_and_smart_pointers.md#id3)** | 指定函数并支持间接调用。 | • 声明：`R (*f)(Args...)` <br>• 调用：`f(args...)` |
| | **[成员指针 (Pointer to Member)](./note_12_1_dynamic_memory_and_smart_pointers.md#id4)** | 指定类的非静态数据成员或普通非静态成员函数。 | • 使用时结合对象：`.*` / `->*` <br>• 与指向具体成员对象的普通指针区分 |
| | **[this 指针](./note_12_1_dynamic_memory_and_smart_pointers.md#id5)** | 在普通非静态成员函数中指向当前对象的指针表达式。 | • 普通非 const、非 volatile 成员函数中为 `C*`，对应 const 成员函数中为 `const C*` <br>• 不是 `C* const` 变量，静态成员函数没有 `this` |
| **🔧 内存管理基础** | **new** | 从**自由空间（堆）**分配内存的表达式。 | • 分配单个对象：`new T` <br>• 分配数组：`new T[n]` <br>• 默认**默认初始化**，可提供初始化器 |
| | **delete** | 释放由`new`分配的内存。 | • 释放单个对象：`delete p` <br>• 释放数组：`delete [] p` <br>• `p`可以为空或必须指向`new`分配的内存 |
| | **自由空间 (Free Store) / 堆 (Heap)** | 程序用于保存**动态分配对象**的内存池。 | • 动态分配的对象在其中生存，直到被显式删除或程序终止。 |
| | **动态分配对象 (Dynamically Allocated Object)** | 在自由空间上分配的对象。 | • 生命周期由其分配方式控制，而非作用域。 |
| **🛡️ 智能指针核心** | **智能指针 (Smart Pointer)** | 行为类似指针，但能自动管理所指向内存生命周期的库类型。 | • 核心目的：**自动释放内存**，避免内存泄漏和悬垂指针。 <br>• 现代C++程序应优先使用。 |
| | **shared_ptr** | 提供**共享所有权**的智能指针。 | • **引用计数**跟踪有多少`shared_ptr`指向同一对象。 <br>• 当最后一个指向对象的`shared_ptr`被销毁时，对象被自动删除。 |
| | **unique_ptr** | 提供**独占所有权**的智能指针。 | • 同一时间只能有一个`unique_ptr`指向特定对象。 <br>• **不能直接拷贝或赋值**（可通过`move`转移所有权）。 <br>• 指向对象销毁时，`unique_ptr`自动删除它。 |
| | **weak_ptr** | 指向由`shared_ptr`管理的对象的**弱引用**智能指针。 | • **不控制对象生命周期**，不增加引用计数。 <br>• 用于解决`shared_ptr`可能产生的循环引用问题。 |
| | **引用计数 (Reference Count)** | 追踪共享同一对象的用户数量的计数器。 | • `shared_ptr`使用它来决定何时可以安全删除内存。 |
| | **删除器 (Deleter)** | 传递给智能指针的函数，用于替代`delete`来销毁其绑定的对象。 | • 允许自定义对象释放逻辑（如关闭文件、释放特定资源）。 |
| **⚙️ 相关机制与概念** | **allocator** | 一个库类，用于分配**未构造的原始内存块**。 | • 提供比`new/delete`更底层、更灵活的内存控制，常与容器和算法配合使用。 |
| | **[野指针 (Wild Pointer)](./note_12_1_dynamic_memory_and_smart_pointers.md#id19)** | 本处指没有确定的有效指向的指针，典型情况是未初始化的普通局部指针。 | • 使用前初始化 <br>• 不能先读取未初始化的指针来判断是否为空 |
| | **[悬空／悬挂／悬垂指针 (Dangling Pointer)](./note_12_1_dynamic_memory_and_smart_pointers.md#id19)** | 原先所指对象的生命周期已经结束的指针。 | • 动态内存释放或局部对象离开作用域均可造成 <br>• 非空不代表有效，置空只影响当前指针 |
| | **[空指针 (Null Pointer)](./note_12_1_dynamic_memory_and_smart_pointers.md#id19)** | 具有确定的空值，不指向对象或函数。 | • 可用 `nullptr` 初始化 <br>• 与未初始化指针不同，不能用于访问对象 |
| | **析构函数 (Destructor)** | 当对象离开作用域或被`delete`时，用于清理对象的特殊成员函数。 | • 智能指针在释放内存时会调用其所管理对象的析构函数。 |
| | **placement new** | 一种接受额外参数的`new`形式。 | • 例如：`new (nothrow) int`，指示`new`在分配失败时不抛出异常。 |

---
### **使用说明**
1.  **快速自查**：按类别查找相关概念及其精确定义。
2.  **对比记忆**：对比`new/delete`与`allocator`、三种智能指针之间的核心差异。
3.  **要点复习**：关注“关键点”列，快速回顾每个概念的核心特性和注意事项。

**来源章节**：C++ 动态内存管理基础（涵盖原始指针、成员指针、原始内存操作与智能指针）。

---

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)
