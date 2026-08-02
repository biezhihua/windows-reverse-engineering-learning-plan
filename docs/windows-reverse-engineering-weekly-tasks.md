# 全方向 Windows 逆向 — 每周任务清单

> 每天投入 2-3 小时。每周 5 天学习 + 1 天练习/复盘 + 1 天休息。
> 每周末检查验收标准，未通过则顺延，不要赶进度。

---

## 阶段 0：公共地基（第 1-4 周）

### 第 1 周：x86 汇编基础

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 安装 x64dbg + Visual Studio（Community）。写一个 hello world C 程序，编译为 32 位 Debug exe | 环境就绪 |
| 周二 | 学寄存器：EAX/EBX/ECX/EDX/ESI/EDI/ESP/EBP/EIP。在 x64dbg 中打开 hello world，观察寄存器窗口 | 笔记：8 个通用寄存器用途 |
| 周三 | 学 MOV/PUSH/POP/ADD/SUB/CMP/JMP/JE/JNE。在 x64dbg 中单步 hello world 的 main 函数，逐条记录指令和寄存器变化 | 笔记：指令→效果对照表 |
| 周四 | 学栈帧：函数序言 `push ebp; mov ebp, esp`、`leave; ret`。写一个有 3 个参数的函数，观察栈上布局 | 笔记：画出栈帧图 |
| 周五 | 学 CALL/RET 机制、条件跳转实现 if/else。写 `if (a > b) return a; else return b;` 并单步 | 笔记：C if → 汇编映射 |
| 周六 | 综合练习：写 for 循环、switch-case、while，分别编译后在 x64dbg 中对照汇编 | 能预测简单 C 的汇编形态 |
| 周日 | 休息 / 翻看本周笔记 | — |

**本周验收：** 给你 10 行含 if + 循环的汇编，能口述等价的 C 逻辑。

---

### 第 2 周：调用约定 + 函数调用

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 学 cdecl：参数从右到左压栈，调用者清栈。写 `int add(int a, int b, int c)` 编译观察 | 笔记：cdecl 栈帧图 |
| 周二 | 学 stdcall：被调用者清栈。用 `__stdcall` 修饰同一函数，对比汇编差异 | 笔记：cdecl vs stdcall 区别 |
| 周三 | 学 thiscall：ECX = this。写一个 C++ 类带成员函数，编译后观察 ECX 赋值 | 笔记：thiscall 识别方法 |
| 周四 | 学 fastcall（x64 唯一约定）：RCX/RDX/R8/R9。编译 64 位版本对比 | 笔记：32 位 vs 64 位传参差异 |
| 周五 | 在 x64dbg 中打开一个未知程序，找 3 个函数调用，判断各自的调用约定 | 练习记录 |
| 周六 | 写一个含虚函数的 C++ 类（2 个虚方法），编译后在 x64dbg 中找虚表地址，观察 `call [ecx+offset]` | 笔记：虚表调用模式 |
| 周日 | 休息 | — |

**本周验收：** 给一段汇编，能判断调用约定、参数个数、是否有 this 指针。

---

### 第 3 周：PE 文件格式

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 安装 PE-bear。打开一个 exe，逐字段看 DOS Header（MZ 签名、e_lfanew） | 笔记：DOS Header 结构 |
| 周二 | NT Headers：PE 签名、FileHeader（Machine、NumberOfSections、TimeDateStamp）、OptionalHeader（EntryPoint、ImageBase、SectionAlignment） | 笔记：关键字段含义 |
| 周三 | 节表：.text/.data/.rdata/.rsrc 的 VirtualAddress/VirtualSize/RawSize/Characteristics。对比内存中 vs 磁盘上的大小差异 | 笔记：节对齐原理 |
| 周四 | 导入表（IAT）：找到 kernel32.dll 的导入函数，理解 OriginalFirstThunk → FirstThunk 的解析过程 | 笔记：IAT 解析流程图 |
| 周五 | 导出表（EAT）：打开一个 dll 看导出函数。重定位表：理解为什么需要基址重定位 | 笔记：EAT + 重定位 |
| 周六 | 手动练习：用 PE-bear 修改一个 exe 的 EntryPoint 指向一段 shellcode（`xor eax,eax; ret`），验证能运行 | 完成 PE 手动修改实验 |
| 周日 | 休息 | — |

