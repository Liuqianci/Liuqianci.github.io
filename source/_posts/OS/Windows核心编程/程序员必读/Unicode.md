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

> 阅读依据为随附的 `002.PDF`，全文 16 页。下文页码均为书内页码，即第 11–26 页。PDF 第 1 页为未标页码的章首页，第 2 页起标为第 12 页。历史平台行为、表格和原书代码按这份文件记录，现行接口与实践见「补充说明」。

## 字符集与 Unicode 的作用

### 单字节、双字节与宽字符（§2.1.1–§2.1.2，页 11–12）

本地化程序既要处理多种文字，也要通过文件、系统 API 和组件传递文本。单字节编码最多只有 256 个取值，DBCS 则在同一代码页内允许一个字符占一个或两个字节。例如书中日文代码页举出的 `0x81–0x9F`、`0xE0–0xFC` 是首字节范围，还要结合下一字节才能解码。`strlen` 只数到 NUL 为止的字节，DBCS 下字符个数可能更少。书中举的 Visual C++ `_mbslen` 用于按多字节字符计数，前提是运行库按与输入匹配的多字节代码页解释字符串。

| 表 2-1，页 12 | 在 DBCS 字符串中的作用 |
| --- | --- |
| `CharNextA(current)` | 从当前位置前进一个字符，返回原缓冲区内的指针。 |
| `CharPrevA(start, current)` | 借助字符串起点确定边界，再返回上一字符的位置。直接向前退一个字节可能落在某个字符的中间。 |
| `IsDBCSLeadByte(byte)` | 按当前 ANSI 代码页判断该字节是否可能是首字节。要确认字符有效，仍需检查后续字节。 |

§2.1.2 引入码点，也就是字符在编码空间中的编号。书中用早期的 16 位模型解释宽字符为何易于遍历。在一个字符占一个 16 位单元的前提下，递增或递减宽指针便能移动一个字符，省去识别 DBCS 首字节的步骤。表 2-2（页 12）按编号区间举例，包括 `U+0000–U+007F` 的 ASCII、`U+0400–U+04FF` 的西里尔字母和 `U+0600–U+06FF` 的阿拉伯文。书中所说的 65,536 个位置及当时的分配数量，描述的是这套 16 位模型。UTF-16 的遍历边界见后文补充。

### 为什么采用 Unicode（§2.2，页 13）

统一的字符表示便于交换跨语言文本，也让同一份 `.exe` 或 DLL 具备支持多语言的基础。实际界面仍需要相应的翻译资源、区域规则和字体支持。书中所说的效率收益来自特定调用路径，即应用直接使用系统的宽字符接口，省去原本发生的代码页转换和临时分配。

## 历史平台与组件边界

| 原书小节 | 平台 | API 边界上的行为 |
| --- | --- | --- |
| §2.3、§2.6，页 13–14 | Windows 2000 | 核心文本接口采用宽字符，系统同时提供许多 `A` 和 `W` 入口。以 `CreateWindowExA` 为例，系统临时分配缓冲区，将类名和标题转为宽字符串，调用 `CreateWindowExW`，返回后释放临时缓冲区。向 `A` 版输出缓冲区写文本的路径也可能需要反向转换。 |
| §2.4、§2.6、§2.8.3，页 13–14、18 | Windows 98 | 大多数系统接口以 ANSI 路径为主。若程序内部用宽字符串，则在需要的 `A` 调用边界临时转换，例如创建窗口后释放转换缓冲区。书中列有少数可用的宽入口，如 `MessageBoxW`、`TextOutW`、部分资源、文字度量函数及两个转换 API，也指出字体、堆和打印驱动兼容问题。对于提供了入口却未实现的 `W` 函数，调用可能失败并报告 `ERROR_CALL_NOT_IMPLEMENTED`。 |
| §2.5–§2.6，页 14 | Windows CE | 书中所述 CE 使用 Unicode，省去 ANSI 版 Windows 文本函数。设备面向多语言市场，同时需要约束系统体积。 |

