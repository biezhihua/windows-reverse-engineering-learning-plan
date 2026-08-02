# 阶段 3：内核 / 驱动逆向 — 逐日详细计划（第 19-26 周）

> 每天 2-3 小时 | 最陡学习曲线 | 工具：WinDbg Preview + WDK + IDA/Ghidra + 双 VM
> ⚠️ 安全规则：所有驱动实验在 VM 中进行，每次实验前创建快照，蓝屏后回滚

---

## 第 19 周：内核调试环境搭建（Day 111-116）

---

### Day 111：双 VM 调试环境搭建

**知识范围：**
- 内核调试与用户态调试的本质区别：调试器运行在另一台机器（Host），目标机（Target）完全暂停
- 双 VM 拓扑：Host VM（运行 WinDbg Preview）+ Target VM（被调试的 Windows 10）
- 测试签名模式（testsigning）：允许加载未签名驱动，`bcdedit /set testsigning on`
- 虚拟机网络模式选择：Host-Only / 内部网络用于 KDNET 通信
- 快照策略：每次实验前创建快照，蓝屏后 5 秒回滚
- WinDbg Preview 安装：Microsoft Store 获取，支持 KDNET/串口/USB 多种连接

**学习目标：**
1. 完成 Host VM + Target VM 双虚拟机环境搭建，网络互通（ping 通）
2. Target VM 成功开启 testsigning 模式并验证水印显示
3. 制定快照管理策略，确保蓝屏后可在 30 秒内恢复

**任务：**
1. 创建 Target VM：Windows 10 x64，分配 4GB RAM、2 核 CPU，安装 VMware Tools / VirtualBox Guest Additions
2. 配置网络为 Host-Only 模式，Host VM 与 Target VM 互相 ping 通，记录 Target IP
3. 在 Target VM 中以管理员运行 `bcdedit /set testsigning on`，重启后验证桌面右下角出现"测试模式"水印
4. 在 Target VM 中运行 `bcdedit /debug on` 启用调试模式
5. 在 Host VM 中安装 WinDbg Preview（Microsoft Store），验证可启动
6. 创建 Target VM 快照命名为"Day111-Baseline"，记录回滚操作流程

**Demo：**
```cmd
:: ===== Target VM 管理员 CMD =====

:: 开启测试签名
bcdedit /set testsigning on

:: 开启调试模式
bcdedit /debug on

:: 验证设置
bcdedit /enum {current}
:: 应看到:
::   testsigning    Yes
::   debug          Yes

:: 查看网络配置
ipconfig
:: 记录 IPv4 地址，例如 192.168.56.101
```

```powershell
# ===== Host VM PowerShell =====

# 验证与 Target 网络连通
Test-Connection -ComputerName 192.168.56.101 -Count 4

# 安装 WinDbg Preview (Microsoft Store)
winget install "9PGJGD53TN86"  # WinDbg Preview 的 Store ID

# 验证安装
Get-AppxPackage *WinDbg* | Select Name, Version
```

```
# ===== 快照策略文档 =====
# 命名规范: Day{NNN}-{实验描述}
# 示例:
#   Day111-Baseline        (环境搭建完成)
#   Day114-BeforeBP        (断点实验前)
#   Day116-BeforeTrace     (综合实验前)
#
# 回滚流程:
#   VMware: VM → Snapshot → Snapshot Manager → Revert
#   VirtualBox: 右键快照 → Restore
```

**验证手段：**
- [ ] Target VM 桌面右下角显示"测试模式 Windows 10"水印
- [ ] Host VM 可以 ping 通 Target VM（延迟 < 1ms）
- [ ] 快照创建成功，可在 30 秒内完成回滚并正常启动

**可视化工具：**
- WinDbg Preview（Host VM，后续连接用）
- VMware Workstation / VirtualBox 快照管理器

---

### Day 112：网络内核调试配置（KDNET）

**知识范围：**
- KDNET 协议：基于 UDP 的内核调试传输，端口 50000+，比串口快 100 倍
- `bcdedit /dbgsettings net` 配置：hostip、port、key 三要素
- 调试密钥（key）：自动生成的 GUID 格式密钥，Host 端 WinDbg 需要匹配
- 防火墙规则：Target VM 需放行 UDP 调试端口
- WinDbg 连接流程：File → Kernel Debug → Net → 填入 IP/Port/Key
- 连接状态判断：`l+m`（loaded modules）成功 = 连接建立

**学习目标：**
1. 完成 KDNET 网络调试配置，WinDbg 成功附加到 Target VM 内核
2. 理解调试密钥的作用和配置流程
3. 能够在 Target 蓝屏/重启后重新建立调试连接

**任务：**
1. 在 Target VM 运行 `bcdedit /dbgsettings net hostip:<Host_IP> port:50001`，记录输出的 key
2. 在 Target VM 防火墙中放行 UDP 50001 端口（入站规则）
3. 重启 Target VM，在 Host 打开 WinDbg Preview → File → Kernel Debug → Net
4. 填入 Target IP、Port 50001、Key，点击 OK 等待连接
5. 连接成功后执行 `lm` 查看已加载模块列表，确认 ntoskrnl.exe 在列
6. 执行 `g` 让 Target 继续运行，验证 Target VM 恢复正常操作

**Demo：**
```cmd
:: ===== Target VM 管理员 CMD =====

:: 配置网络调试（hostip 填 Host VM 的 IP）
bcdedit /dbgsettings net hostip:192.168.56.1 port:50001

:: 输出示例:
::   key=1.2.3.4-5.6.7.8-9.0.1.2-3.4.5.6
::   已成功地更新启动项设置。

:: 查看完整调试设置
bcdedit /dbgsettings
::   busparams       hostip:192.168.56.1 port:50001
::   key             1.2.3.4-5.6.7.8-9.0.1.2-3.4.5.6
::   debugtype       Net

:: 添加防火墙规则
netsh advfirewall firewall add rule name="KDNET" dir=in action=allow protocol=UDP localport=50001
```

```
===== WinDbg Preview (Host VM) =====

连接步骤:
  File → Kernel Debug → Net 标签页
  Port: 50001
  Key:  1.2.3.4-5.6.7.8-9.0.1.2-3.4.5.6
  点击 OK

连接成功后命令行显示:
  Kernel Debugger connection established.
  ...
  nt! ...

===== 验证命令 =====
0: kd> lm
start             end                 module name
fffff802`4a200000 fffff802`4b000000   nt       (pdb symbols)

0: kd> !sysinfo machine
Machine Name: TARGET-PC
...

0: kd> g
( Target VM 恢复运行 )
```

**验证手段：**
- [ ] WinDbg 命令行显示 "Kernel Debugger connection established"
- [ ] `lm` 命令输出包含 `nt` 模块（ntoskrnl.exe）
- [ ] 输入 `g` 后 Target VM 恢复正常操作，鼠标键盘可用

**可视化工具：**
- WinDbg Preview（Kernel Debug 连接界面）
- Wireshark（可选：抓取 KDNET UDP 包观察协议格式）

---

### Day 113：WinDbg 基础命令实战

**知识范围：**
- 进程/线程查看：`!process 0 0`（列表）、`!process <addr> 7`（详情含线程）
- 结构体查看：`dt nt!_EPROCESS <addr>`（类型 + 地址）、`dt nt!_EPROCESS`（仅类型定义）
- 模块管理：`lm`（所有模块）、`lm m nt*`（过滤）、`lmDvm nt`（详细信息）
- 调用栈：`k`（当前线程）、`kv`（含参数）、`kn`（帧编号）
- IRQL 查看：`!irql`（当前处理器 IRQL）
- 内存查看：`db/dw/dd/dq`（字节/字/双字/四字）、`u`（反汇编）

**学习目标：**
1. 熟练使用 `!process`、`dt`、`lm`、`k`、`!irql` 五大核心命令
2. 能够通过 WinDbg 查看任意进程的 EPROCESS 结构体字段
3. 理解 IRQL 概念并能在调试器中验证当前 IRQL 级别

**任务：**
1. 连接调试后执行 `!process 0 0` 列出所有进程，找到 explorer.exe 的 EPROCESS 地址
2. 用 `dt nt!_EPROCESS <addr>` 查看 explorer.exe 的 UniqueProcessId、ImageFileName
3. 用 `!process <addr> 7` 查看该进程的所有线程，记录线程数量和 Cid
4. 执行 `!thread` 查看当前线程，用 `k` 查看调用栈，理解栈帧含义
5. 执行 `!irql` 查看当前 IRQL，执行 `lm m nt*` 查看内核模块
6. 用 `u nt!NtCreateFile` 反汇编前 20 条指令，观察 syscall 入口

**Demo：**
```
===== WinDbg 命令序列 =====

:: 列出所有进程（简要）
0: kd> !process 0 0
**** NT ACTIVE PROCESS DUMP ****
PROCESS ffff9c8a12345080
    SessionId: none  Cid: 0004    Peb: 00000000  ParentCid: 0000
    DirBase: 001aa000  ObjectTable: ffff8b0e12340000  HandleCount: 512.
    Image: System

PROCESS ffff9c8a1a2b3c40
    SessionId: 1  Cid: 0d48    Peb: 00fca000  ParentCid: 0d2c
    DirBase: 04a22000  ObjectTable: ffff8b0e56780000  HandleCount: 890.
    Image: explorer.exe

:: 查看 EPROCESS 结构
0: kd> dt nt!_EPROCESS ffff9c8a1a2b3c40
   +0x000 Pcb              : _KPROCESS
   +0x2e0 CreateTime       : _LARGE_INTEGER
   +0x2e8 ExitTime         : _LARGE_INTEGER
   +0x440 UniqueProcessId  : 0x00000000`00000d48 Void
   +0x448 ActiveProcessLinks : _LIST_ENTRY [ 0xffff9c8a`1b3c4d40 - 0xffff9c8a`192a3b40 ]
   +0x4b8 Token            : _EX_FAST_REF
   +0x550 ImageFileName    : [15]  "explorer.exe"

:: 查看进程详情（含线程）
0: kd> !process ffff9c8a1a2b3c40 7

:: 当前线程和调用栈
0: kd> !thread
THREAD ffff9c8a11223340  Cid 0004.0008  Teb: 0000000000000000

0: kd> kv
 # Child-SP          RetAddr           Call Site
00 ffff8b0e`12345678 fffff802`4a567890 nt!KiIdleLoop+0x5a
01 ffff8b0e`12345680 fffff802`4a456789 nt!KiIdleSchedule+0x88

:: 查看 IRQL
0: kd> !irql
Processor 0: IRQL = 0 (PASSIVE_LEVEL)

:: 模块列表
0: kd> lm m nt*
start             end                 module name
fffff802`4a200000 fffff802`4b000000   nt       (pdb symbols)

:: 反汇编
0: kd> u nt!NtCreateFile L14
nt!NtCreateFile:
fffff802`4a678900 4c8bdc          mov     r11,rsp
fffff802`4a678903 4883ec68        sub     rsp,68h
fffff802`4a678907 4533c0          xor     r8d,r8d
...
```

**验证手段：**
- [ ] 能独立找到任意进程的 EPROCESS 地址并查看 ImageFileName 字段
- [ ] `!irql` 输出 PASSIVE_LEVEL (0)，`k` 能显示完整调用栈
- [ ] `u nt!NtCreateFile` 成功反汇编，能看到 mov/sub 等指令

**可视化工具：**
- WinDbg Preview（核心调试界面）
- WinDbg 内置 `dt` 结构体浏览器（可展开嵌套结构）

---

### Day 114：断点实战 — 拦截 NtCreateFile

**知识范围：**
- 内核断点类型：`bp`（软件断点 INT3）、`ba`（硬件断点 DR0-DR3）
- 条件断点：`bp nt!NtCreateFile ".printf \"hit\\n\"; gc"`（打印后继续）
- 断点触发机制：Target CPU 执行到断点地址 → INT3 → 控制权交给 Host WinDbg
- 调用栈分析：断点命中后 `k` 查看从用户态到内核态的完整路径
- 参数读取：x64 调用约定 RCX/RDX/R8/R9 + 栈，NtCreateFile 的 ObjectAttributes
- 断点管理：`bl`（列出）、`bc *`（清除所有）、`bd/be`（禁用/启用）

**学习目标：**
1. 成功在 `nt!NtCreateFile` 设置断点并从 Target VM 触发
2. 断点命中后能分析调用栈，识别用户态调用来源
3. 掌握条件断点和日志断点的使用，避免频繁中断影响操作

**任务：**
1. 在 WinDbg 中设置断点：`bp nt!NtCreateFile`
2. 在 Target VM 中打开记事本（notepad.exe），触发文件打开操作
3. 断点命中后执行 `k` 查看调用栈，找到用户态调用者（ntdll → kernel32 → notepad）
4. 用 `dt nt!_OBJECT_ATTRIBUTES @r8` 查看要打开的文件路径（ObjectName）
5. 清除断点，设置日志断点：`bp nt!NtCreateFile ".printf \"CreateFile hit, PID=%x\\n\", @$proc; gc"`
6. 执行 `g` 继续运行，观察 Output 窗口打印的日志信息

**Demo：**
```
===== WinDbg 断点操作 =====

:: 设置断点
0: kd> bp nt!NtCreateFile
0: kd> bl
 0 e Disable Enable Clear  fffff802`4a678900     0001 (0001)  nt!NtCreateFile

:: 在 Target VM 中打开 notepad.exe ...
:: 断点命中:
Breakpoint 0 hit
nt!NtCreateFile:
fffff802`4a678900 4c8bdc          mov     r11,rsp

:: 查看调用栈
0: kd> k
 # Child-SP          RetAddr           Call Site
00 ffff8b0e`5a12f4a8 fffff802`4a789abc nt!NtCreateFile
01 ffff8b0e`5a12f4b0 00007ff8`12345678 nt!KiSystemServiceCopyEnd+0x28
02 000000a3`4567f890 00007ff8`0abc1234 ntdll!NtCreateFile+0x14
03 000000a3`4567f898 00007ff7`00456789 KERNELBASE!CreateFileW+0x7c
04 000000a3`4567f9a0 00007ff7`00412345 notepad!WinMain+0x1234

:: 查看 OBJECT_ATTRIBUTES (第3个参数 = R8)
0: kd> dt nt!_OBJECT_ATTRIBUTES @r8
   +0x000 Length           : 0x30
   +0x008 RootDirectory    : (null)
   +0x010 ObjectName       : 0x000000a3`4567f700 _UNICODE_STRING
   +0x018 Attributes       : 0x40

:: 查看文件名
0: kd> du poi(@r8+0x10)
000000a3`4567f708  "C:\Windows\System32\notepad.exe"

:: 日志断点（不中断，只打印）
0: kd> bc *
0: kd> bp nt!NtCreateFile ".printf \"[CreateFile] PID=%p\\n\", @$proc; gc"
0: kd> g
:: Output 窗口持续打印:
:: [CreateFile] PID=ffff9c8a1a2b3c40
:: [CreateFile] PID=ffff9c8a11223340
```

**验证手段：**
- [ ] 断点成功命中，`k` 调用栈中能看到 notepad 或 ntdll 帧
- [ ] 能通过 `dt nt!_OBJECT_ATTRIBUTES` 解析出被打开的文件路径
- [ ] 日志断点工作正常，Target VM 不中断但 Output 有打印

**可视化工具：**
- WinDbg Preview（断点命中时的调用栈窗口 + Registers 窗口）
- WinDbg Timeline（查看断点命中时间线）

---

### Day 115：IRQL 概念深入

**知识范围：**
- IRQL 层级：PASSIVE_LEVEL(0) < APC_LEVEL(1) < DISPATCH_LEVEL(2) < DIRQL(3-26) < HIGH_LEVEL(31)
- 为什么 DISPATCH_LEVEL 以上不能访问分页内存：页面换入需要磁盘 I/O → 需要线程调度 → 调度器在 DISPATCH 运行
- KeRaiseIrql / KeLowerIrql：手动提升/降低 IRQL 的 API
- DPC（Deferred Procedure Call）：运行在 DISPATCH_LEVEL，用于延迟高优先级工作
- IRQL 与锁的关系：自旋锁（SpinLock）提升到 DISPATCH，互斥量（Mutex）只能在 PASSIVE
- 实际影响：驱动代码中 KeGetCurrentIrql() 判断当前级别，选择正确的同步机制

**学习目标：**
1. 理解 IRQL 四级层次及其对内存访问的限制（DISPATCH+ 禁止分页内存）
2. 能在 WinDbg 中观察不同上下文的 IRQL 值
3. 理解为什么驱动 BugCheck 0xA（IRQL_NOT_LESS_OR_EQUAL）是最常见蓝屏

**任务：**
1. 在 WinDbg 中执行 `!irql` 查看空闲线程的 IRQL（应为 PASSIVE_LEVEL = 0）
2. 设置断点 `bp nt!KiTimerDispatch`（DPC 例程），触发后查看 IRQL = DISPATCH_LEVEL(2)
3. 用 `dt nt!_KPCR` 查看当前处理器控制区，找到 Irql 字段偏移
4. 阅读 BugCheck 0xA 文档，理解参数含义（访问地址、IRQL、读/写、调用地址）
5. 故意触发高 IRQL 访问分页内存（在后续驱动实验中验证），观察蓝屏参数
6. 整理 IRQL 对照表：哪些操作在哪个级别可用

**Demo：**
```
===== WinDbg IRQL 观察 =====

:: 空闲时 IRQL
0: kd> !irql
Processor 0: IRQL = 0

:: 查看 KPCR 中的 IRQL 字段
0: kd> dt nt!_KPCR @$cproc
   +0x000 NtTib            : _NT_TIB
   +0x180 Prcb             : _KPRCB
   ...
0: kd> dt nt!_KPRCB @$cproc+0x180 CurrentThread
   +0x008 CurrentThread    : 0xffff9c8a`11223340 _KTHREAD

:: 查看线程的 KernelApcDisable 等字段
0: kd> dt nt!_KTHREAD 0xffff9c8a11223340 KernelApcDisable ApcState
   +0x074 KernelApcDisable : 0n0
   +0x098 ApcState         : _KAPC_STATE

:: 断在 DPC 例程观察 DISPATCH_LEVEL
0: kd> bp nt!KiTimerDispatch
0: kd> g
:: 命中后:
Breakpoint 0 hit
nt!KiTimerDispatch:
0: kd> !irql
Processor 0: IRQL = 2   ← DISPATCH_LEVEL

:: 查看 IRQL 相关 BugCheck
0: kd> .bugcheck
:: 如果是 0xA 蓝屏:
:: BugCheck A, {address, irql, operation, caller}
:: 参数1: 被访问的虚拟地址
:: 参数2: 当前 IRQL
:: 参数3: 0=读 1=写
:: 参数4: 访问指令地址
```

```
===== IRQL 对照表 =====

┌─────────────────┬───────┬──────────────────────────────────────┐
│ 级别            │ 数值  │ 允许的操作                            │
├─────────────────┼───────┼──────────────────────────────────────┤
│ PASSIVE_LEVEL   │   0   │ 所有操作，可访问分页/非分页内存       │
│ APC_LEVEL       │   1   │ 禁止 APC 投递，可访问分页内存         │
│ DISPATCH_LEVEL  │   2   │ 禁止线程调度，只能访问非分页内存      │
│ DIRQL           │ 3-26  │ 设备中断，只能访问非分页+中断安全代码 │
│ HIGH_LEVEL      │  31   │ NMI/机器检查，几乎不能做任何事        │
└─────────────────┴───────┴──────────────────────────────────────┘

分页内存 (PagedPool):    仅 IRQL <= APC_LEVEL
非分页内存 (NonPagedPool): IRQL <= DISPATCH_LEVEL (实际任意级别)
```

**验证手段：**
- [ ] 能在 WinDbg 中验证空闲线程 IRQL=0，DPC 中 IRQL=2
- [ ] 能正确解释 BugCheck 0xA 的四个参数含义
- [ ] 能说出 DISPATCH_LEVEL 以上为什么不能访问分页内存（调度器死锁）

**可视化工具：**
- WinDbg Preview（`!irql` + `dt nt!_KPCR`）
- 自制 IRQL 层级图（Visio / draw.io 绘制金字塔图）

---

### Day 116：综合实验 — 追踪 NtCreateProcessEx

**知识范围：**
- NtCreateProcessEx 调用链：用户态 CreateProcess → ntdll!NtCreateProcessEx → syscall → nt!NtCreateProcessEx
- EPROCESS 创建过程：PspCreateProcess → 分配 EPROCESS → 初始化 Token/Peb → 插入进程链表
- 用户态→内核态转换：syscall 指令 → MSR_LSTAR → KiSystemCall64 → SSDT 分发
- 进程创建的关键结构：EPROCESS.Token（安全令牌）、EPROCESS.Peb（进程环境块）
- WinDbg 追踪技巧：`bp` + `k` + `dt` 组合，`gu`（go up）返回调用者
- 实验目标：完整观察一次进程创建，记录 EPROCESS 关键字段变化

**学习目标：**
1. 完整追踪一次进程创建：从用户态 CreateProcess 到内核 EPROCESS 建立
2. 在 NtCreateProcessEx 返回前读取新进程的 EPROCESS，观察 UniqueProcessId 和 ImageFileName
3. 综合运用本周所有 WinDbg 技能（断点、调用栈、结构体、IRQL）

**任务：**
1. 设置断点 `bp nt!NtCreateProcessEx`，在 Target VM 中运行 `calc.exe`
2. 断点命中后 `k` 查看完整调用栈，确认用户态来源
3. 设置返回断点：`bp @rip "gu"` 或直接 `gu` 单步返回，观察返回值
4. 在 `nt!PspCreateProcess` 设断点，命中后查看新 EPROCESS 地址（返回值 RAX）
5. 用 `dt nt!_EPROCESS <新地址> UniqueProcessId ImageFileName Token` 查看新进程信息
6. 用 `!process <新地址> 0` 确认进程已加入系统进程列表

**Demo：**
```
===== 完整追踪流程 =====

:: Step 1: 设置断点
0: kd> bp nt!NtCreateProcessEx
0: kd> g

:: Step 2: Target VM 中双击 calc.exe
:: 断点命中:
Breakpoint 0 hit
nt!NtCreateProcessEx:
fffff802`4a890100 4c8bdc          mov     r11,rsp

:: Step 3: 查看调用栈
0: kd> k
 # Child-SP          RetAddr           Call Site
00 ffff8b0e`5a12f3a8 fffff802`4a789abc nt!NtCreateProcessEx
01 ffff8b0e`5a12f3b0 00007ff8`12345678 nt!KiSystemServiceCopyEnd+0x28
02 000000a3`4567f790 00007ff8`0abc9999 ntdll!NtCreateProcessEx+0x14
03 000000a3`4567f798 00007ff8`0def1111 kernel32!CreateProcessInternalW+0x2a5
04 000000a3`4567f9a0 00007ff7`00401234 explorer!CProcessCreate+0x123

:: Step 4: 在 PspCreateProcess 设断点
0: kd> bp nt!PspCreateProcess
0: kd> g
Breakpoint 1 hit
nt!PspCreateProcess:

:: Step 5: 单步到返回，获取新 EPROCESS
0: kd> gu
:: 返回后 RAX = 新进程 EPROCESS 地址
0: kd> r rax
rax=ffff9c8a22334455

:: Step 6: 查看新进程信息
0: kd> dt nt!_EPROCESS ffff9c8a22334455 UniqueProcessId ImageFileName Token
   +0x440 UniqueProcessId  : 0x00000000`00001a2c Void
   +0x550 ImageFileName    : [15]  "calc.exe"
   +0x4b8 Token            : _EX_FAST_REF

:: Step 7: 确认在进程列表中
0: kd> !process ffff9c8a22334455 0
PROCESS ffff9c8a22334455
    SessionId: 1  Cid: 1a2c    Peb: 00a12000  ParentCid: 0d48
    Image: calc.exe

:: 清理
0: kd> bc *
0: kd> g
```

**验证手段：**
- [ ] 完整调用栈中能看到 explorer → kernel32 → ntdll → nt 的层次
- [ ] 新进程的 ImageFileName 显示 "calc.exe"，PID 非零
- [ ] 能解释从用户态 CreateProcess 到内核 EPROCESS 创建的完整路径

**可视化工具：**
- WinDbg Preview（调用栈 + 结构体 + 寄存器联合视图）
- Process Hacker（对比验证：WinDbg 看到的 PID 与 Process Hacker 一致）

---

### 第 19 周验收标准

| 验收项 | 标准 |
|--------|------|
| 环境搭建 | 双 VM KDNET 连接成功率 100%，蓝屏后 30 秒回滚 |
| 基础命令 | 不看笔记独立完成 `!process` → `dt` → `k` → `!irql` 全流程 |
| 断点操作 | 能设置/触发/分析/清除断点，能使用日志断点 |
| IRQL 理解 | 口头解释 DISPATCH_LEVEL 限制，正确识别 BugCheck 0xA |
| 综合追踪 | 独立完成 NtCreateProcessEx 追踪，输出 EPROCESS 关键字段 |

---

## 第 20 周：驱动开发基础（Day 117-122）

---

### Day 117：WDK 安装 + 最小驱动程序

**知识范围：**
- WDK（Windows Driver Kit）组成：头文件、库、KMDF/UMDF 框架、驱动模板
- 驱动入口点 DriverEntry：类似用户态 main()，由 IoInitSystem 调用
- DriverObject 结构：驱动对象，包含 MajorFunction 分发表、DriverUnload 指针
- RegistryPath：驱动的注册表服务路径（HKLM\SYSTEM\CurrentControlSet\Services\）
- DbgPrint / KdPrint：内核打印函数，输出到 WinDbg Output 或 DbgView
- DriverUnload：卸载回调，释放资源，必须设置否则驱动无法卸载

**学习目标：**
1. 完成 WDK + VS 驱动开发环境配置，成功编译第一个 .sys 文件
2. 理解 DriverEntry / DriverUnload 的调用时机和参数
3. 编译出的驱动能通过 DbgPrint 输出 "Hello Kernel" 到调试器

**任务：**
1. 安装 Visual Studio 2022（Community）+ Windows SDK + WDK（版本匹配）
2. 创建 KMDF 驱动项目：VS → 新建项目 → "Kernel Mode Driver, Empty (KMDF)"
3. 编写 DriverEntry：打印 "Hello Kernel" + 设置 DriverUnload
4. 编写 UnloadRoutine：打印 "Driver Unloading"
5. 配置 x64 Release 编译，确认生成 .sys 文件
6. 用 DbgView（Sysinternals）或 WinDbg 验证打印输出

**Demo：**
```c
// ===== HelloDriver.c =====
#include <ntddk.h>

