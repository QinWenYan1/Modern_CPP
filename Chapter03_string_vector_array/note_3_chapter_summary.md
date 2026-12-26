# 📘 Chapter Summary & Defined Terms 术语总览（完整收录版）

> 基于《C++ Primer》第五版 Chapter 3。覆盖本章提到的所有定义性术语。
> 每个术语一句话解释，方便复习与查阅。

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)

---

## 🔑 Chapter Summary

* **string**：可变长字符序列（类库类型）。
* **vector**：同类型对象的集合容器（类库类型）。
* **iterator**：用于访问和遍历 `string`、`vector` 等容器的对象。
* **array/pointer**：底层替代方案，但容易出错，应优先使用标准库类型。

---

## 📚 Defined Terms 全部收录

### 容器与迭代器

* **begin**：`string` 和 `vector` 成员函数，返回指向首元素的迭代器；自由函数 `begin(arr)` 返回指向数组首元素的指针。
* **end**：`string` 和 `vector` 成员函数，返回尾后迭代器；自由函数 `end(arr)` 返回指向数组尾后位置的指针。
* **iterator**：访问容器元素的类型。
* **off-the-end iterator**：由 `end()` 返回，不指向实际元素，只作边界标记。
* **iterator arithmetic**：对迭代器进行加减、比较等操作；与指针算术类似。

### 字符串与数组

* **C-style strings**：以 `'\0'` 结尾的字符数组。字面值字符串即为 C 风格字符串。
* **null-terminated string**：末尾以 `'\0'` 结束的字符串。
* **string**：表示字符序列的标准库类型。
* **buffer overflow**：越界访问导致严重错误，例如数组/字符串访问超范围。

### 容器操作

* **empty**：成员函数，检查 `string` 或 `vector` 是否为空，返回 `bool`。
* **size**：成员函数，返回 `string` 或 `vector` 元素个数，类型为 `size_type`。
* **push\_back**：`vector` 成员函数，尾部添加一个元素。
* **range**：范围控制语句（如范围 for 循环）。

### 类型与大小

* **size\_type**：`string` 和 `vector` 定义的类型，用于表示大小（无符号整型）, 来自头文件 `string`, `vector`
* **size\_t**：标准库定义的无符号整型，能表示对象最大可能大小, 来自头文件 `<cstddef>`
* **difference\_type**：有符号整型，用于表示两个迭代器之间的距离, 来自头文件 `<iterator>`
* **ptrdiff\_t**：C 标准定义的有符号整型，可表示两个指针的差，来自头文件 `<cstddef>`

### 初始化与构造

* **direct initialization**：直接初始化，不用 `=`。
* **copy initialization**：拷贝初始化，用 `=`。
* **value initialization**：值初始化，内置类型设为 0，类类型调用默认构造函数。

### 模板与类

* **class template**：类模板蓝图，例如 `vector<int>`，其中 `int` 是模板参数。
* **instantiation**：模板实例化过程，根据模板和实参生成具体类/函数。
* **container**：持有一组给定类型对象的类型，如 `vector` 是一个容器类型。

### 运算符

* **\[] operator**：下标运算符，`obj[i]` 返回第 i 个元素。
* **++ operator**：迭代器或指针的自增，移动到下一个元素。
* **-> operator**：箭头运算符，相当于 `(*p).member`。
* **<< operator**：`string` 定义的输出运算符，把字符打印到输出流。
* **>> operator**：`string` 定义的输入运算符，从输入流读入字符块。
* **! operator**：逻辑非，返回布尔值的相反。
* **&& operator**：逻辑与，两个操作数都为 true 时返回 true。
* **|| operator**：逻辑或，任一操作数为 true 时返回 true。

### 其他

* **getline**：定义在 `<string>` 中，读取一整行到 `string`。
* **using declarations**：简化命名空间前缀，例如 `using std::cout;`。
* **compiler extension**：编译器提供的非标准扩展，影响可移植性。

---

## 📌 高频考点提炼（考试速记版）

> **口诀记忆 + 高频考点归纳**

### 🌟 核心口诀

1. **string/vector = 动态容器，首选**；array/pointer = 底层替代，少用。
2. **begin / end → 首迭代器 / 尾后迭代器**；尾后位置不可解引用。
3. **C 风格字符串危险点**：`'\0'` 结尾、缓冲区溢出、不能直接比较（需 `strcmp`）。
4. **迭代器算术 = 指针算术**：`p+n` 跳 n 元素，`p2-p1` 返回距离。
5. **size/empty**：容器大小与是否为空；返回 `size_type`。
6. **push\_back**：vector 扩容关键接口，动态增长。
7. **初始化三板斧**：直接、拷贝、值初始化。
8. **下标运算符**：容器/数组下标从 0 开始，到 `size()-1`；访问越界 = UB。
9. **逻辑运算符**：`!` 取反，`&&` 短路与，`||` 短路或。
10. **模板实例化**：类模板 + 参数 → 具体类（如 `vector<int>`）。

---


## 🎯 高频考点速览表

| 分类        | 高频考点                    | 速记说明                      |
| --------- | ----------------------- | ------------------------- |  
| **容器**    | `string` / `vector`     | 可变长；标准库首选容器               | 
| **迭代器**   | `begin()` / `end()`     | 返回首元素 / 尾后元素              |    
| **数组**    | 指针衰变                    | `arr → &arr[0]`           |   
| **C 字符串** | 必须 `'\0'` 结尾            | 错误源头：缓冲区溢出 / 未终止          |    
| **大小相关**  | `size_type` / `size_t`  | 前者 = 容器相关类型；后者 = 机器相关类型   |    
| **运算符**   | `[]`, `++`, `->`        | 下标访问；迭代器 / 指针移动；成员访问      |    
| **I/O**   | `<<` / `>>` / `getline` | 输出、输入、整行读取                
| **初始化**   | 直接 / 拷贝 / 值初始化          | `T a(x); T b = x; T c{};` |    
| **逻辑运算**  | `!`, `&&`,            |      取反、与（短路）、或（短路）                     
| **模板**    | 类模板 / 实例化               | `vector<int>` = 模板实例化     |                    

---

[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)