**本周验收：** 给一个 PE 文件，能说出入口点在哪、导入了哪些 DLL、有几个节、是否加壳（看节名和熵值）。

---

### 第 4 周：Win32 内存模型 + 综合串联

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 学虚拟地址空间：用户态 0x00010000-0x7FFEFFFF（32位）、64位空间。用 System Informer 观察一个进程的内存布局 | 笔记：进程地址空间图 |
| 周二 | 学 VirtualAlloc/VirtualProtect/VirtualFree。写代码分配一块内存、改属性为 RWX、写入 shellcode 并执行 | 完成 shellcode 加载实验 |
| 周三 | 学进程隔离：为什么不能直接指针访问别的进程。用 ReadProcessMemory/WriteProcessMemory 跨进程读写一个值 | 完成跨进程读写实验 |
| 周四 | 学 DLL 加载：LoadLibrary 做了什么（映射→重定位→IAT解析→DllMain）。用 Process Monitor 观察加载过程 | 笔记：DLL 加载 5 步 |
| 周五 | 综合：用 x64dbg 打开一个真实程序（如 notepad.exe），从 EntryPoint 单步，识别 CRT 初始化 → WinMain → 消息循环 | 笔记：程序启动全流程 |
| 周六 | 阶段 0 总复习：自己写一个含类、虚函数、DLL 导入的程序，全程 x64dbg 跟踪，验证所有知识点 | 通过自我测试 |
| 周日 | 休息 | — |

**本周验收：** 能完整描述"双击 exe 到 main 执行"的全部步骤（加载器→PE映射→IAT→TLS→CRT→main）。

---

## 阶段 1：应用层逆向（第 5-12 周）

### 第 5 周：Cheat Engine 入门（Tutorial 1-5）

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 安装 Cheat Engine。完成 Tutorial Step 1（打开进程）+ Step 2（精确值搜索 int） | 完成 2 关 |
| 周二 | Step 3（未知初始值）+ Step 4（浮点数） | 完成 2 关 |
| 周三 | Step 5（代码注入：找到扣血指令，NOP 掉） | 完成 1 关 |
| 周四 | Step 6（指针：理解 [base+offset] 寻址，用指针扫描找基址） | 完成 1 关 |
| 周五 | Step 7（代码注入进阶：用 CE 的 Auto Assemble 写注入脚本） | 完成 1 关 |
| 周六 | 重做 Step 2-7，不看提示，限时 30 分钟全通 | 速度达标 |
| 周日 | 休息 | — |

**本周验收：** CE Tutorial 1-7 独立通过。

---

### 第 6 周：Cheat Engine 进阶（Tutorial 8-9 + 实战）

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | Step 8（多级指针：4 级偏移链） | 完成 |
| 周二 | Step 9（注入共享代码：DLL 注入概念） | Tutorial 全通 |
| 周三 | 实战：找一个免费单机游戏（如 Plants vs Zombies），搜索阳光值 | 找到地址 |
| 周四 | 继续：找向日葵冷却时间、豌豆射手攻击力。用指针扫描找基址 | 找到基址+偏移 |
| 周五 | 用 CE 的 Memory View 找到写入阳光值的指令，分析上下文（哪个函数、this 是什么） | 笔记：函数上下文分析 |
| 周六 | 用 CE 的 Auto Assemble 写一个脚本：锁定阳光为 9999 | 完成脚本 |
| 周日 | 休息 | — |

**本周验收：** 对任意单进程游戏，15 分钟内定位目标值的基址+偏移链。

