# 全方向 Windows 逆向学习计划

---

## 阶段 0：公共地基（3-4 周）

所有方向共享，不能跳过。

| 主题 | 内容 | 验收标准 |
|------|------|----------|
| x86 汇编 | 寄存器、栈帧、条件跳转、循环、call/ret | 看 20 行汇编能写出等价 C |
| 调用约定 | cdecl / stdcall / thiscall / fastcall | 从汇编判断参数个数和位置 |
| PE 格式 | DOS头→NT头→节表→IAT/EAT→重定位→TLS | 用 PE-bear 手动解析一个 exe 的每个字段 |
| Win32 内存模型 | 虚拟地址空间、页属性、VirtualAlloc、进程隔离 | 能解释"为什么跨进程要 ReadProcessMemory" |
| C 语言阅读 | 指针、结构体、虚表布局 | 能预测一个 C++ 类的内存布局 |

**工具：** x64dbg（单步自己写的小程序）、PE-bear、Visual Studio（编译测试用例）

**资源：**
- 书：《逆向工程核心原理》前 10 章
- 视频：OpenSecurityTraining2 - Architecture 1001 (x86)
- 练：自己写 C → 编译 → x64dbg 单步对照，每天 30 分钟

---

## 阶段 1：应用层逆向（6-8 周）

主线，投入最多时间。

### 第 1-2 周：动态分析基本功
- Cheat Engine Tutorial 9 关全通
- 掌握：精确/模糊搜索、指针扫描、多级偏移、代码注入（CE 自带）
- 验收：对任意单进程程序，能在 10 分钟内定位一个 int 值的基址+偏移链

### 第 3-4 周：静态分析
- IDA Free 或 Ghidra 上手
- 从入口点开始跟：CRT 初始化 → WinMain → 消息循环
- 识别编译器特征（MSVC vs MinGW）、库函数签名（FLIRT/sig）
- 验收：给一个 crackme，不调试纯静态分析出校验逻辑

### 第 5-6 周：结构体还原 + 对象模型
- C++ 虚表识别、this 指针追踪、继承层次还原
- 从已知地址反查写入函数 → 还原对象字段
- 验收：对一个中等复杂度程序还原出 3+ 个类的结构体定义

### 第 7-8 周：Hook 与注入
- DLL 注入（CreateRemoteThread → 手动映射）
- IAT Hook、Inline Hook（MinHook / Detours）
- Frida 快速 hook（Python 脚本，5 行搞定）
- 验收：注入 DLL，hook 一个目标函数，打印参数并修改返回值

**资源：**
- 练：crackmes.one（难度 1→4 递进）
- 书：《加密与解密》第 4 版相关章节
- 社区：看雪论坛精华帖

---

## 阶段 2：恶意代码分析（4-6 周）

建立在阶段 1 之上，新增"对抗"思维。

### 第 1-2 周：行为分析 + 环境搭建
- 搭建隔离分析环境（VMware 快照、Host-only 网络、INetSim）
- 静态三件套：DIE 查壳、PE-bear 看结构、strings/FLOSS 提字符串
- 动态：API Monitor / Procmon 观察行为
- 验收：对公开样本写出"做了什么、连了哪、写了什么文件"的行为报告

### 第 3-4 周：脱壳 + 反混淆
- 手动脱壳：ESP 定律（UPX → ASPack → FSG）
- 识别加壳特征（入口点节名、熵值异常）
- Scylla 修 IAT、重建 PE
- 验收：手动脱掉 3 种不同壳，dump 出可分析的原程序

### 第 5-6 周：加密还原 + C2 分析
- 识别 XOR/RC4/AES 常量，用 IDAPython/Frida 写解密脚本
- 网络层：Wireshark + 逆向解密函数还原明文协议
- 反调试对抗：IsDebuggerPresent、PEB、rdtsc 时间差、TLS 回调
- 验收：完成 Flare-On 往年 2-3 道题，写出完整分析报告

**资源：**
- 书：《Practical Malware Analysis》（前半工具+后半实验）
- 练：Flare-On Challenge（往年全公开）、malware-traffic-analysis.net
- 样本源：theZoo（GitHub）、VirusTotal

---

## 阶段 3：内核 / 驱动逆向（6-8 周）

最陡的学习曲线，需要阶段 0 的 PE/内存知识 + 阶段 1 的调试器肌肉记忆。

