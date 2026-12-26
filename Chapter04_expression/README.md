# 📘 Chapter 04 - 表达式 (Expressions)

> 《C++ Primer》第 4 章学习笔记导航  
> 本章涵盖：C++ 运算符详解、类型转换与运算符优先级

[← 上一章：第 3 章 - 字符串、向量和数组](../Chapter03_string_vector_array/README.md) · [↑ 返回根目录](../README.md) · [→ 下一章：第 5 章 - 语句](../Chapter05_statement/README.md)

---

## 📑 章节导航

### 4.1 表达式基础 🧮
基本概念、左值右值、求值顺序与运算符优先级  
[→ 查看笔记](./note_4_1_fundamentals.md)

### 4.2 算术运算符 ➕
加减乘除、取模与溢出行为  
[→ 查看笔记](./note_4_2_arithmetic_operator.md)

### 4.3 逻辑与关系运算符 ⚖️
比较运算符、逻辑运算符与短路求值  
[→ 查看笔记](./note_4_3_logical_relational_operator.md)

### 4.4 赋值运算符 📝
赋值基础、复合赋值与赋值返回值  
[→ 查看笔记](./note_4_4_assignment_operator.md)

### 4.5 递增递减运算符 ⬆️
前置与后置、使用建议与注意事项  
[→ 查看笔记](./note_4_5_increment_decrement_operator.md)

### 4.6 成员访问运算符 🔍
点运算符、箭头运算符与解引用  
[→ 查看笔记](./note_4_6_member_access_operator.md)

### 4.7 条件运算符 ❓
三目运算符与嵌套条件  
[→ 查看笔记](./note_4_7_conditonal_operator.md)

### 4.8 位运算符 🔢
按位与或非、移位运算与使用场景  
[→ 查看笔记](./note_4_8_bitwise_operator.md)

### 4.9 sizeof 运算符 📏
获取类型/对象大小与数组大小  
[→ 查看笔记](./note_4_9_size_of_operator.md)

### 4.10 逗号运算符 ，
逗号表达式与求值顺序  
[→ 查看笔记](./note_4_10_comma_operator.md)

### 4.11 类型转换 🔄
隐式转换、显式转换与转换运算符  
[→ 查看笔记](./note_4_11_type_conversation.md)

### 4.12 运算符优先级表 📊
完整优先级与结合性参考表  
[→ 查看笔记](./note_4_12_operator_precedence_table.md)

### 章节总结 📝
第 4 章核心概念速查表  
[→ 查看总结](./note_4_chapter_summary.md)

### 练习题 💪
本章所有练习代码  
[→ 查看代码](./exercises/)

---

## 🎯 知识点索引

<details>
<summary><b>🧮 表达式基础</b></summary>

- [左值与右值](./note_4_1_fundamentals.md)
- [运算符优先级](./note_4_1_fundamentals.md)
- [求值顺序](./note_4_1_fundamentals.md)
- [运算符结合性](./note_4_1_fundamentals.md)

</details>

<details>
<summary><b>➕ 算术运算符</b></summary>

- [基本算术运算](./note_4_2_arithmetic_operator.md)
- [整数除法与取模](./note_4_2_arithmetic_operator.md)
- [溢出行为](./note_4_2_arithmetic_operator.md)
- [整数提升](./note_4_2_arithmetic_operator.md)

</details>

<details>
<summary><b>⚖️ 逻辑与关系运算符</b></summary>

- [关系运算符](./note_4_3_logical_relational_operator.md)
- [逻辑运算符](./note_4_3_logical_relational_operator.md)
- [短路求值](./note_4_3_logical_relational_operator.md)
- [比较浮点数](./note_4_3_logical_relational_operator.md)

</details>

<details>
<summary><b>📝 赋值运算符</b></summary>

- [基本赋值](./note_4_4_assignment_operator.md)
- [复合赋值](./note_4_4_assignment_operator.md)
- [赋值右结合性](./note_4_4_assignment_operator.md)
- [赋值返回值](./note_4_4_assignment_operator.md)

</details>

<details>
<summary><b>⬆️ 递增递减运算符</b></summary>

- [前置递增/递减](./note_4_5_increment_decrement_operator.md)
- [后置递增/递减](./note_4_5_increment_decrement_operator.md)
- [使用建议](./note_4_5_increment_decrement_operator.md)
- [与解引用结合](./note_4_5_increment_decrement_operator.md)

</details>

<details>
<summary><b>🔍 成员访问运算符</b></summary>