---

### 第 7 周：IDA/Ghidra 静态分析入门

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 安装 IDA Free（或 Ghidra）。打开一个 crackme（crackmes.one 难度 1），看入口点和字符串引用 | 环境就绪 |
| 周二 | 学 IDA 基本操作：F5 反编译、G 跳转、X 交叉引用、N 重命名、Y 改类型 | 笔记：快捷键表 |
| 周三 | 从字符串 "Wrong" / "Correct" 反查引用 → 找到校验函数 → F5 看伪代码 | 完成一个 crackme |
| 周四 | 学识别编译器特征：MSVC 的 `__security_check_cookie`、MinGW 的 `__main`、Delphi 的 TForm | 笔记：编译器指纹 |
| 周五 | 学 FLIRT 签名（IDA）/ Function ID（Ghidra）：识别标准库函数，减少噪声 | 笔记：签名应用方法 |
| 周六 | 完成 2 个难度 1 的 crackme，纯静态（不开调试器） | 2 个 writeup |
| 周日 | 休息 | — |

**本周验收：** 给一个简单 crackme，纯静态分析出校验逻辑并写出 keygen。

---

### 第 8 周：静态分析进阶

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 学 Windows 消息循环逆向：找 RegisterClass → CreateWindow → GetMessage → DispatchMessage → WndProc | 笔记：GUI 程序骨架 |
| 周二 | 学 MFC 程序识别：`AfxWinInit`、消息映射表（MESSAGE_MAP）、虚函数表定位 | 笔记：MFC 逆向套路 |
| 周三 | crackme 难度 2：含序列号算法（通常是数学变换）。用 IDA 还原算法 | 完成 1 个 |
| 周四 | crackme 难度 2：含 anti-debug（IsDebuggerPresent、rdtsc）。识别并 patch | 完成 1 个 |
| 周五 | 学 IDAPython 基础：写脚本批量重命名函数、搜索特征字节 | 完成 2 个小脚本 |
| 周六 | 完成 1 个难度 3 的 crackme（多步校验/加密） | writeup |
| 周日 | 休息 | — |

**本周验收：** 能处理含反调试、多步校验的中等 crackme。

---

### 第 9 周：C++ 对象模型还原

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 理论：MSVC 虚表布局（单继承、多继承、虚继承）。写测试代码验证 | 笔记：虚表内存布局图 |
| 周二 | 在 IDA 中识别虚表：找 `mov ecx, offset vtable` 模式（构造函数特征） | 笔记：构造函数识别 |
| 周三 | 实践：打开一个开源 C++ 程序的 release 版，还原 1 个类的虚表 → 命名虚函数 | 完成 1 个类 |
| 周四 | this 指针追踪：从成员函数入口的 ECX/RCX 出发，找所有 `[this+offset]` 访问 → 推断字段 | 笔记：字段推断方法 |
| 周五 | 结构体定义：在 IDA 中用 Struct 功能创建结构体，填入已推断的字段 | 完成结构体定义 |
| 周六 | 综合：对一个程序还原 3 个类的结构体（含继承关系），字段命名过半 | 通过验收 |
| 周日 | 休息 | — |

**本周验收：** 还原出 3+ 个类的结构体定义，字段命名过半。

---

### 第 10 周：动态跟踪 + 结构体实战

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | x64dbg + IDA 联动：x64dbg 中找到的地址 → IDA 中定位函数 → 分析上下文 | 建立工作流 |
| 周二 | 从 CE 找到的内存地址出发：在 x64dbg 中下硬件写入断点 → 断下写入函数 | 找到写入函数 |
| 周三 | 分析写入函数的 this → 回溯构造函数 → 还原完整对象 | 完成 1 个对象还原 |
| 周四 | 找对象数组/链表：`[this+0x04]` 是 count，`[this+0x08]` 是 array ptr → 遍历 | 笔记：容器识别 |
| 周五 | 实战：对一个目标程序还原"角色对象"（HP/MP/坐标/状态等字段） | 完成角色结构体 |
| 周六 | 验证：写一个外部程序用 ReadProcessMemory 读取还原的字段，与程序内显示对比 | 读取正确 |
| 周日 | 休息 | — |