// 前向声明
VOID UnloadRoutine(PDRIVER_OBJECT DriverObject);

// 驱动入口点 - 由系统调用，类似 main()
NTSTATUS DriverEntry(
    _In_ PDRIVER_OBJECT  DriverObject,
    _In_ PUNICODE_STRING RegistryPath
)
{
    UNREFERENCED_PARAMETER(RegistryPath);

    DbgPrint("[HelloDriver] DriverEntry called! PID=%lu\n",
             (ULONG)(ULONG_PTR)PsGetCurrentProcessId());

    // 必须设置卸载例程，否则 sc stop 无法卸载
    DriverObject->DriverUnload = UnloadRoutine;

    DbgPrint("[HelloDriver] Hello Kernel! Driver loaded successfully.\n");
    return STATUS_SUCCESS;
}

// 卸载例程 - sc stop 时调用
VOID UnloadRoutine(
    _In_ PDRIVER_OBJECT DriverObject
)
{
    UNREFERENCED_PARAMETER(DriverObject);
    DbgPrint("[HelloDriver] Driver Unloading. Goodbye Kernel!\n");
}
```

```
===== 编译配置 =====

项目属性:
  - 平台: x64
  - 配置: Release (调试用 Debug)
  - WDK 版本: 与 Windows SDK 匹配
  - 签名: 测试签名 (testsigning 模式)

编译输出:
  x64\Release\HelloDriver.sys  (约 8KB)

===== 验证打印 (WinDbg 连接后) =====
0: kd> ed nt!Kd_DEFAULT_Mask 0xFFFFFFFF
:: 然后在 Target 加载驱动，Output 窗口显示:
:: [HelloDriver] DriverEntry called! PID=4
:: [HelloDriver] Hello Kernel! Driver loaded successfully.
```

**验证手段：**
- [ ] VS 编译成功生成 .sys 文件，无错误无警告
- [ ] DbgPrint 输出在 WinDbg 或 DbgView 中可见
- [ ] 能解释 DriverEntry 两个参数的含义和调用时机

**可视化工具：**
- Visual Studio 2022（驱动项目模板 + 编译输出）
- DbgView（Sysinternals，捕获 DbgPrint 输出）

---

### Day 118：驱动加载与卸载（sc 命令）

**知识范围：**
- 服务控制管理器（SCM）：驱动作为"内核服务"注册在 HKLM\SYSTEM\CurrentControlSet\Services\
- `sc create` 参数：type= kernel（驱动）、binPath=（.sys 绝对路径）、start= demand（手动）
- `sc start` 流程：SCM → IoCreateDriver → 调用 DriverEntry
- `sc stop` 流程：SCM → 调用 DriverUnload → IoDeleteDriver
- WinDbg 验证：`lm m Hello*` 查看模块是否加载，`!drvobj` 查看驱动对象
- 常见错误：STATUS_IMAGE_ALREADY_LOADED(0xC000010E)、路径错误、签名问题

**学习目标：**
1. 使用 `sc create/start/stop/delete` 完整管理驱动生命周期
2. 在 WinDbg 中验证驱动加载（lm）和卸载
3. 理解驱动在注册表中的服务项结构

**任务：**
1. 将编译好的 HelloDriver.sys 复制到 Target VM 的 C:\Drivers\ 目录
2. 管理员 CMD 执行 `sc create HelloDriver type= kernel binPath= C:\Drivers\HelloDriver.sys start= demand`
3. 执行 `sc start HelloDriver`，观察 WinDbg Output 中的 DbgPrint 输出
4. 在 WinDbg 中执行 `lm m Hello*` 确认模块已加载
5. 执行 `sc stop HelloDriver`，观察卸载打印，`lm m Hello*` 确认消失
6. 执行 `sc delete HelloDriver` 清理注册表项

**Demo：**
```cmd
:: ===== Target VM 管理员 CMD =====

:: 创建驱动服务
sc create HelloDriver type= kernel binPath= C:\Drivers\HelloDriver.sys start= demand
:: [SC] CreateService 成功

:: 启动驱动
sc start HelloDriver
:: SERVICE_NAME: HelloDriver
::         TYPE               : 1  KERNEL_DRIVER
::         STATE              : 4  RUNNING
::         WIN32_EXIT_CODE    : 0  (0x0)

:: 停止驱动
sc stop HelloDriver
:: SERVICE_NAME: HelloDriver
::         STATE              : 1  STOPPED

:: 删除服务
sc delete HelloDriver
:: [SC] DeleteService 成功

:: 查看注册表（可选）
reg query HKLM\SYSTEM\CurrentControlSet\Services\HelloDriver
```

```
===== WinDbg 验证 =====

:: 加载后
0: kd> lm m Hello*
start             end                 module name
fffff802`5b100000 fffff802`5b108000   HelloDriver   (private pdb symbols)

:: 查看驱动对象
0: kd> !drvobj HelloDriver
Driver object (ffff9c8a33445566) is for:
 \Driver\HelloDriver
Driver Extension List: (id , addr)
Device Object list:

:: 卸载后
0: kd> lm m Hello*
:: (无输出 - 模块已卸载)

:: 如果加载失败，查看错误
0: kd> !error 0xC000010E
:: STATUS_IMAGE_ALREADY_LOADED - 驱动已加载
```

**验证手段：**
- [ ] `sc start` 后 WinDbg 显示 "Hello Kernel" 打印，`lm` 可见模块
- [ ] `sc stop` 后 WinDbg 显示 "Driver Unloading"，`lm` 模块消失
- [ ] `sc delete` 后注册表中服务项不存在

**可视化工具：**
- WinDbg Preview（`lm` + `!drvobj` 验证）
- Process Hacker → Services 标签页（图形化查看驱动服务状态）

---

### Day 119：在 WinDbg 中调试自己的驱动

**知识范围：**
- 驱动符号加载：`lm` 显示 pdb 路径，`.reload /f HelloDriver.sys` 强制加载
- 模块断点：`bp HelloDriver!DriverEntry`（需要符号）
- 单步调试：`p`（step over）、`t`（step into）、`gu`（go up/return）
- 局部变量查看：`dv`（display variables）、`dt` 查看结构体字段
- 源码级调试：`.srcpath` 设置源码路径，`l+s` 开启源码显示
- 驱动重载：修改代码后需 `sc stop` + `sc start`，WinDbg 需 `.reload`

**学习目标：**
1. 在 WinDbg 中对自己的驱动设置源码级断点并单步执行
2. 能在断点处查看局部变量和 DriverObject 结构体内容
3. 掌握驱动修改→重编译→重载→重调试的迭代流程

**任务：**
1. 编译 Debug x64 版本的 HelloDriver.sys（含完整 PDB）
2. 将 .sys 和 .pdb 复制到 Target VM，设置 WinDbg 符号路径包含 PDB 目录
3. 加载驱动前设断点：`bu HelloDriver!DriverEntry`（未加载断点）
4. `sc start HelloDriver` 触发断点，用 `p` 单步执行 DriverEntry 每一行
5. 在断点处执行 `dt nt!_DRIVER_OBJECT @rcx` 查看 DriverObject 完整内容
6. 修改代码添加新打印，重编译，`sc stop/start` 重载，验证新断点

**Demo：**
```
===== WinDbg 调试自己的驱动 =====

:: 设置符号路径（包含 PDB 目录）
0: kd> .sympath+ C:\Symbols
0: kd> .reload /f HelloDriver.sys

:: 设置未加载断点（驱动还没加载时）
0: kd> bu HelloDriver!DriverEntry
0: kd> bl
 0 e Disable Enable Clear  fffff802`5b101000     0001 (0001)  HelloDriver!DriverEntry

:: 在 Target 执行 sc start HelloDriver
:: 断点命中:
Breakpoint 0 hit
HelloDriver!DriverEntry:
fffff802`5b101000 48895c2408      mov     qword ptr [rsp+8],rbx

:: 查看参数 (x64: RCX=DriverObject, RDX=RegistryPath)
0: kd> dt nt!_DRIVER_OBJECT @rcx
   +0x000 Type             : 0n4
   +0x002 Size             : 0n216
   +0x008 DeviceObject     : (null)
   +0x010 Flags            : 0
   +0x018 DriverStart      : 0xfffff802`5b100000 Void
   +0x020 DriverSize       : 0x8000
   +0x028 DriverSection    : 0xffff9c8a`33445566 Void
   +0x030 DriverExtension  : 0xffff9c8a`33445588 _DRIVER_EXTENSION
   +0x038 DriverName       : _UNICODE_STRING "\Driver\HelloDriver"
   +0x050 MajorFunction    : [28] 0xfffff802`4a567890  nt!IopInvalidDeviceRequest
   +0x0e0 DriverUnload     : 0xfffff802`5b101080  HelloDriver!UnloadRoutine
   +0x0e8 FastIoDispatch   : (null)

:: 单步执行
0: kd> p
HelloDriver!DriverEntry+0x15:
fffff802`5b101015 e8a6000000      call    HelloDriver!DbgPrint

:: 查看局部变量
0: kd> dv
           DriverObject = 0xffff9c8a`33445500 _DRIVER_OBJECT
           RegistryPath = 0xffff8b0e`12345678 _UNICODE_STRING

:: 继续执行完成加载
0: kd> g
:: Output: [HelloDriver] Hello Kernel! Driver loaded successfully.
```

```
===== 迭代流程 =====
1. 修改 HelloDriver.c
2. VS 编译 (Ctrl+B)
3. Target: sc stop HelloDriver
4. 复制新 .sys 到 Target
5. Target: sc start HelloDriver
6. WinDbg: .reload /f HelloDriver.sys
7. 设置新断点，验证
```

**验证手段：**
- [ ] `bu HelloDriver!DriverEntry` 在驱动加载时成功命中
- [ ] 能用 `p` 单步执行并看到每行代码对应的汇编
- [ ] 修改代码后重载驱动，新逻辑生效

**可视化工具：**
- WinDbg Preview（源码窗口 + 反汇编窗口 + 寄存器窗口三联视图）
- Visual Studio（编辑 + 编译一体化）

---

### Day 120：设备对象与符号链接

**知识范围：**
- 设备对象（DEVICE_OBJECT）：驱动与外界通信的端点，IoCreateDevice 创建
- 符号链接（Symbolic Link）：将设备对象映射到 \DosDevices\ 命名空间，用户态可访问
- 命名规则：设备名 \Device\MyDevice，符号链接 \DosDevices\MyDevice 或 \\.\MyDevice
- 用户态访问：CreateFile("\\\\.\\MyDevice", ...) 打开设备句柄
- IoDeleteDevice / IoDeleteSymbolicLink：卸载时必须清理
- DEVICE_OBJECT 关键字段：DeviceType、Flags（DO_BUFFERED_IO/DO_DIRECT_IO）、StackSize

**学习目标：**
1. 在驱动中创建设备对象和符号链接，用户态能通过 CreateFile 打开
2. 理解 \Device\ 和 \DosDevices\ 命名空间的关系
3. 卸载时正确清理设备对象和符号链接

**任务：**
1. 修改 DriverEntry：调用 IoCreateDevice 创建设备 \Device\HelloDevice
2. 调用 IoCreateSymbolicLink 创建链接 \DosDevices\HelloDevice
3. 在 DriverUnload 中调用 IoDeleteSymbolicLink + IoDeleteDevice
4. 编写用户态测试程序：CreateFile("\\\\.\\HelloDevice") 打开设备
5. 加载驱动，运行测试程序，验证句柄有效
6. 在 WinDbg 中用 `!devobj` 查看设备对象，`!object` 查看符号链接

**Demo：**
```c
// ===== DeviceDriver.c =====
#include <ntddk.h>

#define DEVICE_NAME     L"\\Device\\HelloDevice"
#define SYMLINK_NAME    L"\\DosDevices\\HelloDevice"

PDEVICE_OBJECT g_DeviceObject = NULL;

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    UNICODE_STRING symLink;
    RtlInitUnicodeString(&symLink, SYMLINK_NAME);

    IoDeleteSymbolicLink(&symLink);
    if (g_DeviceObject) {
        IoDeleteDevice(g_DeviceObject);
    }
    DbgPrint("[DeviceDriver] Unloaded, device deleted.\n");
}

NTSTATUS DriverEntry(
    _In_ PDRIVER_OBJECT  DriverObject,
    _In_ PUNICODE_STRING RegistryPath
)
{
    NTSTATUS status;
    UNICODE_STRING devName, symLink;

    UNREFERENCED_PARAMETER(RegistryPath);

    // 创建设备对象
    RtlInitUnicodeString(&devName, DEVICE_NAME);
    status = IoCreateDevice(
        DriverObject,
        0,                  // DeviceExtensionSize
        &devName,
        FILE_DEVICE_UNKNOWN,
        FILE_DEVICE_SECURE_OPEN,
        FALSE,              // Not Exclusive
        &g_DeviceObject
    );

    if (!NT_SUCCESS(status)) {
        DbgPrint("[DeviceDriver] IoCreateDevice failed: 0x%08X\n", status);
        return status;
    }

    // 创建符号链接（用户态可见）
    RtlInitUnicodeString(&symLink, SYMLINK_NAME);
    status = IoCreateSymbolicLink(&symLink, &devName);

    if (!NT_SUCCESS(status)) {
        DbgPrint("[DeviceDriver] IoCreateSymbolicLink failed: 0x%08X\n", status);
        IoDeleteDevice(g_DeviceObject);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[DeviceDriver] Device created: %ws -> %ws\n", SYMLINK_NAME, DEVICE_NAME);
    return STATUS_SUCCESS;
}
```

```c
// ===== UserModeTest.c (用户态测试) =====
#include <windows.h>
#include <stdio.h>

int main()
{
    HANDLE hDevice = CreateFileA(
        "\\\\.\\HelloDevice",     // 符号链接路径
        GENERIC_READ | GENERIC_WRITE,
        0,
        NULL,
        OPEN_EXISTING,
        FILE_ATTRIBUTE_NORMAL,
        NULL
    );

    if (hDevice == INVALID_HANDLE_VALUE) {
        printf("CreateFile failed: %lu\n", GetLastError());
        return 1;
    }

    printf("Device opened successfully! Handle = 0x%p\n", hDevice);
    CloseHandle(hDevice);
    return 0;
}
```

```
===== WinDbg 验证 =====
0: kd> !devobj \Device\HelloDevice
Device object (ffff9c8a44556677) is for:
 HelloDevice \Driver\DeviceDriver
DriverObject ffff9c8a33445500
Current Irp 00000000 RefCount 0 Type 00000022
Flags 00000040 (DO_BUFFERED_IO)

0: kd> !object \DosDevices\HelloDevice
Object: ffff9c8a44556789  Type: (ffff9c8a11112222) SymbolicLink
ObjectHeader: ffff9c8a44556759
HandleCount: 0  PointerCount: 1
SymbolicLink -> \Device\HelloDevice
```

**验证手段：**
- [ ] 用户态 CreateFile 返回有效句柄（非 INVALID_HANDLE_VALUE）
- [ ] WinDbg `!devobj` 能看到设备对象，`!object` 能看到符号链接
- [ ] `sc stop` 后设备对象和符号链接被正确删除

**可视化工具：**
- WinObj（Sysinternals，图形化浏览 \Device\ 和 \DosDevices\ 命名空间）
- WinDbg Preview（`!devobj` + `!object`）

---

### Day 121：DispatchRoutine 分发例程

**知识范围：**
- MajorFunction 数组：DRIVER_OBJECT 中 28 个 IRP 处理函数指针（IRP_MJ_CREATE 到 IRP_MJ_MAXIMUM_FUNCTION）
- IRP_MJ_CREATE：用户态 CreateFile 时触发，必须处理否则打开失败
- IRP_MJ_CLOSE：最后一个句柄关闭时触发
- IRP_MJ_DEVICE_CONTROL：DeviceIoControl 时触发，驱动通信核心
- IRP 完成：设置 Irp->IoStatus.Status + Information，调用 IoCompleteRequest
- 默认处理：未设置的 MajorFunction 默认为 IopInvalidDeviceRequest（返回 STATUS_INVALID_DEVICE_REQUEST）

**学习目标：**
1. 实现 IRP_MJ_CREATE / IRP_MJ_CLOSE / IRP_MJ_DEVICE_CONTROL 三个分发例程
2. 理解 IRP 完成流程：IoStatus.Status + IoCompleteRequest
3. 用户态 CreateFile/CloseHandle 能正确触发对应分发例程

**任务：**
1. 在 DriverEntry 中注册三个 MajorFunction 处理函数
2. 实现 CreateDispatch：打印调用者 PID，返回 STATUS_SUCCESS
3. 实现 CloseDispatch：打印关闭信息
4. 实现 DeviceControlDispatch：暂时只返回 STATUS_NOT_SUPPORTED
5. 用户态测试：CreateFile → 验证打印 → CloseHandle → 验证打印
6. WinDbg 中用 `!irp` 观察 IRP 流转（可选）

**Demo：**
```c
// ===== DispatchDriver.c =====
#include <ntddk.h>

#define DEVICE_NAME  L"\\Device\\DispatchDev"
#define SYMLINK_NAME L"\\DosDevices\\DispatchDev"

PDEVICE_OBJECT g_DeviceObject = NULL;

// IRP_MJ_CREATE 处理
NTSTATUS CreateDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);

    PEPROCESS process = PsGetCurrentProcess();
    DbgPrint("[Dispatch] CREATE - PID=%lu, Process=%s\n",
             (ULONG)(ULONG_PTR)PsGetCurrentProcessId(),
             PsGetProcessImageFileName(process));

    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

// IRP_MJ_CLOSE 处理
NTSTATUS CloseDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);

    DbgPrint("[Dispatch] CLOSE - PID=%lu\n",
             (ULONG)(ULONG_PTR)PsGetCurrentProcessId());

    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

// IRP_MJ_DEVICE_CONTROL 处理
NTSTATUS DeviceControlDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);

    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctlCode = stack->Parameters.DeviceIoControl.IoControlCode;

    DbgPrint("[Dispatch] DEVICE_CONTROL - IOCTL=0x%08X\n", ioctlCode);

    Irp->IoStatus.Status = STATUS_NOT_SUPPORTED;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_NOT_SUPPORTED;
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    UNICODE_STRING symLink;
    RtlInitUnicodeString(&symLink, SYMLINK_NAME);
    IoDeleteSymbolicLink(&symLink);
    IoDeleteDevice(g_DeviceObject);
    DbgPrint("[Dispatch] Driver unloaded.\n");
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNICODE_STRING devName, symLink;
    UNREFERENCED_PARAMETER(RegistryPath);

    RtlInitUnicodeString(&devName, DEVICE_NAME);
    status = IoCreateDevice(DriverObject, 0, &devName,
                            FILE_DEVICE_UNKNOWN, 0, FALSE, &g_DeviceObject);
    if (!NT_SUCCESS(status)) return status;

    RtlInitUnicodeString(&symLink, SYMLINK_NAME);
    status = IoCreateSymbolicLink(&symLink, &devName);
    if (!NT_SUCCESS(status)) {
        IoDeleteDevice(g_DeviceObject);
        return status;
    }

    // 注册分发例程
    DriverObject->MajorFunction[IRP_MJ_CREATE]         = CreateDispatch;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]          = CloseDispatch;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DeviceControlDispatch;
    DriverObject->DriverUnload = UnloadRoutine;

    DbgPrint("[Dispatch] Driver loaded with 3 dispatch routines.\n");
    return STATUS_SUCCESS;
}
```

```c
// ===== 用户态测试 =====
#include <windows.h>
#include <stdio.h>

int main()
{
    printf("Opening device...\n");
    HANDLE h = CreateFileA("\\\\.\\DispatchDev", GENERIC_ALL, 0, NULL,
                           OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        printf("Failed: %lu\n", GetLastError());
        return 1;
    }
    printf("Handle opened: 0x%p\n", h);

    printf("Closing handle...\n");
    CloseHandle(h);
    printf("Done. Check WinDbg output.\n");
    return 0;
}
// 预期 WinDbg 输出:
// [Dispatch] CREATE - PID=5678, Process=UserModeTest.exe
// [Dispatch] CLOSE - PID=5678
```

**验证手段：**
- [ ] CreateFile 触发 CREATE 打印，CloseHandle 触发 CLOSE 打印
- [ ] WinDbg 中能看到调用者 PID 和进程名
- [ ] 未注册 DEVICE_CONTROL 前，DeviceIoControl 返回 STATUS_INVALID_DEVICE_REQUEST

**可视化工具：**
- WinDbg Preview（Output 窗口观察 DbgPrint）
- WinObj（确认设备对象和符号链接存在）

---

### Day 122：用户态↔内核态通信（DeviceIoControl）

**知识范围：**
- DeviceIoControl API：用户态发送控制码 + 数据到驱动
- CTL_CODE 宏：由 DeviceType(16bit) + Access(2bit) + Function(12bit) + Method(2bit) 组成
- METHOD_BUFFERED：输入输出共用 Irp->AssociatedIrp.SystemBuffer，最简单
- 输入/输出缓冲区：stack->Parameters.DeviceIoControl.InputBufferLength / OutputBufferLength
- Information 字段：返回给用户的字节数（输出缓冲区实际写入量）
- 安全考虑：验证缓冲区大小、ProbeForRead/Write（用户态指针）

**学习目标：**
1. 实现完整的 DeviceIoControl 通信：用户态发送字符串，内核反转后返回
2. 理解 CTL_CODE 的 32 位编码结构
3. 正确处理缓冲区大小验证，避免溢出

**任务：**
1. 定义共享 IOCTL 码：`CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)`
2. 修改 DeviceControlDispatch：读取 SystemBuffer 输入，反转字符串，写回 SystemBuffer
3. 验证 InputBufferLength / OutputBufferLength，不足时返回 STATUS_BUFFER_TOO_SMALL
4. 编写用户态程序：DeviceIoControl 发送 "Hello Kernel"，接收 "lenreK olleH"
5. 加载驱动运行测试，验证双向通信成功
6. 在 WinDbg 中断在 DeviceControlDispatch，观察 SystemBuffer 内容

**Demo：**
```c
// ===== Common.h (用户态和内核共享) =====
#pragma once
#include <winioctl.h>

#define IOCTL_HELLO_REVERSE \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)

#define IOCTL_HELLO_GETPID \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)
```

```c
// ===== IoctlDriver.c (内核部分) =====
#include <ntddk.h>
#include "Common.h"

#define DEVICE_NAME  L"\\Device\\IoctlDev"
#define SYMLINK_NAME L"\\DosDevices\\IoctlDev"
PDEVICE_OBJECT g_DeviceObject = NULL;

NTSTATUS DeviceControlDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    NTSTATUS status = STATUS_SUCCESS;
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = stack->Parameters.DeviceIoControl.IoControlCode;
    ULONG inLen  = stack->Parameters.DeviceIoControl.InputBufferLength;
    ULONG outLen = stack->Parameters.DeviceIoControl.OutputBufferLength;
    PVOID buffer = Irp->AssociatedIrp.SystemBuffer;  // METHOD_BUFFERED
    ULONG info = 0;

    UNREFERENCED_PARAMETER(DeviceObject);

    switch (ioctl) {
    case IOCTL_HELLO_REVERSE:
    {
        if (inLen == 0 || outLen < inLen) {
            status = STATUS_BUFFER_TOO_SMALL;
            break;
        }
        // 反转字符串
        PCHAR src = (PCHAR)buffer;
        ULONG len = inLen;
        for (ULONG i = 0; i < len / 2; i++) {
            CHAR tmp = src[i];
            src[i] = src[len - 1 - i];
            src[len - 1 - i] = tmp;
        }
        info = len;
        DbgPrint("[IOCTL] Reversed %lu bytes\n", len);
        break;
    }
    case IOCTL_HELLO_GETPID:
    {
        if (outLen < sizeof(ULONG)) {
            status = STATUS_BUFFER_TOO_SMALL;
            break;
        }
        *(PULONG)buffer = (ULONG)(ULONG_PTR)PsGetCurrentProcessId();
        info = sizeof(ULONG);
        break;
    }
    default:
        status = STATUS_INVALID_DEVICE_REQUEST;
        break;
    }

    Irp->IoStatus.Status = status;
    Irp->IoStatus.Information = info;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return status;
}

// ... DriverEntry / Unload 同前 ...
```

```c
// ===== UserModeIoctl.c (用户态测试) =====
#include <windows.h>
#include <stdio.h>
#include "Common.h"