§2.7（页 14–15）用 Win32 COM 的宽字符串约定说明组件边界。Windows 2000 或 CE 应用内部也用宽字符串时，接口两侧容易对齐。Windows 98 程序则可能同时面对 COM 的宽字符串约定和系统的窄字符串接口，转换应留在各自的边界。CRT 的 `wcslen`、`wcscat` 等宽字符串运算由运行库实现，书中指出它们可以在 Windows 98 上使用，这和该系统有没有实现某个 Win32 `W` 入口是两回事（§2.8.1，页 15）。

## 用同一份源码构建 A/W 版本

### 类型、字面量和函数名（§2.8.1–§2.8.3，页 15–19）

| 来源 | 通用写法 | 切换方式 |
| --- | --- | --- |
| Microsoft CRT 的 `<tchar.h>` | `_tcscpy`、`_tcslen`、`_TEXT("...")`、`_TEXT('J')` | `_UNICODE` 使通用函数选用宽版本，并让字面量带 `L` 前缀。原书对照的是普通窄字符构建与宽字符构建。 |
| Win32 头文件 | `TCHAR`、`PTSTR`、`PCTSTR`、`TEXT("...")`、不带后缀的 Win32 函数名 | `UNICODE` 控制通用文本类型、字面量和 A/W 别名。有意固定为宽接口时可以直接用 `W` 名称和宽类型。 |

清单 2-1（§2.8.1，页 15）把 `strcat`、`strchr`、`strcmp`、`strcpy`、`strlen` 分别与 `wcscat`、`wcschr`、`wcscmp`、`wcscpy`、`wcslen` 对照。表 2-3（§2.8.2，页 17）给出 Win32 固定宽类型 `WCHAR`、可写的 `PWSTR` 和只读的 `PCWSTR`。宽字面量形如 `L"Error"`。移植双版本源码时，应在包含头文件之前统一设置 `UNICODE` 与 `_UNICODE`，否则 Win32 别名和 CRT 的参数类型可能对不上。

**原书代码节选（§2.8.3，页 18）。** 省略前面跨页的两份完整函数声明，保留决定调用目标的宏。

```cpp
#ifdef UNICODE
#define CreateWindowEx CreateWindowExW
#else
#define CreateWindowEx CreateWindowExA
#endif // !UNICODE
```

对照页 17–18 的声明，类名和窗口名参数在 `W` 版为宽字符串指针，在 `A` 版为窄字符串指针。选择发生在编译期，宏本身不转换数据。`CreateWindowEx` 成功返回 `HWND`，返回 `NULL` 后可用 `GetLastError` 取失败原因。书中另以 `WinExec`、`OpenFile` 为例说明 16 位 Windows 兼容入口的限制，并举 `CreateProcess`、`CreateFile` 作为后续接口。

### Win32 字符串函数与容量单位（§2.8.4、§2.9，页 19）

`Shlwapi.h` 中的 `StrCat`、`StrChr`、`StrCmp`、`StrCpy` 提供 A/W 版本，通用名随 `UNICODE` 展开。书中将可用环境限定为 Windows 2000、Windows 98，或装有 IE 4.0 及更新版本的较早 Windows。作者考虑系统 DLL 可能已经驻留内存，因此建议复用这组函数。这个性能理由依赖当时的组件与加载环境。

迁移时先辨别数据是什么。可随构建切换的文本才改用 `TCHAR`、`PTSTR`、`TEXT`，二进制缓冲区用 `BYTE` 等字节类型，固定编码的协议字段按接口契约保留自身类型。`TCHAR buffer[100]` 有 100 个元素，保存 NUL 结尾的字符串时最多用 99 个元素存正文。对实际数组，`sizeof(buffer) / sizeof(buffer[0])` 得到元素容量，`sizeof(buffer)` 得到字节容量。动态申请 `n` 个 `TCHAR` 时，分配量为 `n * sizeof(TCHAR)` 字节，且字符串需要的终止符也要计入 `n`。指针本身的 `sizeof` 无法得出它指向的缓冲区容量。

## 操作文本、资源和文件

### 比较、大小写与格式化（§2.9.1，页 19–22）

