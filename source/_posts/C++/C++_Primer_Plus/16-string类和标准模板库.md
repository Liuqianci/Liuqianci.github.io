---
published: false
title: 第十六章 string类和标准模板库
tags:
    - C++ Primer Plus
categories:
    - C++ Primer Plus
---

> 《C++ Primer Plus》第 6 版中文版 · PDF 第 1378～1538 页

前面十几章我们一直在自己造轮子——手写字符串类、手动配对 `new`/`delete`、自己维护链表节点。从这一章开始，正式切入 C++ 标准库的重头戏：先用 `std::string` 告别裸 `char*` 的各种越界和泄漏，再用智能指针把堆内存的释放绑到对象生命周期上，最后进入标准模板库（STL），看容器、迭代器、函数对象和算法是怎么把“数据存储”和“通用逻辑”彻底拆开的。文末还会顺带补上数值数组 `valarray` 和 C++11 的 `initializer_list`。

---

## 16.1 string 类

`std::string` 定义在头文件 `<string>` 中（注意不是 C 语言的 `<string.h>` 或 `<cstring>`，那俩只管以空字符结尾的 C 风格字符串）。本质上，`string` 是模板类 `basic_string<char>` 的类型别名，内部已经把内存分配、扩容和释放全都接管了。

### 16.1.1 构造字符串

先理清 `string` 的构造方式。下面表 16.1 里的 `size_type` 是头文件 `<string>` 定义的无符号整型，`string::npos` 是静态常量，表示字符串能容纳的最大字符数（通常是 `size_t` / `unsigned int` 的最大值），`NBTS`（null-terminated string）指传统的以 `'\0'` 结尾的 C 风格字符串。

**表 16.1 `string` 类的构造函数**

| 构造函数 | 描述 |
| --- | --- |
| `string(const char * s)` | 将 `string` 对象初始化为 `s` 指向的 NBTS |
| `string(size_type n, char c)` | 创建一个包含 `n` 个元素的 `string` 对象，其中每个元素都被初始化为字符 `c` |
| `string(const string & str)` | 将一个 `string` 对象初始化为 `string` 对象 `str`（复制构造函数） |
| `string()` | 创建一个默认的 `string` 对象，长度为 `0`（默认构造函数） |
| `string(const char * s, size_type n)` | 将 `string` 对象初始化为 `s` 指向的 NBTS 的前 `n` 个字符，即使超过了 NBTS 结尾 |
| `template<class Iter> string(Iter begin, Iter end)` | 将 `string` 对象初始化为区间 `[begin, end)` 内的字符，其中 `begin` 和 `end` 的行为就像指针，范围包括 `begin`，但不包括 `end` |
| `string(const string & str, size_type pos = 0, size_type n = npos)` | 将一个 `string` 对象初始化为对象 `str` 中从位置 `pos` 开始到结尾的字符，或从位置 `pos` 开始的 `n` 个字符 |
| `string(string && str) noexcept` | C++11 新增，将一个 `string` 对象初始化为 `string` 对象 `str`，并可能修改 `str`（移动构造函数） |
| `string(initializer_list<char> il)` | C++11 新增，将一个 `string` 对象初始化为初始化列表 `il` 中的字符 |

> **原书勘误：** 表 16.1 第 7 行原书误印为 `string size_type pos = 0`，实际形参类型就是类内的 `size_type`（带类作用域写作 `string::size_type`）。

实际写代码时，有三个构造细节最容易踩坑：

- **`string(s, n)` 不看 `'\0'`**：只要给了长度 `n`，它就会硬拷贝 `n` 个字节。如果 `s` 指向的字符串实际只有 25 个字符而你传了 40，它会把 `'\0'` 后面的 15 个垃圾字节也一并拷进来（越界读属于未定义行为）。反过来，这个特性也允许你在 `string` 里合法地存入包含中间 `'\0'` 的二进制数据。
- **区间构造 `[begin, end)` 的指针陷阱**：对 C 风格字符数组 `char alls[] = "All's well that ends well";`，数组名会退化为 `char*`，所以 `string six(alls + 6, alls + 10)` 会得到 `"well"`。但 `string` 是类对象，**对象名不会退化成指针**，写 `string(five + 6, five + 10)` 直接编不过；要取它内部某一段，得写成 `string(&five[6], &five[10])`，或者直接用迭代器 `string(five.begin() + 6, five.begin() + 10)`。
- **C++11 的两个新构造**：移动构造函数 `string(string &&)` 在源串是临时对象时直接“接管”底层缓冲区，省掉深拷贝（第 18 章详述）；`initializer_list<char>` 允许写 `string s = {'h', 'i'};`，对 `string` 本身用处不大，主要是为了和整个 C++11 列表初始化体系保持一致。

另外，`string` 重载了 `=`、`+`、`+=`、`<<` 和 `[]`，右侧操作数均支持 `string` 对象、C 风格字符串和单个 `char`。

### 16.1.2 `string` 类输入

把 C 风格字符串和 `string` 对象的输入方式摆在一起看，差异一眼就能明白：

- **C 风格字符串（3 种）**：`cin >> info;`、`cin.getline(info, 100);`、`cin.get(info, 100);`——后两个是 `istream` 的成员函数，必须手动传缓冲区大小。
- **`string` 对象（2 种）**：`cin >> str;`、`getline(cin, str);`——**都是独立（非成员）函数**，`cin` 作为实参传进去。因为 `string` 能自动扩容，`getline` 不需要传长度上限。

`getline(in, str, delim)` 还支持第三个可选参数，用来指定自定义分界符（默认是 `'\n'`）。它持续读取并追加到 `str`，直到碰到以下三种情况之一：

1. **到达文件尾（EOF）**：设置流的 `eofbit`，此时 `eof()` 和 `fail()` 都返回 `true`。
2. **遇到分界符**：把分界符从输入流中取走并丢弃，**不存入** `str`。
3. **达到最大允许字符数**（`string::npos` 与可用内存字节数中的较小值）：设置流的 `failbit`，`fail()` 返回 `true`。

相比之下，`operator>>` 会先跳过前导空白，一直读到下一个空白字符（`isspace()` 返回 `true` 的空格、制表符、换行符等）为止，且**把该空白字符留在输入流里**。

> **避坑提示：** 一旦给 `getline(fin, item, ':')` 指定了自定义分界符（比如冒号），**换行符 `'\n'` 就不再是分界符了，而会被当成普通字符原样读进字符串里**。原书 `strfile.cpp` 读 `tobuy.txt` 时，行尾的 `'\n'` 就混进了下一个字符串的开头。按行读取再用冒号切分，往往比直接用 `':'` 当 `getline` 分界符更稳妥。

### 16.1.3 比较、长度与查找

`string` 重载了全部 6 个关系运算符（`==`、`!=`、`<`、`<=`、`>`、`>=`），并且每个都重载了 3 个版本（`string` 与 `string`、`string` 与 `const char*`、`const char*` 与 `string`），按机器字符集编码逐字符做字典序比较（ASCII 下数字 < 大写字母 < 小写字母），比 `strcmp()` 直观得多。

获取长度有两个完全等价的方法：`size()` 和 `length()`。`length()` 来自早期设计，`size()` 是为了和 STL 容器接口对齐加的。注意它们统计的是字符单元（`char` 字节）数——对 UTF-8 编码的中文字符串，返回的是字节数，不是可见字数。

在字符串里找子串或字符，最常用的是 `find()`，它有 4 个重载版本：

**表 16.2 重载的 `find()` 方法**

| 方法原型 | 描述 |
| --- | --- |
| `size_type find(const string & str, size_type pos = 0) const` | 从字符串的 `pos` 位置开始，查找子字符串 `str`。如果找到，返回其首次出现时首字符的索引；否则返回 `string::npos` |
| `size_type find(const char * s, size_type pos = 0) const` | 从字符串的 `pos` 位置开始，查找 C 风格子字符串 `s`。如果找到，返回首次出现时首字符的索引；否则返回 `string::npos` |
| `size_type find(const char * s, size_type pos, size_type n) const` | 从字符串的 `pos` 位置开始，查找 `s` 的前 `n` 个字符组成的子字符串。如果找到，返回首次出现时首字符的索引；否则返回 `string::npos` |
| `size_type find(char ch, size_type pos = 0) const` | 从字符串的 `pos` 位置开始，查找字符 `ch`。如果找到，返回首次出现的位置；否则返回 `string::npos` |

> **原书勘误：** 表 16.2 第 3 行原书误印成 `size_type find(const char * s, size_type pos = 0, size_type n)`（C++ 语法不允许默认参数后面再跟非默认参数，且漏了末尾的 `const`）；同页正文里的 `snake1.find_last_of("hark")` 也误印成了 `snake1.last_first_of("hark")`。

除了 `find()`，`<string>` 还提供了 5 个重载签名完全一致的姐妹方法，分成“找子串”和“按字符集合找单字符”两拨：

- **`rfind()`**：从后往前找整个子串或字符**最后一次**出现的位置。
- **`find_first_of()` / `find_last_of()`**：把参数当成**字符集合**，找集合里**任意一个字符**首次或最后一次出现的位置。比如 `"cobra"` 中调 `find_first_of("hark")` 返回 `3`（`'r'`），调 `find_last_of("hark")` 返回 `4`（`'a'`）。
- **`find_first_not_of()` / `find_last_not_of()`**：找第一个或最后一个**不在**参数字符集合里的位置。比如 `"cobra"` 调 `find_first_not_of("hark")` 返回 `0`（`'c'`）。做字符串去首尾空白（trim）时，这两个函数非常趁手。

结合原书猜词游戏（`hangman.cpp`）的核心循环，来看怎么找一个字符在串中出现的**全部**位置：