int main()
{
    HANDLE h = CreateFileA("\\\\.\\IoctlDev", GENERIC_ALL, 0, NULL,
                           OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        printf("Open failed: %lu\n", GetLastError());
        return 1;
    }

    // 测试 1: 字符串反转
    char buf[256] = "Hello Kernel";
    DWORD bytesReturned;
    BOOL ok = DeviceIoControl(h, IOCTL_HELLO_REVERSE,
                              buf, (DWORD)strlen(buf),
                              buf, sizeof(buf),
                              &bytesReturned, NULL);
    if (ok) {
        buf[bytesReturned] = '\0';
        printf("Reversed: %s (%lu bytes)\n", buf, bytesReturned);
        // 输出: Reversed: lenreK olleH (12 bytes)
    }

    // 测试 2: 获取 PID
    ULONG pid = 0;
    ok = DeviceIoControl(h, IOCTL_HELLO_GETPID,
                         NULL, 0, &pid, sizeof(pid),
                         &bytesReturned, NULL);
    if (ok) {
        printf("My PID (from kernel): %lu\n", pid);
    }

    CloseHandle(h);
    return 0;
}
```

```
===== WinDbg 观察 =====
0: kd> bp IoctlDriver!DeviceControlDispatch
0: kd> g
:: 运行用户态程序后命中:
0: kd> dt nt!_IRP @rcx AssociatedIrp.SystemBuffer
   +0x018 SystemBuffer : 0xffff9c8a`55667788 Void
0: kd> db 0xffff9c8a55667788 L0c
ffff9c8a`55667788  48 65 6c 6c 6f 20 4b 65-72 6e 65 6c  Hello Kernel
```

**验证手段：**
- [ ] 用户态发送 "Hello Kernel"，接收 "lenreK olleH"，双向通信成功
- [ ] 缓冲区过小时返回 STATUS_BUFFER_TOO_SMALL，用户态 GetLastError = 0xC0000023
- [ ] WinDbg 中能看到 SystemBuffer 的输入数据

**可视化工具：**
- WinDbg Preview（断点 + 内存窗口查看 SystemBuffer）
- API Monitor（用户态，观察 DeviceIoControl 调用参数和返回值）

---

### 第 20 周验收标准

| 验收项 | 标准 |
|--------|------|
| 编译环境 | WDK 项目一次编译通过，生成 .sys + .pdb |
| 驱动生命周期 | sc create/start/stop/delete 全流程无错误 |
| 调试能力 | 能对自己驱动设断点、单步、查看变量 |
| 设备通信 | CreateFile + DeviceIoControl 双向通信成功 |
| 代码质量 | 所有 NTSTATUS 检查、卸载时资源释放完整 |

---

## 第 21 周：IRP 与 I/O 模型（Day 123-128）

---

### Day 123：IRP 结构深入

**知识范围：**
- IRP（I/O Request Packet）：Windows I/O 系统的核心数据结构，所有 I/O 操作的载体
- IRP 头部字段：Type/Size、MdlAddress、Flags、AssociatedIrp（SystemBuffer/MasterIrp）
- IoStatus：Status（NTSTATUS）+ Information（字节数），完成时填写
- IO_STACK_LOCATION：每层驱动一个栈帧，包含 MajorFunction/MinorFunction/Parameters
- IRP 与线程的关系：Irp->Tail.Overlay.Thread 记录发起 I/O 的线程
- Cancel 机制：Irp->Cancel + CancelRoutine，用于取消挂起的 I/O

**学习目标：**
1. 能用 `dt nt!_IRP` 完整解读 IRP 各字段含义
2. 理解 IO_STACK_LOCATION 的分层结构和 Parameters 联合体
3. 能在 WinDbg 中 dump 一个活跃 IRP 并分析其当前状态

**任务：**
1. 在 WinDbg 中执行 `dt nt!_IRP` 查看完整结构定义（约 30 个字段）
2. 在 Day 122 的驱动中设断点，命中后 `dt nt!_IRP @rcx` 查看实际 IRP
3. 用 `!irp @rcx` 扩展命令查看 IRP 摘要（含所有栈帧）
4. 查看 IoStackLocation：`dt nt!_IO_STACK_LOCATION` 理解 Parameters 联合体
5. 观察 Irp->Tail.Overlay.Thread，用 `!thread` 查看发起 I/O 的线程
6. 记录 IRP 从分配到完成各字段的变化过程

**Demo：**
```
===== WinDbg IRP 分析 =====

:: 查看 IRP 结构定义
0: kd> dt nt!_IRP
   +0x000 Type             : Int2B
   +0x002 Size             : Uint2B
   +0x008 MdlAddress       : Ptr64 _MDL
   +0x010 Flags            : Uint4B
   +0x018 AssociatedIrp    : <anonymous-union>
   +0x018   SystemBuffer   : Ptr64 Void        ← METHOD_BUFFERED 用这个
   +0x018   MasterIrp      : Ptr64 _IRP
   +0x020 ThreadListEntry  : _LIST_ENTRY
   +0x030 IoStatus         : _IO_STATUS_BLOCK
   +0x030   Status         : Int4B / Ptr64
   +0x038   Information    : Uint8B            ← 返回字节数
   +0x040 RequestorMode    : Char              ← 0=Kernel, 1=User
   +0x041 PendingReturned  : UChar
   +0x060 Cancel           : UChar
   +0x068 ApcEnvironment   : Char
   +0x070 UserIosb         : Ptr64 _IO_STATUS_BLOCK
   +0x078 Tail             : <anonymous-union>
   +0x078   Overlay        : <anonymous-union>
   +0x080     Thread       : Ptr64 _ETHREAD    ← 发起 I/O 的线程

:: 断在驱动的 Dispatch 中
0: kd> bp IoctlDriver!DeviceControlDispatch
:: 命中后:
0: kd> !irp @rcx
Irp is active with 1 stacks 1 is current (= 0x1)
 No Mdl: System buffer=ffff9c8a55667788:  No User Buffer:  Unrecognized flags
     Flags = 00000840
     Thread = ffff9c8a11223340:  Irp is currently being processed
     Irp activity:  IRP_ACTIVITY_ALLOCATED  IRP_ACTIVITY_DISPATCH
  Stack 1:  DeviceObject=ffff9c8a44556677  MajorFunction=IRP_MJ_DEVICE_CONTROL

:: 查看栈帧
0: kd> dt nt!_IO_STACK_LOCATION poi(@rcx+0x60)
:: 或者:
0: kd> dt nt!_IO_STACK_LOCATION @rcx+0x98
   +0x000 MajorFunction    : 0xe ''  ← IRP_MJ_DEVICE_CONTROL
   +0x001 MinorFunction    : 0 ''
   +0x008 Parameters       : <anonymous-union>
   +0x008   DeviceIoControl : <anonymous-struct>
   +0x008     OutputBufferLength : 0x100
   +0x010     InputBufferLength  : 0xc
   +0x018     IoControlCode      : 0x222000

:: 查看发起线程
0: kd> !thread poi(@rcx+0x80)
THREAD ffff9c8a11223340  Cid 0004.1a2c  Teb: 000000a345678000
```

**验证手段：**
- [ ] 能指出 IRP 中 SystemBuffer、IoStatus、Thread 字段的偏移和含义
- [ ] `!irp` 输出中能识别 MajorFunction 和当前栈帧编号
- [ ] 能解释 RequestorMode 字段的作用（区分用户态/内核态请求）

**可视化工具：**
- WinDbg Preview（`dt` + `!irp` 组合分析）
- IRP 结构图（手绘或 draw.io：IRP 头 + 栈帧数组 + 数据缓冲区）

---

### Day 124：IRP 生命周期

**知识范围：**
- IRP 分配：IoAllocateIrp（手动）或由 I/O 管理器自动创建（用户态 API 触发）
- IRP 发送：IoCallDriver（将 IRP 传递给下层驱动的 DispatchRoutine）
- IRP 处理：DispatchRoutine 读取参数、操作数据、设置 IoStatus
- IRP 完成：IoCompleteRequest → 唤醒等待线程 → 调用 CompletionRoutine
- 同步 vs 异步：KeWaitForSingleObject(Irp 事件) vs APC 回调
- IRP 取消：IoCancelIrp → CancelRoutine → 完成 IRP with STATUS_CANCELLED

**学习目标：**
1. 画出 IRP 从创建到完成的完整生命周期图
2. 理解 IoCallDriver 的栈帧递减机制（CurrentLocation++）
3. 能在 WinDbg 中追踪一个 IRP 从分配到完成的全过程

**任务：**
1. 绘制 IRP 生命周期流程图：Allocate → InitStack → CallDriver → Dispatch → Complete
2. 在驱动中 IoAllocateIrp 手动创建 IRP（用于内核态 I/O），观察 WinDbg
3. 设置断点 `bp nt!IoAllocateIrp` + `bp nt!IoCompleteRequest`，追踪配对
4. 用 `!irp` 在两个断点处分别查看 IRP 状态变化
5. 理解 IoGetCurrentIrpStackLocation 与 CurrentLocation 的关系
6. 编写内核代码：手动创建 IRP 发送给下层设备（模拟 I/O）

**Demo：**
```
===== IRP 生命周期追踪 =====

:: 断在分配和完成
0: kd> bp nt!IoAllocateIrp
0: kd> bp nt!IoCompleteRequest
0: kd> g

:: IoAllocateIrp 命中:
Breakpoint 0 hit
nt!IoAllocateIrp:
0: kd> k 3
 # Call Site
00 nt!IoAllocateIrp
01 nt!IopParseDevice+0x5a2    ← CreateFile 路径
02 nt!ObpLookupObjectName+0x8e

:: 记录 IRP 地址 (返回值)
0: kd> gu
0: kd> r rax
rax=ffff9c8a66778899    ← 新 IRP 地址

:: 等待 IoCompleteRequest 命中
0: kd> g
Breakpoint 1 hit
nt!IoCompleteRequest:
0: kd> r rcx
rcx=ffff9c8a66778899    ← 同一个 IRP!

:: 查看完成时的状态
0: kd> dt nt!_IRP ffff9c8a66778899 IoStatus
   +0x030 IoStatus : _IO_STATUS_BLOCK
   +0x030   Status : 0n0 = STATUS_SUCCESS
   +0x038   Information : 0x1
```

```c
// ===== 内核手动创建 IRP 示例 =====
// 在驱动中向另一个设备发送 IRP
NTSTATUS SendIrpToDevice(PDEVICE_OBJECT TargetDevice)
{
    PIRP irp = IoAllocateIrp(TargetDevice->StackSize, FALSE);
    if (!irp) return STATUS_INSUFFICIENT_RESOURCES;

    // 初始化栈帧
    PIO_STACK_LOCATION stack = IoGetNextIrpStackLocation(irp);
    stack->MajorFunction = IRP_MJ_READ;
    stack->Parameters.Read.Length = 512;
    stack->Parameters.Read.ByteOffset.QuadPart = 0;

    // 设置完成事件
    KEVENT event;
    KeInitializeEvent(&event, NotificationEvent, FALSE);
    irp->UserEvent = &event;

    // 发送
    IoCallDriver(TargetDevice, irp);

    // 等待完成
    KeWaitForSingleObject(&event, Executive, KernelMode, FALSE, NULL);

    NTSTATUS status = irp->IoStatus.Status;
    IoFreeIrp(irp);
    return status;
}
```

**验证手段：**
- [ ] 能画出 IRP 完整生命周期图（至少 5 个阶段）
- [ ] WinDbg 中能追踪同一个 IRP 从 IoAllocateIrp 到 IoCompleteRequest
- [ ] 能解释 CurrentLocation 递增和栈帧的关系

**可视化工具：**
- draw.io / Visio（IRP 生命周期流程图）
- WinDbg Preview（双断点追踪 IRP 地址）

---

### Day 125：Buffered I/O vs Direct I/O

**知识范围：**
- METHOD_BUFFERED：I/O 管理器分配 SystemBuffer，拷贝用户数据到内核，完成后拷贝回用户
- METHOD_IN_DIRECT / METHOD_OUT_DIRECT：用户缓冲区锁定为 MDL，驱动通过 MmGetSystemAddressForMdlSafe 访问
- METHOD_NEITHER：直接传递用户态指针（Type3InputBuffer），驱动需 ProbeForRead/Write，最危险
- MDL（Memory Descriptor List）：描述虚拟内存对应的物理页，MmBuildMdlForNonPagedPool
- 选择策略：小数据用 Buffered（简单安全），大数据/高频用 Direct（避免拷贝）
- DO_BUFFERED_IO / DO_DIRECT_IO：在 IoCreateDevice 的 Flags 中设置设备默认方式

**学习目标：**
1. 实现 METHOD_BUFFERED 和 METHOD_IN_DIRECT 两种通信方式并对比
2. 理解 MDL 的作用和 MmGetSystemAddressForMdlSafe 的使用
3. 能解释三种 I/O 方法的性能差异和安全风险

**任务：**
1. 定义两个 IOCTL：一个用 METHOD_BUFFERED，一个用 METHOD_IN_DIRECT
2. Buffered 处理：从 SystemBuffer 读输入，写输出到 SystemBuffer
3. Direct 处理：从 SystemBuffer 读输入，通过 MDL 写输出到用户缓冲区
4. 用户态测试两种方法，对比 DeviceIoControl 的使用差异（实际上用户态 API 相同）
5. WinDbg 中对比观察：Buffered 看 SystemBuffer，Direct 看 MdlAddress
6. 记录两种方法的内存拷贝次数和适用场景

**Demo：**
```c
// ===== IoMethodDriver.c =====
#include <ntddk.h>

#define IOCTL_BUFFERED  CTL_CODE(FILE_DEVICE_UNKNOWN, 0x900, METHOD_BUFFERED, FILE_ANY_ACCESS)
#define IOCTL_DIRECT    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x901, METHOD_IN_DIRECT, FILE_ANY_ACCESS)

NTSTATUS DispatchControl(PDEVICE_OBJECT DevObj, PIRP Irp)
{
    NTSTATUS status = STATUS_SUCCESS;
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = stack->Parameters.DeviceIoControl.IoControlCode;
    ULONG info = 0;

    UNREFERENCED_PARAMETER(DevObj);

    switch (ioctl) {
    case IOCTL_BUFFERED:
    {
        // METHOD_BUFFERED: 输入输出都在 SystemBuffer
        PVOID buffer = Irp->AssociatedIrp.SystemBuffer;
        ULONG inLen = stack->Parameters.DeviceIoControl.InputBufferLength;
        ULONG outLen = stack->Parameters.DeviceIoControl.OutputBufferLength;

        DbgPrint("[IO] BUFFERED: SystemBuffer=%p, In=%lu, Out=%lu\n",
                 buffer, inLen, outLen);

        // 输入数据已经在 SystemBuffer 中（I/O 管理器已拷贝）
        // 输出也写到 SystemBuffer（I/O 管理器稍后拷贝回用户）
        if (outLen >= 4) {
            *(PULONG)buffer = 0xDEADBEEF;
            info = 4;
        }
        break;
    }
    case IOCTL_DIRECT:
    {
        // METHOD_IN_DIRECT: 输入在 SystemBuffer，输出在 MDL
        PVOID inBuffer = Irp->AssociatedIrp.SystemBuffer;
        ULONG inLen = stack->Parameters.DeviceIoControl.InputBufferLength;

        DbgPrint("[IO] DIRECT: SystemBuffer=%p (input), Mdl=%p (output)\n",
                 inBuffer, Irp->MdlAddress);

        if (Irp->MdlAddress) {
            // 获取输出缓冲区的内核映射地址
            PVOID outBuffer = MmGetSystemAddressForMdlSafe(
                Irp->MdlAddress, NormalPagePriority);

            if (outBuffer) {
                // 直接写入用户缓冲区的物理页映射
                *(PULONG)outBuffer = 0xCAFEBABE;
                info = 4;
                DbgPrint("[IO] DIRECT: Wrote to MDL-mapped buffer %p\n", outBuffer);
            } else {
                status = STATUS_INSUFFICIENT_RESOURCES;
            }
        }
        break;
    }
    default:
        status = STATUS_INVALID_DEVICE_REQUEST;
    }

    Irp->IoStatus.Status = status;
    Irp->IoStatus.Information = info;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return status;
}

// DriverEntry 中设置:
// g_DeviceObject->Flags |= DO_BUFFERED_IO;  // 或 DO_DIRECT_IO
```

```
===== WinDbg 对比观察 =====

:: Buffered IOCTL 命中时:
0: kd> dt nt!_IRP @rcx AssociatedIrp.SystemBuffer MdlAddress
   +0x018 SystemBuffer : 0xffff9c8a`55667788 Void   ← 有值
   +0x008 MdlAddress   : (null)                      ← 无 MDL

:: Direct IOCTL 命中时:
0: kd> dt nt!_IRP @rcx AssociatedIrp.SystemBuffer MdlAddress
   +0x018 SystemBuffer : 0xffff9c8a`55667788 Void   ← 输入数据
   +0x008 MdlAddress   : 0xffff9c8a`99aabbcc _MDL   ← 输出 MDL

:: 查看 MDL 内容
0: kd> dt nt!_MDL 0xffff9c8a99aabbcc
   +0x000 Next             : (null)
   +0x008 Size             : 0n48
   +0x00c MdlFlags         : 0n5 (MDL_MAPPED_TO_SYSTEM_VA | MDL_PAGES_LOCKED)
   +0x010 StartVa          : 0x000000a3`45670000
   +0x018 ByteCount        : 0x1000
   +0x01c ByteOffset       : 0x0
```

**验证手段：**
- [ ] 两种 IOCTL 都能正确返回数据（0xDEADBEEF / 0xCAFEBABE）
- [ ] WinDbg 中能区分 Buffered（SystemBuffer 非空，MDL 空）和 Direct（MDL 非空）
- [ ] 能说出 METHOD_NEITHER 的安全风险（用户态指针可能被释放/修改）

**可视化工具：**
- WinDbg Preview（内存窗口对比 SystemBuffer vs MDL 映射地址）
- 手绘内存布局图（用户空间 → 内核 SystemBuffer / MDL 物理页映射）

---

### Day 126：设备栈与过滤驱动

**知识范围：**
- 设备栈（Device Stack）：多个 DEVICE_OBJECT 垂直堆叠，IRP 从顶层向下传递
- 过滤驱动（Filter Driver）：附加到现有设备栈，拦截/修改/监控 IRP
- IoAttachDeviceToDeviceStack：将过滤设备附加到目标设备栈顶部
- 上层过滤 vs 下层过滤：文件系统过滤（上层）vs 磁盘过滤（下层）
- IRP 在栈中的传递：IoCallDriver → 下一层的 DispatchRoutine
- 过滤驱动模式：修改后转发、只读监控、替换返回值

**学习目标：**
1. 理解设备栈的分层结构和 IRP 在栈中的传递方向
2. 掌握 IoAttachDeviceToDeviceStack 的使用和 LowerDeviceObject 的保存
3. 能画出"文件系统 → 卷管理器 → 磁盘"的典型设备栈

**任务：**
1. 在 WinDbg 中用 `!devstack` 查看 \Device\HarddiskVolume1 的设备栈
2. 用 `!drvobj disk 2` 查看磁盘驱动的 MajorFunction 分发表
3. 理解 IoAttachDeviceToDeviceStack 返回值（下层设备指针）
4. 编写过滤驱动框架代码：创建设备 → 附加到目标栈 → 转发所有 IRP
5. 理解为什么过滤驱动必须转发未处理的 IRP（否则 I/O 挂起）
6. 画出 IRP 在三层设备栈中的传递路径图

**Demo：**
```
===== WinDbg 查看设备栈 =====

:: 查看磁盘设备栈
0: kd> !devstack \Device\Harddisk0\Partition0
  DevObj           DevNode            DevType          DeviceName
  ffff9c8a11111111 0000000000000000   00000007         \Device\HarddiskVolume1
  ffff9c8a22222222 0000000000000000   00000007         \Device\HarddiskVolume1
  ffff9c8a33333333 ffff9c8a44444444   00000007         \Device\Harddisk0\DR0

:: 查看某设备的完整栈
0: kd> !devobj ffff9c8a11111111
Device object (ffff9c8a11111111) is for:
 HarddiskVolume1 \Driver\volmgr
DriverObject ffff9c8a55555555
Current Irp 00000000 RefCount 3 Type 00000007
Flags 00000040 (DO_BUFFERED_IO)
AttachedTo: ffff9c8a22222222  ← 下层设备

:: 查看驱动分发表
0: kd> !drvobj disk 2
Driver object (ffff9c8a66666666) is for: \Driver\disk
  MajorFunction[0]  = fffff802`4a111111  disk!DiskCreate
  MajorFunction[2]  = fffff802`4a222222  disk!DiskRead
  MajorFunction[3]  = fffff802`4a333333  disk!DiskWrite
  MajorFunction[4]  = fffff802`4a444444  disk!DiskDeviceControl
  ...
```

```c
// ===== FilterSkeleton.c (过滤驱动框架) =====
#include <ntddk.h>

typedef struct _DEVICE_EXTENSION {
    PDEVICE_OBJECT LowerDevice;  // 下层设备指针
} DEVICE_EXTENSION, *PDEVICE_EXTENSION;

PDEVICE_OBJECT g_FilterDevice = NULL;

// 通用转发例程：所有未特殊处理的 IRP 都走这里
NTSTATUS FilterDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    PDEVICE_EXTENSION ext = (PDEVICE_EXTENSION)DeviceObject->DeviceExtension;

    // 复制当前栈帧到下一层
    IoCopyCurrentIrpStackLocationToNext(Irp);

    // 转发给下层设备
    return IoCallDriver(ext->LowerDevice, Irp);
}

NTSTATUS AttachToTarget(PDRIVER_OBJECT DriverObject)
{
    NTSTATUS status;
    UNICODE_STRING targetName;
    PDEVICE_OBJECT targetDevice;
    PFILE_OBJECT fileObject;

    // 打开目标设备
    RtlInitUnicodeString(&targetName, L"\\Device\\HarddiskVolume1");
    status = IoGetDeviceObjectPointer(&targetName, FILE_ALL_ACCESS,
                                      &fileObject, &targetDevice);
    if (!NT_SUCCESS(status)) return status;

    // 创建过滤设备
    status = IoCreateDevice(DriverObject, sizeof(DEVICE_EXTENSION),
                            NULL, targetDevice->DeviceType,
                            0, FALSE, &g_FilterDevice);
    if (!NT_SUCCESS(status)) {
        ObDereferenceObject(fileObject);
        return status;
    }

    // 附加到设备栈
    PDEVICE_EXTENSION ext = (PDEVICE_EXTENSION)g_FilterDevice->DeviceExtension;
    ext->LowerDevice = IoAttachDeviceToDeviceStack(g_FilterDevice, targetDevice);

    if (!ext->LowerDevice) {
        IoDeleteDevice(g_FilterDevice);
        ObDereferenceObject(fileObject);
        return STATUS_UNSUCCESSFUL;
    }

    // 继承下层设备的标志
    g_FilterDevice->Flags |= (ext->LowerDevice->Flags &
        (DO_BUFFERED_IO | DO_DIRECT_IO | DO_POWER_PAGABLE));
    g_FilterDevice->Flags &= ~DO_DEVICE_INITIALIZING;

    ObDereferenceObject(fileObject);
    DbgPrint("[Filter] Attached to device stack.\n");
    return STATUS_SUCCESS;
}
```

**验证手段：**
- [ ] `!devstack` 输出能识别出至少两层设备（卷管理器 + 磁盘）
- [ ] 能解释 IoCopyCurrentIrpStackLocationToNext 为什么必须在 IoCallDriver 前调用
- [ ] 过滤驱动框架代码逻辑正确：附加 → 转发 → 卸载时分离

**可视化工具：**
- WinDbg Preview（`!devstack` + `!devobj`）
- draw.io（设备栈层次图：IRP 从上到下的箭头）

---

### Day 127：编写磁盘过滤驱动

**知识范围：**
- 过滤驱动实战：附加到磁盘设备栈，监控所有 I/O 操作
- IRP MajorFunction 打印：CREATE/READ/WRITE/DEVICE_CONTROL/FLUSH 等
- CompletionRoutine：设置完成例程，在 IRP 返回时查看结果
- 性能考虑：过滤驱动在 I/O 路径上，打印过多会严重影响性能
- IoSetCompletionRoutine：设置完成回调，需要 IoCopyCurrentIrpStackLocationToNext
- 分离设备：IoDetachDevice，卸载时必须先分离再删除

**学习目标：**
1. 完成一个能打印所有 IRP MajorFunction 的磁盘过滤驱动
2. 使用 CompletionRoutine 在 IRP 完成时打印结果
3. 正确实现卸载流程：IoDetachDevice → IoDeleteDevice

**任务：**
1. 基于 Day 126 框架，实现完整的过滤驱动（附加到 \Device\HarddiskVolume1）
2. 在 FilterDispatch 中打印 MajorFunction 名称（用查找表）
3. 对 IRP_MJ_READ/WRITE 额外打印字节偏移和长度
4. 设置 CompletionRoutine，在 IRP 完成时打印 IoStatus.Status
5. 加载驱动后在 Target VM 中读写文件，观察 WinDbg 输出
6. 实现卸载：IoDetachDevice + IoDeleteDevice

**Demo：**
```c
// ===== DiskFilter.c =====
#include <ntddk.h>

typedef struct _DEVICE_EXTENSION {
    PDEVICE_OBJECT LowerDevice;
} DEVICE_EXTENSION, *PDEVICE_EXTENSION;

PDEVICE_OBJECT g_FilterDevice = NULL;

static const char* MajorFunctionNames[] = {
    "CREATE", "CREATE_NAMED_PIPE", "CLOSE", "READ", "WRITE",
    "QUERY_INFORMATION", "SET_INFORMATION", "QUERY_EA", "SET_EA",
    "FLUSH_BUFFERS", "QUERY_VOLUME_INFORMATION", "SET_VOLUME_INFORMATION",
    "DIRECTORY_CONTROL", "FILE_SYSTEM_CONTROL", "DEVICE_CONTROL",
    "INTERNAL_DEVICE_CONTROL", "SHUTDOWN", "LOCK_CONTROL", "CLEANUP",
    "CREATE_MAILSLOT", "QUERY_SECURITY", "SET_SECURITY", "POWER",
    "SYSTEM_CONTROL", "DEVICE_CHANGE", "QUERY_QUOTA", "SET_QUOTA", "PNP"
};

// 完成例程
NTSTATUS FilterCompletion(
    PDEVICE_OBJECT DeviceObject, PIRP Irp, PVOID Context)
{
    UNREFERENCED_PARAMETER(DeviceObject);
    UNREFERENCED_PARAMETER(Context);

    if (Irp->PendingReturned) {
        IoMarkIrpPending(Irp);
    }

    DbgPrint("[Filter] COMPLETE: Status=0x%08X, Info=%llu\n",
             Irp->IoStatus.Status, Irp->IoStatus.Information);

    return STATUS_SUCCESS;
}