表 2-4（页 20）列出 `lstrcat`、`lstrcpy`、`lstrlen` 以及区分和忽略大小写的 `lstrcmp`、`lstrcmpi`，这些通用名也按 `UNICODE` 选 A/W。拼接和复制需要调用者提供足够的目标空间，包含 NUL。`lstrlen` 返回的长度不含 NUL，窄端按字节、宽端按宽元素计。`strcmp`、`wcscmp` 比较的是编码单元的值，`lstrcmp`、`lstrcmpi` 则按当前线程区域设置比较，分别以负数、零、正数表示小于、等于、大于。原书用 `GetThreadLocale` 所得的 `LCID` 说明其 `CompareString` 调用，两个函数分别使用 `0`、`NORM_IGNORECASE`。这类比较适合面向用户的排序，排序等价的字符串可以有不同的底层表示。

直接调用 `CompareStringW` 时，传区域标识、比较标志、两个宽字符串和各自的长度。显式长度以宽元素计，不含末尾 NUL。NUL 结尾的输入可按原书示例传 `-1`，由 API 计算长度。成功用 `CSTR_LESS_THAN`、`CSTR_EQUAL`、`CSTR_GREATER_THAN` 判定顺序，返回 `0` 表示失败，此时读取 `GetLastError`。

| 表 2-5，页 20 | 比较时改变的规则 |
| --- | --- |
| `NORM_IGNORECASE` | 忽略大小写差异。 |
| `NORM_IGNOREKANATYPE` | 忽略平假名与片假名的差异。 |
| `NORM_IGNORENONSPACE` | 忽略非间距标记对应的比较差异，如某些重音差异。 |
| `NORM_IGNORESYMBOLS` | 忽略符号等差异。 |
| `NORM_IGNOREWIDTH` | 忽略半角和全角的差异。 |
| `SORT_STRINGSORT` | 按符号的规则处理标点，改变排序方式。 |

`CharLower`、`CharUpper` 可以原地修改可写的 NUL 结尾字符串并返回原指针，API 没有单独的失败返回值或扩展错误信息。原书还展示了把单个值放入低 16 位的旧式调用，按 32 位值解释参数和结果。处理定长缓冲区时，用 `CharLowerBuff`、`CharUpperBuff` 并传长度，遇到内嵌 NUL 仍会处理指定范围，返回处理数量。这些调用不分配需要由调用者释放的字符串。`IsCharAlpha`、`IsCharAlphaNumeric`、`IsCharLower`、`IsCharUpper` 返回分类结果，书中用它们说明 Windows 的语言相关字符分类。

跨页示例（页 21–22）演示 Microsoft 格式约定。目标为 `char[]` 的 `sprintf` 用 `%s` 读窄串、用 `%S` 读宽串。目标为 `WCHAR[]` 的 `swprintf` 用 `L"%s"` 读宽串、用 `L"%S"` 读窄串。参数宽度要与格式匹配，跨宽度格式化还涉及代码页转换。这一组示例用于理解旧代码，现代写法与编译条件见补充说明。

### 编译后的字符串资源（§2.9.2，页 22）

书中讨论的是编译后的字符串表、对话框模板和菜单等资源，文本以宽字符串表示。在书中 Windows 98/2000 的 ANSI 调用路径里，`LoadString` 展开为 `LoadStringA`，查找资源后在返回前转为窄字符串。常见的复制模式向 `LoadString` 传模块、资源 ID、调用方缓冲区和容量，容量包含 NUL 的位置。返回复制的长度，不计 NUL，找不到指定资源时返回 `0`。复制用的缓冲区仍由调用方管理。

### 判断文件里的字节怎样解码（§2.9.3，页 22–23）

图 2-1（页 22）是 Windows 2000 记事本的「另存为」对话框，展示了 ANSI、Unicode、Unicode big endian、UTF-8 四项。它说明同一段文本可以按不同方式保存，打开时需要重新确定解码方式。

`IsTextUnicode` 检查指定缓冲区，长度按字节传，可只检查文件的一部分。第三个参数可指向已初始化的测试位掩码，返回后从中读取所选测试的结果，也可以传 `NULL` 让函数执行所有可用测试。`TRUE` 和 `FALSE` 是对给定数据的判断，统计测试有误判可能。原书特别注明 Windows 98 上该入口返回 `FALSE`，`GetLastError` 为 `ERROR_CALL_NOT_IMPLEMENTED`，并指向第 17 章的 File Rev 示例。