```cpp
std::string target = "level";
std::string attempt(target.size(), '-');
char letter = 'e';

auto loc = target.find(letter);
while (loc != std::string::npos) {
    attempt[loc] = letter;
    loc = target.find(letter, loc + 1); // 从上一个命中位置的下一位继续找
}
// attempt 变为 "-e-e-"
```

关键有两点：一是用 `std::string::npos`（而不是 `0` 或 `-1`）判断是否没找到，因为下标 `0` 是合法的首字符位置；二是先判 `loc != std::string::npos` 再做 `loc + 1`，否则无符号最大值加 1 会回绕成 `0` 导致死循环。

### 16.1.4 自动内存增长与 `c_str()`

往 `string` 末尾反复追加字符时，原内存块后面可能已经被别的数据占了，不可能原地无限延伸。如果每次加 1 个字符都重新分配并拷贝整段内存，性能会直接崩掉。所以主流实现都会**预留富余空间**：容量不够时通常直接按 2 倍（或 1.5 倍）重新分配新块，把旧内容挪过去，把单次追加的均摊成本降到常数时间。

- `size()`：当前实际存了多少个字符。
- `capacity()`：不触发重新分配的前提下，当前缓冲区最多能装多少个字符（很多实现的默认最小容量是 15，对应 16 字节的小字符串优化缓冲区减去 1 个结尾 `'\0'`）。
- `reserve(n)`：预先向系统申请至少能容纳 `n` 个字符的空间，避免频繁扩容。**注意 `reserve(n)` 只改容量，不改 `size()`**，不会凭空造出 `n` 个字符。
- `c_str()`：返回指向内部以 `'\0'` 结尾字符数组的 `const char*`，用来对接只认 C 字符串的旧接口（比如 C 库函数或旧版 `ifstream::open()`）。一旦后续对这个 `string` 做了修改（尤其是触发扩容），之前拿到的 `c_str()` 指针就会失效，也绝对不要手动 `delete` 它。

> **现代补充：** C++11 起，`std::ifstream::open()` 等文件流接口已经直接重载了 `const std::string&` 版本，打开文件不必再绕一层 `filename.c_str()` 了。

### 16.1.5 字符串模板家族

`string` 只是标准库字符模板家族的冰山一角，底层统一由类模板 `basic_string` 支撑：

```cpp
template <class charT,
          class traits = std::char_traits<charT>,
          class Allocator = std::allocator<charT>>
class basic_string;
```

标准库预定义了 4 个具体化别名：

- `string`：`basic_string<char>`
- `wstring`：`basic_string<wchar_t>`
- `u16string`：`basic_string<char16_t>`（C++11）
- `u32string`：`basic_string<char32_t>`（C++11）

其中 `traits` 负责定义该字符类型的比较、拷贝、求长等底层语义，`Allocator` 负责底层内存的申请与释放（默认走 `new`/`delete`）。

---

## 16.2 智能指针模板类

### 16.2.1 裸指针为什么容易泄漏

看一段再普通不过的堆内存分配代码：

```cpp
void remodel(std::string & str) {
    std::string * ps = new std::string(str);
    if (weird_thing())
        throw std::exception(); // 一旦这里抛异常，下面的 delete 根本执行不到！
    str = *ps;
    delete ps;
}
```

哪怕程序员记性再好，从来不漏写 `delete`，只要中间冒出一条提前 `return` 或抛出异常的路径，`ps` 这个栈上指针变量会随栈解退被销毁，但它指向的那块堆内存却永远没人回收了。

解决思路非常干净——**把堆内存的释放绑定到栈对象的析构函数上**（也就是 C++ 里最核心的 RAII 思想）。不管是正常返回还是异常栈解退，栈上局部对象的析构函数**一定会被调用**。如果我们用一个类模板把裸指针包起来，析构时自动执行 `delete`，内存泄漏的问题就从根上消掉了。

C++ 标准库在 `<memory>` 中提供了这套智能指针模板：C++98 的 `auto_ptr`，以及 C++11 新增的 `unique_ptr`、`shared_ptr`（外加原书略过的 `weak_ptr`）。

使用它们有几条硬规矩：

- **构造函数都是 `explicit` 的**：不能靠隐式转换把裸指针直接赋给智能指针：

  ```cpp
  std::unique_ptr<double> p1(new double);   // 正确：直接初始化
  std::unique_ptr<double> p2 = new double;  // 编译错误：构造函数是 explicit
  ```

- **绝对不要把非堆内存地址塞给智能指针**：比如 `string vac("I wandered..."); shared_ptr<string> p(&vac);`，等 `p` 离开作用域时会对栈变量执行 `delete`，直接未定义行为。
- **配对 `new` 与 `delete`**：`auto_ptr` 和 C++11 下的 `shared_ptr<T>` 析构时默认调用 `delete`（而不是 `delete[]`），不能直接接管 `new[]` 分配的数组；只有 `unique_ptr<T[]>` 特化版会调用 `delete[]`。

### 16.2.2 所有权难题：`auto_ptr`、`unique_ptr` 与 `shared_ptr`

把一个智能指针赋给另一个时，马上会撞上一个棘手问题：

```cpp
std::auto_ptr<std::string> ps(new std::string("I reigned lonely as a cloud."));
std::auto_ptr<std::string> vocation;
vocation = ps; // 现在两个智能指针怎么处理同一块堆内存？
```

如果像裸指针一样傻傻地浅拷贝，等 `ps` 和 `vocation` 依次过期，同一块内存会被 `delete` 两次，程序当场崩溃。为了避开二次释放，设计上有三条路：

1. **深拷贝**：赋值时新 `new` 一份副本，各管各的（开销大，不符合指针共享语义）。
2. **独占所有权（ownership）**：同一块堆内存同时只归一个智能指针管，赋值时转移所有权——这是 `auto_ptr` 和 `unique_ptr` 的路线，但二者严格程度天差地别。
3. **引用计数（reference counting）**：内部维护计数器，拷贝一次计数 +1，析构一次计数 -1，只有计数归零时才真正 `delete`——这是 `shared_ptr` 的路线。

原书 `fowl.cpp` 演了一场经典的翻车现场：把 5 部电影名存进 `auto_ptr<string> films[5]`，再执行 `pwin = films[2];`，随后遍历打印 `films[0..4]`。用 `auto_ptr` 时，赋值偷偷把所有权从 `films[2]` 抢给了 `pwin`，`films[2]` 自己变成空指针，后面循环解引用 `*films[2]` 直接段错误（`core dumped`）。

换成 `shared_ptr` 后，`films[2]` 和 `pwin` 共享同一对象（引用计数变为 2），打印和析构都安然无恙；而换成 `unique_ptr`，**编译器在 `pwin = films[2];` 这一行直接报错，根本不让你编过去**。

### 16.2.3 `unique_ptr` 为何全面碾压 `auto_ptr`

同样是独占所有权，`unique_ptr` 凭什么取代 `auto_ptr`？核心就是两条：

1. **把运行期崩溃提前到编译期报错**：如果源 `unique_ptr` 是一个还会继续活着的有名变量（左值），编译器禁止直接拷贝或赋值，防止留下悬空指针；但如果源 `unique_ptr` 是一个马上就销毁的**临时右值**（比如函数返回值），编译器就会放行，因为临时对象转手即死，根本没机会再被误用。
2. **真正需要移交所有权时，强制显式写 `std::move()`**：写代码的人明确表态“我知道旧指针马上变空，后面不会再解引用它”。底层靠的是 C++11 的右值引用和移动语义（第 18 章详述）。
3. **原生支持动态数组**：`unique_ptr<double[]> pda(new double[5]);` 不仅能用 `pda[i]` 下标访问，析构时还会自动调 `delete[]`。

```cpp
std::unique_ptr<std::string> demo(const char * s) {
    return std::unique_ptr<std::string>(new std::string(s)); // 返回临时右值
}

std::unique_ptr<std::string> p1(new std::string("North"));
// std::unique_ptr<std::string> p2 = p1;       // 编译错误！禁止拷贝左值
std::unique_ptr<std::string> p2 = demo("OK");  // 合法：接管临时右值的所有权

const std::string * view = p1.get();           // 只借用裸指针，不转移所有权
std::unique_ptr<std::string> p3 = std::move(p1); // 显式转移：p1 变为空，p3 接管
// 此时 view 仍指向该对象，直到 p3 销毁或重置

std::unique_ptr<double[]> arr(new double[5]);  // 数组版，自动调用 delete[]
arr[0] = 3.14;
```

顺手分清三个常用成员函数，别用混了：

- `get()`：借用底层裸指针，所有权不变。
- `release()`（仅 `unique_ptr`）：交出底层裸指针并把自身置空，**不释放内存**，调用方接盘负责 `delete`。
- `reset(ptr)`：释放当前管理的对象，转而接管 `ptr`（不传参则直接释放并置空）。

### 16.2.4 智能指针选型指南

选哪种智能指针，本质上是在回答“这块堆内存的所有权归谁”：

```mermaid
graph TD
    A["需要管理动态分配的对象"] --> B{"是否需要多个指针共享同一对象?"}
    B -->|否 - 独占所有权| C["首选 unique_ptr"]
    B -->|是 - 共享所有权| D["使用 shared_ptr"]
    C --> C1["工厂函数返回值 / 单一归属对象"]
    C --> C2["动态数组用 unique_ptr 数组版调用 delete[]"]
    C --> C3["需要移交时用 std::move 或返回临时右值"]
    C3 --> C4["右值 unique_ptr 也可无缝转为 shared_ptr"]
    D --> D1["拷贝时引用计数加 1，析构减 1，归零释放"]
    D --> D2["适合存入需拷贝元素的 STL 容器或辅助指针"]
    D --> D3["仅观察或打破循环引用时配合 weak_ptr"]
```