// 过滤分发例程
NTSTATUS FilterDispatch(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    PDEVICE_EXTENSION ext = (PDEVICE_EXTENSION)DeviceObject->DeviceExtension;
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    UCHAR major = stack->MajorFunction;

    // 打印 IRP 类型
    const char* name = (major <= IRP_MJ_MAXIMUM_FUNCTION)
                       ? MajorFunctionNames[major] : "UNKNOWN";
    DbgPrint("[Filter] IRP_MJ_%s\n", name);

    // READ/WRITE 额外信息
    if (major == IRP_MJ_READ || major == IRP_MJ_WRITE) {
        DbgPrint("[Filter]   Offset=%lld, Length=%lu\n",
                 stack->Parameters.Read.ByteOffset.QuadPart,
                 stack->Parameters.Read.Length);
    }

    // 设置完成例程
    IoCopyCurrentIrpStackLocationToNext(Irp);
    IoSetCompletionRoutine(Irp, FilterCompletion, NULL, TRUE, TRUE, TRUE);

    return IoCallDriver(ext->LowerDevice, Irp);
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    PDEVICE_EXTENSION ext = (PDEVICE_EXTENSION)g_FilterDevice->DeviceExtension;

    if (ext->LowerDevice) {
        IoDetachDevice(ext->LowerDevice);
    }
    IoDeleteDevice(g_FilterDevice);
    DbgPrint("[Filter] Detached and unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}
```

```
===== 预期 WinDbg 输出 (在 Target 中打开文件) =====
[Filter] IRP_MJ_CREATE
[Filter] COMPLETE: Status=0x00000000, Info=1
[Filter] IRP_MJ_READ
[Filter]   Offset=0, Length=4096
[Filter] COMPLETE: Status=0x00000000, Info=4096
[Filter] IRP_MJ_CLOSE
[Filter] COMPLETE: Status=0x00000000, Info=0
```

**验证手段：**
- [ ] 在 Target VM 中读写文件时，WinDbg 打印对应的 IRP_MJ_READ/WRITE
- [ ] CompletionRoutine 打印的 Status 为 0（成功）
- [ ] `sc stop` 卸载后不再有任何打印，无蓝屏

**可视化工具：**
- WinDbg Preview（Output 窗口实时观察 IRP 流）
- Process Monitor（对比：过滤驱动看到的 I/O 与 ProcMon 一致）

---

### Day 128：WinDbg 调试过滤驱动

**知识范围：**
- 过滤驱动调试挑战：IRP 快速流过，需要精确断点
- 条件断点过滤：只断特定 MajorFunction（如 READ=3, WRITE=4）
- IRP 修改实验：在过滤层修改 IRP 参数或 IoStatus，观察效果
- `!irp` 深度使用：查看所有栈帧、当前处理状态
- 设备栈断点：在多层设备同时设断点，观察 IRP 传递顺序
- 死锁排查：过滤驱动中不当的锁使用导致 I/O 挂起

**学习目标：**
1. 在过滤驱动中设置条件断点，只拦截特定类型的 IRP
2. 能在 WinDbg 中修改 IRP 的 IoStatus 并观察对用户态的影响
3. 掌握多层设备栈的断点调试技巧

**任务：**
1. 在 FilterDispatch 设断点，添加条件：只在 MajorFunction==IRP_MJ_WRITE 时中断
2. 断点命中后用 `dt nt!_IRP @rcx` 查看完整 IRP 内容
3. 实验：修改 Irp->IoStatus.Status 为 STATUS_ACCESS_DENIED，观察用户态写入失败
4. 在下层设备（disk.sys）也设断点，观察 IRP 从过滤层到磁盘层的传递
5. 用 `!irp` 查看 IRP 的所有栈帧，理解 CurrentLocation 变化
6. 恢复修改，确认正常 I/O 不受影响

**Demo：**
```
===== 条件断点调试 =====

:: 只在 WRITE (major=4) 时中断
0: kd> bp DiskFilter!FilterDispatch "r t0 = poi(@rcx+0x98); .if (by(@$t0) == 4) { .printf \"WRITE IRP!\\n\" } .else { gc }"

:: 或者更简单：直接在写路径设断点
0: kd> bp DiskFilter!FilterDispatch ".if (by(poi(@rcx+0x60)+0xb8) == 4) {} .else {gc}"

:: 命中 WRITE IRP:
Breakpoint 0 hit
DiskFilter!FilterDispatch:
0: kd> !irp @rcx
Irp is active with 3 stacks 2 is current (= 0x2)
 Stack 1:  DeviceObject=ffff9c8a11111111  volmgr!VolMgrDispatch
 Stack 2:  DeviceObject=ffff9c8a22222222  DiskFilter!FilterDispatch  ← 当前
 Stack 3:  DeviceObject=ffff9c8a33333333  disk!DiskReadWrite

:: 查看 IRP 详情
0: kd> dt nt!_IRP @rcx IoStatus MdlAddress CurrentLocation
   +0x030 IoStatus : _IO_STATUS_BLOCK
   +0x030   Status : 0n0
   +0x038   Information : 0
   +0x008 MdlAddress : 0xffff9c8a`99aabbcc _MDL
   +0x064 CurrentLocation : 2 ''

:: 实验：修改返回状态（模拟拒绝写入）
0: kd> ed @rcx+0x30 0xC0000022
:: STATUS_ACCESS_DENIED = 0xC0000022

:: 在下层也设断点观察传递
0: kd> bp disk!DiskReadWrite
0: kd> g
:: 先命中 DiskFilter，然后命中 disk!DiskReadWrite
:: 观察 CurrentLocation 从 2 变为 3
```

**验证手段：**
- [ ] 条件断点只在 WRITE 操作时中断，READ 操作自动继续
- [ ] 修改 IoStatus 后用户态写操作返回 ERROR_ACCESS_DENIED
- [ ] 能识别 `!irp` 输出中的多层栈帧和当前处理位置

**可视化工具：**
- WinDbg Preview（多窗口：反汇编 + 内存 + IRP 结构）
- WinDbg 命令别名脚本（.scriptload 加载常用调试命令集）

---

### 第 21 周验收标准

| 验收项 | 标准 |
|--------|------|
| IRP 理解 | 能完整解释 IRP 从分配到完成的生命周期 |
| I/O 方法 | 能实现 Buffered 和 Direct 两种方式并解释区别 |
| 过滤驱动 | 磁盘过滤驱动能打印所有 IRP 类型，卸载无蓝屏 |
| 调试能力 | 能在设备栈中设条件断点，修改 IRP 观察效果 |
| 设备栈 | 能用 `!devstack` 分析任意设备的层次结构 |

---

## 第 22 周：内核对象模型（Day 129-134）

---

### Day 129：EPROCESS 结构深入

**知识范围：**
- EPROCESS 是进程的内核表示，每个进程一个，大小约 0x800+ 字节（版本相关）
- 关键字段：UniqueProcessId(PID)、ActiveProcessLinks(链表)、Token(安全令牌)、Peb(用户态环境)
- KPROCESS 嵌入：EPROCESS 开头是 KPROCESS（调度相关：线程列表、优先级、目录表基址）
- Token 字段：_EX_FAST_REF 编码（低 4 位是引用计数，需掩码 &~0xF）
- ActiveProcessLinks：双向链表，连接所有进程，PsInitialSystemProcess 是链表头
- 版本差异：Win10 不同 build 的 EPROCESS 偏移不同，必须用 `dt` 动态获取

**学习目标：**
1. 用 `dt nt!_EPROCESS` 掌握至少 10 个关键字段的偏移和含义
2. 能从 EPROCESS 提取 PID、进程名、Token、Peb、父进程
3. 理解 ActiveProcessLinks 双向链表如何连接所有进程

**任务：**
1. 执行 `dt nt!_EPROCESS` 查看完整结构（约 200+ 字段），标记关键字段
2. 找到 System 进程（PID=4）的 EPROCESS，查看其所有字段
3. 从 EPROCESS.Token 提取安全令牌地址（注意 EX_FAST_REF 编码）
4. 查看 EPROCESS.Peb，用 `!peb` 扩展命令查看进程环境块
5. 通过 ActiveProcessLinks 手动遍历到下一个进程，验证链表结构
6. 对比 Win10 21H2 和 22H2 的 EPROCESS 偏移差异

**Demo：**
```
===== EPROCESS 深入分析 =====

:: 查看结构定义（关键字段）
0: kd> dt nt!_EPROCESS
   +0x000 Pcb              : _KPROCESS
   +0x2e0 CreateTime       : _LARGE_INTEGER
   +0x2f0 RundownProtect   : _EX_RUNDOWN_REF
   +0x2f8 UniqueProcessId  : Ptr64 Void         ← PID
   +0x300 ActiveProcessLinks : _LIST_ENTRY      ← 进程链表
   +0x358 Flags2           : Uint4B
   +0x4b8 Token            : _EX_FAST_REF       ← 安全令牌
   +0x550 ImageFileName    : [15] UChar         ← 进程名
   +0x560 PriorityClass    : UChar
   +0x568 ActiveThreads    : Uint4B
   +0x578 Peb              : Ptr64 _PEB         ← 用户态 PEB

:: 查看 System 进程
0: kd> !process 0 0 System
PROCESS ffff9c8a10001080
    SessionId: none  Cid: 0004    Peb: 00000000  ParentCid: 0000
    Image: System

0: kd> dt nt!_EPROCESS ffff9c8a10001080 UniqueProcessId ImageFileName Token Peb ActiveProcessLinks
   +0x2f8 UniqueProcessId  : 0x00000000`00000004 Void
   +0x550 ImageFileName    : [15]  "System"
   +0x4b8 Token            : _EX_FAST_REF
   +0x578 Peb              : (null)              ← System 进程无 PEB
   +0x300 ActiveProcessLinks : _LIST_ENTRY [ 0xffff9c8a`10001380 - 0xffff9c8a`10001380 ]

:: 提取 Token（EX_FAST_REF: 低4位是引用计数）
0: kd> dt nt!_EX_FAST_REF ffff9c8a10001080+0x4b8
   +0x000 Object           : 0xffff9c8a`10099061 Void
   +0x000 RefCnt           : 0y0001
:: 实际 Token 地址 = 0xffff9c8a10099060 (去掉低4位)
0: kd> !token 0xffff9c8a10099060

:: 遍历链表：从 Flink 找下一个进程
0: kd> dt nt!_LIST_ENTRY ffff9c8a10001080+0x300
   +0x000 Flink            : 0xffff9c8a`10002380 _LIST_ENTRY
   +0x008 Blink            : 0xffff9c8a`10002380 _LIST_ENTRY
:: 下一个 EPROCESS = Flink - 0x300
0: kd> dt nt!_EPROCESS (0xffff9c8a10002380-0x300) ImageFileName UniqueProcessId
   +0x550 ImageFileName    : [15]  "Registry"
   +0x2f8 UniqueProcessId  : 0x00000000`00000068 Void
```

**验证手段：**
- [ ] 能手动从 ActiveProcessLinks.Flink 计算下一个进程的 EPROCESS 地址
- [ ] 能正确解码 EX_FAST_REF 获取 Token 真实地址
- [ ] 能说出 EPROCESS 中至少 8 个关键字段的偏移（当前系统版本）

**可视化工具：**
- WinDbg Preview（`dt` 结构体浏览器 + 链表跟踪）
- 手绘 EPROCESS 内存布局图（标注关键字段偏移）

---

### Day 130：ETHREAD 结构

**知识范围：**
- ETHREAD 是线程的内核表示，嵌入 KTHREAD（调度相关）
- 关键字段：Cid（CLIENT_ID: UniqueProcess + UniqueThread）、Teb、StartAddress
- KTHREAD 字段：State（Ready/Running/Waiting）、Priority、StackBase/StackLimit
- 线程与进程关系：EPROCESS.ThreadListHead → ETHREAD.ThreadListEntry
- Teb（Thread Environment Block）：用户态线程环境，包含 TLS、PEB 指针
- !thread 扩展命令：显示线程摘要（Cid、Teb、Win32Thread、状态）

**学习目标：**
1. 用 `dt nt!_ETHREAD` 掌握线程结构关键字段
2. 能从 EPROCESS 遍历其所有线程（ThreadListHead）
3. 理解线程状态（Initialized/Ready/Running/Waiting/Terminated）

**任务：**
1. 执行 `dt nt!_ETHREAD` 和 `dt nt!_KTHREAD` 查看结构定义
2. 用 `!process <addr> 7` 查看某进程的所有线程
3. 选择一个线程，`dt nt!_ETHREAD <addr>` 查看 Cid、StartAddress、Teb
4. 用 `!thread <addr>` 查看线程摘要信息
5. 从 EPROCESS.ThreadListHead 手动遍历线程链表
6. 查看线程的栈：StackBase（高地址）和 StackLimit（低地址）

**Demo：**
```
===== ETHREAD 分析 =====

:: 查看结构
0: kd> dt nt!_ETHREAD
   +0x000 Tcb              : _KTHREAD           ← 嵌入的 KTHREAD
   +0x480 CreateTime       : _LARGE_INTEGER
   +0x490 ExitTime         : _LARGE_INTEGER
   +0x498 ExitStatus       : Int4B
   +0x4a0 ThreadListEntry  : _LIST_ENTRY        ← 进程线程链表
   +0x4b8 Cid              : _CLIENT_ID         ← PID + TID
   +0x4c8 ApcState         : _KAPC_STATE
   +0x520 StartAddress     : Ptr64 Void         ← 线程入口

0: kd> dt nt!_KTHREAD
   +0x000 Header           : _DISPATCHER_HEADER
   +0x058 State            : UChar              ← 线程状态
   +0x05c WaitReason       : UChar
   +0x060 Priority         : Char
   +0x078 StackBase        : Ptr64 Void         ← 栈顶（高地址）
   +0x080 StackLimit       : Ptr64 Void         ← 栈底（低地址）
   +0x090 InitialStack     : Ptr64 Void

:: 查看 explorer.exe 的线程
0: kd> !process ffff9c8a1a2b3c40 7
PROCESS ffff9c8a1a2b3c40
    Image: explorer.exe
    THREAD ffff9c8a11223340  Cid 0004.0d48  Teb: 000000a345678000
    THREAD ffff9c8a11224450  Cid 0004.0d4c  Teb: 000000a345679000
    THREAD ffff9c8a11225560  Cid 0004.0d50  Teb: 000000a34567a000

:: 查看单个线程详情
0: kd> dt nt!_ETHREAD ffff9c8a11223340 Cid StartAddress Tcb.State
   +0x4b8 Cid : _CLIENT_ID
   +0x4b8   UniqueProcess : 0x00000000`00000d48
   +0x4c0   UniqueThread  : 0x00000000`00000d48
   +0x520 StartAddress : 0x00007ff8`12345678  kernel32!BaseThreadInitThunk
   +0x000 Tcb  : _KTHREAD
   +0x058   State : 5 ''  ← Waiting

:: 线程状态枚举:
:: 0=Initialized, 1=Ready, 2=Running, 3=Standby
:: 4=Terminated, 5=Waiting, 6=Transition, 7=DeferredReady
```

**验证手段：**
- [ ] 能从 EPROCESS 遍历所有线程并打印 TID
- [ ] 能解释 KTHREAD.State 各数值含义
- [ ] 能指出 StackBase > StackLimit（栈向低地址增长）

**可视化工具：**
- WinDbg Preview（`!process 7` + `dt nt!_ETHREAD`）
- Process Hacker（Threads 标签页对比验证）

---

### Day 131：HANDLE_TABLE 句柄表

**知识范围：**
- 句柄表：每个进程一个，将用户态句柄值映射到内核对象指针
- HANDLE_TABLE 结构：TableCode（编码的表地址 + 层级）、QuotaProcess
- 句柄→对象解析：句柄值 / 4 = 索引，查表得到 OBJECT_HEADER 指针
- 三级表结构：Level 0（直接）、Level 1（一级间接）、Level 2（二级间接）
- !handle 扩展命令：查看进程的所有句柄及对应对象
- 句柄继承：CreateProcess 时 bInheritHandles 参数，DuplicateHandle API

**学习目标：**
1. 理解句柄表的多级结构和句柄→对象的解析过程
2. 能用 `!handle` 查看任意进程的所有句柄
3. 能从 HANDLE_TABLE.TableCode 手动解析出对象指针

**任务：**
1. 用 `dt nt!_HANDLE_TABLE` 查看结构定义
2. 找到 explorer.exe 的 EPROCESS，获取其 ObjectTable 字段
3. 用 `!handle 0 f explorer` 列出 explorer 的所有句柄
4. 选择一个文件句柄，用 `!handle <value> f` 查看对应对象
5. 手动解析：TableCode & ~3 得到表地址，句柄/4 得到索引
6. 理解句柄表的锁机制（HANDLE_TABLE 中的 SpinLock）

**Demo：**
```
===== 句柄表分析 =====

:: 查看 HANDLE_TABLE 结构
0: kd> dt nt!_HANDLE_TABLE
   +0x000 NextHandleNeedingPool : Uint4B
   +0x008 TableCode        : Uint8B         ← 编码的表地址
   +0x010 QuotaProcess     : Ptr64 _EPROCESS
   +0x018 HandleTableList  : _LIST_ENTRY
   +0x028 UniqueProcessId  : Ptr64 Void
   +0x030 Flags            : Uint4B
   +0x038 HandleContentionEvent : _EX_PUSH_LOCK
   +0x040 HandleTableLock  : _EX_PUSH_LOCK

:: 获取 explorer 的句柄表
0: kd> dt nt!_EPROCESS ffff9c8a1a2b3c40 ObjectTable
   +0x570 ObjectTable : 0xffff8b0e`56780000 _HANDLE_TABLE

0: kd> dt nt!_HANDLE_TABLE 0xffff8b0e56780000
   +0x008 TableCode : 0xffff8b0e`56790001  ← 低2位=1表示Level1

:: 列出所有句柄
0: kd> !handle 0 f explorer
Searching for Process with Cid == d48
PROCESS ffff9c8a1a2b3c40
    Image: explorer.exe

Handle table at 0xffff8b0e56780000 with 890 Entries in use
0004: Object: ffff9c8a10001080  GrantedAccess: 00100000
    Entry: ffff8b0e56790010
    Object: ffff9c8a10001080  Type: (ffff9c8a11112233) Process
    ObjectHeader: ffff9c8a10001050

0008: Object: ffff9c8a44556677  GrantedAccess: 0012019f
    Entry: ffff8b0e56790020
    Object: ffff9c8a44556677  Type: (ffff9c8a11112244) File
    ObjectHeader: ffff9c8a44556647
    Name: \Device\HarddiskVolume1\Windows\explorer.exe

:: 手动解析句柄 0x0008:
:: 索引 = 0x0008 / 4 = 2
:: 表项地址 = TableBase + 2 * sizeof(HANDLE_TABLE_ENTRY)
:: HANDLE_TABLE_ENTRY 包含 Object 指针（编码后）
```

**验证手段：**
- [ ] `!handle` 能列出进程句柄，包含对象类型和名称
- [ ] 能解释 TableCode 低 2 位的含义（表层级）
- [ ] 能说出句柄值 0x4 对应索引 1 的计算过程

**可视化工具：**
- WinDbg Preview（`!handle` + `dt nt!_HANDLE_TABLE`）
- Process Hacker → Handles 标签页（图形化对比）

---

### Day 132：OBJECT_HEADER 对象头

**知识范围：**
- OBJECT_HEADER：每个内核对象前的 0x30 字节头部，包含类型、安全描述符、引用计数
- TypeIndex：索引到 ObTypeIndexTable，对应对象类型（Process/Thread/File/Event...）
- SecurityDescriptor：安全描述符指针（DACL/SACL），控制访问权限
- Body：OBJECT_HEADER 之后就是对象本体（EPROCESS/ETHREAD/FILE_OBJECT...）
- 地址关系：ObjectBody - 0x30 = OBJECT_HEADER（固定偏移）
- !object 扩展命令：查看对象头信息（类型、句柄数、引用数）

**学习目标：**
1. 理解 OBJECT_HEADER 的结构和每个字段的作用
2. 能从对象本体地址反推 OBJECT_HEADER，获取类型和安全信息
3. 理解 ObTypeIndexTable 和 TypeIndex 的映射关系

**任务：**
1. 用 `dt nt!_OBJECT_HEADER` 查看结构定义
2. 从已知 EPROCESS 地址计算 OBJECT_HEADER（减去 0x30）
3. 用 `!object <OBJECT_HEADER地址>` 查看对象信息
4. 查看 ObTypeIndexTable：`dt nt!ObTypeIndexTable`，找到 Process 类型的索引
5. 查看 SecurityDescriptor，理解谁有权访问该对象
6. 对比 Process/File/Event 三种对象的 OBJECT_HEADER

**Demo：**
```
===== OBJECT_HEADER 分析 =====

:: 结构定义
0: kd> dt nt!_OBJECT_HEADER
   +0x000 PointerCount     : Int8B           ← 引用计数
   +0x008 HandleCount      : Int8B           ← 句柄计数
   +0x010 Lock             : _EX_PUSH_LOCK
   +0x018 TypeIndex        : UChar           ← 对象类型索引
   +0x019 TraceFlags       : UChar
   +0x01a InfoMask         : UChar           ← 可选头标志
   +0x01b Flags            : UChar
   +0x020 ObjectCreateInfo : Ptr64 _OBJECT_CREATE_INFORMATION
   +0x028 SecurityDescriptor : Ptr64 Void    ← 安全描述符
   +0x030 Body             : _QUAD           ← 对象本体开始

:: 从 EPROCESS 计算 OBJECT_HEADER
:: EPROCESS 地址 = ffff9c8a1a2b3c40
:: OBJECT_HEADER = ffff9c8a1a2b3c40 - 0x30 = ffff9c8a1a2b3c10

0: kd> !object ffff9c8a1a2b3c10
Object: ffff9c8a1a2b3c40  Type: (ffff9c8a11112233) Process
ObjectHeader: ffff9c8a1a2b3c10
HandleCount: 3  PointerCount: 12
Directory Object: 0000000000000000

:: 查看类型表
0: kd> dt nt!ObTypeIndexTable
   [0] = (null)
   [1] = (null)
   [2] = 0xffff9c8a`11112233 _OBJECT_TYPE  "Process"
   [3] = 0xffff9c8a`11112244 _OBJECT_TYPE  "Thread"
   [4] = 0xffff9c8a`11112255 _OBJECT_TYPE  "File"
   [5] = 0xffff9c8a`11112266 _OBJECT_TYPE  "Event"
   ...

:: 查看对象类型详情
0: kd> dt nt!_OBJECT_TYPE 0xffff9c8a11112233
   +0x000 TypeList         : _LIST_ENTRY
   +0x010 Name             : _UNICODE_STRING "Process"
   +0x020 DefaultObject    : (null)
   +0x028 Index            : 0x2 ''
   +0x02c TotalNumberOfObjects : 0x4a
   +0x030 TotalNumberOfHandles : 0x1a2

:: 查看安全描述符
0: kd> !sd poi(ffff9c8a1a2b3c10+0x28)
```

**验证手段：**
- [ ] 能从任意对象地址正确计算 OBJECT_HEADER（-0x30）
- [ ] `!object` 输出中 Type 字段与实际对象类型一致
- [ ] 能解释 TypeIndex 到 ObTypeIndexTable 的映射

**可视化工具：**
- WinDbg Preview（`!object` + `dt nt!_OBJECT_HEADER`）
- 手绘对象内存布局：[OBJECT_HEADER 0x30] [Object Body ...]

---

### Day 133：进程枚举（ActiveProcessLinks 遍历）

**知识范围：**
- PsInitialSystemProcess：全局变量，指向 System 进程（PID=4）的 EPROCESS
- ActiveProcessLinks：EPROCESS 中的 LIST_ENTRY，所有进程通过此字段形成双向循环链表
- 遍历算法：从 PsInitialSystemProcess 开始，沿 Flink 走，直到回到起点
- CONTAINING_RECORD 宏：从链表成员地址反推结构体首地址
- 隐藏进程检测：DKOM（Direct Kernel Object Manipulation）摘链 → 对比 PsGetNextProcess
- 安全考虑：遍历时需要处理进程退出（RundownProtect / ObReferenceObject）

**学习目标：**
1. 理解 ActiveProcessLinks 双向循环链表的结构
2. 能手动在 WinDbg 中遍历完整进程链表
3. 理解 DKOM 隐藏进程的原理（摘链）和检测方法

**任务：**
1. 在 WinDbg 中找到 PsInitialSystemProcess 的值：`x nt!PsInitialSystemProcess`
2. 从 System 进程开始，沿 ActiveProcessLinks.Flink 遍历 5 个进程
3. 用 CONTAINING_RECORD 逻辑（Flink - Offset）计算每个 EPROCESS 地址
4. 验证遍历结果与 `!process 0 0` 输出一致
5. 理解如果某进程被摘链（Flink/Blink 被修改），遍历会跳过它
6. 了解 PsGetNextProcess 等安全遍历 API（处理并发）

**Demo：**
```
===== 手动遍历进程链表 =====

:: 找到链表起点
0: kd> x nt!PsInitialSystemProcess
fffff802`4b000000 nt!PsInitialSystemProcess = 0xffff9c8a`10001080

:: System 进程 EPROCESS = 0xffff9c8a10001080
:: ActiveProcessLinks 偏移 = 0x300 (用 dt 确认)
0: kd> dt nt!_EPROCESS ffff9c8a10001080 ActiveProcessLinks
   +0x300 ActiveProcessLinks : _LIST_ENTRY [ 0xffff9c8a`10002380 - 0xffff9c8a`10002380 ]

:: 第1个进程: Flink=0xffff9c8a10002380
:: EPROCESS = 0xffff9c8a10002380 - 0x300 = 0xffff9c8a10002080
0: kd> dt nt!_EPROCESS 0xffff9c8a10002080 ImageFileName UniqueProcessId
   +0x550 ImageFileName    : [15]  "Registry"
   +0x2f8 UniqueProcessId  : 0x00000000`00000068 Void

:: 继续: 查看 Registry 的 Flink
0: kd> dt nt!_LIST_ENTRY 0xffff9c8a10002080+0x300
   +0x000 Flink : 0xffff9c8a`10003380
:: EPROCESS = 0xffff9c8a10003380 - 0x300 = 0xffff9c8a10003080
0: kd> dt nt!_EPROCESS 0xffff9c8a10003080 ImageFileName UniqueProcessId
   +0x550 ImageFileName    : [15]  "smss.exe"
   +0x2f8 UniqueProcessId  : 0x00000000`00000148 Void

:: 对比验证
0: kd> !process 0 0
:: 输出顺序应与手动遍历一致

:: 批量遍历脚本
0: kd> .foreach (proc {!process 0 0}) { dt nt!_EPROCESS ${proc} ImageFileName UniqueProcessId }
```

```c
// ===== 内核遍历代码（伪代码）=====
VOID EnumerateProcesses(VOID)
{
    PEPROCESS systemProc = PsInitialSystemProcess;
    PLIST_ENTRY head = &systemProc->ActiveProcessLinks;
    PLIST_ENTRY entry = head->Flink;

    while (entry != head) {
        PEPROCESS proc = CONTAINING_RECORD(entry, EPROCESS, ActiveProcessLinks);
        DbgPrint("PID=%lu Name=%s\n",
                 (ULONG)(ULONG_PTR)proc->UniqueProcessId,
                 proc->ImageFileName);
        entry = entry->Flink;
    }
}
```

**验证手段：**
- [ ] 手动遍历结果与 `!process 0 0` 输出完全一致
- [ ] 能正确计算 CONTAINING_RECORD（Flink - 偏移 = EPROCESS）
- [ ] 能解释 DKOM 摘链如何隐藏进程（修改前后进程的 Flink/Blink）

**可视化工具：**
- WinDbg Preview（链表遍历 + `!process` 对比）
- draw.io（双向循环链表图：标注 Flink/Blink 方向）

---

### Day 134：驱动实战 — 内核进程管理器

**知识范围：**
- 综合驱动开发：结合设备对象 + IOCTL + 进程遍历
- PsInitialSystemProcess 导出：内核全局变量，驱动中直接 extern 使用
- CONTAINING_RECORD 宏：`#define CONTAINING_RECORD(address, type, field) ((type *)((PCHAR)(address) - (ULONG_PTR)(&((type *)0)->field)))`
- 用户态接口：DeviceIoControl 返回进程列表（PID + Name 数组）
- 缓冲区管理：内核分配 NonPagedPool，拷贝进程信息，用户态读取
- 并发安全：遍历时进程可能退出，需要 try/except 或引用计数保护

**学习目标：**
1. 编写完整驱动：通过 IOCTL 返回系统所有进程的 PID 和名称
2. 用户态程序显示进程列表（类似简化版 Task Manager）
3. 处理遍历中的异常情况（进程退出、内存无效）

**任务：**
1. 定义共享结构：PROCESS_INFO { ULONG Pid; CHAR Name[16]; }
2. 定义 IOCTL_PROCESS_LIST，内核遍历 ActiveProcessLinks 填充数组
3. 用户态程序：DeviceIoControl 获取列表，循环打印 PID + Name
4. 添加异常保护：__try/__except 包裹链表遍历
5. 与 Task Manager / Process Hacker 对比，验证列表完整性
6. 在 WinDbg 中调试驱动，观察遍历过程

**Demo：**
```c
// ===== Common.h =====
#pragma once
#include <winioctl.h>

typedef struct _PROCESS_INFO {
    ULONG Pid;
    CHAR  Name[16];
} PROCESS_INFO, *PPROCESS_INFO;

#define IOCTL_PROC_LIST \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x810, METHOD_BUFFERED, FILE_ANY_ACCESS)

#define MAX_PROCESSES 512
```

```c
// ===== ProcEnumDriver.c =====
#include <ntddk.h>
#include "Common.h"

#define DEVICE_NAME  L"\\Device\\ProcEnum"
#define SYMLINK_NAME L"\\DosDevices\\ProcEnum"
PDEVICE_OBJECT g_DeviceObject = NULL;

// 获取 ActiveProcessLinks 偏移（版本相关，实际应动态获取）
// Win10 22H2: 0x448 (用 dt nt!_EPROCESS ActiveProcessLinks 确认)
#define EPROCESS_ACTIVEPROCESSLINKS_OFFSET 0x448
#define EPROCESS_UNIQUEPROCESSID_OFFSET    0x440
#define EPROCESS_IMAGEFILENAME_OFFSET      0x5A8

NTSTATUS GetProcessList(PIRP Irp, ULONG OutLen, PULONG Info)
{
    if (OutLen < sizeof(ULONG)) {
        return STATUS_BUFFER_TOO_SMALL;
    }

    PPROCESS_INFO buffer = (PPROCESS_INFO)Irp->AssociatedIrp.SystemBuffer;
    ULONG maxCount = (OutLen - sizeof(ULONG)) / sizeof(PROCESS_INFO);
    ULONG count = 0;

    PEPROCESS sysProc = PsInitialSystemProcess;
    PLIST_ENTRY head = (PLIST_ENTRY)((PUCHAR)sysProc + EPROCESS_ACTIVEPROCESSLINKS_OFFSET);
    PLIST_ENTRY entry = head->Flink;

    __try {
        while (entry != head && count < maxCount) {
            PEPROCESS proc = (PEPROCESS)((PUCHAR)entry - EPROCESS_ACTIVEPROCESSLINKS_OFFSET);

            buffer[count].Pid = (ULONG)(ULONG_PTR)*(PVOID*)((PUCHAR)proc + EPROCESS_UNIQUEPROCESSID_OFFSET);
            RtlCopyMemory(buffer[count].Name,
                         (PUCHAR)proc + EPROCESS_IMAGEFILENAME_OFFSET, 15);
            buffer[count].Name[15] = '\0';
            count++;

            entry = entry->Flink;
        }
    } __except (EXCEPTION_EXECUTE_HANDLER) {
        DbgPrint("[ProcEnum] Exception during enumeration\n");
    }

    // 第一个 ULONG 是进程数量
    *(PULONG)Irp->AssociatedIrp.SystemBuffer = count;
    // 实际数据从第二个 ULONG 开始（需要调整 buffer 指针）
    *Info = sizeof(ULONG) + count * sizeof(PROCESS_INFO);

    DbgPrint("[ProcEnum] Enumerated %lu processes\n", count);
    return STATUS_SUCCESS;
}

NTSTATUS DispatchControl(PDEVICE_OBJECT DevObj, PIRP Irp)
{
    NTSTATUS status;
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = stack->Parameters.DeviceIoControl.IoControlCode;
    ULONG info = 0;
    UNREFERENCED_PARAMETER(DevObj);

    switch (ioctl) {
    case IOCTL_PROC_LIST:
        status = GetProcessList(Irp,
            stack->Parameters.DeviceIoControl.OutputBufferLength, &info);
        break;
    default:
        status = STATUS_INVALID_DEVICE_REQUEST;
    }

    Irp->IoStatus.Status = status;
    Irp->IoStatus.Information = info;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return status;
}
// ... DriverEntry / Unload 同前 ...
```

```c
// ===== UserModeProcList.c =====
#include <windows.h>
#include <stdio.h>
#include "Common.h"

int main()
{
    HANDLE h = CreateFileA("\\\\.\\ProcEnum", GENERIC_ALL, 0, NULL,
                           OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        printf("Open failed: %lu\n", GetLastError());
        return 1;
    }

    ULONG bufSize = sizeof(ULONG) + MAX_PROCESSES * sizeof(PROCESS_INFO);
    PUCHAR buffer = (PUCHAR)malloc(bufSize);
    DWORD returned;

    if (DeviceIoControl(h, IOCTL_PROC_LIST, NULL, 0,
                        buffer, bufSize, &returned, NULL)) {
        ULONG count = *(PULONG)buffer;
        PPROCESS_INFO procs = (PPROCESS_INFO)(buffer + sizeof(ULONG));

        printf("=== Kernel Process List (%lu processes) ===\n", count);
        for (ULONG i = 0; i < count; i++) {
            printf("  PID %6lu  %s\n", procs[i].Pid, procs[i].Name);
        }
    } else {
        printf("IOCTL failed: %lu\n", GetLastError());
    }

    free(buffer);
    CloseHandle(h);
    return 0;
}
```

**验证手段：**
- [ ] 用户态程序打印的进程列表包含 System、smss.exe、csrss.exe、explorer.exe
- [ ] 与 Task Manager 对比，进程数量一致（±2 个，因为枚举时刻不同）
- [ ] 驱动卸载后无蓝屏，资源正确释放

**可视化工具：**
- WinDbg Preview（调试遍历过程）
- Process Hacker（对比验证进程列表完整性）

---

### 第 22 周验收标准

| 验收项 | 标准 |
|--------|------|
| EPROCESS | 能说出 10 个关键字段偏移，手动遍历进程链表 |
| ETHREAD | 能从进程遍历线程，解释线程状态 |
| 句柄表 | 能用 `!handle` 分析句柄→对象映射 |
| OBJECT_HEADER | 能从对象地址反推对象头，获取类型信息 |
| 驱动实战 | 进程枚举驱动工作正常，用户态显示完整列表 |

---

## 第 23 周：回调机制（Day 135-140）

---

### Day 135：PsSetCreateProcessNotifyRoutine

**知识范围：**
- 进程创建/退出通知：PsSetCreateProcessNotifyRoutine 注册回调
- 回调签名：`VOID Callback(HANDLE ParentId, HANDLE ProcessId, BOOLEAN Create)`
- Create=TRUE：进程创建（在初始线程运行前）；Create=FALSE：进程退出
- 注册限制：最多 64 个回调（PspNotifyEnable 限制）
- Ex 版本：PsSetCreateProcessNotifyRoutineEx 提供更多信息（PSCREATEPROCESS_NOTIFY_INFORMATION）
- 应用场景：安全软件监控进程创建、反作弊检测可疑进程

**学习目标：**
1. 编写驱动注册进程创建/退出回调，打印所有进程事件
2. 理解回调的调用时机（进程创建早期 vs 退出时）
3. 正确注销回调（PsRemoveCreateProcessNotifyRoutine），卸载时必须执行

**任务：**
1. 编写驱动：DriverEntry 中注册 PsSetCreateProcessNotifyRoutine
2. 回调中打印：ParentPID、ChildPID、Create/Exit、进程名
3. 加载驱动后在 Target VM 中启动/关闭多个程序
4. 观察 WinDbg 输出，验证所有进程事件都被捕获
5. 卸载驱动前注销回调，验证无蓝屏
6. 对比 PsSetCreateProcessNotifyRoutineEx 的额外信息

**Demo：**
```c
// ===== ProcessNotify.c =====
#include <ntddk.h>

// 进程创建/退出回调
VOID ProcessNotifyCallback(
    _In_ HANDLE ParentId,
    _In_ HANDLE ProcessId,
    _In_ BOOLEAN Create
)
{
    if (Create) {
        PEPROCESS process = NULL;
        if (NT_SUCCESS(PsLookupProcessByProcessId(ProcessId, &process))) {
            DbgPrint("[ProcNotify] CREATE: PID=%lu, ParentPID=%lu, Name=%s\n",
                     (ULONG)(ULONG_PTR)ProcessId,
                     (ULONG)(ULONG_PTR)ParentId,
                     PsGetProcessImageFileName(process));
            ObDereferenceObject(process);
        }
    } else {
        DbgPrint("[ProcNotify] EXIT:   PID=%lu, ParentPID=%lu\n",
                 (ULONG)(ULONG_PTR)ProcessId,
                 (ULONG)(ULONG_PTR)ParentId);
    }
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    // 必须注销回调！
    PsRemoveCreateProcessNotifyRoutine(ProcessNotifyCallback);
    DbgPrint("[ProcNotify] Callback removed, driver unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    status = PsSetCreateProcessNotifyRoutine(ProcessNotifyCallback, FALSE);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ProcNotify] Register failed: 0x%08X\n", status);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[ProcNotify] Process notify callback registered.\n");
    return STATUS_SUCCESS;
}
```

```
===== 预期 WinDbg 输出 =====
[ProcNotify] Process notify callback registered.
[ProcNotify] CREATE: PID=6789, ParentPID=3408, Name=notepad.exe
[ProcNotify] CREATE: PID=6790, ParentPID=6789, Name=conhost.exe
[ProcNotify] EXIT:   PID=6790, ParentPID=6789
[ProcNotify] EXIT:   PID=6789, ParentPID=3408
[ProcNotify] Callback removed, driver unloaded.
```

**验证手段：**
- [ ] 启动 notepad.exe 时 WinDbg 打印 CREATE 事件，关闭时打印 EXIT
- [ ] ParentPID 正确（notepad 的父进程是 explorer）
- [ ] 卸载驱动后不再有回调打印，系统稳定

**可视化工具：**
- WinDbg Preview（Output 窗口实时观察进程事件）
- Process Monitor（对比：ProcMon 的 Process Create 事件与驱动回调一致）

---

### Day 136：PsSetCreateThreadNotifyRoutine

**知识范围：**
- 线程创建/退出通知：PsSetCreateThreadNotifyRoutine 注册回调
- 回调签名：`VOID Callback(HANDLE ProcessId, HANDLE ThreadId, BOOLEAN Create)`
- 调用时机：线程创建后初始线程体运行前（Create=TRUE），线程退出时（Create=FALSE）
- 与进程回调的区别：线程回调在目标进程上下文中执行
- 应用：监控远程线程注入（CreateRemoteThread）、DLL 注入检测
- Non-Alertable 版本：PsSetCreateThreadNotifyRoutineEx（可在 APC 中运行）

**学习目标：**
1. 注册线程创建/退出回调，监控所有线程活动
2. 能识别远程线程注入（线程所属进程 ≠ 创建者进程）
3. 理解线程回调与进程回调的调用上下文差异

**任务：**
1. 编写驱动注册 PsSetCreateThreadNotifyRoutine
2. 回调中打印：ProcessId、ThreadId、Create/Exit
3. 额外获取线程 StartAddress（PsLookupThreadByThreadId → ETHREAD.StartAddress）
4. 测试：正常启动程序 + 用 CreateRemoteThread 注入，对比输出
5. 卸载时注销回调
6. 在 WinDbg 中验证回调的 IRQL 和调用栈

**Demo：**
```c
// ===== ThreadNotify.c =====
#include <ntddk.h>

VOID ThreadNotifyCallback(
    _In_ HANDLE ProcessId,
    _In_ HANDLE ThreadId,
    _In_ BOOLEAN Create
)
{
    if (Create) {
        PETHREAD thread = NULL;
        if (NT_SUCCESS(PsLookupThreadByThreadId(ThreadId, &thread))) {
            // 获取线程入口地址
            PVOID startAddr = PsGetThreadStartAddress(thread);

            // 获取所属进程名
            PEPROCESS process = NULL;
            PsLookupProcessByProcessId(ProcessId, &process);

            DbgPrint("[ThreadNotify] CREATE: PID=%lu, TID=%lu, Start=%p, Proc=%s\n",
                     (ULONG)(ULONG_PTR)ProcessId,
                     (ULONG)(ULONG_PTR)ThreadId,
                     startAddr,
                     process ? PsGetProcessImageFileName(process) : "?");

            if (process) ObDereferenceObject(process);
            ObDereferenceObject(thread);
        }
    } else {
        DbgPrint("[ThreadNotify] EXIT:   PID=%lu, TID=%lu\n",
                 (ULONG)(ULONG_PTR)ProcessId,
                 (ULONG)(ULONG_PTR)ThreadId);
    }
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    PsRemoveCreateThreadNotifyRoutine(ThreadNotifyCallback);
    DbgPrint("[ThreadNotify] Unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    status = PsSetCreateThreadNotifyRoutine(ThreadNotifyCallback);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ThreadNotify] Register failed: 0x%08X\n", status);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[ThreadNotify] Thread notify registered.\n");
    return STATUS_SUCCESS;
}
```

```
===== 预期输出 =====
[ThreadNotify] CREATE: PID=3408, TID=6800, Start=0x7ff812345678, Proc=explorer.exe
[ThreadNotify] CREATE: PID=6789, TID=6804, Start=0x7ff80abc1234, Proc=notepad.exe
[ThreadNotify] EXIT:   PID=6789, TID=6804

===== 远程线程注入检测 =====
:: 正常线程: StartAddress 在 ntdll/kernel32 范围内
:: 注入线程: StartAddress 可能在未知 DLL 或 shellcode 区域
:: 检测逻辑: 如果 StartAddress 不在任何已加载模块范围内 → 可疑
```

**验证手段：**
- [ ] 启动程序时能看到线程 CREATE 事件，包含正确的 StartAddress
- [ ] 能区分正常线程（StartAddress 在已知模块）和可疑线程
- [ ] 卸载后无回调打印，系统稳定

**可视化工具：**
- WinDbg Preview（Output 窗口 + `lm` 对比 StartAddress 所属模块）
- Process Hacker → Threads 标签页（对比线程入口地址）

---

### Day 137：PsSetLoadImageNotifyRoutine

**知识范围：**
- 映像加载通知：PsSetLoadImageNotifyRoutine 在 DLL/驱动/EXE 映射到内存时触发
- 回调签名：`VOID Callback(PUNICODE_STRING FullImageName, HANDLE ProcessId, PIMAGE_INFO ImageInfo)`
- IMAGE_INFO 结构：ImageBase（加载基址）、ImageSize、ImageSelector、ImageAddressingMode
- 区分类型：ImageInfo->SystemModeImage（1=驱动，0=用户态DLL/EXE）
- 应用：检测 DLL 注入（未知 DLL 加载）、驱动加载监控
- 限制：回调中不能阻止加载（只能观察），不能调用大部分内核 API

**学习目标：**
1. 注册映像加载回调，监控所有 DLL 和驱动加载事件
2. 能从 IMAGE_INFO 获取加载基址和大小，判断模块类型
3. 理解此回调在反作弊中用于检测注入 DLL

**任务：**
1. 编写驱动注册 PsSetLoadImageNotifyRoutine
2. 回调中打印：模块全路径、PID、ImageBase、ImageSize、SystemModeImage
3. 加载驱动后在 Target 中启动程序，观察 DLL 加载事件
4. 用 `sc start` 加载另一个驱动，观察 SystemModeImage=1 的事件
5. 实现简单过滤：只打印非微软签名的模块（通过路径判断）
6. 卸载时注销回调

**Demo：**
```c
// ===== ImageNotify.c =====
#include <ntddk.h>

VOID LoadImageCallback(
    _In_opt_ PUNICODE_STRING FullImageName,
    _In_ HANDLE ProcessId,
    _In_ PIMAGE_INFO ImageInfo
)
{
    if (!FullImageName || !FullImageName->Buffer) return;

    // 只关注特定进程（或全部）
    DbgPrint("[ImageNotify] %s | PID=%lu | Base=%p | Size=0x%lX | %s\n",
             ImageInfo->SystemModeImage ? "KERNEL" : "USER  ",
             (ULONG)(ULONG_PTR)ProcessId,
             ImageInfo->ImageBase,
             (ULONG)ImageInfo->ImageSize,
             FullImageName->Buffer);
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    PsRemoveLoadImageNotifyRoutine(LoadImageCallback);
    DbgPrint("[ImageNotify] Unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    status = PsSetLoadImageNotifyRoutine(LoadImageCallback);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ImageNotify] Register failed: 0x%08X\n", status);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[ImageNotify] Load image notify registered.\n");
    return STATUS_SUCCESS;
}
```

```
===== 预期输出 =====
[ImageNotify] USER   | PID=6789 | Base=0x7ff812340000 | Size=0x1F000 | \Windows\System32\ntdll.dll
[ImageNotify] USER   | PID=6789 | Base=0x7ff80abc0000 | Size=0x2A000 | \Windows\System32\kernel32.dll
[ImageNotify] USER   | PID=6789 | Base=0x7ff80def0000 | Size=0xB000  | \Windows\System32\notepad.exe
[ImageNotify] KERNEL | PID=4    | Base=0xfffff8025b100000 | Size=0x8000 | \??\C:\Drivers\HelloDriver.sys

===== 注入检测逻辑 =====
:: 如果某 DLL 路径不在 \Windows\System32\ 或 \Windows\WinSxS\ 下
:: 且加载到非自身进程 → 高度可疑（DLL 注入）
```

**验证手段：**
- [ ] 启动 notepad 时能看到 ntdll.dll、kernel32.dll 等加载事件
- [ ] 加载驱动时能看到 SystemModeImage=1（KERNEL）的事件
- [ ] ImageBase 与 WinDbg `lm` 显示的模块基址一致

**可视化工具：**
- WinDbg Preview（Output 窗口 + `lm` 验证基址）
- Process Monitor（Image Load 事件对比）

---

### Day 138：CmRegisterCallbackEx（注册表回调）

**知识范围：**
- 注册表回调：CmRegisterCallbackEx 拦截所有注册表操作（查询/设置/创建/删除）
- 回调签名：`NTSTATUS Callback(PVOID Context, PVOID Argument1, PVOID Argument2)`
- Argument1 = REG_NOTIFY_CLASS 枚举（RegNtPreSetValueKey、RegNtPostSetValueKey 等）
- Pre 回调可修改/拒绝操作（返回 STATUS_ACCESS_DENIED），Post 回调只能观察
- REG_SET_VALUE_KEY_INFORMATION：包含 KeyObject、ValueName、Data、DataSize
- 应用：保护注册表键（安全软件自保护）、监控敏感键修改

**学习目标：**
1. 注册注册表回调，拦截特定键的写入操作
2. 理解 Pre/Post 回调的区别和 REG_NOTIFY_CLASS 枚举
3. 实现注册表保护：阻止对指定键的修改

**任务：**
1. 编写驱动用 CmRegisterCallbackEx 注册回调
2. 在 Pre 回调中检查 RegNtPreSetValueKey，打印键名和值名
3. 实现保护逻辑：如果目标键包含 "MyProtectedKey"，返回 STATUS_ACCESS_DENIED
4. 测试：用 regedit 尝试修改受保护键，验证被拒绝
5. 测试：修改其他键正常通过
6. 卸载时 CmUnRegisterCallback

**Demo：**
```c
// ===== RegCallback.c =====
#include <ntddk.h>
#include <wdm.h>

LARGE_INTEGER g_CallbackCookie;

NTSTATUS RegistryCallback(
    _In_ PVOID CallbackContext,
    _In_opt_ PVOID Argument1,
    _In_opt_ PVOID Argument2
)
{
    UNREFERENCED_PARAMETER(CallbackContext);

    REG_NOTIFY_CLASS notifyClass = (REG_NOTIFY_CLASS)(ULONG_PTR)Argument1;

    if (notifyClass == RegNtPreSetValueKey) {
        PREG_SET_VALUE_KEY_INFORMATION info =
            (PREG_SET_VALUE_KEY_INFORMATION)Argument2;

        // 获取键的完整名称
        PUNICODE_STRING keyName = NULL;
        if (NT_SUCCESS(CmCallbackGetKeyObjectIDEx(
                &g_CallbackCookie, info->KeyObject, NULL, &keyName, 0))) {

            if (keyName && keyName->Buffer) {
                // 检查是否是受保护的键
                UNICODE_STRING protected;
                RtlInitUnicodeString(&protected, L"MyProtectedKey");

                if (wcsstr(keyName->Buffer, protected.Buffer) != NULL) {
                    DbgPrint("[RegCB] BLOCKED write to: %wZ\n", keyName);
                    CmCallbackReleaseKeyObjectIDEx(keyName);
                    return STATUS_ACCESS_DENIED;  // 拒绝操作
                }

                DbgPrint("[RegCB] SetValue: %wZ\n", keyName);
            }
            CmCallbackReleaseKeyObjectIDEx(keyName);
        }
    }

    return STATUS_SUCCESS;  // 允许操作
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    CmUnRegisterCallback(g_CallbackCookie);
    DbgPrint("[RegCB] Unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    UNICODE_STRING altName;
    RtlInitUnicodeString(&altName, L"380020");  // Altitude（优先级）

    status = CmRegisterCallbackEx(
        RegistryCallback, &altName,
        DriverObject, NULL,
        &g_CallbackCookie, NULL);

    if (!NT_SUCCESS(status)) {
        DbgPrint("[RegCB] Register failed: 0x%08X\n", status);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[RegCB] Registry callback registered.\n");
    return STATUS_SUCCESS;
}
```

```
===== 测试 =====
:: Target VM 中:
reg add "HKLM\SOFTWARE\MyProtectedKey" /v TestVal /d 123 /f
:: 预期: 错误: 拒绝访问

reg add "HKLM\SOFTWARE\OtherKey" /v TestVal /d 456 /f
:: 预期: 操作成功完成

===== WinDbg 输出 =====
[RegCB] BLOCKED write to: \REGISTRY\MACHINE\SOFTWARE\MyProtectedKey
[RegCB] SetValue: \REGISTRY\MACHINE\SOFTWARE\OtherKey
```

**验证手段：**
- [ ] 修改受保护键时返回"拒绝访问"，WinDbg 打印 BLOCKED
- [ ] 修改其他键正常成功
- [ ] 卸载驱动后受保护键可以正常修改

**可视化工具：**
- WinDbg Preview（Output 窗口观察注册表操作）
- Process Monitor（Registry 事件，对比被拒绝的操作）

---

### Day 139：ObRegisterCallbacks（对象回调）

**知识范围：**
- 对象回调：ObRegisterCallbacks 在进程/线程句柄被打开或复制时触发
- Pre 回调（OB_PRE_OPERATION_INFORMATION）：可修改 GrantedAccess，过滤权限
- Post 回调（OB_POST_OPERATION_INFORMATION）：只能观察最终权限
- 应用：进程保护（移除 PROCESS_TERMINATE/VM_WRITE 等危险权限）
- 权限位：PROCESS_TERMINATE(0x1)、PROCESS_VM_WRITE(0x20)、PROCESS_CREATE_THREAD(0x2)
- 注册要求：驱动必须有签名或在 testsigning 模式，需要 OB_CALLBACK_REGISTRATION

**学习目标：**
1. 注册对象回调，过滤对特定进程的句柄权限
2. 理解 Pre 回调中如何修改 GrantedAccess 实现权限剥离
3. 实现基础进程保护：阻止其他进程获取受保护进程的终止权限

**任务：**
1. 编写驱动注册 ObRegisterCallbacks（进程类型回调）
2. Pre 回调中检查目标进程名，如果是 "protected.exe" 则剥离 TERMINATE 权限
3. 测试：用 Task Manager 尝试结束受保护进程，验证失败
4. 测试：用 Process Hacker 尝试打开进程句柄，观察权限被过滤
5. 理解回调注册结构：OB_CALLBACK_REGISTRATION → OB_OPERATION_REGISTRATION
6. 卸载时 ObUnRegisterCallbacks

**Demo：**
```c
// ===== ObCallback.c =====
#include <ntddk.h>

PVOID g_ObCallbackHandle = NULL;

OB_PREOP_CALLBACK_STATUS PreOperationCallback(
    _In_ PVOID RegistrationContext,
    _Inout_ POB_PRE_OPERATION_INFORMATION OperationInformation
)
{
    UNREFERENCED_PARAMETER(RegistrationContext);

    if (OperationInformation->ObjectType != *PsProcessType)
        return OB_PREOP_SUCCESS;

    PEPROCESS targetProcess = (PEPROCESS)OperationInformation->Object;
    PCHAR imageName = PsGetProcessImageFileName(targetProcess);

    // 保护目标进程
    if (_stricmp(imageName, "protected.exe") == 0) {
        // 排除自身进程
        if (PsGetCurrentProcess() != targetProcess) {
            if (OperationInformation->Operation == OB_OPERATION_HANDLE_CREATE) {
                // 剥离危险权限
                OperationInformation->Parameters->CreateHandleInformation.DesiredAccess
                    &= ~(PROCESS_TERMINATE | PROCESS_VM_WRITE | PROCESS_CREATE_THREAD);
            } else if (OperationInformation->Operation == OB_OPERATION_HANDLE_DUPLICATE) {
                OperationInformation->Parameters->DuplicateHandleInformation.DesiredAccess
                    &= ~(PROCESS_TERMINATE | PROCESS_VM_WRITE | PROCESS_CREATE_THREAD);
            }
            DbgPrint("[ObCB] Stripped permissions for %s (PID=%lu)\n",
                     imageName, (ULONG)(ULONG_PTR)PsGetProcessId(targetProcess));
        }
    }

    return OB_PREOP_SUCCESS;
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    if (g_ObCallbackHandle) {
        ObUnRegisterCallbacks(g_ObCallbackHandle);
    }
    DbgPrint("[ObCB] Unloaded.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    OB_CALLBACK_REGISTRATION cbReg;
    OB_OPERATION_REGISTRATION opReg;

    RtlZeroMemory(&cbReg, sizeof(cbReg));
    RtlZeroMemory(&opReg, sizeof(opReg));

    opReg.ObjectType = PsProcessType;
    opReg.Operations = OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE;
    opReg.PreOperation = PreOperationCallback;
    opReg.PostOperation = NULL;

    UNICODE_STRING altName;
    RtlInitUnicodeString(&altName, L"380030");

    cbReg.Version = OB_FLT_REGISTRATION_VERSION;
    cbReg.OperationRegistrationCount = 1;
    cbReg.Altitude = altName;
    cbReg.RegistrationContext = NULL;
    cbReg.OperationRegistration = &opReg;

    status = ObRegisterCallbacks(&cbReg, &g_ObCallbackHandle);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ObCB] Register failed: 0x%08X\n", status);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[ObCB] Object callback registered.\n");
    return STATUS_SUCCESS;
}
```

```
===== 测试 =====
:: 1. 在 Target VM 中运行 protected.exe
:: 2. 打开 Task Manager → 右键 protected.exe → 结束任务
:: 预期: "拒绝访问" 错误
:: 3. WinDbg 输出:
[ObCB] Stripped permissions for protected.exe (PID=7890)
```

**验证手段：**
- [ ] Task Manager 无法结束 protected.exe（显示拒绝访问）
- [ ] WinDbg 打印权限剥离信息
- [ ] 卸载驱动后 Task Manager 可以正常结束进程

**可视化工具：**
- WinDbg Preview（Output 窗口 + `!handle` 验证权限）
- Process Hacker（查看进程句柄的 GrantedAccess 变化）

---

### Day 140：综合实验 — 进程保护驱动

**知识范围：**
- 综合应用：结合进程回调 + 对象回调 + 线程回调实现完整进程保护
- 多层防护：ObRegisterCallbacks 剥离权限 + PsSetCreateThreadNotifyRoutine 阻止远程线程
- 保护策略：防止终止、防止内存写入、防止远程线程注入
- 白名单机制：允许特定进程（如自身、调试器）访问受保护进程
- 反制绕过：攻击者可能先卸载回调（ObUnRegisterCallbacks），需要检测
- 实际产品参考：EAC、BattlEye、Vanguard 的进程保护思路

**学习目标：**
1. 编写完整的进程保护驱动，阻止 Task Manager 和 taskkill 终止目标进程
2. 结合多种回调机制实现多层防护
3. 理解保护与反保护的对抗思路

**任务：**
1. 整合 Day 135-139 的代码，创建统一保护驱动
2. ObRegisterCallbacks：剥离对 protected.exe 的 TERMINATE/VM_WRITE 权限
3. PsSetCreateThreadNotifyRoutine：检测对 protected.exe 的远程线程创建
4. 添加白名单：允许自身 PID 和 csrss.exe 访问
5. 测试：taskkill /F /PID、Task Manager、Process Hacker 全部失败
6. 在 WinDbg 中验证所有防护层的工作日志

**Demo：**
```c
// ===== ProcessGuard.c (核心逻辑) =====
#include <ntddk.h>

#define PROTECTED_PROCESS_NAME "protected.exe"

PVOID g_ObHandle = NULL;
LARGE_INTEGER g_ThreadCookie;

// 白名单检查
BOOLEAN IsWhitelisted(PEPROCESS process)
{
    PCHAR name = PsGetProcessImageFileName(process);
    return (_stricmp(name, "csrss.exe") == 0 ||
            _stricmp(name, "System") == 0 ||
            process == PsGetCurrentProcess());
}

// 对象回调：剥离权限
OB_PREOP_CALLBACK_STATUS PreOpCallback(
    PVOID Context, POB_PRE_OPERATION_INFORMATION Info)
{
    UNREFERENCED_PARAMETER(Context);
    if (Info->ObjectType != *PsProcessType) return OB_PREOP_SUCCESS;

    PEPROCESS target = (PEPROCESS)Info->Object;
    if (_stricmp(PsGetProcessImageFileName(target), PROTECTED_PROCESS_NAME) != 0)
        return OB_PREOP_SUCCESS;

    if (IsWhitelisted(PsGetCurrentProcess()))
        return OB_PREOP_SUCCESS;

    ACCESS_MASK strip = PROCESS_TERMINATE | PROCESS_VM_WRITE |
                        PROCESS_CREATE_THREAD | PROCESS_DUP_HANDLE;

    if (Info->Operation == OB_OPERATION_HANDLE_CREATE) {
        Info->Parameters->CreateHandleInformation.DesiredAccess &= ~strip;
    } else {
        Info->Parameters->DuplicateHandleInformation.DesiredAccess &= ~strip;
    }

    DbgPrint("[Guard] Stripped access: %s -> %s\n",
             PsGetProcessImageFileName(PsGetCurrentProcess()),
             PROTECTED_PROCESS_NAME);
    return OB_PREOP_SUCCESS;
}

// 线程回调：阻止远程线程
VOID ThreadCallback(HANDLE ProcessId, HANDLE ThreadId, BOOLEAN Create)
{
    if (!Create) return;

    PEPROCESS target = NULL;
    if (!NT_SUCCESS(PsLookupProcessByProcessId(ProcessId, &target))) return;

    if (_stricmp(PsGetProcessImageFileName(target), PROTECTED_PROCESS_NAME) == 0) {
        // 检查创建者是否是受保护进程自身
        if (PsGetCurrentProcess() != target && !IsWhitelisted(PsGetCurrentProcess())) {
            DbgPrint("[Guard] REMOTE THREAD DETECTED: %s -> %s (TID=%lu)\n",
                     PsGetProcessImageFileName(PsGetCurrentProcess()),
                     PROTECTED_PROCESS_NAME,
                     (ULONG)(ULONG_PTR)ThreadId);
            // 注意：线程回调中不能直接终止线程
            // 实际产品会在这里标记并后续处理
        }
    }
    ObDereferenceObject(target);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;
    UNREFERENCED_PARAMETER(RegistryPath);

    // 注册对象回调
    OB_CALLBACK_REGISTRATION cbReg = {0};
    OB_OPERATION_REGISTRATION opReg = {0};
    opReg.ObjectType = PsProcessType;
    opReg.Operations = OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE;
    opReg.PreOperation = PreOpCallback;

    UNICODE_STRING alt;
    RtlInitUnicodeString(&alt, L"380040");
    cbReg.Version = OB_FLT_REGISTRATION_VERSION;
    cbReg.OperationRegistrationCount = 1;
    cbReg.Altitude = alt;
    cbReg.OperationRegistration = &opReg;

    status = ObRegisterCallbacks(&cbReg, &g_ObHandle);
    if (!NT_SUCCESS(status)) return status;

    // 注册线程回调
    status = PsSetCreateThreadNotifyRoutine(ThreadCallback);
    if (!NT_SUCCESS(status)) {
        ObUnRegisterCallbacks(g_ObHandle);
        return status;
    }

    DriverObject->DriverUnload = UnloadRoutine;
    DbgPrint("[Guard] Process protection active for: %s\n", PROTECTED_PROCESS_NAME);
    return STATUS_SUCCESS;
}

VOID UnloadRoutine(PDRIVER_OBJECT DriverObject)
{
    PsRemoveCreateThreadNotifyRoutine(ThreadCallback);
    if (g_ObHandle) ObUnRegisterCallbacks(g_ObHandle);
    DbgPrint("[Guard] Protection disabled.\n");
    UNREFERENCED_PARAMETER(DriverObject);
}
```

```
===== 测试矩阵 =====
| 攻击方式                    | 预期结果     | 防护层        |
|-----------------------------|-------------|---------------|
| taskkill /F /PID xxx        | 拒绝访问     | ObCallback    |
| Task Manager 结束任务        | 拒绝访问     | ObCallback    |
| Process Hacker Terminate    | 拒绝访问     | ObCallback    |
| CreateRemoteThread 注入     | 检测到并记录  | ThreadNotify  |
| OpenProcess(PROCESS_TERMINATE)| 权限被剥离  | ObCallback    |
```

**验证手段：**
- [ ] taskkill /F 和 Task Manager 均无法终止 protected.exe
- [ ] WinDbg 日志显示权限剥离和远程线程检测
- [ ] 卸载驱动后所有操作恢复正常

**可视化工具：**
- WinDbg Preview（多层防护日志）
- Process Hacker（验证句柄权限被剥离：GrantedAccess 不含 TERMINATE）

---

### 第 23 周验收标准

| 验收项 | 标准 |
|--------|------|
| 进程回调 | 能捕获所有进程创建/退出事件 |
| 线程回调 | 能检测远程线程注入并打印 StartAddress |
| 映像回调 | 能监控 DLL/驱动加载，区分用户态/内核态 |
| 注册表回调 | 能拦截特定键的写入并返回拒绝 |
| 对象回调 | 能剥离进程句柄权限，阻止终止 |
| 综合驱动 | 进程保护驱动阻止所有常规终止方式 |

---

## 第 24 周：系统调用与 SSDT（Day 141-146）

---

### Day 141：syscall 指令流程

**知识范围：**
- 用户态→内核态转换：ntdll!NtXxx 函数执行 `syscall` 指令（x64）或 `sysenter`（x86）
- MSR_LSTAR：存储 KiSystemCall64 的地址，syscall 指令跳转到此地址
- KiSystemCall64：保存用户态寄存器到 KTRAP_FRAME，切换到内核栈
- SSDT（System Service Descriptor Table）：KiServiceTable，存储所有 Nt 函数指针
- 系统调用号：EAX 寄存器携带，用于索引 SSDT
- 返回路径：sysret 指令恢复用户态，从 KTRAP_FRAME 恢复寄存器

**学习目标：**
1. 完整描述从用户态 API 调用到内核函数执行的每一步
2. 理解 syscall 指令的硬件机制（MSR、特权级切换）
3. 能在 WinDbg 中观察 KiSystemCall64 入口和 SSDT 分发

**任务：**
1. 在 WinDbg 中反汇编 `u ntdll!NtCreateFile L10`，找到 syscall 指令
2. 读取 MSR_LSTAR：`rdmsr 0xC0000082`，验证指向 KiSystemCall64
3. 反汇编 `u nt!KiSystemCall64 L30`，观察寄存器保存和栈切换
4. 找到 SSDT 查找逻辑：EAX 作为索引查 KiServiceTable
5. 在 KiSystemCall64 设断点，从 Target 触发系统调用，观察完整流程
6. 画出 syscall 流程图：用户态 → syscall → KiSystemCall64 → SSDT → NtXxx → sysret

**Demo：**
```
===== syscall 流程分析 =====

:: 1. 用户态 ntdll 中的 syscall
0: kd> u ntdll!NtCreateFile L8
ntdll!NtCreateFile:
00007ff8`12345000 4c8bd1          mov     r10,rcx
00007ff8`12345003 b855000000      mov     eax,55h      ← 系统调用号 0x55
00007ff8`12345008 f604250803fe7f01 test byte ptr [7FFE0308h],1
00007ff8`12345010 7503            jne     ntdll!NtCreateFile+0x15
00007ff8`12345012 0f05            syscall               ← 进入内核!
00007ff8`12345014 c3              ret

:: 2. 读取 MSR_LSTAR
0: kd> rdmsr 0xC0000082
msr[c0000082] = fffff802`4a400000  ← KiSystemCall64 地址

:: 3. KiSystemCall64 入口
0: kd> u nt!KiSystemCall64 L10
nt!KiSystemCall64:
fffff802`4a400000 0f01f8          swapgs              ← 切换 GS 到内核
fffff802`4a400003 654889242510000000 mov qword ptr gs:[10h],rsp  ← 保存用户 RSP
fffff802`4a40000c 65488b2425a8010000 mov rsp,qword ptr gs:[1A8h] ← 加载内核 RSP
fffff802`4a400015 55              push    rbp         ← 开始构建 KTRAP_FRAME
fffff802`4a400016 53              push    rbx
...

:: 4. SSDT 查找
0: kd> x nt!KiServiceTable
fffff802`4b100000 nt!KiServiceTable

:: 5. 断在 KiSystemCall64
0: kd> bp nt!KiSystemCall64
0: kd> g
:: Target 中任意操作触发:
Breakpoint 0 hit
nt!KiSystemCall64:
0: kd> r rax
rax=0000000000000055  ← NtCreateFile 的调用号

:: 6. 查看 SSDT 中对应条目
0: kd> dps nt!KiServiceTable+0x55*8 L1
fffff802`4b1002a8  fffff802`4a678900 nt!NtCreateFile
```

**验证手段：**
- [ ] 能指出 ntdll!NtCreateFile 中 syscall 指令的位置和 EAX 值
- [ ] MSR_LSTAR 的值与 `u nt!KiSystemCall64` 地址一致
- [ ] 能画出完整的 syscall 流程图（至少 6 步）

**可视化工具：**
- WinDbg Preview（反汇编 + 寄存器 + 内存联合视图）
- draw.io（syscall 流程图：用户态 → 内核态 → 返回）

---

### Day 142：WinDbg 观察 SSDT

**知识范围：**
- KiServiceTable：SSDT 基址，存储 Nt 函数指针数组
- KeServiceDescriptorTable：包含 SSDT 基址、服务计数表、服务数量
- 系统调用号分配：ntdll 导出表中的 Nt 函数按编号排列
- 服务计数表（KiArgumentTable）：每个系统调用的参数数量（用于栈拷贝）
- WinDbg 命令：`dps nt!KiServiceTable`（dump 所有 Nt 函数地址）
- ntdll 导出表：`x ntdll!Nt*` 列出所有系统调用包装函数

**学习目标：**
1. 在 WinDbg 中完整 dump SSDT，列出所有系统调用函数
2. 理解 KeServiceDescriptorTable 的结构
3. 能从系统调用号反查函数名，从函数名反查调用号

**任务：**
1. 执行 `dps nt!KiServiceTable L20` 查看前 32 个系统调用
2. 找到 NtCreateFile 的调用号：`u ntdll!NtCreateFile` 中的 mov eax, XXh
3. 验证：`dps nt!KiServiceTable+XX*8 L1` 应指向 nt!NtCreateFile
4. 查看 KeServiceDescriptorTable：`dt nt!KeServiceDescriptorTable`
5. 统计系统调用总数：从 KiServiceTable 的结束地址计算
6. 对比 ntdll 导出表中的 Nt 函数数量与 SSDT 条目数

**Demo：**
```
===== SSDT 分析 =====

:: 查看 SSDT 前几个条目
0: kd> dps nt!KiServiceTable L10
fffff802`4b100000  fffff802`4a567890 nt!NtAccessCheck
fffff802`4b100008  fffff802`4a567900 nt!NtWorkerFactoryWorkerReady
fffff802`4b100010  fffff802`4a567a00 nt!NtAcceptConnectPort
fffff802`4b100018  fffff802`4a567b00 nt!NtMapUserPhysicalPagesScatter
fffff802`4b100020  fffff802`4a567c00 nt!NtWaitForSingleObject
fffff802`4b100028  fffff802`4a567d00 nt!NtCallbackReturn
fffff802`4b100030  fffff802`4a567e00 nt!NtReadFile
fffff802`4b100038  fffff802`4a567f00 nt!NtDeviceIoControlFile
fffff802`4b100040  fffff802`4a568000 nt!NtWriteFile
fffff802`4b100048  fffff802`4a568100 nt!NtRemoveIoCompletion
...

:: 验证 NtCreateFile (调用号 0x55)
0: kd> dps nt!KiServiceTable+0x55*8 L1
fffff802`4b1002a8  fffff802`4a678900 nt!NtCreateFile  ← 正确!

:: 查看 KeServiceDescriptorTable
0: kd> dt nt!KeServiceDescriptorTable
   +0x000 Base             : 0xfffff802`4b100000  ← KiServiceTable
   +0x008 Count            : (null)
   +0x010 Limit            : 0x200               ← 512 个系统调用
   +0x018 Number           : 0xfffff802`4b200000  ← KiArgumentTable

:: 列出所有 Nt 函数
0: kd> x nt!Nt*
:: 输出数百个函数...

:: 从函数反查调用号
0: kd> u ntdll!NtWriteFile L4
ntdll!NtWriteFile:
00007ff8`12345100 4c8bd1          mov     r10,rcx
00007ff8`12345103 b808000000      mov     eax,8       ← 调用号 0x08
```

**验证手段：**
- [ ] 能从 ntdll 反汇编获取调用号，在 SSDT 中验证对应函数
- [ ] KeServiceDescriptorTable.Limit 显示系统调用总数
- [ ] 能说出 SSDT 查找的完整过程：EAX → KiServiceTable[EAX] → 函数地址

**可视化工具：**
- WinDbg Preview（`dps` + `u` + `dt` 组合）
- 自制 SSDT 表格（Excel：调用号 | 函数名 | 参数数量）

---

### Day 143：Shadow SSDT（win32k.sys）

**知识范围：**
- Shadow SSDT（W32pServiceTable）：存储 win32k.sys 的图形/窗口系统调用
- 触发条件：线程加载 user32.dll 后，SSDT 查找会同时检查 Shadow SSDT
- 调用号范围：0x1000+ 为 Shadow SSDT（高 12 位为索引，低 12 位为参数大小）
- KeServiceDescriptorTableShadow：包含两个表（nt + win32k）
- win32k.sys 函数：NtUserXxx（窗口管理）、NtGdiXxx（图形绘制）
- !w32calls 扩展命令：列出所有 win32k 系统调用

**学习目标：**
1. 理解 Shadow SSDT 的存在原因和触发机制
2. 能在 WinDbg 中查看 W32pServiceTable 和 win32k 系统调用
3. 区分 nt!NtXxx（内核服务）和 win32k!NtUserXxx（图形服务）

**任务：**
1. 查看 KeServiceDescriptorTableShadow：`dt nt!KeServiceDescriptorTableShadow`
2. 找到 W32pServiceTable 地址，dump 前 20 个条目
3. 反汇编 `u win32k!NtUserCreateWindowEx L8`，观察调用号格式
4. 使用 `!w32calls` 列出所有 win32k 系统调用（如果可用）
5. 理解为什么图形调用在独立的 win32k.sys 中（安全隔离）
6. 对比 nt SSDT 和 Shadow SSDT 的调用号范围

**Demo：**
```
===== Shadow SSDT 分析 =====

:: 查看 Shadow 描述符表
0: kd> dt nt!KeServiceDescriptorTableShadow
   +0x000 Base    : 0xfffff802`4b100000  ← nt!KiServiceTable (同主 SSDT)
   +0x008 Count   : (null)
   +0x010 Limit   : 0x200
   +0x018 Number  : 0xfffff802`4b200000
   +0x020 Base    : 0xfffff802`5c200000  ← win32k!W32pServiceTable
   +0x028 Count   : (null)
   +0x030 Limit   : 0x400               ← 1024 个 win32k 调用
   +0x038 Number  : 0xfffff802`5c300000

:: dump Shadow SSDT
0: kd> dps win32k!W32pServiceTable L10
fffff802`5c200000  fffff802`5c123456 win32k!NtUserGetThreadState
fffff802`5c200008  fffff802`5c123500 win32k!NtUserPeekMessage
fffff802`5c200010  fffff802`5c123600 win32k!NtUserCallOneParam
fffff802`5c200018  fffff802`5c123700 win32k!NtUserGetKeyState
fffff802`5c200020  fffff802`5c123800 win32k!NtUserInvalidateRect
...

:: win32k 调用号格式
0: kd> u win32k!NtUserCreateWindowEx L4
win32k!NtUserCreateWindowEx:
00007ff8`12400000 4c8bd1          mov     r10,rcx
00007ff8`12400003 b841110000      mov     eax,1141h   ← 0x1141
:: 高12位 0x1 = Shadow SSDT 索引
:: 低12位 0x141 = 参数信息

:: 列出 win32k 调用
0: kd> x win32k!NtUser*
:: 输出数百个 NtUserXxx 函数

0: kd> x win32k!NtGdi*
:: 输出数百个 NtGdiXxx 函数
```

**验证手段：**
- [ ] 能指出 Shadow SSDT 的基址和条目数
- [ ] 能区分 NtCreateFile（nt SSDT）和 NtUserCreateWindowEx（Shadow SSDT）
- [ ] 能解释为什么线程必须先加载 user32.dll 才能使用 Shadow SSDT

**可视化工具：**
- WinDbg Preview（`dps` + `x win32k!*`）
- 自制对比表：nt SSDT vs Shadow SSDT（调用号范围、函数前缀、所属模块）

---

### Day 144：PatchGuard（KPP）与 DSE

**知识范围：**
- PatchGuard（Kernel Patch Protection）：Windows x64 内核完整性保护机制
- 保护对象：SSDT、IDT、GDT、MSR、关键内核结构（EPROCESS 链表等）
- 检测方式：周期性校验（随机间隔），发现修改则 BugCheck 0x109（CRITICAL_STRUCTURE_CORRUPTION）
- DSE（Driver Signature Enforcement）：驱动必须有有效签名才能加载
- 为什么不能 Hook SSDT：PatchGuard 会检测 KiServiceTable 的完整性
- 绕过历史：早期通过修改 PatchGuard 上下文（已修复），现在基本不可绕过

**学习目标：**
1. 理解 PatchGuard 保护的对象和检测机制
2. 理解为什么 x64 Windows 上 SSDT Hook 不可行
3. 了解 DSE 的工作流程和合法绕过方式（testsigning、EV 证书）

**任务：**
1. 阅读 Microsoft 文档：Kernel Patch Protection 白皮书
2. 在 WinDbg 中查看 BugCheck 0x109 的参数含义
3. 理解 PatchGuard 的上下文加密（防止直接修改检测逻辑）
4. 了解 DSE：`bcdedit /set nointegritychecks on`（仅测试环境）
5. 对比 x86（无 PatchGuard）和 x64（有 PatchGuard）的安全差异
6. 讨论：为什么微软选择回调接口而非允许 Hook

**Demo：**
```
===== PatchGuard 相关 =====

:: BugCheck 0x109 参数
:: 参数1: 类型（1=SSDT修改, 2=IDT修改, 3=GDT修改, 4=MSR修改...）
:: 参数2: 原始值
:: 参数3: 当前值
:: 参数4: 上下文

:: 查看 DSE 状态
0: kd> !ci
:: CI (Code Integrity) 信息

:: 查看 PatchGuard 相关定时器（不直接可见，但可观察）
0: kd> x nt!KiPatchGuard*
:: 部分相关符号

:: 如果触发 PatchGuard（不要在生产环境做！）
:: 修改 SSDT 条目 → 等待随机时间 → BugCheck 0x109
:: 参数1 = 0x00000001 (SSDT corruption)

===== DSE 相关 =====
:: 查看驱动签名状态
0: kd> lm m HelloDriver
:: 如果未签名且 testsigning 关闭 → 加载失败 0xC0000428

:: testsigning 模式（已在 Day 111 开启）
:: bcdedit /set testsigning on
:: 允许加载测试签名驱动

:: 正式驱动需要:
:: 1. EV 代码签名证书
:: 2. 通过 Microsoft Partner Center 提交
:: 3. 获得 WHQL 或 Attestation 签名
```

**验证手段：**
- [ ] 能说出 PatchGuard 保护的至少 4 种对象
- [ ] 能解释 BugCheck 0x109 的触发条件和参数含义
- [ ] 能说出 DSE 的三种合法绕过方式（testsigning/调试模式/EV证书）

**可视化工具：**
- WinDbg Preview（`!analyze -v` 分析 PatchGuard 蓝屏 dump）
- Microsoft 文档（PatchGuard 白皮书 PDF）

---

### Day 145：合法替代方案（回调接口）

**知识范围：**
- 微软设计哲学：不允许 Hook，但提供丰富的回调接口
- 进程/线程/映像回调：PsSetCreateProcessNotifyRoutine 等（Week 23 已学）
- 文件系统微过滤驱动：FltRegisterFilter（minifilter 框架）
- 网络回调：WFP（Windows Filtering Platform）网络过滤
- 注册表回调：CmRegisterCallbackEx
- 对象回调：ObRegisterCallbacks
- 对比：回调 vs Hook 的安全性（回调由系统管理，不会被 PatchGuard 检测）

**学习目标：**
1. 列出 Windows 提供的所有合法内核监控接口
2. 理解为什么回调接口比 Hook 更安全、更稳定
3. 能为给定监控需求选择正确的回调 API

**任务：**
1. 整理表格：监控需求 → 对应回调 API → 注册/注销函数
2. 对比分析：如果想监控文件操作，Hook NtCreateFile vs FltRegisterFilter
3. 对比分析：如果想监控网络，Hook tcpip.sys vs WFP
4. 理解 minifilter 框架的优势（Altitude 排序、系统管理生命周期）
5. 阅读 WFP 文档，理解网络过滤的 callout driver 模型
6. 总结：为什么现代 Windows 安全产品都使用回调而非 Hook

**Demo：**
```
===== 合法监控接口对照表 =====

┌──────────────────┬─────────────────────────────────┬──────────────────────────┐
│ 监控需求         │ 回调 API                        │ 注册/注销                │
├──────────────────┼─────────────────────────────────┼──────────────────────────┤
│ 进程创建/退出    │ PsSetCreateProcessNotifyRoutine │ PsRemove...NotifyRoutine │
│ 线程创建/退出    │ PsSetCreateThreadNotifyRoutine  │ PsRemove...NotifyRoutine │
│ DLL/驱动加载     │ PsSetLoadImageNotifyRoutine     │ PsRemove...NotifyRoutine │
│ 注册表操作       │ CmRegisterCallbackEx            │ CmUnRegisterCallback     │
│ 对象句柄操作     │ ObRegisterCallbacks             │ ObUnRegisterCallbacks    │
│ 文件 I/O         │ FltRegisterFilter (minifilter)  │ FltUnregisterFilter      │
│ 网络流量         │ FwpsCalloutRegister (WFP)       │ FwpsCalloutUnregisterById│
│ 电源事件         │ IoRegisterPlugPlayNotification  │ IoUnregisterPlugPlay...  │
│ 进程内存访问     │ ObRegisterCallbacks (Pre)       │ ObUnRegisterCallbacks    │
└──────────────────┴─────────────────────────────────┴──────────────────────────┘

===== 为什么回调优于 Hook =====

Hook 方式（已废弃/不可行）:
  - 修改 SSDT → PatchGuard BugCheck 0x109
  - Inline Hook (jmp) → PatchGuard 检测代码完整性
  - 不兼容多安全产品（Hook 链断裂）
  - 系统更新后偏移变化导致蓝屏

回调方式（推荐）:
  - 系统管理回调列表，稳定可靠
  - 多个安全产品可共存（回调数组）
  - 系统更新不影响（API 稳定）
  - 有明确的注册/注销生命周期
```

**验证手段：**
- [ ] 能说出至少 6 种合法内核监控回调 API
- [ ] 能解释为什么 SSDT Hook 在 x64 上不可行
- [ ] 能为"监控文件删除"需求选择正确的 API（FltRegisterFilter）

**可视化工具：**
- 自制对照表（Excel/Notion：需求→API→示例代码链接）
- Microsoft Docs（各回调 API 的官方文档页面）

---

### Day 146：综合实验 — 追踪 NtWriteFile 全路径

**知识范围：**
- NtWriteFile 完整路径：用户态 WriteFile → ntdll!NtWriteFile → syscall → nt!NtWriteFile → I/O 管理器 → 文件系统 → 磁盘驱动
- I/O 管理器处理：构建 IRP → 发送到文件系统设备栈
- 文件系统层：NTFS 处理写请求 → 缓存管理器 → 日志
- 磁盘层：disk.sys → storport → 硬件驱动
- WinDbg 多层断点：在 syscall 入口、NtWriteFile、文件系统、磁盘层分别设断
- 性能计数：从 syscall 到磁盘完成的耗时

**学习目标：**
1. 完整追踪一次 WriteFile 从用户态到磁盘的全过程
2. 在每一层设置断点，观察 IRP 的传递和转换
3. 理解系统调用 → I/O 管理器 → 设备栈的完整链路

**任务：**
1. 在 ntdll!NtWriteFile 设断点，从 Target 触发文件写入
2. 在 nt!NtWriteFile 设断点，观察内核入口参数
3. 在 nt!IoCallDriver 设断点，观察 IRP 被发送到文件系统
4. 在 fltmgr 或 NTFS 的写处理函数设断点
5. 在 disk.sys 的写处理设断点，观察最终磁盘 I/O
6. 记录每层的 IRP 地址，验证是同一个 IRP 贯穿全栈

**Demo：**
```
===== NtWriteFile 全路径追踪 =====

:: Layer 1: 用户态入口
0: kd> bp ntdll!NtWriteFile
:: Target 中执行: echo test > C:\test.txt
Breakpoint 0 hit
ntdll!NtWriteFile:
0: kd> r rax
rax=0000000000000008  ← 调用号 8

:: Layer 2: 内核 NtWriteFile
0: kd> bp nt!NtWriteFile
0: kd> g
Breakpoint 1 hit
nt!NtWriteFile:
0: kd> k 5
 # Call Site
00 nt!NtWriteFile
01 nt!KiSystemServiceCopyEnd+0x28
02 ntdll!NtWriteFile+0x14
03 KERNELBASE!WriteFile+0x7c
04 cmd!WriteFile+0x123

:: Layer 3: IRP 创建和发送
0: kd> bp nt!IoCallDriver
0: kd> g
Breakpoint 2 hit
nt!IoCallDriver:
0: kd> r rdx
rdx=ffff9c8a66778899  ← IRP 地址
0: kd> !irp ffff9c8a66778899
Irp is active with 4 stacks
 Stack 1: fltmgr!FltpPerformPreCallbacks  ← 过滤管理器
 Stack 2: NTFS!NtfsFsdWrite                ← NTFS 文件系统
 Stack 3: ...
 Stack 4: disk!DiskReadWrite               ← 磁盘驱动

:: Layer 4: 磁盘层
0: kd> bp disk!DiskReadWrite
0: kd> g
Breakpoint 3 hit
disk!DiskReadWrite:
0: kd> !irp @rcx
:: 同一个 IRP! 地址 = ffff9c8a66778899

:: 追踪完成路径
0: kd> bp nt!IoCompleteRequest
0: kd> g
:: IRP 完成，数据写入磁盘
```

**验证手段：**
- [ ] 能追踪同一个 IRP 从 NtWriteFile 到 disk.sys 的完整路径
- [ ] 调用栈中能看到 ntdll → nt → fltmgr → NTFS → disk 的层次
- [ ] 能说出 IRP 在每层被处理的内容（参数解析、缓存、物理写入）

**可视化工具：**
- WinDbg Preview（多层断点 + IRP 追踪）
- draw.io（I/O 路径图：用户态 → 内核 → 文件系统 → 磁盘）

---

### 第 24 周验收标准

| 验收项 | 标准 |
|--------|------|
| syscall 流程 | 能完整描述 syscall 指令到内核函数执行的每一步 |
| SSDT | 能在 WinDbg 中 dump SSDT，从调用号找到函数 |
| Shadow SSDT | 能区分 nt 和 win32k 系统调用 |
| PatchGuard | 能解释为什么不能 Hook SSDT，BugCheck 0x109 含义 |
| 合法替代 | 能列出 6+ 种回调 API 并匹配监控需求 |
| 综合追踪 | 能追踪 NtWriteFile 从用户态到磁盘的完整路径 |

---

## 第 25 周：逆向真实驱动（Day 147-152）

---

### Day 147：选择逆向目标

**知识范围：**
- 目标选择标准：复杂度适中、有文档参考、合法获取
- 推荐目标：tcpip.sys（网络栈）、volmgr.sys（卷管理）、公开的反作弊样本
- 驱动获取：从 Target VM 的 C:\Windows\System32\drivers\ 复制
- 逆向准备：IDA Pro / Ghidra 加载 .sys，配置 PDB 符号路径
- 驱动特征：无 main()，入口是 DriverEntry；无 CRT（或有限 CRT）
- 分析策略：先找 DriverEntry → 分析初始化 → 找分发表 → 分析功能

**学习目标：**
1. 选定一个逆向目标并准备好所有分析材料
2. 配置 IDA/Ghidra 的驱动分析环境（符号、类型库）
3. 制定分析计划：DriverEntry → Dispatch → 功能函数

**任务：**
1. 从 Target VM 复制目标驱动（如 tcpip.sys）到分析机
2. 在 IDA/Ghidra 中加载 .sys 文件（选择 x64 内核模式）
3. 配置 Microsoft 符号服务器，加载 PDB
4. 找到 DriverEntry（通常是 DriverEntry 或 GSDriverEntry）
5. 初步浏览：函数列表、导入表、字符串，建立整体印象
6. 制定 6 天分析计划：每天的分析重点和预期产出

**Demo：**
```
===== 环境准备 =====

:: 从 Target VM 复制驱动
copy C:\Windows\System32\drivers\tcpip.sys E:\Analysis\

:: 获取 PDB（Microsoft Symbol Server）
:: 在 IDA 中: File → Load File → PE file
:: 设置符号路径: srv*C:\Symbols*https://msvcrt.com/download/symbols

===== IDA/Ghidra 配置 =====

IDA Pro:
  1. File → Open → tcpip.sys
  2. Processor: MetaPC (x64)
  3. Loading segment: 选择 .text
  4. Debugger → Select debugger → Local Windows debugger
  5. Options → Debugger → Symbol path: srv*C:\Symbols*https://msvcrt.com

Ghidra:
  1. File → Import → tcpip.sys
  2. Format: PE, Language: x86:LE:64:default
  3. Analysis → Auto Analyze
  4. 安装 PDB Analyzer 插件（自动下载符号）

===== 初步观察 =====
:: 导入表关键函数（IDA: View → Open Subviews → Imports）
::   IoCreateDevice, IoDeleteDevice
::   PsSetCreateProcessNotifyRoutine
::   ObRegisterCallbacks
::   ZwOpenFile, ZwReadFile
:: 字符串: 设备名、注册表路径、错误信息
```

**验证手段：**
- [ ] IDA/Ghidra 成功加载驱动，函数列表非空
- [ ] PDB 符号加载成功，函数名已恢复
- [ ] 能找到 DriverEntry 函数入口

**可视化工具：**
- IDA Pro / Ghidra（主分析工具）
- CFF Explorer（查看 PE 头、导入表、节区）

---

### Day 148：分析 DriverEntry 和初始化

**知识范围：**
- DriverEntry 分析：参数（DriverObject, RegistryPath）、返回值
- 初始化序列：读取注册表配置 → 创建设备 → 注册回调 → 启动工作线程
- GSDriverEntry：GS cookie 初始化包装，真正的 DriverEntry 在其内部调用
- 注册表读取：ZwOpenKey/ZwQueryValueKey 读取服务配置
- 设备创建：IoCreateDevice + IoCreateSymbolicLink（找设备名）
- 全局变量识别：初始化时赋值的全局指针（设备对象、配置结构）

**学习目标：**
1. 完整分析目标驱动的 DriverEntry，理解初始化流程
2. 识别设备名、符号链接、注册的回调
3. 标记所有全局变量并命名

**任务：**
1. 在 IDA 中定位 DriverEntry（或 GSDriverEntry → 内部调用）
2. 逐步分析初始化代码，标注每个 API 调用的用途
3. 找到 IoCreateDevice 调用，提取设备名（UNICODE_STRING 参数）
4. 找到所有 PsSet*/ObRegister*/CmRegister* 调用
5. 识别并命名全局变量（g_DeviceObject、g_Config 等）
6. 绘制初始化流程图

**Demo：**
```
===== IDA 分析 DriverEntry =====

; 典型 DriverEntry 伪代码（IDA F5 反编译）
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    NTSTATUS status;

    // 1. 读取注册表配置
    status = ReadConfig(RegistryPath, &g_Config);
    if (!NT_SUCCESS(status)) return status;

    // 2. 创建设备
    RtlInitUnicodeString(&devName, L"\\Device\\TargetDev");
    status = IoCreateDevice(DriverObject, 0x100, &devName,
                            FILE_DEVICE_UNKNOWN, 0, FALSE, &g_DeviceObject);

    // 3. 创建符号链接
    RtlInitUnicodeString(&symLink, L"\\DosDevices\\TargetDev");
    IoCreateSymbolicLink(&symLink, &devName);

    // 4. 设置分发表
    DriverObject->MajorFunction[IRP_MJ_CREATE] = DispatchCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE] = DispatchClose;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DispatchControl;
    DriverObject->DriverUnload = DriverUnload;

    // 5. 注册回调
    PsSetCreateProcessNotifyRoutine(ProcessCallback, FALSE);
    PsSetLoadImageNotifyRoutine(ImageCallback);

    // 6. 启动工作线程
    PsCreateSystemThread(&hThread, ...WorkerThread, ...);

    return STATUS_SUCCESS;
}