**本周验收：** 从内存地址反查到对象定义，外部程序能正确读取字段。

---

### 第 11 周：DLL 注入

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 写一个最简 DLL（DllMain 弹 MessageBox）。用 CreateRemoteThread + LoadLibrary 注入到 notepad | 完成注入 |
| 周二 | 学手动映射（Manual Map）：不经过 LoadLibrary，自己映射节、修重定位、填 IAT、调 DllMain | 笔记：手动映射步骤 |
| 周三 | 实现手动映射注入器（C/C++），注入到目标进程 | 完成代码 |
| 周四 | 学注入检测与绕过：EnumModules 检测、PEB 断链、线程隐藏 | 笔记：检测/绕过对照 |
| 周五 | 用 Rust 写注入器（windows-rs crate 调 Win32 API），验证跨语言可行性 | Rust 注入器完成 |
| 周六 | 综合：注入 DLL 到目标程序，DLL 内部读取之前还原的对象字段并输出到控制台 | 端到端验证 |
| 周日 | 休息 | — |

**本周验收：** 能注入自定义 DLL 到任意进程，DLL 内能访问目标进程内存。

---

### 第 12 周：Hook 技术

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | IAT Hook 原理：修改目标进程的 IAT 表项，替换函数指针。手写一个 hook MessageBoxA | 完成 IAT Hook |
| 周二 | Inline Hook 原理：前 5 字节改 JMP，保存原字节做 trampoline。理解 MinHook 库 | 笔记：Inline Hook 原理图 |
| 周三 | 用 MinHook 库 hook 一个 Win32 API（如 Send/Recv），打印参数 | 完成 MinHook 实战 |
| 周四 | 用 Microsoft Detours 做同样的事，对比两个库的 API 差异 | 笔记：MinHook vs Detours |
| 周五 | Frida 快速 hook：5 行 Python 脚本 hook 一个函数，打印参数和返回值 | 完成 Frida 实战 |
| 周六 | 综合：hook 目标程序的一个内部函数（非导出），打印 this 指针和关键参数 | 通过验收 |
| 周日 | 休息 + 阶段 1 总复盘 | — |

**本周验收：** 注入 DLL + hook 内部函数 + 打印参数，全链路跑通。

---

## 阶段 2：恶意代码分析（第 13-18 周）

### 第 13 周：分析环境搭建 + 行为分析

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | VMware 装 Windows 10 分析 VM：关闭共享文件夹、关闭拖拽、Host-only 网络、安装 VMware Tools 后回滚快照 | 环境就绪 |
| 周二 | VM 内装工具：x64dbg、PE-bear、DIE、Procmon、Process Explorer、API Monitor、Wireshark、Python | 工具就绪 |
| 周三 | 装 INetSim（Linux VM 或同一 VM）：模拟 DNS/HTTP/HTTPS，让样本"以为"能联网 | 网络模拟就绪 |
| 周四 | 拿一个公开样本（theZoo 或 Flare-On 2019 #1）。先静态：DIE 查壳、PE-bear 看结构、strings 提字符串 | 静态初筛报告 |
| 周五 | 动态：运行样本，Procmon 看文件/注册表、Process Explorer 看进程/网络、Wireshark 看流量 | 行为报告 |
| 周六 | 写完整行为分析报告：做了什么、持久化方式、C2 地址、释放文件 | 报告完成 |
| 周日 | 休息 | — |

**本周验收：** 对未知样本，1 小时内产出结构化行为报告。

---