补充两个实战细节：

- **工厂函数优先返回 `unique_ptr`**：调用方想独占就直接用 `unique_ptr` 接，想共享也可以直接拿右值 `unique_ptr` 去构造 `shared_ptr`（`shared_ptr` 提供了接管右值 `unique_ptr` 的构造函数），进退自如。
- **往 STL 容器里放 `unique_ptr`**：`vector<unique_ptr<int>>` 是合法的，只要不触发拷贝即可——比如 `vp.push_back(make_int(n))` 传临时右值就没问题，遍历函数也必须按引用接参（`const unique_ptr<int>&`），而不能按值传参；如果算法必须拷贝元素，那就该换 `shared_ptr`。
- **绝不要用同一个裸指针分别构造两个独立的 `shared_ptr`**：那会产生两套互不知情的引用计数，最终还是 double free。要共享，必须从已有的 `shared_ptr` 拷贝。

> **现代补充：**
> 1. `auto_ptr` 在 C++11 已弃用，**C++17 已彻底移除**，新代码一律不要再碰。
> 2. 创建智能指针优先用 `std::make_shared<T>(...)`（C++11）和 `std::make_unique<T>(...)`（C++14），而不是手写 `new`：一来避免异常安全漏洞，二来 `make_shared` 能把对象本体和控制块合并成一次内存分配。
> 3. `std::weak_ptr` 不增加强引用计数，专门用来打破 `shared_ptr` 互相持有导致的循环引用（用前调 `lock()` 提升为临时的 `shared_ptr`）。
> 4. C++17 起，`shared_ptr<T[]>` 也原生支持数组释放了。

---

## 16.3 标准模板库（STL）

STL 由 Alex Stepanov 和 Meng Lee 在惠普实验室提出，1994 年进入 C++ 标准。它代表的不是面向对象编程（OOP），而是**泛型编程（generic programming）**——OOP 围绕“数据对象”建模，泛型编程围绕“算法”建模。

整套 STL 由四块核心拼图组成：

- **容器（Container）**：存放同质元素的类模板，默认通过可选模板参数 `std::allocator<T>` 管理内存。
- **迭代器（Iterator）**：广义指针，负责用统一的方式遍历不同底层结构的容器。
- **算法（Algorithm）**：独立于具体容器的通用非成员函数模板。
- **函数对象（Functor）**：能像函数一样配合 `()` 调用的对象，用来给算法注入定制逻辑。

### 16.3.1 模板类 `vector` 与常用操作

计算机里的 `vector`（矢量）对应动态数组，支持 `O(1)` 随机访问（和第 11 章的数学向量不是一回事）。

所有 STL 容器都提供一组基础接口：`size()`（元素个数）、`swap()`（交换两个容器内容）、`begin()`（指向首元素的迭代器）、`end()`（指向最后一个元素**之后**的**超尾 past-the-end** 迭代器）。每个容器类内部都定义了嵌套类型 `iterator`，比如 `vector<double>::iterator`（C++11 里直接用 `auto` 省事多了）。

STL 用一对迭代器 `[first, last)` 表示**左闭右开区间**（包含 `first`，不包含 `last`）。这么设计有两个极爽的好处：空区间就是 `[p, p)`；相邻两段 `[a, b)` 和 `[b, c)` 无缝拼接、绝不重叠；遍历循环条件统一写成 `pd != scores.end()`。

在通用接口之上，`vector` 常用的动态修改方法包括：

- `push_back(x)`：尾部追加，自动扩容。
- `erase(first, last)`：删除 `[first, last)` 区间内的元素，返回指向被删区间之后首个元素的迭代器。
- `insert(pos, first, last)`：把另一段区间 `[first, last)` 插到 `pos` 前面。因为有超尾 `end()`，往尾部追加区间直接写 `old_v.insert(old_v.end(), new_v.begin(), new_v.end())` 就行。

> **避坑提示（迭代器失效）：** `vector` 底层是连续内存。`push_back` 或 `insert` 一旦触发扩容搬家，之前保存的所有迭代器、指针和引用**全部失效**；哪怕没触发扩容，`insert`/`erase` 位置及之后的迭代器也全失效，`push_back` 也会让旧的 `end()` 失效。千万别边遍历边插删却继续复用旧迭代器。

### 16.3.2 非成员算法：`for_each`、`random_shuffle` 与 `sort`

为什么 `find()`、`sort()` 这些常用操作不写成 `vector` 的成员函数？算一笔账就懂了：假设有 `M` 种容器、`N` 种算法，全写成成员函数要实现 `M × N` 份；抽成面向迭代器的非成员函数，只要写 `M + N` 份，以后新增容器只要提供合规范的迭代器，现成的算法全能直接用。只有当某个容器的专属实现比通用版本快得多（比如 `vector::swap` 只换内部指针，`list::sort` 不用随机访问）时，STL 才会顺带提供同名成员函数。

原书重点拿三个算法打样：

1. **`for_each(first, last, fn)`**：对区间每个元素依次调用 `fn(*it)`，只需最低级的输入迭代器，几乎所有容器都能用（注意原书强调不要借 `for_each` 修改容器元素，想原地改写推荐范围 `for` 或 `transform`）。
2. **`random_shuffle(first, last)`**：把区间随机打乱，**要求随机访问迭代器**（所以 `vector` 能用，`list` 不能）。
   > **现代补充：** `std::random_shuffle` 在 C++14 弃用、**C++17 已移除**，现代代码改用 `<algorithm>` + `<random>` 的 `std::shuffle(v.begin(), v.end(), std::mt19937{std::random_device{}()})`。
3. **`sort(first, last)` 与 `sort(first, last, comp)`**：同样要求**随机访问迭代器**。两参数版本默认调用元素类型的 `operator<` 做升序排列；三参数版本允许传入自定义比较函数或函数对象。

```cpp
struct Review {
    std::string title;
    int rating;
};

// 全排序：先比书名，书名相同再比评分
bool operator<(const Review & r1, const Review & r2) {
    if (r1.title != r2.title) return r1.title < r2.title;
    return r1.rating < r2.rating;
}

// 严格弱序：只按评分排，评分相同视为等价
bool worseThan(const Review & r1, const Review & r2) {
    return r1.rating < r2.rating;
}

// 用法：
// std::sort(books.begin(), books.end());            // 走 operator<
// std::sort(books.begin(), books.end(), worseThan); // 按评分升序
```

这里顺带分清原书提到的两个排序术语：**全排序（total ordering）**里，若 `!(a < b)` 且 `!(b < a)`，则 `a` 与 `b` 必然完全相同；而**严格弱序（strict weak ordering，原书译“完整弱排序”）**下，两个元素只要求在比较维度上**等价**（比如两本书书名不同但评分一样）。

> **高频大坑：** 传给 `sort()` 的比较器必须满足严格弱序——核心一条是**任何元素和自己比较必须返回 `false`**（非自反）。想降序排必须写 `a > b`，**千万不能写成 `a >= b` 或 `a <= b`**，否则元素相等时 `sort` 内部可能越界直接崩溃！

### 16.3.3 基于范围的 `for` 循环（C++11）

遍历容器时，C++11 的范围 `for` 比手写迭代器甚至 `for_each` 都更干净：

```cpp
for (const auto & x : books) ShowReview(x);  // 只读，避免拷贝大对象
for (auto & x : books) x.rating += 1;        // 传引用，可直接修改容器元素
```

记住按值写 `for (auto x : books)` 会把每个元素拷贝一份，改 `x` 不会影响原容器。

---

## 16.4 泛型编程：迭代器与容器

### 16.4.1 为什么必须有迭代器

假设要写一个通用的 `find` 函数：

- 在 `double` 数组里找：拿下标或指针 `p++` 往后走，用 `p == end` 判断结束。
- 在链表里找：顺着节点指针 `p = p->p_next` 往后走，用 `p == nullptr` 判断结束。

两段代码干的明明是同一件事（逐个比对，找到就停），却因为底层数据结构不同写成了两份。**模板解决了“数据类型不同”的问题，但没解决“数据结构不同”的问题**。

迭代器的使命就是把遍历动作抽象出来。只要给链表包一层迭代器类，重载 `*`（解引用）、`++`（前移一步）、`==` / `!=`（判等）和 `=`（赋值），再约定每个容器都给出首位置 `begin()` 和超尾位置 `end()`，上面两份代码瞬间就合并成了同一份 `std::find`！

### 16.4.2 5 种迭代器类型与能力层级

不同算法对遍历能力的胃口不一样：`find` 只要单向走一遍能读就行；`reverse` 得一头一尾往中间夹逼，必须能后退；`sort` 和二分查找得直接跳到中点，必须支持随机访问。

STL 因此划分了 **5 类迭代器**：

1. **输入迭代器（Input）**：从容器往程序读数据，单向递增、只读、**单通行（single-pass）**——递增后再去解引用之前保存的副本，结果无保证（典型例子：`istream_iterator`）。
2. **输出迭代器（Output）**：从程序往容器写数据，单向递增、只写、单通行（典型例子：`ostream_iterator`、插入迭代器）。
3. **正向迭代器（Forward）**：只能 `++` 前进，但保证**多次遍历顺序固定且可重复**，保存旧迭代器后续仍有效；既可只读也可读写。
4. **双向迭代器（Bidirectional）**：具备正向迭代器的全部能力，再补上 `--i` 和 `i--` 往回走。
5. **随机访问迭代器（Random Access）**：具备双向迭代器的全部能力，再补上常数时间跳转、相减、下标和大小比较。

表 16.3 列出了随机访问迭代器在双向迭代器之外新增的操作（`a`、`b` 为迭代器值，`r` 为迭代器变量或引用，`n` 为整数）：