===== 分析要点 =====
:: 在 IDA 中:
:: - 双击 IoCreateDevice 参数 → 找到设备名字符串
:: - 双击 MajorFunction 赋值 → 跳转到 Dispatch 函数
:: - 双击 PsSet* 参数 → 找到回调函数
:: - 对全局变量右键 → Rename → g_DeviceObject
```

**验证手段：**
- [ ] 能说出驱动的初始化步骤（至少 4 步）
- [ ] 能提取设备名和符号链接字符串
- [ ] 能列出所有注册的回调函数地址

**可视化工具：**
- IDA Pro / Ghidra（反编译视图 + 交叉引用）
- draw.io（初始化流程图）

---

### Day 149：识别 DispatchRoutine 分发表

**知识范围：**
- MajorFunction 数组：DRIVER_OBJECT 偏移 0x70 开始的 28 个函数指针
- 识别方法：DriverEntry 中 `DriverObject->MajorFunction[N] = Func` 模式
- IRP_MJ_CREATE(0)、IRP_MJ_CLOSE(2)、IRP_MJ_DEVICE_CONTROL(14) 最常见
- 默认处理：未设置的槽位指向 IopInvalidDeviceRequest
- 分析策略：先分析 DEVICE_CONTROL（功能核心），再看 CREATE/CLOSE
- 函数签名：`NTSTATUS Dispatch(PDEVICE_OBJECT, PIRP)`

**学习目标：**
1. 从 DriverEntry 中提取完整的 MajorFunction 分发表
2. 识别每个 Dispatch 函数处理的 IRP 类型
3. 重点标记 IRP_MJ_DEVICE_CONTROL 处理函数（功能核心）

**任务：**
1. 在 DriverEntry 中找到所有 MajorFunction 赋值语句
2. 建立分发表映射：IRP 类型 → 函数地址 → 函数名（自定义）
3. 快速浏览每个 Dispatch 函数的前几行，判断复杂度
4. 重点分析 IRP_MJ_DEVICE_CONTROL 处理函数的结构
5. 在 IDA 中为每个 Dispatch 函数设置有意义的名称
6. 如果有 FastIoDispatch，也一并分析

**Demo：**
```
===== 分发表提取 =====

