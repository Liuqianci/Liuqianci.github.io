---
published: false
title: 第二章 Unicode
tags:
    - Windows核心编程
categories:
    - Windows核心编程
    - 程序员必读
    - Unicode
---

Windows 底层几乎所有核心文本接口都围绕 Unicode 构建，这本书后面的每一章也都会和它打交道。搞清楚字符集演进、Windows 的 A/W 两套 API 机制以及正确的编码转换姿势，是写 Windows C/C++ 程序绕不开的第一课。

## 一、字符集演进与 Unicode

### 1. 从单字节到 DBCS 的痛点

早年写 C 程序，大家习惯把字符串当成以 `0`（NUL）结尾的单字节数组，`strlen` 数一下到 `0` 为止有多少字节，就是有多少字符。但单字节最多只能表示 256 个符号，放英文够用，碰上中文、日文、韩文这些动辄上万字的文字就彻底捉襟见肘。

为了兼容旧的单字节体系，后来出现了**双字节字符集（DBCS）**：同一个字符串里，英文等符号占 1 个字节，汉字等字符占 2 个字节。比如日文代码页里，如果一个字节落在 `0x81–0x9F` 或 `0xE0–0xFC` 之间，它只是“前导字节（Lead Byte）”，必须连着下一个字节一起看才能确定是什么字。

这种变长混排写起代码来非常折磨人：
- `strlen` 只能算出**字节数**，算不出真实字符数；标准 ANSI C 库没有提供 DBCS 操作函数（MSVC 的运行库倒是补充了 `_mbslen` 等多字节函数）。
- 指针不能随便 `p++` 或 `p--`，往前退一个字节很可能刚好劈在某个双字节字符的中间。

为此，Windows 提供了一组辅助函数来安全地遍历 DBCS 字符串：

| 函数原型 | 作用 |
| --- | --- |
| `PTSTR CharNext(PCTSTR pszCurrentChar);` | 返回字符串中下一个字符的地址（自动跳过 1 或 2 字节） |
| `PTSTR CharPrev(PCTSTR pszStart, PCTSTR pszCurrentChar);` | 必须传入字符串起始地址 `pszStart` 来确定边界，返回上一个字符的地址 |
| `BOOL IsDBCSLeadByte(BYTE bTestChar);` | 判断该字节在当前系统 ANSI 代码页下是不是 DBCS 字符的前导字节 |

### 2. Unicode：统一的宽字符集

DBCS 的各种辅助函数终究只是打补丁。1988 年 Apple 和 Xerox 提出了 Unicode 标准，1991 年成立 Unicode 联盟统一维护。

在早期设计中，Unicode 用统一的 **16 位（2 字节）** 表示每一个字符，总共提供 65,536 个**代码点（Code Point）**——也就是字符在编码空间里的编号。不需要区分前导字节，遍历字符串直接递增、递减宽字符指针即可，彻底告别 `CharNext` / `CharPrev`。

书中列出了部分 16 位 Unicode 代码点的区域划分：

| 16 位代码区间 | 对应字符区域 | 16 位代码区间 | 对应字符区域 |
| --- | --- | --- | --- |
| `0000–007F` | ASCII | `0300–036F` | 通用区分标志 |
| `0080–00FF` | 拉丁文 1 字符 | `0400–04FF` | 西里尔字母（俄文等） |
| `0100–017F` | 欧洲拉丁文 | `0530–058F` | 亚美尼亚文 |
| `0180–01FF` | 扩充拉丁文 | `0590–05FF` | 希伯来文 |
| `0250–02AF` | 标准拼音 | `0600–06FF` | 阿拉伯文 |
| `02B0–02FF` | 修改型字母 | `0900–097F` | 梵文 |

> **现代补充：** 65,536 个码位后来也不够装下全世界所有文字和 Emoji 了。Windows 实际采用的是 **UTF-16** 编码：基本多文种平面（BMP）内的字符占 1 个 `WCHAR`（16 位码元），超出 BMP 的补充字符（如常见 Emoji `😀`）需要用一对**代理对（Surrogate Pair）**表示，占 2 个 `WCHAR`。所以按码元遍历指针加减没问题，但涉及到按“视觉字符”截断或反转字符串时，要注意别把代理对劈开了。

### 3. 为什么一定要用 Unicode