**表 16.3 随机访问迭代器操作**

| 表达式 | 描述 |
| --- | --- |
| `a + n` | 指向 `a` 所指向的元素后的第 `n` 个元素 |
| `n + a` | 与 `a + n` 相同 |
| `a - n` | 指向 `a` 所指向的元素前的第 `n` 个元素 |
| `r += n` | 等价于 `r = r + n` |
| `r -= n` | 等价于 `r = r - n` |
| `a[n]` | 等价于 `*(a + n)` |
| `b - a` | 结果为这样的 `n` 值，即 `b = a + n` |
| `a < b` | 如果 `b - a > 0`，则为真 |
| `a > b` | 如果 `b < a`，则为真 |
| `a >= b` | 如果 `!(a < b)`，则为真 |
| `a <= b` | 如果 `!(a > b)`，则为真 |

把 5 类迭代器的能力横向铺开，就是 STL 里最经典的表 16.4（`i` 为迭代器，`n` 为整数）：

**表 16.4 迭代器性能**

| 迭代器功能 | 输入 | 输出 | 正向 | 双向 | 随机访问 |
| --- | --- | --- | --- | --- | --- |
| 解除引用读取 | 有 | 无 | 有 | 有 | 有 |
| 解除引用写入 | 无 | 有 | 有 | 有 | 有 |
| 固定和可重复排序 | 无 | 无 | 有 | 有 | 有 |
| `++i`、`i++` | 有 | 有 | 有 | 有 | 有 |
| `--i`、`i--` | 无 | 无 | 无 | 有 | 有 |
| `i[n]` | 无 | 无 | 无 | 无 | 有 |
| `i + n` | 无 | 无 | 无 | 无 | 有 |
| `i - n` | 无 | 无 | 无 | 无 | 有 |
| `i += n` | 无 | 无 | 无 | 无 | 有 |
| `i -= n` | 无 | 无 | 无 | 无 | 有 |

> 注：正向/双向/随机访问迭代器同样分为可读写（`iterator`）与只读（`const_iterator`，如 `set` 的键迭代器禁止改写）。

算法永远只声明它需要的**最低级别**迭代器，而能力更强的迭代器天然兼容能力弱的要求。容器、迭代器和算法之间的解耦关系可以用下面这张图串起来：

```mermaid
graph LR
    subgraph 容器提供迭代器模型
        C1["istream_iterator / ostream_iterator"]
        C2["forward_list / unordered 系列"]
        C3["list / set / map"]
        C4["vector / deque / array / 原生指针"]
    end

    subgraph 五类迭代器能力改进层级
        I1["输入 / 输出迭代器"] --> I2["正向迭代器"]
        I2 --> I3["双向迭代器"]
        I3 --> I4["随机访问迭代器"]
    end

    subgraph 算法按最低要求选用
        A1["find / copy / for_each"]
        A2["replace / forward_list 遍扫"]
        A3["reverse"]
        A4["sort / shuffle / 二分查找"]
    end

    C1 --> I1
    C2 --> I2
    C3 --> I3
    C4 --> I4

    I1 --> A1
    I2 --> A2
    I3 --> A3
    I4 --> A4
```

### 16.4.3 概念、改进、模型与预定义迭代器适配器

读 STL 文档常碰到三个词：

- **概念（Concept）**：一组操作和语义要求的抽象描述（如“正向迭代器”），它**不是**一个具体的 C++ 基类。为什么不用 C++ 继承？因为原生指针（`int*`）是内置类型，没法从一个迭代器基类派生，但它完全符合随机访问迭代器的全部要求！
- **改进（Refinement）**：概念层面的“继承”，比如双向迭代器是对正向迭代器的改进。
- **模型（Model）**：满足某个概念的具体类型实现，比如 `double*` 是随机访问迭代器的模型（同时也是正向、双向迭代器的模型）。

正因为原生指针就是随机访问迭代器，且 C++ 语言标准保证指向数组末尾后一格的地址（`arr + SIZE`）是合法的，STL 算法可以直接操作传统 C 数组：

```cpp
double receipts[100];
std::sort(receipts, receipts + 100);
```

除了各容器自带的迭代器，头文件 `<iterator>` 还提供了几类极好用的**预定义迭代器适配器**：

1. **流迭代器 `ostream_iterator` / `istream_iterator`**：把 I/O 流包装成输出/输入迭代器，让 `std::copy()` 能直接读写终端或文件：

   ```cpp
   // 把容器内容以空格分隔打印到 cout
   std::copy(dice.begin(), dice.end(), std::ostream_iterator<int, char>(std::cout, " "));

   // 从 cin 一直读整数到 EOF 或格式错误，写入 dice（前提：dice 已有足够空间）
   std::copy(std::istream_iterator<int, char>(std::cin),
             std::istream_iterator<int, char>(),   // 默认构造表示流结束哨兵
             dice.begin());
   ```

2. **反向迭代器 `reverse_iterator`**：由 `rbegin()` 和 `rend()` 返回，对它执行 `++` 实际上是往容器头部退。这里有个很巧妙的错位补偿：`rbegin()` 在底层其实和 `end()` 指在同一位置，`rend()` 和 `begin()` 指在同一位置，但反向迭代器在解引用 `*rp` 时会**先往前退一格再取值**——既避免了直接解引用超尾，又刚好让半开区间 `[rbegin(), rend())` 精准覆盖倒序后的全部元素。
3. **插入迭代器**：普通的 `std::copy(src.begin(), src.end(), dst.begin())` 是**覆盖写**，目标容器要是空的，直接越界崩溃。三种插入迭代器把“赋值覆盖”改成了“自动扩容插入”：
   - `back_insert_iterator<Container>(c)`（助手函数 `std::back_inserter(c)`）：调用 `push_back()`，要求容器支持常数时间尾插（`vector`、`deque`、`list`）。
   - `front_insert_iterator<Container>(c)`（助手函数 `std::front_inserter(c)`）：调用 `push_front()`，要求容器支持常数时间头插（`deque`、`list`，**`vector` 不行**；原书此处把 `deque` 误写成了 `queue`）。注意连续头插会把原序列顺序**反转**。
   - `insert_iterator<Container>(c, pos)`（助手函数 `std::inserter(c, pos)`）：调用 `c.insert(pos, val)`，任何支持 `insert` 的容器都能用（包括 `vector` 头部以及不支持 `push_back` 的 `set`）。

### 16.4.4 容器概念与通用要求

STL 容器统一满足几个基本前提：元素同质且归容器所有（容器销毁时元素一起销毁，若元素是裸指针则只销毁指针本身，不管所指内存）；元素类型必须可复制构造、可赋值（C++11 细化为 CopyInsertable / MoveInsertable）。

STL 不暴露实现细节，但把**时间复杂度**写进了公开契约，表 16.5 里从快到慢分三档：

- **编译时间**：编译期就确定了，运行零开销。
- **固定时间（`O(1)`）**：耗时与元素个数无关。
- **线性时间（`O(N)`）**：耗时与元素个数成正比。

下面表 16.5 和表 16.6 中，`X` 为容器类型，`T` 为元素类型，`a`、`b` 为 `X` 类型值，`r` 为 `X&`，`u` 为 `X` 类型变量名，`rv` 为 `X` 类型非常量右值。

**表 16.5 一些基本的容器特征**

| 表达式 | 返回类型 | 说明 | 复杂度 |
| --- | --- | --- | --- |
| `X::iterator` | 指向 `T` 的迭代器类型 | 满足正向迭代器要求的任何迭代器 | 编译时间 |
| `X::value_type` | `T` | `T` 的类型 | 编译时间 |
| `X u;` | — | 创建一个名为 `u` 的空容器 | 固定 |
| `X()` | — | 创建一个匿名的空容器 | 固定 |
| `X u(a);` | — | 调用复制构造函数后 `u == a` | 线性 |
| `X u = a;` | — | 作用同 `X u(a);` | 线性 |
| `r = a;` | `X&` | 调用赋值运算符后 `r == a` | 线性 |
| `(&a)->~X()` | `void` | 对容器中每个元素应用析构函数 | 线性 |
| `a.begin()` | 迭代器 | 返回指向容器第一个元素的迭代器 | 固定 |
| `a.end()` | 迭代器 | 返回超尾值迭代器 | 固定 |
| `a.size()` | 无符号整型 | 返回元素个数，等价于 `a.end() - a.begin()` | 固定 |
| `a.swap(b)` | `void` | 交换 `a` 和 `b` 的内容 | 固定 |
| `a == b` | 可转换为 `bool` | 如果 `a` 和 `b` 的长度相同，且每个对应元素都满足 `==`，则为真 | 线性 |
| `a != b` | 可转换为 `bool` | 返回 `!(a == b)` | 线性 |

**表 16.6 C++11 新增的基本容器要求**

| 表达式 | 返回类型 | 说明 | 复杂度 |
| --- | --- | --- | --- |
| `X u(rv);` | — | 调用移动构造函数后，`u` 的值与 `rv` 的原始值相同 | 线性 |
| `X u = rv;` | — | 作用同 `X u(rv);` | 线性 |
| `a = rv;` | `X&` | 调用移动赋值运算符后，`a` 的值与 `rv` 的原始值相同 | 线性 |
| `a.cbegin()` | `const_iterator` | 返回指向容器第一个元素的 `const` 迭代器 | 固定 |
| `a.cend()` | `const_iterator` | 返回超尾值 `const` 迭代器 | 固定 |