; IDA 中 DriverEntry 的赋值模式:
mov [rcx+70h], rax    ; MajorFunction[0] = IRP_MJ_CREATE
mov [rcx+78h], rdx    ; MajorFunction[1] = IRP_MJ_CREATE_NAMED_PIPE
mov [rcx+80h], r8     ; MajorFunction[2] = IRP_MJ_CLOSE
...
mov [rcx+0E0h], r9    ; MajorFunction[14] = IRP_MJ_DEVICE_CONTROL

; 或者数组形式:
lea rax, DispatchTable
mov [rcx+70h], rax    ; 一次性拷贝整个表

===== 分发表映射 =====
┌────┬─────────────────────────┬──────────────────┬─────────┐
│ #  │ IRP 类型                │ 函数地址         │ 复杂度  │
├────┼─────────────────────────┼──────────────────┼─────────┤
│ 0  │ IRP_MJ_CREATE           │ 0x140001200      │ 低      │
│ 2  │ IRP_MJ_CLOSE            │ 0x140001300      │ 低      │
│ 14 │ IRP_MJ_DEVICE_CONTROL   │ 0x140001500      │ 高 ★   │
│ 3  │ IRP_MJ_READ             │ 0x140001800      │ 中      │
│ 4  │ IRP_MJ_WRITE            │ 0x140001A00      │ 中      │
└────┴─────────────────────────┴──────────────────┴─────────┘