### 第 1-2 周：环境 + 心智模型
- 双机调试：WinDbg Preview（主机）+ 目标 VM（串口/网络 kd）
- 核心命令：`!process`、`!thread`、`dt`、`!devobj`、`!drvobj`、`bp`、`!irql`
- 理解：Ring0 vs Ring3、IRQL 级别、分页/非分页池
- 验收：断下目标进程的系统调用，从用户态栈回溯到内核态

### 第 3-4 周：驱动结构 + IRP
- 自己写一个最简驱动（DriverEntry + DispatchRoutine），加载、调试、卸载
- 理解 IRP 生命周期：IoCreateIrp → Dispatch → IoCompleteRequest
- 设备栈、过滤驱动、MajorFunction 分发表
- 验收：在 WinDbg 里断住自己驱动的 IRP 处理，dump 出 IRP 结构各字段

### 第 5-6 周：内核对象 + 回调机制
- EPROCESS、ETHREAD、HANDLE_TABLE 结构
- 回调：PsSetCreateProcessNotifyRoutine、CmRegisterCallback、ObRegisterCallbacks
- SSDT / Shadow SSDT（syscall 入口）
- 验收：写一个进程保护驱动（拦截任务管理器结束进程）

### 第 7-8 周：实战——分析一个真实驱动
- 选目标：开源反作弊（如 EasyAntiCheat 的公开样本）或 Windows 自带驱动
- 逆向 DriverEntry → 注册了哪些回调 → 检测逻辑
- 理解常见反作弊手段：DSE 绕过、PatchGuard、Hypervisor 保护
- 验收：对一个驱动写出"它检测了什么、怎么检测的"分析报告

**资源：**
- 书：《Windows Internals》7th（Part 1 重点读）、张帆《Windows 驱动开发技术详解》
- 源码：Windows Research Kernel (WRK)、ReactOS
- 练：自己写驱动再反它（最高效）

---

## 时间线总览

```
月份:  1    2    3    4    5    6    7    8    9   10   11   12
      [==阶段0==]
           [========阶段1: 应用层========]
                              [====阶段2: 恶意代码====]
                                         [======阶段3: 内核======]
```

总计约 10-12 个月（每天 2-3 小时）。阶段 2 和 3 可以并行（它们互不依赖），但都依赖阶段 1 完成。

---

## 每日节奏建议

| 时间 | 内容 |
|------|------|
| 30 min | 读（书/文档/论坛帖） |
| 60-90 min | 动手（调试/做题/写代码） |
| 15 min | 记笔记（踩坑 + 关键命令） |

**核心原则：70% 时间动手，30% 时间读。** 每学一个概念，立刻用调试验证它。

---

## 工具清单

### 调试器
- x64dbg — 用户态主力，32/64 位
- WinDbg Preview — 内核态必备
- 插件：ScyllaHide（反反调试）、xAnalyzer

### 反汇编/反编译
- IDA Free — 业界标准，带反编译器
- Ghidra — NSA 开源，完全免费

### 内存逆向
- Cheat Engine — 内存搜索/指针扫描，自带 Tutorial

### 辅助
- System Informer（原 Process Hacker）— 进程/模块/句柄/线程
- Process Monitor — 文件注册表行为
- API Monitor — Win32 API 调用观察
- PE-bear — PE 结构查看
- Detect It Easy (DIE) — 查壳/查编译器
- Frida — 动态 instrumentation，Python 绑定

### 内核专用
- WinDbg Preview + 双 VM 配置
- WDK（Windows Driver Kit）— 编译驱动
- Driver Verifier — 驱动验证

### 恶意代码专用
- VMware Workstation（快照隔离）
- INetSim / FakeNet-NG（模拟网络）
- FLOSS（FireEye）— 自动解混淆字符串
- Scylla — dump 修复

---

## 资源汇总

### 中文
- 《加密与解密》第 4 版 — 段钢
- 《逆向工程核心原理》 — 李承远
- 《Windows 驱动开发技术详解》 — 张帆
- 看雪论坛 (kanxue.com)

### 英文
- 《Practical Malware Analysis》 — Sikorski & Honig
- 《Windows Internals》7th — Russinovich et al.
- OpenSecurityTraining2 (opensecuritytraining.info)
- Life of Binary — 免费视频，PE/加载器

### 练习
- Cheat Engine 官方 Tutorial ← 从这里开始
- crackmes.one — 按难度分级
- Flare-On CTF（Mandiant，往年题全公开）
- malware-traffic-analysis.net
- theZoo（GitHub 恶意代码样本库）