> **说明与勘误：** 表 16.6 中 `a = rv;` 原书说明误印为 “`u` 的值与 `rv` 的原始值相同”，`X u = rv;` 一行漏印了复杂度。这里标“线性”是通用容器概念的最坏上限（例如定长 `std::array` 必须逐元素移动）；对 `vector`、`list`、`deque` 等堆分配容器，移动构造/赋值只挪内部指针，实际是常数时间 `O(1)`。

### 16.4.5 序列容器详解

**序列（Sequence）**是对基本容器概念的改进：元素严格按线性顺序排列，迭代器至少是正向迭代器，因此支持在指定位置插入、删除区间等操作。表 16.7 和表 16.8 中，`t` 为 `T` 类型值，`n` 为整数，`p`、`q`、`i`、`j` 为迭代器。

**表 16.7 序列的要求**

| 表达式 | 返回类型 | 说明 |
| --- | --- | --- |
| `X a(n, t);` | — | 声明一个名为 `a` 的由 `n` 个 `t` 值组成的序列 |
| `X(n, t)` | — | 创建一个由 `n` 个 `t` 值组成的匿名序列 |
| `X a(i, j)` | — | 声明一个名为 `a` 的序列，并将其初始化为区间 `[i, j)` 的内容 |
| `X(i, j)` | — | 创建一个匿名序列，并将其初始化为区间 `[i, j)` 的内容 |
| `a.insert(p, t)` | 迭代器 | 将 `t` 插入到 `p` 的前面 |
| `a.insert(p, n, t)` | `void`（C++11 起为迭代器） | 将 `n` 个 `t` 插入到 `p` 的前面 |
| `a.insert(p, i, j)` | `void`（C++11 起为迭代器） | 将区间 `[i, j)` 中的元素插入到 `p` 的前面 |
| `a.erase(p)` | 迭代器 | 删除 `p` 指向的元素 |
| `a.erase(p, q)` | 迭代器 | 删除区间 `[p, q)` 中的元素 |
| `a.clear()` | `void` | 等价于 `erase(begin(), end())` |

有些高频操作只有**能在固定时间 `O(1)` 完成的容器**才会提供——这就是为什么 `list` 和 `deque` 有 `push_front()`，而 `vector` 偏偏没有（`vector` 头插得把后面所有元素整体搬移，是线性时间 `O(N)`，STL 故意不给它 `push_front` 以免你不知不觉写出慢代码）：

**表 16.8 序列的可选要求**

| 表达式 | 返回类型 | 含义 | 支持的容器 |
| --- | --- | --- | --- |
| `a.front()` | `T&` | `*a.begin()` | `vector`、`list`、`deque` |
| `a.back()` | `T&` | `*--a.end()` | `vector`、`list`、`deque` |
| `a.push_front(t)` | `void` | `a.insert(a.begin(), t)` | `list`、`deque` |
| `a.push_back(t)` | `void` | `a.insert(a.end(), t)` | `vector`、`list`、`deque` |
| `a.pop_front()` | `void` | `a.erase(a.begin())` | `list`、`deque` |
| `a.pop_back()` | `void` | `a.erase(--a.end())` | `vector`、`list`、`deque` |
| `a[n]` | `T&` | `*(a.begin() + n)` | `vector`、`deque` |
| `a.at(n)` | `T&` | `*(a.begin() + n)`（带边界检查） | `vector`、`deque` |

> **原书勘误：** 表 16.8 原书误印了 `a.pop_front(t)`、`a.pop_back(t)` 和 `a.at(t)`——`pop_front()` / `pop_back()` 不接受参数，`at(n)` 的参数是索引 `n`。顺便注意 `a[n]` 不做越界检查，而 `a.at(n)` 越界会抛出 `std::out_of_range` 异常。

下面把 7 种序列容器（含适配器）外加 C++11 的 `array` 逐个理顺：

#### `vector`（`<vector>`）

动态数组，连续存储、随机访问、可反转，尾部增删均摊 `O(1)`，头部和中部插删 `O(N)`。**拿不准选什么容器时，默认就选 `vector`**。

#### `deque`（`<deque>`）

双端队列，同样支持随机访问，但在**头尾两端**增删都是 `O(1)`。代价是底层由分段缓冲区拼成（非整体连续），随机访问和中间插删通常比 `vector` 略慢。

#### `list`（`<list>`）

双向链表，双向迭代器、可反转，不支持 `[]` 和随机访问。核心优势有两条：已知位置时任意处插删都是 `O(1)`；**迭代器极稳定**——往链表别处插删节点只会改前后指针，已有迭代器仍牢牢指着原来那个元素。因为不能用通用 `std::sort()`，`list` 自带了一套专属成员工具箱：

**表 16.9 `list` 成员函数**

| 函数 | 说明 |
| --- | --- |
| `void merge(list<T, Alloc>& x)` | 将链表 `x` 与调用链表合并。两个链表必须已经排序。合并后的有序链表保存在调用链表中，`x` 为空。复杂度为线性时间 |
| `void remove(const T & val)` | 从链表中删除 `val` 的所有实例。复杂度为线性时间 |
| `void sort()` | 使用 `<` 运算符对链表进行排序；`N` 个元素的复杂度为 `N log N` |
| `void splice(iterator pos, list<T, Alloc>& x)` | 将链表 `x` 的内容移到 `pos` 的前面，`x` 将为空。复杂度为固定时间 |
| `void unique()` | 将连续的相同元素压缩为单个元素。复杂度为线性时间 |

> **原书勘误与细节：** 表 16.9 中 `splice` 原书漏印了引用符号 `&`。重点区分 `insert` 和 `splice`：`insert` 是**拷贝**区间过来，原链表不动；`splice` 是直接把原链表的节点**嫁接**过来，常数时间完成且源链表变空，原来指向被移动节点的迭代器依然有效。另外 `unique()` 只合并**相邻**重复项，想全局去重得先 `sort()` 再 `unique()`；`sort`/`merge`/`unique` 还都支持传入自定义比较器，`remove_if` 支持传入谓词。

#### `forward_list`（`<forward_list>`，C++11）

单向链表，只有正向迭代器（不可反转），每个节点省掉一个前驱指针，更轻量紧凑，插删使用 `insert_after` / `erase_after`。

#### `queue`（`<queue>`）

**容器适配器**，默认封装 `deque`，屏蔽掉随机访问和遍历，只留标准先进先出（FIFO）接口：

**表 16.10 `queue` 的操作**

| 方法 | 说明 |
| --- | --- |
| `bool empty() const` | 如果队列为空，返回 `true`；否则返回 `false` |
| `size_type size() const` | 返回队列中元素的数目 |
| `T& front()` | 返回指向队首元素的引用 |
| `T& back()` | 返回指向队尾元素的引用 |
| `void push(const T& x)` | 在队尾插入 `x` |
| `void pop()` | 删除队首元素 |

#### `priority_queue`（`<queue>`）

优先队列适配器，默认底层是 `vector`，接口与 `queue` 类似（查看队首用 `top()` 而不是 `front()`），但每次把**最大元素**浮到队首（底层是堆结构）。想改成最小堆，传比较器即可：`priority_queue<int, vector<int>, greater<int>> pq;`。

#### `stack`（`<stack>`）

栈适配器，屏蔽随机访问和遍历，只留后进先出（LIFO）接口：

**表 16.11 `stack` 的操作**

| 方法 | 说明 |
| --- | --- |
| `bool empty() const` | 如果栈为空，返回 `true`；否则返回 `false` |
| `size_type size() const` | 返回栈中的元素数目 |
| `T& top()` | 返回指向栈顶元素的引用 |
| `void push(const T& x)` | 在栈顶部插入 `x` |
| `void pop()` | 删除栈顶元素 |

> **避坑提示 & 原书勘误：**
> - 无论是 `queue` 还是 `stack`，**`pop()` 都只删元素、返回 `void`**，不会把弹出的值返回给你（这是为了保证异常安全）。取值必须先调 `front()` / `top()`，再调 `pop()`。
> - 原书 16.4.5 节误写 `stack` 默认底层容器为 `vector`——实际上 C++ 标准中 `stack` 和 `queue` 的默认底层容器都是 `deque`，只有 `priority_queue` 默认是 `vector`（当然你也可以显式写成 `std::stack<int, std::vector<int>>`）。

#### `array<T, N>`（`<array>`，C++11）

编译期定长数组，不支持 `push_back`/`insert` 这类改变长度的操作，所以严格来说不算完整的动态容器；但它提供 `[]`、`at()`、`begin()`/`end()`，可以直接套用 `copy`、`sort`、`for_each` 等 STL 算法，是内置 C 数组的更安全替代品。

### 16.4.6 关联容器与无序关联容器

**关联容器（Associative Container）**把值与键（`X::key_type`）绑定，底层通常用平衡搜索树（红黑树）实现：插入时不能自己指定位置，容器自动按键排序，换来的是 `O(log N)` 的快速查找与插入删除。

标准库提供 4 种有序关联容器：

| 容器 | 头文件 | 存什么 | 允许重复键？ |
| --- | --- | --- | --- |
| `set` | `<set>` | 值本身就是键 | 否 |
| `multiset` | `<set>` | 值本身就是键 | 是 |
| `map` | `<map>` | `pair<const Key, Value>` | 否 |
| `multimap` | `<map>` | `pair<const Key, Value>` | 是 |

默认都用 `std::less<Key>` 排序（可通过模板参数替换比较器）。实战中记住这几个高频接口：