; IRP_MJ_DEVICE_CONTROL 典型结构:
NTSTATUS DispatchControl(PDEVICE_OBJECT DevObj, PIRP Irp)
{
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = stack->Parameters.DeviceIoControl.IoControlCode;

    switch (ioctl) {
    case 0x222000: return HandleGetInfo(Irp);
    case 0x222004: return HandleSetConfig(Irp);
    case 0x222008: return HandleScanMemory(Irp);
    ...
    }
}
```

**验证手段：**
- [ ] 能列出完整的 MajorFunction 分发表（至少 CREATE/CLOSE/DEVICE_CONTROL）
- [ ] 能指出哪个 Dispatch 函数最复杂（通常是 DEVICE_CONTROL）
- [ ] 能在 IDA 中正确命名所有 Dispatch 函数

**可视化工具：**
- IDA Pro / Ghidra（交叉引用 + 反编译）
- 自制分发表（表格：IRP# → 函数名 → 功能描述）

---

### Day 150：分析 DEVICE_CONTROL 处理器

**知识范围：**
- IOCTL 码结构：CTL_CODE(DeviceType, Function, Method, Access) = 32 位编码
- 解码 CTL_CODE：DeviceType = (code >> 16) & 0xFFFF, Function = (code >> 2) & 0xFFF
- switch/case 识别：IDA 自动识别 switch 跳转表，显示所有 case 值
- 输入输出处理：根据 Method 位判断用 SystemBuffer 还是 MDL
- 功能推断：从 IOCTL 处理逻辑推断驱动功能（读内存、写配置、扫描等）
- 用户态接口重建：从 IOCTL 码和缓冲区结构推断用户态 API

**学习目标：**
1. 从 DEVICE_CONTROL 的 switch 中提取所有 IOCTL 码
2. 解码每个 IOCTL 的 DeviceType/Function/Method/Access
3. 分析每个 IOCTL 的功能，推断用户态接口

**任务：**
1. 在 IDA 中打开 DEVICE_CONTROL 处理函数，找到 switch 跳转表
2. 列出所有 IOCTL 码（case 值），用 CTL_CODE 宏解码
3. 对每个 IOCTL：分析输入缓冲区结构、输出缓冲区结构、核心逻辑
4. 重建用户态接口：定义 IOCTL 宏和输入输出结构体
5. 编写用户态测试代码验证接口（如果是公开驱动）
6. 记录功能映射表：IOCTL → 功能 → 输入 → 输出

**Demo：**
```c
// ===== IOCTL 解码 =====
// CTL_CODE 编码:
// Bits 31-16: DeviceType
// Bits 15-14: Access (0=ANY, 1=READ, 2=WRITE, 3=READ|WRITE)
// Bits 13-2:  Function Code
// Bits 1-0:   Method (0=BUFFERED, 1=IN_DIRECT, 2=OUT_DIRECT, 3=NEITHER)

// 示例: 0x222008
// DeviceType = (0x222008 >> 16) & 0xFFFF = 0x22 (FILE_DEVICE_UNKNOWN)
// Access     = (0x222008 >> 14) & 0x3    = 0 (FILE_ANY_ACCESS)
// Function   = (0x222008 >> 2) & 0xFFF   = 0x802
// Method     = 0x222008 & 0x3             = 0 (METHOD_BUFFERED)

// ===== 重建的接口定义 =====
#define IOCTL_GET_PROCESS_LIST \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)
    // = 0x222000

#define IOCTL_READ_MEMORY \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)
    // = 0x222004

#define IOCTL_PROTECT_PROCESS \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x802, METHOD_BUFFERED, FILE_ANY_ACCESS)
    // = 0x222008

// ===== 输入输出结构（从分析推断）=====
typedef struct _READ_MEMORY_REQUEST {
    ULONG ProcessId;
    ULONG64 Address;
    ULONG Size;
} READ_MEMORY_REQUEST;

typedef struct _PROTECT_REQUEST {
    ULONG ProcessId;
    BOOLEAN Enable;
} PROTECT_REQUEST;
```

```
===== IDA 分析技巧 =====
:: 1. 找到 switch: 看 cmp reg, max_case + ja default
:: 2. IDA 自动创建跳转表: 右键 → Create Switch Idiom
:: 3. 每个 case 分支: F5 反编译，分析逻辑
:: 4. 缓冲区访问: 找 Irp->AssociatedIrp.SystemBuffer (偏移 0x18)
:: 5. 结构体推断: 从偏移访问模式推断字段布局
```

**验证手段：**
- [ ] 能列出所有 IOCTL 码并正确解码
- [ ] 能推断每个 IOCTL 的输入输出结构体
- [ ] 能描述驱动的核心功能（如：进程保护、内存读取）

**可视化工具：**
- IDA Pro / Ghidra（switch 跳转表 + 反编译）
- 自制 IOCTL 表（Excel：IOCTL码 | 功能 | 输入结构 | 输出结构）

---

### Day 151：识别回调注册和检测逻辑

**知识范围：**
- 回调注册识别：搜索导入表中的 PsSet*、ObRegister*、CmRegister* 调用
- 回调函数分析：从注册调用回溯找到回调函数体
- 检测逻辑模式：遍历进程列表、检查模块、验证签名、比较哈希
- 黑名单/白名单：字符串引用（进程名、路径、签名者）
- 工作线程：PsCreateSystemThread 创建的后台扫描线程
- 通信机制：回调收集信息 → 全局队列 → 工作线程处理 → 用户态报告

**学习目标：**
1. 找到驱动中所有回调注册点并分析回调逻辑
2. 识别检测算法（进程扫描、模块验证、行为检测）
3. 理解检测信息如何传递到用户态组件

**任务：**
1. 在导入表中搜索所有 PsSet*/Ob*/Cm* 函数，标记调用位置
2. 对每个回调函数进行 F5 反编译，分析检测逻辑
3. 搜索字符串：进程名（"cheat.exe"）、路径、注册表键
4. 找到工作线程入口，分析周期性扫描逻辑
5. 识别用户态通信：共享内存、DeviceIoControl、命名管道
6. 绘制检测流程图：事件触发 → 回调 → 检测 → 报告

**Demo：**
```
===== IDA 搜索策略 =====

:: 1. 导入表搜索 (View → Imports)
::    过滤: PsSet, ObRegister, CmRegister, FltRegister
::    结果:
::    PsSetCreateProcessNotifyRoutine  → xref → sub_140002000
::    PsSetLoadImageNotifyRoutine      → xref → sub_140002100
::    ObRegisterCallbacks              → xref → sub_140002200

:: 2. 字符串搜索 (Search → Text)
::    "cheat" → 黑名单进程名列表
::    "\\Device\\" → 设备名
::    "Protected" → 保护逻辑相关

:: 3. 回调函数分析示例（反编译）
void __fastcall ProcessCallback(HANDLE ParentId, HANDLE ProcessId, BOOLEAN Create)
{
    if (!Create) return;

    PEPROCESS proc;
    PsLookupProcessByProcessId(ProcessId, &proc);
    char* name = PsGetProcessImageFileName(proc);

    // 黑名单检查
    if (IsBlacklisted(name)) {
        // 标记进程
        AddToDetectedList(ProcessId, name);
        // 通知用户态
        NotifyUserMode(DETECT_PROCESS, ProcessId);
    }

    ObDereferenceObject(proc);
}

:: 4. 检测逻辑模式
:: - 进程名哈希比较（避免明文字符串）
:: - 模块签名验证（WinVerifyTrust）
:: - 内存特征扫描（在进程回调中扫描目标进程内存）
:: - 行为检测（远程线程、DLL 注入模式）
```

**验证手段：**
- [ ] 能找到所有回调注册点（至少 2 个）
- [ ] 能描述至少一种检测算法的工作流程
- [ ] 能识别用户态通信机制

**可视化工具：**
- IDA Pro / Ghidra（交叉引用图 + 调用图）
- draw.io（检测流程图：触发→分析→判定→响应）

---

### Day 152：编写逆向分析报告

**知识范围：**
- 分析报告结构：概述、初始化、通信接口、检测机制、对抗思路
- 功能清单：驱动提供的所有功能（保护、检测、通信）
- 接口文档：IOCTL 码、输入输出结构、调用示例
- 检测方法总结：每种检测的触发条件、判定逻辑、响应方式
- 用户态组件：配套 EXE/DLL 的功能和通信方式
- 报告质量：可复现（包含地址、偏移）、有代码片段、有流程图

**学习目标：**
1. 完成一份结构完整的驱动逆向分析报告
2. 报告包含：功能列表、IOCTL 接口、检测逻辑、架构图
3. 报告可被他人阅读后理解驱动的完整功能

**任务：**
1. 整理所有分析成果：DriverEntry 流程、分发表、IOCTL 列表
2. 绘制架构图：用户态组件 ↔ 驱动 ↔ 系统回调
3. 编写功能清单表格：功能 | 实现方式 | 相关函数
4. 编写检测机制章节：每种检测的触发→判定→响应流程
5. 编写接口文档：IOCTL 定义 + 结构体 + 调用示例
6. 自查：让同学/朋友阅读报告，验证可理解性

**Demo：**
```markdown
# [驱动名] 逆向分析报告