哪怕你的程序现在只面向单一语言市场，从一开始按 Unicode 写也能省掉以后重构的麻烦。核心好处有三点：
1. **跨语言数据交换无障碍**：同一段文本里混排中、英、日、俄文不会因为代码页不同而乱码。
2. **单一二进制支持多语言**：同一个 `.exe` 或 `.dll` 文件配合不同语言资源就能在全球发行。
3. **运行效率更高**：直接对接 Windows 原生宽字符内核，省去了隐式的内存分配与字符集转换开销。

---

## 二、Windows 平台与 COM 对 Unicode 的支持

### 1. Windows NT/2000 内部的 A/W 转换机制

Windows 2000（以及整个 NT 家族，包括今天的 Windows 10/11）从底层内核就是完全基于 Unicode 构建的。创建窗口、绘制文本、操作文件等核心函数原生只认宽字符串。

那为什么传 ANSI 字符串也能跑？因为 Windows 同时提供了带 `A` 后缀（ANSI）和带 `W` 后缀（Wide）两套入口。当你调用 `CreateWindowExA` 传入 ANSI 字符串时，系统内部其实做了一层**翻译层（Thunk）**：

```mermaid
flowchart TD
    A["应用程序调用 CreateWindowExA(ANSI 字符串)"] --> B["系统在进程默认堆中分配临时缓冲区"]
    B --> C["将类名和窗口标题从 ANSI 转换为 Unicode"]
    C --> D["内部调用真正的 CreateWindowExW"]
    D --> E["释放临时堆缓冲区"]
    E --> F["将 HWND 返回给应用程序"]
```

如果调用的是往缓冲区写字符串的 ANSI 函数（例如读取窗口标题），返回前系统还得反过来把 Unicode 转回 ANSI 再拷贝给你。**这些转换全程静默发生，既吃内存又拖慢速度**。从头写 Unicode 程序，就能直接走 `W` 版本，把这层开销彻底省掉。

### 2. 历史平台差异与 COM

原书成书时还需要兼顾 Windows 98 和 Windows CE，不同平台的差异非常明显：

| 平台 | 内核字符集 | API 支持情况 |
| --- | --- | --- |
| **Windows 2000（及后续 NT 系统）** | 原生 Unicode | 同时支持 `W` 和 `A` 两套 API，`A` 版内部转调 `W` 版 |
| **Windows 98** | 继承自 16 位 Windows，原生 ANSI | 绝大多数 `W` 函数只是空壳，调用直接失败，`GetLastError()` 返回 `ERROR_CALL_NOT_IMPLEMENTED`；仅 `MessageBoxW`、`TextOutW`、`ExtTextOutW`、`FindResourceW`、`lstrlenW`、`MultiByteToWideChar`/`WideCharToMultiByte` 等十几个函数可用，且存在字体、栈破坏等兼容坑 |
| **Windows CE** | 原生 Unicode | 为控制嵌入式设备体积，彻底砍掉了所有 ANSI 版 Windows API |

另外在 **COM** 组件边界上，微软将 COM 迁移到 Win32 时做了一个很坚决的决定：**所有接受字符串的 COM 接口方法一律只用 Unicode**。在 NT/2000 上写 Unicode 程序调用 COM 无缝对接；以前在 Windows 98 上写 ANSI 程序调 COM，则不得不写大量来回转换的胶水代码。

> **现代补充：** Windows 98 和 Windows CE 早已退出历史舞台，如今开发桌面/服务端 Windows 程序不需要再纠结 ANSI 兼容，新项目直接全面使用 Unicode 即可。

---

## 三、用同一份源码编译 ANSI 与 Unicode 版本

为了方便旧代码平滑迁移，微软在 C 运行库和 Windows 头文件里设计了一套基于宏的切换机制：只要定义（或不定义）`UNICODE` 和 `_UNICODE`，同一份源码就能分别编译出 Unicode 版或 ANSI 版。

### 1. C 运行期库（CRT）与 `<tchar.h>`

标准 C 头文件 `<string.h>` 定义了宽字符类型 `wchar_t`（旧编译环境里是 `typedef unsigned short wchar_t;`，现代 C++ 中已是内建关键字），并提供了一套与 `str*` 对应的 `wcs*`（Wide Character String）函数：