- [点运算符 .](./note_4_6_member_access_operator.md)
- [箭头运算符 ->](./note_4_6_member_access_operator.md)
- [解引用与成员访问](./note_4_6_member_access_operator.md)
- [优先级与结合性](./note_4_6_member_access_operator.md)

</details>

<details>
<summary><b>❓ 条件运算符</b></summary>

- [三目运算符语法](./note_4_7_conditonal_operator.md)
- [嵌套条件运算符](./note_4_7_conditonal_operator.md)
- [与 if-else 对比](./note_4_7_conditonal_operator.md)
- [条件运算符返回值](./note_4_7_conditonal_operator.md)

</details>

<details>
<summary><b>🔢 位运算符</b></summary>

- [按位与 &](./note_4_8_bitwise_operator.md)
- [按位或 |](./note_4_8_bitwise_operator.md)
- [按位异或 ^](./note_4_8_bitwise_operator.md)
- [按位取反 ~](./note_4_8_bitwise_operator.md)
- [左移 << 与右移 >>](./note_4_8_bitwise_operator.md)
- [位运算使用场景](./note_4_8_bitwise_operator.md)

</details>

<details>
<summary><b>📏 sizeof 运算符</b></summary>

- [获取类型大小](./note_4_9_size_of_operator.md)
- [获取对象大小](./note_4_9_size_of_operator.md)
- [sizeof 数组](./note_4_9_size_of_operator.md)
- [sizeof 与 strlen 区别](./note_4_9_size_of_operator.md)

</details>

<details>
<summary><b>， 逗号运算符</b></summary>

- [逗号表达式](./note_4_10_comma_operator.md)
- [求值顺序保证](./note_4_10_comma_operator.md)
- [逗号运算符返回值](./note_4_10_comma_operator.md)
- [for 循环中的应用](./note_4_10_comma_operator.md)

</details>

<details>
<summary><b>🔄 类型转换</b></summary>

- [隐式类型转换](./note_4_11_type_conversation.md)
- [算术转换](./note_4_11_type_conversation.md)
- [显式转换 (cast)](./note_4_11_type_conversation.md)
- [static_cast](./note_4_11_type_conversation.md)
- [const_cast](./note_4_11_type_conversation.md)
- [reinterpret_cast](./note_4_11_type_conversation.md)
- [C 风格类型转换](./note_4_11_type_conversation.md)

</details>

---

## 💡 核心速查

**运算符优先级（从高到低）**
```cpp
::                          // 作用域解析
. -> [] () ++ --           // 成员访问、下标、函数调用
++ -- + - ! ~ * & sizeof   // 一元运算符
.* ->*                     // 成员指针访问
* / %                       // 乘除模
+ -                         // 加减
<< >>                      // 移位
< <= > >=                  // 关系
== !=                       // 相等性
&                           // 按位与
^                           // 按位异或
|                           // 按位或
&&                          // 逻辑与
||                          // 逻辑或
?:                          // 条件
= += -= *= /= %= &= |=     // 赋值
^= <<= >>=                 // 复合赋值
,                           // 逗号
```

**常用运算符示例**
```cpp
// 算术运算
int a = 10 + 5;     // 15
int b = 10 / 3;     // 3 (整数除法)
int c = 10 % 3;     // 1 (取模)

// 关系与逻辑
bool d = (a > b) && (c < 5);  // 短路求值
bool e = !(a == b);             // 逻辑非

// 位运算
int f = 0b1010 & 0b1100;  // 0b1000 (8)
int g = 0b1010 | 0b1100;   // 0b1110 (14)
int h = 1 << 3;            // 8 (左移3位)

// 条件运算符
int max = (a > b) ? a : b;  // 取较大值

// sizeof
size_t sz = sizeof(int);     // 4 (通常)
size_t arr_sz = sizeof(arr) / sizeof(arr[0]);  // 数组元素个数
```

**类型转换**
```cpp
// C++ 风格显式转换
int i = static_cast<int>(3.14);     // 3
double d = static_cast<double>(5); // 5.0

// const_cast - 去除 const
const char* p = "hello";
char* q = const_cast<char*>(p);

// 避免 C 风格转换
int bad = (int)3.14;  // 不推荐，不明确
```

---

[← 上一章：第 3 章 - 字符串、向量和数组](../Chapter03_string_vector_array/README.md) · [↑ 返回根目录](../README.md) · [→ 下一章：第 5 章 - 语句](../Chapter05_statement/README.md)

---

> 🕊️ *"表达式是 C++ 的灵魂，运算符是其脉搏。理解求值顺序与优先级，方能写出清晰可靠的代码。"*