### 第 14 周：静态分析深入

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | IDA 打开样本：从 EntryPoint 开始，识别壳代码 vs 原始代码（熵值、节名） | 笔记：壳代码特征 |
| 周二 | 找导入函数：关注 CreateFile/WriteFile（文件操作）、CreateRemoteThread（注入）、InternetOpen（网络） | 笔记：危险 API 清单 |
| 周三 | 字符串分析：FLOSS 自动解混淆（stack strings、tight strings） | 提取隐藏字符串 |
| 周四 | 交叉引用：从危险 API 反查调用者 → 定位核心恶意函数 | 标注关键函数 |
| 周五 | 识别加密常量：RC4 的 256 初始化、AES S-Box、XOR 循环 | 笔记：加密算法指纹 |
| 周六 | 完成 1 个样本的纯静态分析报告（不运行） | 报告完成 |
| 周日 | 休息 | — |

**本周验收：** 不运行样本，通过静态分析判断其功能和关键函数位置。

---

### 第 15 周：手动脱壳

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | UPX 脱壳：先 `upx -d` 自动脱，再用 x64dbg 手动跟踪理解过程 | 理解 UPX 原理 |
| 周二 | ESP 定律原理：壳代码 pushad → 运行 → popad → jmp OEP。在 pushad 后对 ESP 下硬件访问断点 | 笔记：ESP 定律步骤 |
| 周三 | 手动脱 ASPack：x64dbg 中用 ESP 定律找到 OEP → Scylla dump → 修 IAT | 完成 ASPack 脱壳 |
| 周四 | 手动脱 FSG / MEW：同样流程，注意不同壳的 popad 位置差异 | 完成 2 个壳 |
| 周五 | 识别加壳：DIE 自动识别 + 手动看入口点节（UPX0/UPX1、.aspack、.RLPack） | 笔记：壳指纹表 |
| 周六 | 综合：拿 3 个未知壳的样本，判断壳类型 → 选择脱壳策略 → 脱壳 → IDA 分析 | 3 个脱壳完成 |
| 周日 | 休息 | — |

**本周验收：** 手动脱掉 3 种不同壳，dump 出可在 IDA 中正常分析的程序。

---

### 第 16 周：反调试对抗

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | IsDebuggerPresent / CheckRemoteDebuggerPresent：原理 + patch 方法 + ScyllaHide 自动绕过 | 笔记：API 检测 |
| 周二 | PEB.BeingDebugged / PEB.NtGlobalFlag：手动在 x64dbg 中修改 PEB 字段 | 完成绕过 |
| 周三 | rdtsc / QueryPerformanceCounter 时间差检测：原理 + NOP 掉检测跳转 | 完成绕过 |
| 周四 | TLS 回调：在 EntryPoint 之前执行。x64dbg 设置 TLS 断点（Options→Preferences→Events→TLS） | 笔记：TLS 回调处理 |
| 周五 | 硬件断点检测：读 DR0-DR3 寄存器。绕过：用软件断点或 ScyllaHide | 笔记：HW BP 检测 |
| 周六 | 综合：分析一个含 3+ 种反调试的 crackme/样本，全部绕过后到达核心逻辑 | 完成 |
| 周日 | 休息 | — |

**本周验收：** 识别并绕过至少 5 种反调试手段。

---

### 第 17 周：加密还原 + 网络分析

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | XOR 加密识别：找循环 + 单字节/多字节 XOR。写 IDAPython 脚本解密 | 完成解密脚本 |
| 周二 | RC4 识别：256 字节 S-Box 初始化。用 Frida hook 加密函数，dump 明文 | 完成 RC4 还原 |
| 周三 | AES 识别：S-Box 常量搜索。找到 key 和 IV（通常在数据段或硬编码） | 笔记：AES 定位方法 |
| 周四 | Wireshark 分析：对样本的 C2 流量抓包，识别协议结构（magic bytes、length、encrypted payload） | 完成流量分析 |
| 周五 | 逆向解密函数 → 写 Python 脚本解密 C2 通信 → 还原明文命令 | 完成协议还原 |
| 周六 | 综合：对一个含加密 C2 的样本，产出完整报告（行为+脱壳+加密还原+协议） | 报告完成 |
| 周日 | 休息 | — |