- **`set` 集合运算与范围查找**：通用算法 `set_union`、`set_intersection`、`set_difference` 接受 5 个迭代器（两个有序输入区间 + 一个输出迭代器），任何排好序的区间都能用，而 `set` 天生有序。注意把并集写入空集合 `C` 时，**绝对不能把 `C.begin()` 当输出迭代器**：一来 `set` 的键是只读常量，二来 `C` 根本没有空间，必须改用插入迭代器 `std::inserter(C, C.begin())`。另外，`lower_bound(k)` 返回第一个**不小于 `k`** 的位置，`upper_bound(k)` 返回第一个**大于 `k`** 的位置，合起来正好切出闭区间 `[b, f]` 的左闭右开迭代器段。
- **`multimap` 查同键多值**：插入元素是 `pair<const Key, Value>`（通过 `it->first` 和 `it->second` 访问）；`count(k)` 查某个键有几条记录；`equal_range(k)` 返回一对迭代器 `pair<iter, iter>`，正好圈出所有键等于 `k` 的区间 `[range.first, range.second)`：

  ```cpp
  auto range = codes.equal_range(718);
  for (auto it = range.first; it != range.second; ++it) {
      std::cout << it->second << '\n';
  }
  ```

> **高频大坑：** 普通 `map` 支持下标 `m[key]`，非常方便，但如果你只是**查**一个键在不在，千万别写 `if (m[key] == 0)`——只要 `key` 不存在，`operator[]` 会**顺手帮你插入一条默认构造的新记录**！只读查询一律用 `m.find(key) != m.end()`（或 C++20 的 `m.contains(key)`）。

**无序关联容器（C++11）**：`unordered_set`、`unordered_multiset`、`unordered_map`、`unordered_multimap`（分别在 `<unordered_set>` 和 `<unordered_map>` 中）。它们同样按键查值，但底层换成了**哈希表**，不再保证按键有序，换来的是平均 `O(1)` 的查找、插入和删除速度（最坏哈希冲突时退化到 `O(N)`）。不需要顺序时，哈希容器往往比红黑树容器更快。

---

## 16.5 函数对象（函数符 Functor）

### 16.5.1 什么是函数符与五大概念

凡是能放在 `()` 左边像函数一样调用的东西，在 STL 里都叫**函数对象**或**函数符（functor）**，包括：普通函数名、函数指针、以及重载了 `operator()` 的类对象。

像 `for_each` 这样的算法之所以全都能接，是因为它把回调参数做成了模板参数 `Function`，模板实例化时不管 `f` 是函数指针还是类对象，执行 `f(*it)` 全都合法。

按参数个数和返回值，STL 定义了 5 个函数符概念：

- **生成器（Generator）**：0 个参数。
- **一元函数（Unary Function）**：1 个参数。
- **二元函数（Binary Function）**：2 个参数。
- **谓词（Predicate）**：返回 `bool` 的一元函数。
- **二元谓词（Binary Predicate）**：返回 `bool` 的二元函数。

比起普通函数指针，**类函数符最大的杀手锏是“能带状态”**。比如 `list::remove_if()` 只接受一个单参数谓词，如果想按不同阈值删掉“大于 100”或“大于 200”的元素，普通函数只能写死两个函数；写成类函数符，把阈值存进成员变量就行：

```cpp
template <class T>
class TooBig {
private:
    T cutoff;
public:
    TooBig(const T & t) : cutoff(t) {}
    bool operator()(const T & v) const { return v > cutoff; }
};

std::list<int> yadayada{50, 100, 90, 180, 60, 210, 415};
TooBig<int> f100(100);
yadayada.remove_if(f100);             // 具名函数对象：删掉 > 100 的元素
yadayada.remove_if(TooBig<int>(200)); // 匿名临时函数对象：删掉 > 200 的元素
```

此外，编译器对类函数符的 `operator()` 往往比对间接调用的函数指针更容易做内联优化。

### 16.5.2 预定义函数符

看 `std::transform()` 的两个版本：

- 4 参数版：`transform(first, last, out, unary_op)`，对单区间每个元素做一元变换（如求 `sqrt`）写入 `out`。
- 5 参数版：`transform(first1, last1, first2, out, binary_op)`，把两个区间对应元素两两交给二元函数计算写入 `out`（第二个区间至少和第一个一样长）。

如果想把两个 `vector<double>` 对应元素相加，没法直接把内置运算符 `+` 当参数传给 `transform`。为此，头文件 `<functional>` 把 C++ 所有内置算术、关系、逻辑运算符都封装成了类模板函数符，直接传匿名临时对象 `std::plus<double>()` 就行：

**表 16.12 运算符和相应的函数符**

| 运算符 | 相应的函数符 |
| --- | --- |
| `+` | `plus` |
| `-`（二元减） | `minus` |
| `*` | `multiplies` |
| `/` | `divides` |
| `%` | `modulus` |
| `-`（一元取负） | `negate` |
| `==` | `equal_to` |
| `!=` | `not_equal_to` |
| `>` | `greater` |
| `<` | `less` |
| `>=` | `greater_equal` |
| `<=` | `less_equal` |
| `&&` | `logical_and` |
| `\|\|` | `logical_or` |
| `!` | `logical_not` |

> 注：早期老式 C++ 实现里乘法函数符曾叫 `times`，标准统一为 `multiplies`。这些函数符既适用于内置类型，也适用于重载了对应运算符的自定义类型。

### 16.5.3 自适应函数符与函数适配器

表 16.12 里的预定义函数符在 C++98 中都属于**自适应函数符（Adaptable Functor）**——它们内部提供了 `result_type`、`first_argument_type`、`second_argument_type` 这几个 `typedef`，用来向外部暴露自己的返回类型和参数类型。

为什么要暴露这些类型？是为了让**函数适配器**能把二元函数改造成一元函数。比如想把数组里每个数乘以 `2.5`，`multiplies<double>()` 是二元的，4 参数 `transform` 要的却是一元的；STL 早期就靠 `binder1st` / `binder2nd`（以及助手函数 `bind1st` / `bind2nd`）把其中一个参数钉死：

```cpp
// 把 multiplies<double>() 的第一个参数固定为 2.5，适配成一元函数
std::transform(gr8.begin(), gr8.end(), out,
               std::bind1st(std::multiplies<double>(), 2.5));
```

- `bind1st(f2, val)`：把 `val` 钉在第一参，调用 `f1(x)` 等价于 `f2(val, x)`。
- `bind2nd(f2, val)`：把 `val` 钉在第二参，调用 `f1(x)` 等价于 `f2(x, val)`。

> **现代补充：** `bind1st` / `bind2nd` 和老式自适应 `typedef` 体系在 C++11 已弃用、**C++17 已彻底移除**！现代 C++ 直接写 Lambda 表达式即可，比如 `std::transform(gr8.begin(), gr8.end(), out, [](double x) { return 2.5 * x; });`，可读性甩适配器十条街。另外 C++14 还引入了透明函数符（如 `std::plus<>()`、`std::greater<>()`），连模板类型参数都省了。

---

## 16.6 算法

### 16.6.1 四大算法分组与通用设计约定

STL 把所有通用算法分成了 4 组，前 3 组在 `<algorithm>`，第 4 组在 `<numeric>`：

1. **非修改式序列操作**：只读遍历，不改元素内容和顺序（如 `find`、`for_each`、`count`）。
2. **修改式序列操作**：可改元素值或重排顺序（如 `transform`、`copy`、`replace`、`random_shuffle`）。
3. **排序和相关操作**：排序、二分查找、有序集合运算、排列组合等（如 `sort`、`set_union`、`next_permutation`）。
4. **通用数字运算（`<numeric>`）**：区间累加（`accumulate`）、内积（`inner_product`）、前缀和（`partial_sum`）、相邻差（`adjacent_difference`）。

读算法原型时，记住 STL 的三套命名默契，查文档基本不用死背：

- **模板参数名就是概念提示**：像 `InputIterator`、`ForwardIterator`、`Predicate` 本质上和 `T`、`U` 一样只是模板形参名，C++98/11 编译器本身不按名字校验，传错迭代器只会甩你一屏模板展开报错（直到 C++20 引入语言级 Concepts 才真正解决）。
- **就地版 vs `_copy` 版**：就地算法（如 `replace`）直接覆盖原容器，通常要求正向迭代器；带 `_copy` 后缀的复制版（如 `replace_copy`）多接一个输出迭代器，输入端只要只读输入迭代器，并统一返回**输出区间的超尾迭代器**。`transform` 比较灵活，输出迭代器既可以指向新容器，也可以直接指向输入起点原地覆盖。
- **值匹配 vs `_if` 谓词版**：普通版本按 `==` 匹配特定值（如 `replace`、`find`、`count`），带 `_if` 后缀的版本把固定值换成一元谓词（如 `replace_if`、`replace_copy_if`）。

### 16.6.2 STL 与 `string` 协作

`string` 虽然不算正统 STL 容器，但设计时特意配齐了 `begin()`、`end()`、`rbegin()`、`rend()`，所以可以直接喂给 STL 算法。比如求一个单词字母的全排列：

```cpp
std::string letters = "awl";
std::sort(letters.begin(), letters.end()); // 先排成字典序最小，才能穷举全部排列
do {
    std::cout << letters << '\n';
} while (std::next_permutation(letters.begin(), letters.end()));
```

`next_permutation()` 会原地把区间变成字典序下的**下一个唯一排列**，如果已经到了最大排列就绕回最小排列并返回 `false`。因为它自动跳过重复排列，`"awl"` 会输出 6 种，而带重复字母的 `"all"` 只输出 3 种。

### 16.6.3 成员函数 vs 通用算法（经典 `erase-remove` 惯用法）

当容器成员函数和通用 STL 算法撞名时（比如 `list::remove` vs `std::remove`，`list::sort` vs `std::sort`，`set::find` vs `std::find`），**优先选成员函数**。成员函数了解容器内部结构，既跑得更快，又能直接修改容器大小。

最经典的反面教材就是 `std::remove()`——新手几乎百分百会栽在这儿：**对 `vector` 或 `list` 调 `std::remove(v.begin(), v.end(), 4)` 后，容器的 `size()` 纹丝不动！**