| ANSI C 函数 | 等价 Unicode 函数 | 作用 |
| --- | --- | --- |
| `char* strcat(char*, const char*)` | `wchar_t* wcscat(wchar_t*, const wchar_t*)` | 字符串拼接 |
| `char* strchr(const char*, int)` | `wchar_t* wcschr(const wchar_t*, wchar_t)` | 查找字符 |
| `int strcmp(const char*, const char*)` | `int wcscmp(const wchar_t*, const wchar_t*)` | 字符串比较 |
| `char* strcpy(char*, const char*)` | `wchar_t* wcscpy(wchar_t*, const wchar_t*)` | 字符串拷贝 |
| `size_t strlen(const char*)` | `size_t wcslen(const wchar_t*)` | 计算字符串长度 |

> **避坑提醒：** `wcscat`、`wcslen`、`wcstok` 这些函数由 C 运行期库自己实现，不依赖操作系统内核。所以即便在当年不支持 Unicode API 的 Windows 98 上，CRT 的 `wcs*` 函数也完全能正常运行。

如果想让代码同时支持 ANSI 和 Unicode 编译，不要直接写死 `strcpy` 或 `wcscpy`，而是包含 `<tchar.h>`，使用通用类型 `TCHAR`、通用函数宏（如 `_tcscpy`、`_tcslen`）以及通用字面量宏 `_TEXT`：

```cpp
#include <tchar.h>

// 定义 _UNICODE 时展开为 wchar_t，否则展开为 char
TCHAR szString[100];

// 定义 _UNICODE 时 _TEXT(x) 展开为 L ## x，给字面量加上 L 前缀
const TCHAR* szError = _TEXT("Error");

// 单字符字面量同样需要用 _TEXT 包裹
if (szError[0] == _TEXT('J')) {
    // ...
}
```

如果不加 `L` 前缀，编译器默认把 `"Error"` 当作窄字符串处理，在开启 `_UNICODE` 时直接赋值给 `TCHAR*` 会触发编译报错。

### 2. Windows 头文件的数据类型与 API 宏

Windows 头文件定义了一套自己的字符与指针类型：

| 类型 | 含义 |
| --- | --- |
| `WCHAR` | 16 位 Unicode 字符 |
| `PWSTR` | 指向可写 Unicode 字符串的指针 |
| `PCWSTR` | 指向只读（`const`）Unicode 字符串的指针 |
| `PTSTR` | 通用字符串指针（定义 `UNICODE` 时为 `PWSTR`，否则为 `PSTR`） |
| `PCTSTR` | 通用只读字符串指针（定义 `UNICODE` 时为 `PCWSTR`，否则为 `PCSTR`） |

所有接受字符串的 Win32 API 实际上都在头文件里用宏做了分发。以 `WinUser.h` 中的 `CreateWindowEx` 为例：

```cpp
HWND WINAPI CreateWindowExW(DWORD dwExStyle, PCWSTR pClassName, PCWSTR pWindowName, ...);
HWND WINAPI CreateWindowExA(DWORD dwExStyle, PCSTR  pClassName, PCSTR  pWindowName, ...);

#ifdef UNICODE
#define CreateWindowEx CreateWindowExW
#else
#define CreateWindowEx CreateWindowExA
#endif
```

**特别注意两个宏的区别**：`_UNICODE`（带下划线）控制 C 运行库 `<tchar.h>`，`UNICODE`（不带下划线）控制 Windows 头文件。编译通用源码时**必须同时定义这两个宏**，否则 CRT 类型和 Win32 API 参数类型会直接打架：

```mermaid
flowchart LR
    M1["_UNICODE 宏"] --> CRT["CRT 头文件 tchar.h"]
    CRT --> C1["TCHAR / _TEXT() / _tcscpy()"]
    C1 -->|"已定义"| W1["wchar_t / L前缀字面量 / wcscpy()"]
    C1 -->|"未定义"| A1["char / 窄字面量 / strcpy()"]

    M2["UNICODE 宏"] --> WIN["Windows 头文件 windows.h"]
    WIN --> C2["PTSTR / TEXT() / CreateWindowEx()"]
    C2 -->|"已定义"| W2["PWSTR / L前缀字面量 / CreateWindowExW()"]
    C2 -->|"未定义"| A2["PSTR / 窄字面量 / CreateWindowExA()"]
```