**本周验收：** 能还原样本的加密算法并解密 C2 通信。

---

### 第 18 周：Flare-On 实战 + 阶段总结

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | Flare-On 2020 #1：简单 PE，字符串/资源中藏 flag | 完成 |
| 周二 | Flare-On 2020 #2：含混淆/编码，需要动态跟踪 | 完成 |
| 周三 | Flare-On 2020 #3：含反调试或壳 | 完成 |
| 周四 | Flare-On 2019 #2 或 #3：更高难度 | 完成或记录卡点 |
| 周五 | 整理阶段 2 笔记：工具链、方法论、常见模式 checklist | 个人 playbook |
| 周六 | 阶段 2 总复盘：能否独立分析一个未知样本？薄弱环节标记 | 复盘笔记 |
| 周日 | 休息 | — |

**本周验收：** 独立完成 Flare-On 3+ 道题，写出完整分析报告。

---

## 阶段 3：内核 / 驱动逆向（第 19-26 周）

### 第 19 周：内核调试环境

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 准备双 VM：主机装 WinDbg Preview，目标 VM（Win10）开启测试签名模式（`bcdedit /set testsigning on`） | 环境就绪 |
| 周二 | 配置网络内核调试：目标 VM `bcdedit /dbgsettings net hostip:... port:... key:...`，主机 WinDbg 连接 | 连接成功 |
| 周三 | WinDbg 基础命令：`!process 0 0`（列进程）、`!thread`、`dt nt!_EPROCESS`、`lm`（模块列表） | 笔记：命令速查表 |
| 周四 | 断点练习：`bp nt!NtCreateFile`，在目标 VM 中打开文件，断下后看调用栈 `k` | 完成断点实验 |
| 周五 | 学 IRQL：`!irql` 查看当前级别。理解 PASSIVE < APC < DISPATCH < DIRQL。为什么 DISPATCH 以上不能访问分页内存 | 笔记：IRQL 层级 |
| 周六 | 综合：断下 NtCreateProcessEx，从用户态调用栈回溯到内核，观察 EPROCESS 创建 | 完成跟踪 |
| 周日 | 休息 | — |

**本周验收：** 能连接内核调试器，断下系统调用并分析调用栈。

---

### 第 20 周：驱动开发基础

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 安装 WDK + VS 驱动模板。写最简驱动：DriverEntry 打印 "Hello" 到 DbgView，DriverUnload 清理 | 编译通过 |
| 周二 | 加载驱动：`sc create` + `sc start`，或 OSR Driver Loader。在 WinDbg 中 `lm` 确认加载 | 加载成功 |
| 周三 | 在 WinDbg 中调试自己的驱动：`bp MyDriver!DriverEntry`，重新加载，断下后单步 | 完成调试 |
| 周四 | 学设备对象：IoCreateDevice + IoCreateSymbolicLink。用户态用 CreateFile 打开 `\\.\MyDevice` | 设备创建成功 |
| 周五 | 学 DispatchRoutine：处理 IRP_MJ_CREATE / IRP_MJ_CLOSE / IRP_MJ_DEVICE_CONTROL | 完成 dispatch |
| 周六 | 用户态 ↔ 内核态通信：DeviceIoControl 发数据到驱动，驱动处理后返回 | 完成双向通信 |
| 周日 | 休息 | — |

**本周验收：** 能写、编译、加载、调试一个最简驱动，并与用户态通信。

---