## 在代码页字节串与 UTF-16 之间转换（§2.9.4，页 23–26）

| API | 输入与长度 | 输出、容量和成功返回值 |
| --- | --- | --- |
| `MultiByteToWideChar` | 按指定代码页解码，`cbMultiByte` 按字节计。 | 写入宽缓冲区，`cchWideChar` 和返回值按 UTF-16 码元计。 |
| `WideCharToMultiByte` | 把宽字符串编码到指定代码页，`cchWideChar` 按 UTF-16 码元计。 | 写入窄缓冲区，`cbMultiByte` 和返回值按字节计。 |

两个函数的典型顺序相同。先传空的输出指针和 `0` 输出容量查询所需大小，再按正确单位分配，随后用同一份输入和同样的代码页、标志进行转换。查询和实际转换都可能失败，返回 `0` 时要立即保存 `GetLastError`，成功后才能使用目标内容。输入长度取 `-1` 时会处理 NUL，查询值与成功返回值都含输出终止符。传正数时只处理指定范围，该范围若不含 NUL，函数也不会补上。两次调用期间输入必须保持有效且内容一致，输入与输出使用不同缓冲区，缓冲区仍由调用者管理。

书中使用 `CP_ACP`，即当时的系统 ANSI 代码页，示例的 `dwFlags` 取 `0`。具体可用的标志由代码页决定。宽转窄时，目标代码页可能表示不了某些字符。对支持替代的代码页，可通过 `lpDefaultChar` 指定替代值，传 `NULL` 则用系统默认值。若传入可选的 `lpUsedDefaultChar`，API 会写出是否用过替代值。系统默认值常为 `?`，若结果又被当作带通配符的文件名使用，含义可能改变。转换成功只表示产生了输出，旧代码页下仍须考虑替代或近似映射。

### 原书的 A/W 包装示例

`StringReverseW`（页 24–25）通过 `pWideCharStr + wcslen(pWideCharStr) - 1` 定位末尾，用两个指针原地交换宽元素。`StringReverseA`（页 25–26）先计算所需宽容量，在 `GetProcessHeap()` 上按 `nLenOfWideCharStr * sizeof(WCHAR)` 字节申请临时缓冲区，填充后委托给 `StringReverseW`，再转回窄串并以同一个堆的 `HeapFree` 释放。默认堆句柄由系统持有，包装函数负责释放自己分配的块。书末头文件以 `UNICODE` 选择 `StringReverseA` 或 `StringReverseW`。

**原书代码节选（§2.9.4，页 26）。** 取回写处的两行，省略前面的解码、分配和反转，以及后面的释放、返回和宏定义。

```cpp
WideCharToMultiByte(CP_ACP, 0, pWideCharStr, -1,
    pMultiByteStr, strlen(pMultiByteStr), NULL, NULL);
```

这里 `-1` 要求把 NUL 一起输出，`strlen` 却只得到原内容的字节数，也无法知道调用者提供的实际容量。原例还跳过了两次宽向转换的结果检查，回写也未检查返回值，最终的 `fOk` 只反映宽版本的返回结果。宽版本碰到空串时会形成数组起点之前的指针，逐个交换宽元素也会拆开 UTF-16 代理对。可以保留「窄入口转换后委托给宽操作」这一设计，同时让回写容量、错误传播和可反转的文本单位成为明确的接口约定。

## 补充说明

### 宽字符串与工具链