关于 Win32 API 还有两个细节：
- **避开 16 位遗留函数**：像 `WinExec`、`OpenFile` 这些为兼容 16 位 Windows 保留的老函数**只有 ANSI 版本**，不接受 Unicode 字符串，应该一律改用 `CreateProcess` 和 `CreateFile`。
- **Shell 字符串函数（`ShlWApi.h`）**：Windows 在 `ShlWApi.h` 中还提供了一套 `StrCat`、`StrChr`、`StrCmp`、`StrCpy`（同样受 `UNICODE` 宏控制）。原书提到因为 `Explorer.exe` 已经把它们加载到内存里，调用它们可以略微减少内存占用。不过在现代开发中，这类不带缓冲区长度检查的函数容易引发溢出，更推荐使用安全字符串库 `<strsafe.h>`（如 `StringCchCopy`）或直接用 C++ `std::wstring`。

### 3. 改造代码的 6 条核心原则

把老的 ANSI 代码改造成 ANSI/Unicode 通用代码，遵循下面 6 条原则最稳妥：
1. 把文本串当作**字符数组**，而不是 `char` 数组或字节数组。
2. 文本字符和字符串统一用通用类型（`TCHAR`、`PTSTR`、`PCTSTR`）。
3. 真正的二进制数据缓冲区明确用字节类型（`BYTE`、`PBYTE`），千万别误改成 `TCHAR`。
4. 所有字符串和字符字面量都用 `TEXT(...)` 或 `_TEXT(...)` 包起来。
5. 做全局类型替换（例如把 `PSTR` 换成 `PTSTR`）。
6. **最容易踩坑的一条：严格区分“字符数”和“字节数”**。

第 6 条之所以危险，是因为**写错了编译器完全不会警告**：
- 传给 Win32 API 的缓冲区容量通常是**字符数**，不要传 `sizeof(szBuffer)`，而要传 `sizeof(szBuffer) / sizeof(TCHAR)`（现代 MSVC 可直接用 `_countof(szBuffer)`）。
- 用 `malloc` 或 `HeapAlloc` 申请内存时参数是**字节数**，一定要写成 `malloc(nCharacters * sizeof(TCHAR))`，漏乘 `sizeof(TCHAR)` 在 Unicode 下会直接少分一半内存导致堆越界。

---

## 四、Windows 文本处理、资源与编码检测

### 1. `lstr*` 系列与语言文化比较（`CompareString`）

Windows 核内提供了一组基础字符串函数（通过宏映射到 A/W 版）：

| 函数 | 功能说明 |
| --- | --- |
| `lstrcat` | 将源字符串追加到目标字符串末尾 |
| `lstrcmp` | 区分大小写比较两个字符串 |
| `lstrcmpi` | 不区分大小写比较两个字符串 |
| `lstrcpy` | 拷贝字符串到目标缓冲区 |
| `lstrlen` | 返回字符串长度（以字符/码元计，不含结尾 NUL） |

这里有个很重要的差异：**`lstrcmp` / `lstrcmpi` 和 CRT 的 `strcmp` / `wcscmp` 行为完全不同**。
- CRT 的 `strcmp` / `wcscmp` 只是机械地逐个比较字符的**编码数值**，适合做哈希键、协议字段或内部标识符比对。
- Windows 的 `lstrcmp` / `lstrcmpi` 底层调用的是 `CompareString`，它会通过 `GetThreadLocale()` 拿到当前线程的语言区域 ID（`LCID`），按照真实人类语言的字典序和语法规则来比较，更适合给用户看的列表排序。

`CompareString` 的原型如下：

```cpp
int CompareString(
    LCID   lcid,       // 语言 ID，通常由 GetThreadLocale() 获取
    DWORD  fdwStyle,   // 比较标志，0 表示默认（lstrcmp），NORM_IGNORECASE 表示忽略大小写（lstrcmpi）
    PCTSTR pString1,   // 字符串 1
    int    cch1,       // 字符串 1 字符数，传 -1 表示以 NUL 结尾由系统自动计算
    PCTSTR pString2,   // 字符串 2
    int    cch2        // 字符串 2 字符数，传 -1 同上
);
```

`fdwStyle` 支持的常用标志：

| 标志 | 含义 |
| --- | --- |
| `NORM_IGNORECASE` | 忽略字母大小写 |
| `NORM_IGNOREKANATYPE` | 不区分日文平假名与片假名 |
| `NORM_IGNORENONSPACE` | 忽略无间隔字符（如某些重音附加符号） |
| `NORM_IGNORESYMBOLS` | 忽略符号 |
| `NORM_IGNOREWIDTH` | 不区分半角字符与全角字符 |
| `SORT_STRINGSORT` | 将标点符号当作普通符号参与排序 |