原因其实特别朴素：`std::remove` 拿到手的只有一对迭代器，**它根本不知道、也碰不到容器对象本身**，当然没权限去收缩容器长度或释放链表节点。它能干的，只是把所有不等于 `4` 的元素往前挪紧，然后返回一个指向“新逻辑末尾”的迭代器；后面多出来的尾巴依然占着坑，里面的值处于有效但未指定状态。要真正删掉尾巴，必须再把返回的迭代器交给容器自己的 `erase()`：

```mermaid
graph TD
    A["初始 vector: 4, 5, 4, 2, 3 (size = 5)"] --> B["第一步: auto tail = std::remove(v.begin(), v.end(), 4)"]
    B --> C["保留元素前移: 5, 2, 3；残留区: ?, ? (size 仍为 5)"]
    C --> D["第二步: v.erase(tail, v.end())"]
    D --> E["容器真正收缩: 5, 2, 3 (size = 3)"]

    F["对照 list::remove(4)"] --> G["成员函数直接摘除节点并释放，一步到位 (size 直接变 3)"]
```

把两步合在一行，就是 C++ 里大名鼎鼎的 **erase-remove 惯用法**：

```cpp
std::vector<int> v{4, 5, 4, 2, 3};
v.erase(std::remove(v.begin(), v.end(), 4), v.end()); // v 变为 {5, 2, 3}
```

> **现代补充：** C++20 终于为序列容器补上了非成员统一删除函数 `std::erase(v, 4)` 和 `std::erase_if(v, pred)`，不用再每次手写两遍 `v.end()` 了。

### 16.6.4 综合运用 STL（词频统计示例拆解）

原书 `usealgo.cpp` 把这一章的组件串成了一个完整的词频统计小工具：

1. 用 `vector<string>` 按原样保存用户输入的每个单词。
2. 用 `transform()` 配合转小写函数 + `insert_iterator` 把单词塞进 `set<string>`——既保住了原始 `vector` 不被原地排序破坏，又借助 `set` 自动完成了**排序 + 去重**。
3. 遍历 `set` 里的每个词，用 `std::count()` 统计它在原始 `vector` 里出现的次数，写进 `map<string, int>`（`wordmap[*si] = count(...)`）。

这里藏着两个很实用的工程细节：

- **别直接把 `std::tolower` 传给 `transform`**：`<cctype>` 的 `tolower` 原型是 `int tolower(int)`，且 `<locale>` 里还有同名重载模板，直接传名字给 `transform` 经常触发重载解析失败。包一层 `char toLower(char ch) { return static_cast<char>(std::tolower(static_cast<unsigned char>(ch))); }`（转 `unsigned char` 可避免负值 `char` 触发未定义行为）是最稳的做法。
- **算法复杂度优化**：原书示例为了演示 `set` + `count` 协作，对 `set` 里的每个词都扫一遍整个 `vector`，时间复杂度是 `O(W × N)`。如果实际业务只关心词频，读入时转完小写直接 `++wordmap[word]`，一遍扫完只要 `O(N log W)`。

> **顺手纠错：** 原书 16.6 节开头顺口提了一句“可以用 `==` 比较不同类型的容器，如 `deque` 和 `vector`”，这并不成立——容器重载的 `operator==` 只能比较**相同类型**的容器；要比较不同容器的内容是否一致，应使用 `std::equal()` 算法。

---

## 16.7 其他库

除 STL 外，C++ 还为特定场景准备了专用模板，比如复数库 `<complex>`、C++11 随机数库 `<random>`、数值数组 `<valarray>` 和初始化列表 `<initializer_list>`。

### 16.7.1 `vector`、`valarray` 与 `array`

C++ 里一下子冒出三个“数组”模板，初学者很容易懵。其实它们由不同小组设计，各干各的活：

| 特性 | `std::vector<T>` | `std::valarray<T>` | `std::array<T, N>` |
| --- | --- | --- | --- |
| 头文件 | `<vector>` | `<valarray>` | `<array>` |
| 长度能否动态变 | 能（`push_back` 自动扩容） | 只能手动 `resize()`，不支持 `push_back`/`insert` | 不能，编译期固定 |
| 所属体系 | 正统 STL 容器 | 独立数值计算库（非 STL 容器） | 替代内置数组，兼容大部分 STL 算法 |
| 逐元素数学运算 | 无，需手动循环或 `transform` | 原生支持 `+`、`*`、`log()`、`apply()` 等 | 无 |
| `begin()`/`end()` | 成员函数 | **无成员函数**，C++11 提供非成员 `std::begin()`/`std::end()` | 成员函数 |

`valarray` 最大的好处是写数值表达式干净利落：

```cpp
std::valarray<double> vad1{1.0, 2.0, 3.0};
std::valarray<double> vad2{4.0, 5.0, 6.0};
std::valarray<double> vad3 = vad1 + vad2;             // 对应元素相加
vad3 = 2.0 * (vad1 + 3.0 * std::log(vad2));           // 复杂逐项公式一行搞定
std::valarray<bool> mask = (vad1 > 1.5);              // 生成布尔掩码数组
double total = vad1.sum();                            // 还自带 size / min / max / apply
```

> **避坑提示（把 STL 算法用在 `valarray` 上）：** `valarray` 没有 `.begin()` / `.end()` 成员方法，也不能像普通数组那样写 `vad + N`。有人图省事写 `sort(&vad[0], &vad[size])`，但标准**并未定义 `valarray` 越界取超尾下标 `&vad[size]` 的行为**，在特殊内存布局下可能踩雷。正确写法是用 C++11 新增的非成员函数 `std::sort(std::begin(vad), std::end(vad))`。

`valarray` 还有一个很巧的切片工具 **`std::slice(start, count, stride)`**（起始下标、元素个数、步长/跨距），可以把一维 `valarray` 当成二维矩阵切片来用。比如把 4 行 3 列共 12 个元素按行拉平存进 `valarray<int> valint(12)`：

- `slice(0, 3, 1)`：取下标 `0, 1, 2`（第 1 行）。
- `slice(1, 4, 3)`：取下标 `1, 4, 7, 10`（第 2 列）。

注意 `valint[slice(1, 4, 3)]` 返回的是一个代理类型（`slice_array`），可以直接整体赋值（`valint[slice(1, 4, 3)] = 10;`），但**没有定义 `+` 运算符**；要把两列相加，得先显式转成真正的 `valarray` 对象：

```cpp
// 把第 2 列和第 3 列相加，结果写回第 1 列
valint[std::slice(0, 4, 3)] =
    std::valarray<int>(valint[std::slice(1, 4, 3)]) +
    std::valarray<int>(valint[std::slice(2, 4, 3)]);
```

多维切片还可以用更通用的 `std::gslice`。

### 16.7.2 模板 `initializer_list`（C++11）

在 C++11 里，你可以直接用花括号初始化 STL 容器：

```cpp
std::vector<double> payments{45.99, 39.23, 19.95, 89.01};
```

背后干活的就是头文件 `<initializer_list>` 里的类模板 `std::initializer_list<T>`——只要类提供了接受 `initializer_list<T>` 的构造函数，就能吃下任意长度的同类型花括号列表。

使用它要注意三个规则：

1. **禁止隐式窄化转换**：元素类型不同时，允许无损拓宽（如 `int` 转 `double`），但绝不允许丢精度的窄化转换（`std::vector<int>{1, 5.5}` 编译报错）。
2. **圆括号 `()` vs 花括号 `{}` 的经典大坑**：如果一个类**同时**有普通构造函数和 `initializer_list` 构造函数，用 `{}` 初始化时会**优先死磕 `initializer_list` 构造函数**！

   ```cpp
   std::vector<int> a(3, 7); // 调 (size, val) 构造：得到 3 个 7，即 {7, 7, 7}
   std::vector<int> b{3, 7}; // 调 initializer_list 构造：得到 2 个元素，即 {3, 7}
   ```

   也正因如此，只有表示“变长序列”的类才应该提供 `initializer_list` 构造函数；像 `Position(int x, int y, int z)` 这种固定字段的类不要画蛇添足，这样 `Position{1, 2, 3}` 就能自然匹配三参构造函数。
3. **轻量且只读**：`initializer_list<T>` 提供 `begin()`、`end()`、`size()`，迭代器和元素都是 `const`（不能通过它修改列表里的元素）。对象本身极小（通常是两个指针，或一个指针加一个长度），拷贝它只拷贝外壳、不深拷贝底层元素，所以 STL 和日常代码都习惯直接**按值传递**：

   ```cpp
   double sum(std::initializer_list<double> il) {
       double tot = 0;
       for (auto p = il.begin(); p != il.end(); ++p)
           tot += *p;
       return tot;
   }
   // 可直接传花括号字面量 sum({2, 3, 4})，也可传 initializer_list 变量
   ```

---

## 16.9 复习题

<details>
<summary>第 1 题 · 用 string 重写类</summary>

1．考虑下面的类声明：

```cpp
class RQ1
{
private:
    char * st;       // points to C-style string
public:
    RQ1() { st = new char [1]; strcpy(st,""); }
    RQ1(const char * s)
    {st = new char [strlen(s) + 1]; strcpy(st, s); }
    RQ1(const RQ1 & rq)
    {st = new char [strlen(rq.st) + 1]; strcpy(st, rq.st); }
    ~RQ1() {delete [] st};
    RQ & operator=(const RQ & rq);
    // more stuff
};
```

将它转换为使用string对象的声明。哪些方法不再需要显式定义？

> **原书核对**　原图把类名写作 `RQ1`，赋值运算符处写作 `RQ`，析构函数里分号的位置也有排印问题。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 2 题 · 两种字符串的差异</summary>