### 第 21 周：IRP 与 I/O 模型

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | IRP 结构：`dt nt!_IRP`。理解 MajorFunction/MinorFunction、IoStatus、MdlAddress | 笔记：IRP 字段 |
| 周二 | IRP 生命周期：IoAllocateIrp → IoCallDriver → DispatchRoutine → IoCompleteRequest。在 WinDbg 中跟踪 | 笔记：IRP 流程图 |
| 周三 | 缓冲 I/O vs 直接 I/O：METHOD_BUFFERED（SystemBuffer）vs METHOD_IN_DIRECT（Mdl）。写代码验证 | 完成两种模式 |
| 周四 | 设备栈与过滤驱动：IoAttachDeviceToDeviceStack。理解上层驱动的 IRP 如何传递到下层 | 笔记：设备栈图 |
| 周五 | 写一个过滤驱动：attach 到磁盘设备栈，打印所有经过的 IRP 的 MajorFunction | 完成过滤驱动 |
| 周六 | 在 WinDbg 中观察自己的过滤驱动：断住 IRP，dump 结构，修改后放行 | 完成调试 |
| 周日 | 休息 | — |

**本周验收：** 能解释 IRP 从创建到完成的完整生命周期，并写出过滤驱动。

---

### 第 22 周：内核对象模型

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | EPROCESS：`dt nt!_EPROCESS`。关键字段：UniqueProcessId、ActiveProcessLinks、Token、Peb | 笔记：EPROCESS 结构 |
| 周二 | ETHREAD：`dt nt!_ETHREAD`。Cid、Teb、StartAddress。`!thread` 命令 | 笔记：ETHREAD 结构 |
| 周三 | HANDLE_TABLE：`dt nt!_HANDLE_TABLE`。句柄→对象头的解析过程。`!handle` 命令 | 笔记：句柄解析 |
| 周四 | 对象头：`dt nt!_OBJECT_HEADER`。TypeIndex、SecurityDescriptor、Body。`!object` 命令 | 笔记：对象头布局 |
| 周五 | 进程遍历：从 PsInitialSystemProcess 出发，沿 ActiveProcessLinks 双向链表遍历所有进程 | 完成遍历代码 |
| 周六 | 综合：写一个驱动，遍历进程链表，打印所有进程名+PID（类似任务管理器的内核实现） | 完成 |
| 周日 | 休息 | — |

**本周验收：** 能 dump 并解释 EPROCESS/ETHREAD/HANDLE_TABLE 的关键字段。

---

### 第 23 周：回调机制

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 进程回调：PsSetCreateProcessNotifyRoutine。写驱动注册回调，打印进程创建/退出事件 | 完成 |
| 周二 | 线程回调：PsSetCreateThreadNotifyRoutine。同上 | 完成 |
| 周三 | 镜像加载回调：PsSetLoadImageNotifyRoutine。打印所有加载的 DLL/驱动 | 完成 |
| 周四 | 注册表回调：CmRegisterCallbackEx。拦截对特定注册表键的写入 | 完成 |
| 周五 | 对象回调：ObRegisterCallbacks。对进程/线程句柄的打开操作进行过滤（去掉 PROCESS_TERMINATE 权限） | 完成 |
| 周六 | 综合：写一个"进程保护"驱动——注册 ObRegisterCallbacks，阻止任务管理器结束指定进程 | 通过验收 |
| 周日 | 休息 | — |

**本周验收：** 能使用至少 3 种内核回调机制，并实现进程保护。

---

### 第 24 周：系统调用 + SSDT

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | syscall 流程：用户态 ntdll!NtXxx → `syscall` 指令 → KiSystemCall64 → SSDT 查表 → 目标函数 | 笔记：syscall 路径 |
| 周二 | 在 WinDbg 中：`u ntdll!NtCreateFile` 看 syscall 号，`nt!KiServiceTable` 看 SSDT | 完成观察 |
| 周三 | 学 Shadow SSDT：win32k.sys 的图形相关系统调用。`!w32calls` | 笔记：SSDT vs Shadow SSDT |
| 周四 | PatchGuard（KPP）：为什么不能直接 hook SSDT。理解 DSE（Driver Signature Enforcement） | 笔记：保护机制 |
| 周五 | 合法替代：用微软提供的回调接口（上周一学的）代替 SSDT hook | 笔记：合规方案 |
| 周六 | 综合：在 WinDbg 中跟踪一次完整的 NtWriteFile 从用户态到磁盘驱动的全路径 | 完成跟踪 |
| 周日 | 休息 | — |