注意 `CompareString` 的返回值不是 `-1/0/1`：返回 `0` 表示调用失败（此时调 `GetLastError()`），成功时返回 `CSTR_LESS_THAN`（1）、`CSTR_EQUAL`（2）或 `CSTR_GREATER_THAN`（3）。习惯上可以减去 `2` 再和 `0` 比较。

> **现代补充：** Windows Vista 及之后推荐使用接受区域名称（如 `L"zh-CN"`）的 `CompareStringEx` 替代基于 `LCID` 的 `CompareString`。另外 `lstrcpy`/`lstrcat` 不接收缓冲区长度，存在溢出风险，新代码应改用 `StringCchCopy`/`StringCchCat`。

### 2. 大小写转换、字符分类与混合格式化

CRT 的 `tolower`、`toupper` 无法正确处理带重音符号的字符（如欧洲语言字母），`isalpha` 等分类函数也没考虑用户的区域设置。Windows 提供了更完善的替代品：

- **大小写转换**：
  - `PTSTR CharLower(PTSTR pszString);` / `PTSTR CharUpper(PTSTR pszString);`：原地修改以 NUL 结尾的字符串。
  - **单字符转换技巧**：如果把单个字符强转成 `PTSTR`（保证低 16 位存字符、高 16 位全为 0），函数看到高位是 0 就知道你传的是单字符而不是指针，转换后的字符放在返回值的低 16 位：
    ```cpp
    TCHAR cLowerCaseChar = (TCHAR)(DWORD_PTR)CharLower((PTSTR)(DWORD_PTR)szString[0]);
    ```
  - 如果缓冲区**不以 NUL 结尾**，改用定长版本 `DWORD CharLowerBuff(PTSTR pszString, DWORD cchString);` 和 `CharUpperBuff`，返回值是实际处理的字符数。
- **字符分类**：`IsCharAlpha`、`IsCharAlphaNumeric`、`IsCharLower`、`IsCharUpper`，都会结合用户在控制面板里设置的语言习惯进行判断。
- **混合格式化（MSVC 扩展）**：MSVC 给 `printf` / `sprintf` / `swprintf` 和系统的 `wsprintf` 扩展了大写 `%S` 格式符，用来在宽窄字符串之间混搭：

```cpp
char  szA[100];
WCHAR szW[100];

sprintf(szA,  "%s",   "ANSI Str");     // 窄 -> 窄
sprintf(szA,  "%S",   L"Unicode Str"); // 宽 -> 窄（自动转换）
swprintf(szW, 100, L"%s", L"Unicode Str"); // 宽 -> 宽（现行标准 swprintf 需传入容量）
swprintf(szW, 100, L"%S", "ANSI Str");     // 窄 -> 宽（自动转换）
```

### 3. 二进制资源中的字符串

资源编译器把 `.rc` 文件里的字符串表、对话框模板、菜单等编译进二进制资源后，**里面的文本永远以 Unicode 形式存储**。

如果你的程序没有定义 `UNICODE`，调用 `LoadString` 实际走的是 `LoadStringA`：系统先从资源里读出 Unicode 字符串，在内部转换成 ANSI 后再拷贝进你的缓冲区。如果程序本身就是 Unicode 版，就直接免去了这层转换。

### 4. 检测文件编码：`IsTextUnicode`

纯文本文件本身没有强制的格式头（比如记事本保存文件时可选 ANSI、Unicode、Unicode big endian、UTF-8）。如果打开一个未知文本文件，想判断里面是不是 UTF-16 Unicode，可以调用 `IsTextUnicode`：

```cpp
BOOL IsTextUnicode(
    CONST VOID* pvBuffer, // 待检测缓冲区（因为未知编码，所以用 void*）
    int         cb,       // 缓冲区字节数（越多越准，不必是整个文件）
    LPINT       pResult   // 传入要执行的测试标志掩码，返回时写入各项测试结果；传 NULL 表示全测
);
```

- 返回 `TRUE` 表示函数认为缓冲区里是 Unicode 文本，否则返回 `FALSE`。（原书把原型返回值错印成了 `DWORD`，实际 SDK 声明为 `BOOL`。）
- **局限性**：`IsTextUnicode` 本质上是靠统计学和启发式规则去“猜”的，**并不保证 100% 准确**（著名的记事本“Bush hid the facts”乱码 Bug 就是它猜错导致的）。实际工程里应该优先检查 BOM 头或依据明确的协议/文件格式来决定编码，统计检测只适合兜底。