## 1. 概述
- 文件: tcpip.sys / 目标驱动.sys
- 大小: 1.2 MB
- 类型: 内核驱动 (KMDF/WDM)
- 功能: [一句话描述]

## 2. 初始化流程
DriverEntry (0x140001000):
  1. 读取注册表配置 → g_Config
  2. 创建设备 \Device\XXX
  3. 注册 5 个回调
  4. 启动 2 个工作线程

## 3. 通信接口
| IOCTL      | 功能         | 输入              | 输出           |
|------------|-------------|-------------------|----------------|
| 0x222000   | 获取版本     | 无                | VERSION_INFO   |
| 0x222004   | 读取内存     | READ_REQ          | 数据           |
| 0x222008   | 保护进程     | PROTECT_REQ       | 状态           |

## 4. 检测机制
### 4.1 进程黑名单
- 触发: PsSetCreateProcessNotifyRoutine
- 判定: 进程名 SHA256 与内置列表比较
- 响应: 标记 + 通知用户态

### 4.2 模块完整性
- 触发: PsSetLoadImageNotifyRoutine
- 判定: 验证 PE 签名
- 响应: 阻止加载（Ex版本）/ 记录

## 5. 架构图
[用户态EXE] ←DeviceIoControl→ [驱动] ←回调→ [系统事件]
```

**验证手段：**
- [ ] 报告包含完整的 IOCTL 接口表（至少 3 个 IOCTL）
- [ ] 报告包含至少 2 种检测机制的详细分析
- [ ] 他人阅读后能理解驱动的核心功能

**可视化工具：**
- IDA Pro / Ghidra（截图嵌入报告）
- draw.io / Mermaid（架构图 + 流程图）

---

### 第 25 周验收标准

| 验收项 | 标准 |
|--------|------|
| 目标选择 | 驱动成功加载到 IDA/Ghidra，符号恢复 |
| DriverEntry | 完整分析初始化流程，提取设备名和回调 |
| 分发表 | 列出所有 MajorFunction 映射 |
| IOCTL 分析 | 解码所有 IOCTL，推断输入输出结构 |
| 检测逻辑 | 识别至少 2 种检测机制 |
| 分析报告 | 完成结构化报告，可被他人理解 |

---

## 第 26 周：反作弊概览 + 阶段总结（Day 153-158）

---

### Day 153：用户态反作弊技术

**知识范围：**
- 完整性检查：CRC/哈希校验自身代码段，检测 Inline Hook 和补丁
- 窗口检测：EnumWindows/FindWindow 检测调试器、作弊工具窗口
- 时间检测：QueryPerformanceCounter 间隔检测（单步调试会导致时间异常）
- 模块枚举：遍历 PEB.LoaderData 检测注入的 DLL
- 父进程检查：验证自身父进程是否为合法启动器
- 内存扫描：在自身进程内搜索已知特征码（Cheat Engine 签名等）

**学习目标：**
1. 理解用户态反作弊的 5+ 种常见检测技术
2. 能分析简单的用户态反作弊样本（如 CrackMe 级别）
3. 理解每种检测的绕过思路（学术目的）

**任务：**
1. 整理用户态反作弊技术清单（至少 6 种）
2. 编写 Demo：CRC 完整性检查（检测代码段是否被修改）
3. 编写 Demo：时间检测（rdtsc 间隔 > 阈值则报警）
4. 编写 Demo：模块枚举检测（遍历 PEB 找未知 DLL）
5. 分析一个公开的用户态反作弊样本（如有）
6. 对比用户态 vs 内核态反作弊的优劣

**Demo：**
```c
// ===== 用户态反作弊 Demo =====
#include <windows.h>
#include <stdio.h>
#include <intrin.h>

// 1. 时间检测（反单步调试）
BOOL TimingCheck()
{
    ULONGLONG start = __rdtsc();
    // 执行一些正常操作
    volatile int x = 0;
    for (int i = 0; i < 100; i++) x += i;
    ULONGLONG end = __rdtsc();

    // 正常执行 < 10000 cycles，单步调试 > 1000000 cycles
    if (end - start > 100000) {
        printf("[AC] Timing anomaly detected! (delta=%llu)\n", end - start);
        return TRUE;
    }
    return FALSE;
}

// 2. 模块枚举检测
BOOL ModuleCheck()
{
    PPEB peb = (PPEB)__readgsqword(0x60);
    PPEB_LDR_DATA ldr = peb->Ldr;
    PLIST_ENTRY head = &ldr->InMemoryOrderModuleList;
    PLIST_ENTRY entry = head->Flink;

    while (entry != head) {
        PLDR_DATA_TABLE_ENTRY mod = CONTAINING_RECORD(entry, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks);
        if (mod->FullDllName.Buffer) {
            // 检查是否在已知作弊工具列表中
            if (wcsstr(mod->FullDllName.Buffer, L"cheatengine") ||
                wcsstr(mod->FullDllName.Buffer, L"x64dbg")) {
                printf("[AC] Suspicious module: %ws\n", mod->FullDllName.Buffer);
                return TRUE;
            }
        }
        entry = entry->Flink;
    }
    return FALSE;
}

// 3. 窗口检测
BOOL CALLBACK EnumWindowsProc(HWND hwnd, LPARAM lParam)
{
    char title[256] = {0};
    GetWindowTextA(hwnd, title, sizeof(title));
    if (strstr(title, "Cheat Engine") || strstr(title, "x64dbg")) {
        printf("[AC] Suspicious window: %s\n", title);
        *(BOOL*)lParam = TRUE;
    }
    return TRUE;
}

int main()
{
    printf("=== Anti-Cheat Demo ===\n");
    TimingCheck();
    ModuleCheck();
    BOOL found = FALSE;
    EnumWindows(EnumWindowsProc, (LPARAM)&found);
    printf("Scan complete.\n");
    return 0;
}
```

**验证手段：**
- [ ] 时间检测在正常运行时不报警，用调试器单步时报警
- [ ] 模块枚举能检测到已加载的特定 DLL
- [ ] 能说出用户态反作弊的至少 3 种局限性

**可视化工具：**
- Visual Studio（编译运行 Demo）
- x64dbg（观察反作弊检测逻辑的执行）

---

### Day 154：内核态反作弊技术

**知识范围：**
- 签名验证：驱动加载时验证所有内核模块的数字签名
- 回调移除检测：周期性检查回调数组，发现被摘除则报警
- DKOM 检测：对比 ActiveProcessLinks 遍历和 PsGetNextProcess 结果
- HVCI（Hypervisor-protected Code Integrity）：虚拟化保护代码完整性
- 内存扫描：在内核态扫描用户进程内存（KeStackAttachProcess + 特征码）
- 硬件断点检测：读取 DR0-DR3 寄存器，检测硬件断点

**学习目标：**
1. 理解内核态反作弊的 5+ 种高级检测技术
2. 理解 HVCI 如何使内核 Hook 更加困难
3. 能分析内核反作弊驱动的回调移除检测逻辑

**任务：**
1. 整理内核态反作弊技术清单
2. 编写 Demo：回调完整性检查（验证自己注册的回调还在数组中）
3. 编写 Demo：DKOM 检测（对比两种进程遍历结果）
4. 了解 HVCI：阅读 Microsoft 文档，理解 VBS 如何保护内核
5. 理解硬件断点检测：读取 DR 寄存器
6. 对比内核态 vs 用户态反作弊的检测能力

**Demo：**
```c
// ===== 内核态反作弊检测 Demo =====
#include <ntddk.h>

// 1. 回调完整性检查
// 保存注册时的回调地址，周期性验证
typedef struct _CALLBACK_INTEGRITY {
    PVOID RegisteredAddress;
    BOOLEAN IsActive;
} CALLBACK_INTEGRITY;

CALLBACK_INTEGRITY g_Callbacks[4];

BOOLEAN CheckCallbackIntegrity()
{
    // 遍历 PspCreateProcessNotifyRoutine 数组
    // 验证我们的回调地址仍然存在
    // 如果被摘除 → 报警
    // 注意：数组地址需要动态获取（非导出）
    return TRUE;
}

// 2. DKOM 检测（对比遍历）
ULONG CountProcessesByLinks()
{
    ULONG count = 0;
    PEPROCESS sys = PsInitialSystemProcess;
    PLIST_ENTRY head = (PLIST_ENTRY)((PUCHAR)sys + 0x448);
    PLIST_ENTRY entry = head->Flink;
    while (entry != head) {
        count++;
        entry = entry->Flink;
    }
    return count;
}

ULONG CountProcessesByApi()
{
    ULONG count = 0;
    PEPROCESS proc = NULL;
    // PsGetNextProcess 需要引用
    for (proc = PsInitialSystemProcess;
         proc != NULL;
         proc = PsGetNextProcess(proc)) {
        count++;
        ObDereferenceObject(proc);
    }
    return count;
}

BOOLEAN DetectDKOM()
{
    ULONG byLinks = CountProcessesByLinks();
    ULONG byApi = CountProcessesByApi();

    if (byLinks != byApi) {
        DbgPrint("[AC-KERNEL] DKOM detected! Links=%lu, API=%lu\n",
                 byLinks, byApi);
        return TRUE;  // 有进程被摘链隐藏
    }
    return FALSE;
}

// 3. 硬件断点检测
BOOLEAN DetectHardwareBreakpoints()
{
    // 读取 DR0-DR3（需要在当前线程上下文）
    ULONG64 dr0 = __readdr(0);
    ULONG64 dr1 = __readdr(1);
    ULONG64 dr2 = __readdr(2);
    ULONG64 dr3 = __readdr(3);

    if (dr0 || dr1 || dr2 || dr3) {
        DbgPrint("[AC-KERNEL] Hardware breakpoint detected! DR0=%p\n", (PVOID)dr0);
        return TRUE;
    }
    return FALSE;
}
```

```
===== HVCI 概述 =====
:: HVCI (Hypervisor-protected Code Integrity):
:: - 基于 VBS (Virtualization-Based Security)
:: - 内核代码页设为只读（通过 EPT）
:: - 即使 Ring 0 也无法修改代码页
:: - 新驱动必须签名才能映射
:: - 使 Inline Hook / 代码补丁完全不可行

:: 检查 HVCI 状态:
:: 注册表: HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard
::   EnableVirtualizationBasedSecurity = 1
::   HypervisorEnforcedCodeIntegrity = 1
```

**验证手段：**
- [ ] 能解释 DKOM 检测的原理（两种遍历结果不一致）
- [ ] 能说出 HVCI 如何阻止内核代码修改
- [ ] 能列出内核态反作弊的至少 4 种检测技术

**可视化工具：**
- WinDbg Preview（验证 DR 寄存器、进程计数）
- Microsoft Docs（HVCI/VBS 架构图）

---

### Day 155：绕过概念（学术）

**知识范围：**
- Manual Map（手动映射）：不通过 LoadLibrary，手动将 DLL 映射到进程内存
- Direct Syscall：直接执行 syscall 指令，绕过 ntdll 中的 Hook
- EPT Hook：利用虚拟化 EPT 页表实现隐藏 Hook（读写分离）
- 未导出 API 调用：动态解析 ntoskrnl 未导出函数地址
- 注意：这些内容仅供学术理解，不用于实际对抗
- 法律边界：绕过反作弊可能违反 ToS 和法律，仅学习原理

**学习目标：**
1. 理解 Manual Map、Direct Syscall、EPT Hook 的基本原理
2. 能解释每种技术为什么能绕过对应检测
3. 明确学术研究与实际使用的边界

**任务：**
1. 阅读 Manual Map 原理文章，理解 PE 加载器的工作方式
2. 理解 Direct Syscall：为什么绕过 ntdll 能避免用户态 Hook
3. 理解 EPT Hook：虚拟化如何提供读写分离的内存视图
4. 对比三种技术的检测难度和适用场景
5. 讨论：反作弊如何检测这些绕过（签名扫描、调用栈验证、计时）
6. 明确学习边界：理解原理 vs 实际使用的法律和道德约束

**Demo：**
```
===== 概念图解（仅原理，无实际代码）=====

--- Manual Map 原理 ---
正常加载:
  LoadLibrary → ntdll!LdrLoadDll → 映射PE → 调用DllMain
  (触发 PsSetLoadImageNotifyRoutine 回调)

Manual Map:
  分配内存 → 拷贝PE节 → 修复重定位 → 解析导入 → 调用入口
  (不经过 LdrLoadDll，不触发映像回调)
  检测: 扫描进程内存中的 PE 头特征 (MZ/PE)

--- Direct Syscall 原理 ---
正常调用:
  用户代码 → kernel32!CreateFile → ntdll!NtCreateFile → syscall
  (如果 ntdll 被 Hook，调用会被拦截)

Direct Syscall:
  用户代码 → 自己的 syscall stub (mov eax, 55h; syscall)
  (绕过 ntdll，直接进内核)
  检测: 验证 syscall 指令的返回地址是否在 ntdll 范围内

--- EPT Hook 原理 ---
传统 Hook:
  修改代码页第一个字节为 JMP → PatchGuard 检测 / 完整性校验发现

EPT Hook:
  设置 EPT 页表: 读/执行 → 原始页面, 写 → 修改页面
  CPU 执行时看到原始代码，但写入时修改的是影子页面
  检测: 需要 Hypervisor 级别的检测（或计时攻击）
```

**验证手段：**
- [ ] 能解释 Manual Map 为什么不触发映像加载回调
- [ ] 能解释 Direct Syscall 为什么能绕过 ntdll Hook
- [ ] 能说出每种绕过技术对应的检测方法

**可视化工具：**
- draw.io（三种技术的对比流程图）
- 学术文章/白皮书（参考阅读）

---

### Day 156：Hypervisor 基础

**知识范围：**
- VT-x 虚拟化：Intel 硬件虚拟化扩展，VMX root/non-root 模式
- VMCS（Virtual Machine Control Structure）：控制 VM Entry/Exit 的数据结构
- EPT（Extended Page Tables）：二级地址翻译，GPA → HPA
- VM Exit：客户机触发特定事件时陷入 Hypervisor（MSR 访问、I/O、HLT）
- HVCI 实现：Windows 使用 Hypervisor 将内核代码页设为 EPT 只读
- Type-1 vs Type-2：Hyper-V（Type-1）vs VMware（Type-2）

**学习目标：**
1. 理解 VT-x 的 VMX root/non-root 双模式架构
2. 理解 EPT 如何实现内存隔离和 HVCI 保护
3. 能解释为什么 Hypervisor 使传统内核 Hook 失效

**任务：**
1. 阅读 Intel SDM Volume 3 Chapter 23-33（VMX 概述）
2. 理解 VM Entry/VM Exit 的触发条件和处理流程
3. 理解 EPT 页表结构：4 级翻译（PML4→PDPT→PD→PT）+ 权限位
4. 理解 HVCI：EPT 将代码页设为 X+R（可执行可读），W 触发 VM Exit
5. 了解 Windows Hypervisor Platform API（WHvCreatePartition 等）
6. 讨论：Hypervisor 级反作弊（如 Vanguard）的优势

**Demo：**
```
===== VT-x 架构概览 =====

┌─────────────────────────────────────────────────┐
│              VMX Root Mode (Hypervisor)          │
│  ┌───────────────────────────────────────────┐  │
│  │  VMCS: 控制 VM Entry/Exit 行为            │  │
│  │  EPT Pointer: 指向 EPT 页表基址           │  │
│  │  Exit Controls: 哪些事件触发 VM Exit      │  │
│  └───────────────────────────────────────────┘  │
│                    ↕ VM Entry / VM Exit          │
├─────────────────────────────────────────────────┤
│           VMX Non-Root Mode (Guest)              │
│  ┌───────────────────────────────────────────┐  │
│  │  Ring 0: Windows Kernel (ntoskrnl)        │  │
│  │  Ring 3: User Applications                │  │
│  │  以为自己在物理机上运行                    │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘

===== EPT 翻译 =====
Guest Virtual Address (GVA)
    → Guest Page Table (CR3)
        → Guest Physical Address (GPA)
            → EPT (EPTP)
                → Host Physical Address (HPA)

EPT 权限位:
  Read (R) / Write (W) / Execute (X)
  HVCI: 代码页 = R+X (无W) → 写入触发 EPT Violation → VM Exit

===== WinDbg 查看虚拟化状态 =====
0: kd> !vm
:: 显示虚拟化状态

0: kd> r cr4
:: CR4.VMXE (bit 13) = 1 表示 VMX 已启用
```

**验证手段：**
- [ ] 能画出 VMX root/non-root 架构图
- [ ] 能解释 EPT 如何实现 HVCI（代码页只读）
- [ ] 能说出 VM Exit 的至少 3 种触发条件

**可视化工具：**
- draw.io（VT-x 架构图 + EPT 翻译流程图）
- Intel SDM（参考手册）

---

### Day 157：整理阶段 3 笔记

**知识范围：**
- WinDbg 命令速查表：按功能分类（进程/线程/内存/模块/IRP/对象）
- 驱动代码模板库：DriverEntry、Dispatch、IOCTL、回调注册
- 内核结构体速查：EPROCESS/ETHREAD/IRP/DEVICE_OBJECT 关键字段偏移
- 常见 BugCheck 对照表：0xA/0x1E/0x50/0x7E/0x109 参数含义
- 调试技巧总结：条件断点、日志断点、脚本、源码调试
- 学习资源整理：书籍、文档、视频、练习平台

**学习目标：**
1. 创建完整的 WinDbg 命令速查表（至少 30 个命令）
2. 整理可复用的驱动代码模板（至少 5 个模板）
3. 制作内核结构体快速参考卡片

**任务：**
1. 整理 WinDbg 命令表：按类别分组，每个命令附示例
2. 整理驱动模板：HelloDriver、IOCTL通信、过滤驱动、回调注册、进程枚举
3. 制作结构体卡片：EPROCESS/ETHREAD/IRP/DEVICE_OBJECT 关键字段
4. 整理 BugCheck 对照表：常见蓝屏代码和参数含义
5. 整理学习资源：推荐书籍、MSDN 文档、练习题目
6. 创建索引：所有实验代码的位置和用途

**Demo：**
```
===== WinDbg 命令速查表 =====

--- 进程/线程 ---
!process 0 0              列出所有进程
!process <addr> 7         进程详情+线程
!thread                   当前线程信息
!thread <addr>            指定线程
!teb                      线程环境块
!peb                      进程环境块

--- 内存/模块 ---
lm / lm m <name>         模块列表
!address <addr>          地址所属区域
db/dw/dd/dq <addr>      内存 dump
!pool <addr>             池分配信息
!heap -a <addr>          堆信息

--- 结构体 ---
dt nt!_EPROCESS <addr>   进程结构
dt nt!_IRP <addr>        IRP 结构
!devobj <addr/name>      设备对象
!drvobj <name> 2         驱动对象+分发表
!object <addr>           对象头
!handle 0 f <proc>       句柄表

--- 调试控制 ---
bp / bu / ba             断点（软件/未加载/硬件）
bl / bc / bd / be        断点管理
k / kv / kn              调用栈
p / t / gu               单步
g / gc                   继续
.reload /f <module>      重载符号

--- IRP/I/O ---
!irp <addr>              IRP 详情
!devstack <name>         设备栈
!irpfind                 搜索 IRP
!ioqueue                 I/O 队列

--- 系统信息 ---
!sysinfo machine         机器信息
!irql                    当前 IRQL
!error <code>            错误码解释
!analyze -v              自动分析蓝屏
```

```
===== 驱动模板索引 =====
1. HelloDriver     - 最小驱动 (DriverEntry + Unload + DbgPrint)
2. IoctlDriver     - 用户态通信 (设备+符号链接+DeviceIoControl)
3. DiskFilter      - 过滤驱动 (IoAttachDevice + 转发IRP)
4. ProcEnum        - 进程枚举 (ActiveProcessLinks遍历)
5. ProcessGuard    - 进程保护 (ObCallback + ThreadNotify)
6. Callbacks       - 回调集合 (Process/Thread/Image/Registry)
```

**验证手段：**
- [ ] 速查表包含至少 30 个 WinDbg 命令，每个有示例
- [ ] 驱动模板可直接编译运行（无遗漏代码）
- [ ] 结构体卡片包含当前系统版本的关键偏移

**可视化工具：**
- Notion / Obsidian（知识库整理）
- 打印版速查卡（A4 双面，贴在显示器旁）

---

### Day 158：三阶段全面回顾

**知识范围：**
- 阶段 1 回顾（Week 1-8）：x86/x64 汇编、PE 格式、用户态调试、基础逆向
- 阶段 2 回顾（Week 9-18）：Windows API、进程/线程、DLL 注入、Hook、网络协议
- 阶段 3 回顾（Week 19-26）：内核调试、驱动开发、IRP、对象模型、回调、SSDT
- 技能矩阵：评估每个领域的掌握程度（入门/熟练/精通）
- 薄弱环节识别：哪些主题需要额外练习
- 未来方向：漏洞研究、恶意软件分析、安全产品开发、CTF 竞赛

**学习目标：**
1. 完成三阶段技能自评，识别薄弱环节
2. 制定后续学习方向（至少 2 个方向）
3. 整理所有实验代码和笔记为可检索的知识库

**任务：**
1. 制作技能矩阵：列出所有学过的主题，自评掌握程度（1-5 分）
2. 识别最薄弱的 3 个领域，制定补强计划
3. 回顾所有实验代码，确保可编译运行
4. 选择未来方向：漏洞研究 / 恶意软件分析 / 安全产品 / CTF
5. 为选定方向列出下一步学习资源（书籍、课程、练习）
6. 写一篇 158 天学习总结（个人博客或笔记）

**Demo：**
```
===== 技能矩阵（自评模板）=====

┌─────────────────────────────┬─────┬──────────────────────┐
│ 领域                        │ 评分│ 备注                 │
├─────────────────────────────┼─────┼──────────────────────┤
│ x86/x64 汇编               │ 4/5 │ 复杂 SIMD 需加强     │
│ PE 格式                    │ 5/5 │ 完全掌握             │
│ WinDbg 用户态调试           │ 4/5 │ 脚本化需加强         │
│ IDA/Ghidra 逆向            │ 4/5 │ 大型二进制需更多练习 │
│ Windows API 内部机制        │ 4/5 │ COM 部分薄弱         │
│ DLL 注入/Hook              │ 4/5 │ 理解原理，实践充足   │
│ WinDbg 内核调试            │ 3/5 │ 需要更多实战         │
│ 驱动开发                   │ 3/5 │ 基础扎实，复杂驱动需加强│
│ IRP/I/O 模型              │ 4/5 │ 过滤驱动理解良好     │
│ 内核对象模型               │ 4/5 │ 偏移需动态获取       │
│ 回调机制                   │ 4/5 │ 综合应用熟练         │
│ SSDT/系统调用              │ 4/5 │ 流程清晰             │
│ 驱动逆向                   │ 3/5 │ 需要更多真实样本     │
│ 反作弊/对抗                │ 3/5 │ 理论理解，实践有限   │
│ Hypervisor                 │ 2/5 │ 概念理解，未动手     │
└─────────────────────────────┴─────┴──────────────────────┘

===== 未来方向选项 =====
A. 漏洞研究:
   - Windows 内核漏洞 (CVE 分析)
   - Fuzzing (WinAFL, kAFL)
   - 利用开发 (HEVD 练习)

B. 恶意软件分析:
   - Rootkit 分析
   - Bootkit/UEFI
   - 沙箱开发

C. 安全产品开发:
   - EDR 开发
   - 反作弊系统
   - 虚拟化安全

D. CTF/竞赛:
   - pwnable.kr / hackthebox
   - Windows 内核 CTF
   - 逆向工程竞赛
```

**验证手段：**
- [ ] 技能矩阵完成，至少 15 个领域有评分
- [ ] 识别出 3 个薄弱环节并有补强计划
- [ ] 选定至少 1 个未来方向并列出了学习资源

**可视化工具：**
- Notion / Obsidian（知识库 + 技能矩阵）
- 思维导图（XMind：三阶段知识体系全景图）

---

### 第 26 周验收标准

| 验收项 | 标准 |
|--------|------|
| 用户态反作弊 | 能说出 6 种检测技术并编写至少 2 种 Demo |
| 内核态反作弊 | 能解释 DKOM 检测、HVCI、回调完整性检查 |
| 绕过概念 | 能解释 Manual Map/Direct Syscall/EPT Hook 原理 |
| Hypervisor | 能画出 VT-x 架构图，解释 EPT 和 HVCI |
| 笔记整理 | WinDbg 速查表 + 驱动模板 + 结构体卡片完成 |
| 阶段总结 | 技能矩阵完成，未来方向确定 |

---

## 阶段 3 总验收

完成以下全部即为阶段 3 通过：

1. **环境**：双 VM 内核调试环境 5 分钟内搭建完成
2. **驱动开发**：独立完成含 IOCTL 通信 + 回调注册的驱动
3. **WinDbg**：不看笔记完成进程追踪 + IRP 分析 + 设备栈调试
4. **逆向**：完成一个真实驱动的分析报告
5. **理论**：能口头讲解 syscall 流程、IRP 生命周期、PatchGuard 原理
6. **代码库**：至少 6 个可编译的驱动模板 + 用户态测试程序