**本周验收：** 能描述 syscall 完整路径，理解为什么 SSDT hook 在现代 Windows 不可行。

---

### 第 25 周：逆向真实驱动

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 选目标：一个 Windows 自带驱动（如 tcpip.sys 或 http.sys）或公开的反作弊驱动样本 | 确定目标 |
| 周二 | IDA 打开驱动：找 DriverEntry（通常是第一个被调用的函数），分析初始化逻辑 | 完成入口分析 |
| 周三 | 识别注册的 DispatchRoutine：MajorFunction 数组赋值。标注 IRP_MJ_CREATE/READ/WRITE/DEVICE_CONTROL 处理函数 | 完成 dispatch 标注 |
| 周四 | 分析 DEVICE_CONTROL：找 IOCTL 码（ctl code 宏还原），理解用户态接口 | 完成 IOCTL 分析 |
| 周五 | 识别回调注册：搜索 PsSetCreateProcessNotifyRoutine 等导入，分析检测逻辑 | 完成检测逻辑分析 |
| 周六 | 写分析报告：驱动功能、检测手段、用户态接口、绕过思路（学术层面） | 报告完成 |
| 周日 | 休息 | — |

**本周验收：** 对一个真实驱动产出完整逆向分析报告。

---

### 第 26 周：反作弊概览 + 阶段总结

| 天 | 任务 | 产出 |
|----|------|------|
| 周一 | 用户态反作弊：完整性校验（CRC/哈希代码段）、窗口检测（EnumWindows 找调试器）、时间差 | 笔记：用户态手段 |
| 周二 | 内核态反作弊：驱动签名验证、回调摘除检测、DKOM 检测、Hypervisor 保护（VBS） | 笔记：内核态手段 |
| 周三 | 对抗思路（学术）：手动映射绕过模块检测、直接系统调用绕过 hook、EPT hook | 笔记：对抗概览 |
| 周四 | 了解 Hypervisor 基础：VT-x/VT-d、VMCS、EPT。为什么 HVCI 让内核 hook 更难 | 笔记：虚拟化保护 |
| 周五 | 整理阶段 3 笔记：WinDbg 命令集、驱动开发模板、内核结构体速查 | 个人 playbook |
| 周六 | 全三阶段总复盘：标记薄弱环节，制定后续深入方向 | 复盘笔记 |
| 周日 | 休息 | — |

**本周验收：** 能描述现代反作弊的完整技术栈（用户态+内核态+Hypervisor），并理解各层对抗原理。

---

## 附录：每周自检 Checklist

每周日花 10 分钟过一遍：

- [ ] 本周验收标准是否通过？
- [ ] 有没有"看了但没动手"的内容？（补做）
- [ ] 笔记是否记录了踩坑点？（不只是知识，更是错误）
- [ ] 下周任务是否需要调整？（太难拆小，太简单加速）
- [ ] 工具链是否有新发现？（插件、快捷键、脚本）

---

## 附录：卡点处理策略

| 情况 | 处理 |
|------|------|
| 某个概念看了 3 遍还不懂 | 跳过，先做后面的练习，往往回头就懂了 |
| 调试器里跟丢了 | 重新来，这次只关注一个寄存器/一个值 |
| crackme 卡超过 2 小时 | 看 writeup 的"思路"部分（不看答案），再自己试 |
| 驱动蓝屏 | 快照恢复，检查是不是 IRQL 不对或访问了分页内存 |
| 脱壳后 IAT 损坏 | 用 Scylla 的 "IAT autosearch" + "Fix dump"，或手动在 x64dbg 中重建 |