---

## 五、在多字节与 Unicode 之间转换

当程序不可避免地要和外部协议、文件、老旧第三方库打交道时，就需要在多字节（ANSI 代码页或 UTF-8）与宽字符（UTF-16）之间做显式转换。Windows 提供了两个核心 API：

```cpp
int MultiByteToWideChar(
    UINT   uCodePage,       // 源字节串的代码页（如 CP_ACP、CP_UTF8）
    DWORD  dwFlags,         // 转换标志（一般传 0，UTF-8 严格校验可传 MB_ERR_INVALID_CHARS）
    PCSTR  pMultiByteStr,   // 源多字节字符串
    int    cbMultiByte,     // 源字符串字节数；传 -1 自动计算长度（包含结尾 NUL）
    PWSTR  pWideCharStr,    // 目标宽字符串缓冲区；传 NULL 用于查询所需大小
    int    cchWideChar      // 目标缓冲区容量（单位：WCHAR 字符数）；传 0 表示仅查询大小
);

int WideCharToMultiByte(
    UINT   uCodePage,        // 目标字节串的代码页
    DWORD  dwFlags,          // 转换标志（一般传 0）
    PCWSTR pWideCharStr,     // 源宽字符串
    int    cchWideChar,      // 源字符串字符数；传 -1 自动计算长度（包含结尾 NUL）
    PSTR   pMultiByteStr,    // 目标多字节缓冲区；传 NULL 用于查询所需大小
    int    cbMultiByte,      // 目标缓冲区容量（单位：字节数）；传 0 表示仅查询大小
    PCSTR  pDefaultChar,     // 无法映射字符时的替换字符，传 NULL 使用系统默认字符（通常是 '?'）
    PBOOL  pfUsedDefaultChar // 输出参数：只要有至少一个字符用了默认替换，就设为 TRUE；不需要可传 NULL
);
```

两个接口有几个特别容易踩的坑：
1. **单位不要搞混**：`MultiByteToWideChar` 输入按**字节**算、输出和返回值按 **`WCHAR` 码元数**算；`WideCharToMultiByte` 正好反过来，输入按 **`WCHAR` 码元数**算、输出和返回值按**字节**算。
2. **`-1` 的含义**：输入长度传 `-1` 时，函数会把结尾的 `NUL` 也一起算进去并转换；如果传的是明确的正整数长度且不包含 `NUL`，函数转换后也不会帮你补 `NUL`。
3. **默认替换字符 `?` 的风险**：宽转窄时如果目标代码页里根本没有某个字符，`WideCharToMultiByte` 默认会把它替换成问号 `?`。**如果转换结果被当成文件名来用，`?` 是通配符，会引发非常危险的误操作！** 对 `CP_UTF8` 来说不存在无法表示的字符，调用时 `pDefaultChar` 和 `pfUsedDefaultChar` 必须都传 `NULL`，否则函数会直接失败。

### 1. 标准两步调用模式

因为转换前不知道目标缓冲区要开多大，这两个函数都采用经典的“先问大小、再分配、再转换”流程：

```mermaid
flowchart TD
    S1["第 1 步：调用 MultiByteToWideChar(..., NULL, 0) 查询所需 WCHAR 数"] --> S2{"返回值 == 0 ?"}
    S2 -->|"是"| ERR1["调用失败，立即用 GetLastError() 处理错误"]
    S2 -->|"否"| S3["第 2 步：按 返回值 * sizeof(WCHAR) 分配内存"]
    S3 --> S4["第 3 步：再次调用 MultiByteToWideChar(..., pBuf, cchWide)"]
    S4 --> S5{"返回值 == 0 ?"}
    S5 -->|"是"| ERR2["释放内存并处理错误"]
    S5 -->|"否"| S6["第 4 步：使用转换后的宽字符串"]
    S6 --> S7["第 5 步：释放宽字符串缓冲区"]
```

### 2. 实战：DLL 同时导出 A/W 版本的套路

如果你在写一个对外提供服务的 DLL，标准做法是同时导出 `FooW` 和 `FooA` 两个函数，头文件里用 `#ifdef UNICODE` 把 `Foo` 映射到对应版本。**核心业务逻辑只写在 `FooW` 里，`FooA` 只负责把 ANSI 参数转成 Unicode 交给 `FooW`，必要时再把结果转回 ANSI**。