Windows 的 `W` 接口使用 UTF-16。一个 UTF-16 码元占 16 位，补充平面的码点需要一对代理码元，用户看到的一个字符还可能由多个码点组成。例如 `L"A\U0001F600"` 在 Windows 上有 3 个正文码元、2 个码点，缓冲区另需 1 个码元存 NUL。`wcslen` 得到 3。原书页 12 的固定宽度结论适用于按码元处理，涉及按码点或显示字符截断、反转时必须考虑对应的边界。 [Microsoft Learn：代理对和补充字符](https://learn.microsoft.com/en-us/windows/win32/intl/surrogates-and-supplementary-characters)

原书页 15 的 `typedef unsigned short wchar_t` 反映了旧编译环境。MSVC 的 C++ 模式默认把 `wchar_t` 当内建类型，`/Zc:wchar_t-` 才采用相应的兼容 typedef。`_UNICODE` 控制的是 `<tchar.h>` 的通用映射，显式写出的 `printf` 和 `sprintf` 保持窄接口。页 22 的 `%S` 用法依赖 Microsoft CRT，原例的 `swprintf` 使用旧签名。现行标准签名 `swprintf(buffer, count, format, ...)` 的第二个参数是宽缓冲区容量。 [Microsoft Learn：`/Zc:wchar_t`](https://learn.microsoft.com/en-us/cpp/build/reference/zc-wchar-t-wchar-t-is-native-type?view=msvc-170) · [CRT 通用文本映射](https://learn.microsoft.com/en-us/cpp/text/generic-text-mappings-in-tchar-h?view=vs-2019) · [CRT 格式规范](https://learn.microsoft.com/en-us/cpp/c-runtime-library/format-specification-syntax-printf-and-wprintf-functions?view=msvc-170) · [`swprintf` 声明](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l?view=msvc-170)

### 按当前 SDK 核对接口

- 页 12 表 2-1 中 `IsDBCSLeadByte` 的函数名与本该出现在说明栏的 `TRUE` 连在一起。页 20 的 `CompareString` 原型混用 `PCWSTR`、`PCTSTR`，正文把 `GetThreadLocale` 写成 `GetThreadString`。现行 `CompareStringW` 的两个输入都使用宽指针，Windows Vista 及以上可用接受区域名的 `CompareStringEx`。页 21 的 `CharLower` 单字符示例也缺少把指针型返回值显式取回字符值的步骤。 [Microsoft Learn：`IsDBCSLeadByte`](https://learn.microsoft.com/windows/win32/api/winnls/nf-winnls-isdbcsleadbyte) · [`CompareStringW`](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-comparestringw) · [`CompareStringEx`](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-comparestringex) · [`CharLowerW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-charlowerw)
- 页 22–23 把 `IsTextUnicode` 的返回类型印作 `DWORD`，当前声明为 `BOOL`。它的测试面向缓冲区是否像 16 位 Unicode 文本，识别文件应优先使用已知编码契约或格式签名，统计结果只能辅助判断。`LoadStringW` 的普通模式复制到调用者的缓冲区；其零容量模式返回资源内的只读指针，该模式应按返回长度使用，指针随模块资源有效，无需单独释放。 [Microsoft Learn：`IsTextUnicode`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-istextunicode) · [`LoadStringW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-loadstringw)
- 老式 `lstrcpy` 不接收容量。`StringCchCopyW` 的目标容量按宽元素传，`StringCb` 系列用字节。以 `HRESULT` 判断成败，容量不足时返回 `STRSAFE_E_INSUFFICIENT_BUFFER`，在有效目标缓冲区内留下带 NUL 的截断结果。`CreateWindowExW` 返回的窗口如需显式销毁，由创建它的线程调用 `DestroyWindow`。原例参数为 `0` 的 `HeapAlloc` 失败时返回 `NULL`，此时 `GetLastError` 无法提供分配错误。 [Microsoft Learn：`StringCchCopyW`](https://learn.microsoft.com/en-us/windows/win32/api/strsafe/nf-strsafe-stringcchcopyw) · [`CreateWindowExW`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-createwindowexw) · [`DestroyWindow`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-destroywindow) · [`HeapAlloc`](https://learn.microsoft.com/en-us/windows/win32/api/heapapi/nf-heapapi-heapalloc)

### 根据原书改写的示例（对应 §2.9.4，页 24–26）

保留先解码、在宽缓冲区内处理、再编码的流程。输入约定为调用期间保持有效且不被修改的 UTF-8 NUL 结尾字符串，代码显式使用 `CP_UTF8`。输出交给独立的 `std::string`，不用借原输入缓冲区回写。中间宽缓冲区和输出由 C++ 字符串管理，正常退出和异常退出都能释放。示例使用 C++17 和 Windows Vista 起可用的严格宽转 UTF-8 标志，省略 DLL 导出、调用端和构建样板。

```cpp
#include <windows.h>
#include <algorithm>
#include <string>
#include <system_error>

std::string ReverseUtf8ByCodePoint(PCSTR input) {
    const int cch = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                       input, -1, nullptr, 0);
    if (cch == 0) {
        throw std::system_error(GetLastError(), std::system_category(),
                                "MultiByteToWideChar size");
    }
    std::wstring wide(cch, L'\0');
    if (MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                            input, -1, wide.data(), cch) == 0) {
        throw std::system_error(GetLastError(), std::system_category(),
                                "MultiByteToWideChar convert");
    }

    // Keep the NUL in place. Restore surrogate order after reversing the units.
    auto end = wide.end() - 1;
    std::reverse(wide.begin(), end);
    for (auto it = wide.begin(); it != end; ++it) {
        if (IS_LOW_SURROGATE(*it)) {
            std::iter_swap(it, it + 1);
            ++it;
        }
    }

    const int cb = WideCharToMultiByte(CP_UTF8, WC_ERR_INVALID_CHARS,
                                       wide.c_str(), -1, nullptr, 0, nullptr, nullptr);
    if (cb == 0) {
        throw std::system_error(GetLastError(), std::system_category(),
                                "WideCharToMultiByte size");
    }
    std::string output(cb, '\0');
    if (WideCharToMultiByte(CP_UTF8, WC_ERR_INVALID_CHARS, wide.c_str(), -1,
                            output.data(), cb, nullptr, nullptr) == 0) {
        throw std::system_error(GetLastError(), std::system_category(),
                                "WideCharToMultiByte convert");
    }
    output.pop_back();  // Exclude the converted NUL from the logical string length.
    return output;
}
```

严格解码保证输入所产生的代理码元成对出现。按码元反转后，每个低代理码元后都紧接着原来的高代理码元，将两者交换即可恢复码点内部顺序。示例只按码点反转，组合重音和连字所依赖的字符组合可能改变。已知字节串编码时，应选对应代码页。Windows 10 1903 起可通过清单为进程设置 UTF-8 代码页，GDI 仍使用活动系统代码页。旧代码页若支持 `WC_NO_BEST_FIT_CHARS`，可配合 `lpUsedDefaultChar` 诊断有损转换。`CP_UTF8` 则要求宽转窄的两个默认字符参数都传 `NULL`。 [Microsoft Learn：`MultiByteToWideChar`](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-multibytetowidechar) · [`WideCharToMultiByte`](https://learn.microsoft.com/en-us/windows/win32/api/stringapiset/nf-stringapiset-widechartomultibyte) · [Windows UTF-8 代码页](https://learn.microsoft.com/en-us/windows/apps/design/globalizing/use-utf8-code-page)

改写示例已在本机用 Visual Studio 2019 的 MSVC 以 C++17 编译并运行，x86 和 x64 均通过空串、ASCII、基本多文种平面文本、单个或相邻的补充字符、组合重音及非法 UTF-8 共 7 项检查。

## 本章小结

遇到一个字符串，先确定它服从哪种编码、长度以字节还是码元计、由谁持有和释放缓冲区。遇到 A/W 兼容边界，把一次完整转换留在边界，检查查询与实际转换的结果，并在写入前分清源长度、目标容量和终止符占用。对人可见的排序、大小写和显示字符，再按区域规则及文本边界选择操作。

## 待核对事项

**本地 PDF 的中文印本版次。** 目录名标为第 5 版，但本地第二章题名为《Unicode》，正文平台背景和结构与第四版相符。清华大学出版社第 5 版中文目录将第二章列为《字符和字符串处理》，微软出版社英文第五版的章节结构也不同。所附章节没有版权页，若需确认中文译本及印次，可对照实体书或电子书版权页。 [清华大学出版社第 5 版目录](https://www.tup.tsinghua.edu.cn/booksCenter/book_09722101.html) · [Microsoft Press 第 5 版样章](https://ptgmedia.pearsoncmg.com/images/9780735663770/samplepages/9780735663770.pdf) · [Microsoft Press 第 4 版发行公告](https://news.microsoft.com/source/2000/02/17/microsoft-press-announces-complete-line-of-learning-and-reference-solutions-for-microsoft-windows-2000/)