2．在易于使用方面，指出string对象至少两个优于C-风格字符串的地方。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 3 题 · 字符串转大写</summary>

3．编写一个函数，用string对象作为参数，将string对象转换为全部大写。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 4 题 · 检查 auto_ptr 用法</summary>

4．从概念上或语法上说，下面哪个不是正确使用auto_ptr的方法（假设已经包含了所需的头文件）？

```cpp
auto_ptr<int> pia(new int[20]);
auto_ptr<string> (new string);
int rigue = 7;
auto_ptr<int>pr(&rigue);
auto_ptr dbl (new double);
```

**我的解答**

```cpp

```

</details>

<details>
<summary>第 5 题 · 栈与高尔夫球袋</summary>

5．如果可以生成一个存储高尔夫球棍（而不是数字）的栈，为何它（从概念上说）是一个坏的高尔夫袋子？

**我的解答**

```cpp

```

</details>

<details>
<summary>第 6 题 · set 与逐洞成绩</summary>

6．为什么说对于逐洞记录高尔夫成绩来说，set容器是糟糕的选择？

**我的解答**

```cpp

```

</details>

<details>
<summary>第 7 题 · 指针与迭代器</summary>

7．既然指针是一个迭代器，为什么STL设计人员没有简单地使用指针来代替迭代器呢？

**我的解答**

```cpp

```

</details>

<details>
<summary>第 8 题 · 迭代器与泛型算法</summary>

8．为什么STL设计人员仅定义了迭代器基类，而使用继承来派生其他迭代器类型的类，并根据这些迭代器类来表示算法？

> **原书核对**　此处为中文版漏译了“没有”，英文原意为“为什么 STL 设计人员**没有**仅定义一个迭代器基类，再通过继承派生其他迭代器类，并基于这些迭代器类来编写算法？”。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 9 题 · vector 的使用场景</summary>

9．给出vector对象比常规数组方便的3个例子。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 10 题 · 从 vector 换成 list</summary>

10．如果程序清单16.9是使用list（而不是vector）实现的，则该程序的哪些部分将是非法的？非法部分能够轻松修复吗？如果可以，如何修复呢？

> **清单位置**　16.9 `vect3.cpp`（PDF 第 1436 页）

**我的解答**

```cpp

```

</details>

<details>
<summary>第 11 题 · TooBig 函数对象</summary>

11．假设有程序清单16.15所示的函数符TooBig，下面的代码有何功能？赋给bo的是什么值？

```cpp
bool bo = TooBig<int>(10)(15);
```

> **清单位置**　16.15 `functor.cpp`（PDF 第 1492 页）

**我的解答**

```cpp

```

</details>

## 16.10 编程练习

<details>
<summary>第 1 题 · 判断回文</summary>

1．回文指的是顺读和逆读都一样的字符串。例如，“tot”和“otto”都是简短的回文。编写一个程序，让用户输入字符串，并将字符串引用传递给一个bool函数。如果字符串是回文，该函数将返回true，否则返回false。此时，不要担心诸如大小写、空格和标点符号这些复杂的问题。即这个简单的版本将拒绝“Otto”和“Madam，I'm Adam”。请查看附录F中的字符串方法列表，以简化这项任务。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 2 题 · 忽略大小写和标点的回文</summary>

2．与编程练习1中给出的问题相同，但要考虑诸如大小写、空格和标点符号这样的复杂问题。即“Madam，I'm Adam”将作为回文来测试。例如，测试函数可能会将字符串缩略为“madamimadam”，然后测试倒过来是否一样。不要忘了有用的cctype库，您可能从中找到几个有用的STL函数，尽管不一定非要使用它们。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 3 题 · 从文件加载单词</summary>

3．修改程序清单16.3，使之从文件中读取单词。一种方案是，使用`vector<string>`对象而不是string数组。这样便可以使用push_back( )将数据文件中的单词复制到`vector<string>`对象中，并使用size( )来确定单词列表的长度。由于程序应该每次从文件中读取一个单词，因此应使用运算符`>>`而不是getline( )。文件中包含的单词应该用空格、制表符或换行符分隔。

> **清单位置**　16.3 `hangman.cpp`（PDF 第 1394 页）

**我的解答**

```cpp

```

</details>

<details>
<summary>第 4 题 · 数组排序去重</summary>

4．编写一个具有老式风格接口的函数，其原型如下：

```cpp
int reduce(long ar[], int n);
```

实参应是数组名和数组中的元素个数。该函数对数组进行排序，删除重复的值，返回缩减后数组中的元素数目。请使用STL函数编写该函数（如果决定使用通用的unique( )函数，请注意它将返回结果区间的结尾）。使用一个小程序测试该函数。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 5 题 · 泛型排序去重</summary>

5．问题与编程练习4相同，但要编写一个模板函数：

```cpp
template <class T>
int reduce(T ar[], int n);
```

在一个使用long实例和string实例的小程序中测试该函数。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 6 题 · 用 queue 模拟排队</summary>

6．使用STL queue模板类而不是第12章的Queue类，重新编写程序清单12.12所示的示例。

> **清单位置**　12.12 `bank.cpp`（PDF 第 998 页）

**我的解答**

```cpp

```

</details>

<details>
<summary>第 7 题 · 随机选号</summary>

7．彩票卡是一个常见的游戏。卡片上是带编号的圆点，其中一些圆点被随机选中。编写一个lotto( )函数，它接受两个参数。第一个参数是彩票卡上圆点的个数，第二个参数是随机选择的圆点个数。该函数返回一个`vector<int>`对象，其中包含（按排列后的顺序）随机选择的号码。例如，可以这样使用该函数：

```cpp
vector<int> winners;
winners = Lotto(51,6);
```

这样将把一个矢量赋给winner，该矢量包含1～51中随机选定的6个数字。注意，仅仅使用rand( )无法完成这项任务，因它会生成重复的值。提示：让函数创建一个包含所有可能值的矢量，使用random_shuffle( )，然后通过打乱后的矢量的第一个值来获取值。编写一个小程序来测试这个函数。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 8 题 · 合并邀请名单</summary>

8．Mat和Pat希望邀请他们的朋友来参加派对。他们要编写一个程序完成下面的任务。

让Mat输入他朋友的姓名列表。姓名存储在一个容器中，然后按排列后的顺序显示出来。

让Pat输入她朋友的姓名列表。姓名存储在另一个容器中，然后按排列后的顺序显示出来。

创建第三个容器，将两个列表合并，删除重复的部分，并显示这个容器的内容。

**我的解答**

```cpp

```

</details>

<details>
<summary>第 9 题 · 比较两种容器的排序耗时</summary>

9．相对于数组，在链表中添加和删除元素更容易，但排序速度更慢。这就引出了一种可能性：相对于使用链表算法进行排序，将链表复制到数组中，对数组进行排序，再将排序后的结果复制到链表中的速度可能更快；但这也可能占用更多的内存。请使用如下方法检验上述假设。

a．创建大型`vector<int>`对象vi0，并使用rand( )给它提供初始值。

b．创建`vector<int>`对象vi和`list<int>`对象li，它们的长度都和初始值与vi0相同。

c．计算使用STL算法sort( )对vi进行排序所需的时间，再计算使用list的方法sort( )对li进行排序所需的时间。

d．将li重置为排序的vi0的内容，并计算执行如下操作所需的时间：将li的内容复制到vi中，对vi进行排序，并将结果复制到li中。

> **原书核对**　步骤 d 中的“排序的 vi0”为中文版漏译“未”字，英文原意为“未排序的 `vi0`”（`unsorted contents of vi0`）。

要计算这些操作所需的时间，可使用ctime库中的clock( )。正如程序清单5.14演示的，可使用下面的语句来获取开始时间：

```cpp
clock_t start = clock();
```

再在操作结束后使用下面的语句获取经过了多长时间：

```cpp
clock_t end = clock();
cout << (double)(end - start)/CLOCKS_PER_SEC;
```

这种测试并非绝对可靠，因为结果取决于很多因素，如可用内存量、是否支持多处理以及数组（列表）的长度（随着要排序的元素数增加，数组相对于列表的效率将更明显）。另外，如果编译器提供了默认生成方式和发布生成方式，请使用发布生成方式。鉴于当今计算机的速度非常快，要获得有意义的结果，可能需要使用尽可能大的数组。例如，可尝试包含100000、1000000和10000000个元素。

> **清单位置**　5.14 `waiting.cpp`（PDF 第 331 页）

**我的解答**

```cpp

```

</details>

<details>
<summary>第 10 题 · 书籍的多种排序方式</summary>

10．请按如下方式修改程序清单16.9（vect3.cpp）。

a．在结构Review中添加成员price。

b．不使用`vector<Review>`来存储输入，而使用`vector<shared_ptr<Review>>`。别忘了，必须使用new返回的指针来初始化shared_ptr。

c．在输入阶段结束后，使用一个循环让用户选择如下方式之一显示书籍：按原始顺序显示、按字母表顺序显示、按评级升序显示、按评级降序显示、按价格升序显示、按价格降序显示、退出。

下面是一种可能的解决方案：获取输入后，再创建一个shared_ptr矢量，并用原始数组初始化它。定义一个对指向结构的指针进行比较的`operator < ( )`函数，并使用它对第二个矢量进行排序，让其中的shared_ptr按其指向的对象中的书名排序。重复上述过程，创建按rating和price排序的shared_ptr矢量。请注意，通过使用rbegin()和rend()，可避免创建按相反的顺序排列的shared_ptr矢量。

> **清单位置**　16.9 `vect3.cpp`（PDF 第 1436 页）

**我的解答**

```cpp

```

</details>