原书用字符串反转函数 `StringReverseW` / `StringReverseA` 演示了这个套路：

```cpp
// 核心实现：只写一份 Unicode 版本
BOOL StringReverseW(PWSTR pWideCharStr) {
    if (pWideCharStr == NULL || *pWideCharStr == L'\0') {
        return TRUE;
    }
    PWSTR pEndOfStr = pWideCharStr + wcslen(pWideCharStr) - 1;
    while (pWideCharStr < pEndOfStr) {
        wchar_t cCharT = *pWideCharStr;
        *pWideCharStr  = *pEndOfStr;
        *pEndOfStr     = cCharT;
        pWideCharStr++;
        pEndOfStr--;
    }
    return TRUE;
}

// 兼容包装：ANSI -> Unicode -> 委托给 StringReverseW -> Unicode -> ANSI
BOOL StringReverseA(PSTR pMultiByteStr) {
    int nLenOfWideCharStr = MultiByteToWideChar(CP_ACP, 0, pMultiByteStr, -1, NULL, 0);
    if (nLenOfWideCharStr == 0) return FALSE;

    // 注意：必须乘以 sizeof(WCHAR)
    PWSTR pWideCharStr = (PWSTR)HeapAlloc(GetProcessHeap(), 0, nLenOfWideCharStr * sizeof(WCHAR));
    if (pWideCharStr == NULL) return FALSE;

    BOOL fOk = FALSE;
    if (MultiByteToWideChar(CP_ACP, 0, pMultiByteStr, -1, pWideCharStr, nLenOfWideCharStr) > 0) {
        fOk = StringReverseW(pWideCharStr);
        if (fOk) {
            // 原书这里传的是 strlen(pMultiByteStr)，漏掉了结尾 NUL 的 1 字节！
            // 正确写法应包含结尾 NUL（+ 1）并检查返回值
            int cbBuf = (int)strlen(pMultiByteStr) + 1;
            fOk = (WideCharToMultiByte(CP_ACP, 0, pWideCharStr, -1,
                                       pMultiByteStr, cbBuf, NULL, NULL) > 0);
        }
    }

    HeapFree(GetProcessHeap(), 0, pWideCharStr);
    return fOk;
}
```

> **顺手避开原书示例里的几个小坑：**
> 1. 原书 `StringReverseW` 没判空串，传入 `L""` 时 `wcslen(...) - 1` 会让 `pEndOfStr` 指向数组起点之前（上面代码已加上空串守卫）。
> 2. 原书 `StringReverseA` 回写时把 `cbMultiByte` 传成了 `strlen(pMultiByteStr)`，但源长度传的是 `-1`（包含结尾 NUL），缓冲区刚好少 1 字节，导致转换失败返回 `ERROR_INSUFFICIENT_BUFFER`（上面代码已修正为 `+ 1` 并补齐错误检查）。
> 3. 如果字符串包含 UTF-16 代理对（比如 Emoji），逐个交换 `wchar_t` 会把高低代理颠倒破坏编码；现代 C++ 如果需要按码点安全反转 UTF-8 字符串，可以借助 `std::wstring` 管理临时缓冲，反转后再把颠倒的代理对两两换回：

```cpp
std::string ReverseUtf8ByCodePoint(PCSTR input) {
    int cch = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, input, -1, nullptr, 0);
    if (cch == 0) return {};

    std::wstring wide(cch, L'\0');
    if (MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, input, -1, wide.data(), cch) == 0) {
        return {};
    }

    // 保留末尾 NUL 不动，先按码元整体反转，再把被颠倒的代理对换回原序
    auto end = wide.end() - 1;
    std::reverse(wide.begin(), end);
    for (auto it = wide.begin(); it != end; ++it) {
        if (IS_LOW_SURROGATE(*it) && (it + 1) != end) {
            std::iter_swap(it, it + 1);
            ++it;
        }
    }

    int cb = WideCharToMultiByte(CP_UTF8, WC_ERR_INVALID_CHARS,
                                 wide.c_str(), -1, nullptr, 0, nullptr, nullptr);
    if (cb == 0) return {};

    std::string output(cb, '\0');
    if (WideCharToMultiByte(CP_UTF8, WC_ERR_INVALID_CHARS,
                            wide.c_str(), -1, output.data(), cb, nullptr, nullptr) == 0) {
        return {};
    }
    output.pop_back(); // 去掉多余的结尾 NUL
    return output;
}
```
