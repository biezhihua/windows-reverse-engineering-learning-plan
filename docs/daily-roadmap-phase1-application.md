# 阶段 1：应用层逆向 — 逐日详细计划（第 5-12 周）

> 每天 2-3 小时 | 主线阶段，投入最多时间 | 工具：Cheat Engine + Ghidra + x64dbg + Frida

---

## 第 5 周：Cheat Engine 教程 Step 1-7（Day 27-32）

---

### Day 27：CE 安装 + Step 1-2（精确值搜索 int）

**知识范围：**
- Cheat Engine 安装配置（官网下载、避免捆绑软件、以管理员身份运行）
- CE 进程附加机制（OpenProcess + ReadProcessMemory 原理）
- 内存扫描类型：Exact Value / Value between / Unknown initial value
- 数据类型选择：4 Bytes (int32) vs 2 Bytes vs 8 Bytes
- 扫描流程：First Scan → 改变值 → Next Scan 逐步缩小范围
- 地址锁定（Lock）与修改（Change）的底层实现（WriteProcessMemory）

**学习目标：**
1. 能在 60 秒内完成 CE 附加进程 → 精确搜索 → 锁定值的全流程
2. 能解释 First Scan 与 Next Scan 在内存空间中的过滤逻辑
3. 能区分 Value Type 中 4 Bytes / Float / Double 的适用场景

**任务：**
1. 从 https://cheatengine.org 下载 CE 最新版，安装时取消所有捆绑选项，以管理员身份启动
2. 打开 CE 自带 Tutorial（Help → Cheat Engine Tutorial），阅读 Step 1 欢迎页
3. 进入 Step 2：记录初始 HP 值（如 100），点击 "Hit me" 使值变化
4. 在 CE 中选择 Value Type = 4 Bytes，输入当前值执行 First Scan
5. 回到 Tutorial 再次点击 "Hit me"，输入新值执行 Next Scan，直到左侧仅剩 1 个地址
6. 双击地址加入下方列表，勾选锁定，将值改为 5000，点击 Tutorial 的 "Next" 验证通过

**Demo：**

```
=== CE Tutorial Step 2 操作流程 ===

1. 打开 Tutorial，Step 2 页面显示：HP = 100
2. CE 主界面：
   - 点击左上角电脑图标 → 选择 "CETutorial-x86_64.exe" 进程
   - Value Type: 4 Bytes
   - Scan Type: Exact Value
   - 输入框: 100
   - 点击 [First Scan]
   - 左侧 Found 列表出现大量地址（如 23 个）

3. 回到 Tutorial，点击 [Hit me]，HP 变为 96
4. CE 中：
   - 输入框改为: 96
   - 点击 [Next Scan]
   - 左侧仅剩 1-2 个地址

5. 双击地址 → 加入下方地址列表
6. 勾选左侧锁定框 → 双击 Value 列 → 输入 5000
7. 回到 Tutorial → HP 显示 5000 → 点击 [Next] → 进入 Step 3

=== 底层原理 ===
First Scan: 遍历目标进程全部可读写内存页，记录所有 == 100 的 4字节地址
Next Scan:  仅对上次结果列表中的地址重新读取，过滤 != 96 的
```

**验证手段：**
- [ ] Tutorial Step 2 页面显示 "Step 2: Done" 并自动跳转 Step 3
- [ ] 锁定后连续点击 "Hit me" 5 次，HP 值始终不变
- [ ] 能口头解释 First Scan 和 Next Scan 的内存过滤区别

**可视化工具：**
- Cheat Engine 主界面（地址列表 + 内存扫描面板）
- Process Hacker（观察 CE 对目标进程的句柄：OpenProcess 权限）

---

### Day 28：Step 3（未知初始值）+ Step 4（浮点数）

**知识范围：**
- Unknown initial value 扫描模式：首次扫描记录全部内存快照
- 变化方向过滤：Increased / Decreased / Changed / Unchanged
- 浮点数内存表示（IEEE 754 单精度/双精度）
- Float vs Double 的精度差异与搜索陷阱
- 扫描对齐（Alignment）：4 字节对齐对搜索速度的影响
- 多次 "Changed/Unchanged" 交替缩小范围的策略

**学习目标：**
1. 能在不知道初始值的情况下，通过 3-5 次 Changed/Unchanged 过滤定位目标地址
2. 能正确选择 Float 或 Double 类型搜索浮点数值
3. 能解释为什么浮点搜索有时需要用 "Value between" 而非精确值

**任务：**
1. 进入 Tutorial Step 3：观察 HP 值（显示为 ???），理解初始值未知
2. CE 中选择 Scan Type = Unknown initial value，Value Type = 4 Bytes，执行 First Scan
3. 点击 "Hit me"，选择 Scan Type = Decreased value，执行 Next Scan
4. 重复 2-3 次 Decreased 过滤，直到地址数 < 10，逐个尝试锁定
5. 通过 Step 3 后进入 Step 4：观察 HP 和 Ammo 的浮点特征（如 5000.0、100.0）
6. 分别用 Float 和 Double 搜索 HP 与 Ammo，锁定后通过 Step 4

**Demo：**

```
=== Step 3: Unknown Initial Value ===

1. Tutorial Step 3: HP = ??? (每次重启随机)
2. CE 设置:
   - Scan Type: Unknown initial value
   - Value Type: 4 Bytes
   - 点击 [First Scan]  → Found: ~150,000 地址（全部内存快照）

3. 点击 Tutorial [Hit me] → HP 减少
4. CE: Scan Type 改为 "Decreased value" → [Next Scan] → Found: ~800
5. 再次 [Hit me] → "Decreased value" → [Next Scan] → Found: ~40
6. 不点击 → "Unchanged value" → [Next Scan] → Found: ~8
7. 逐个双击尝试锁定，找到正确地址 → 锁定为 5000 → [Next]

=== Step 4: Floats ===

Tutorial 显示: Health = 5000  Ammo = 100

Health (Float):
- Value Type: Float
- 输入: 5000
- First Scan → 通常 1-3 个结果
- 锁定为 99999

Ammo (Double):
- Value Type: Double
- 输入: 100
- First Scan → 通常 1-3 个结果
- 锁定为 9999

注意: 如果 Float 搜不到，尝试 Double；反之亦然
```

**验证手段：**
- [ ] Step 3 和 Step 4 均显示 "Done"，成功进入 Step 5
- [ ] 能解释 Unknown initial value 首次扫描为何耗时较长（全内存快照）
- [ ] 能说明 Float 和 Double 在内存中分别占 4/8 字节

**可视化工具：**
- Cheat Engine（Scan Type 下拉菜单切换演示）
- Windows 计算器（程序员模式，查看 IEEE 754 浮点二进制表示）

---

### Day 29：Step 5（代码注入：NOP 伤害指令）

**知识范围：**
- "Find out what writes to this address" 功能原理（硬件断点 / 调试器附加）
- 反汇编窗口解读：识别 `sub [rax],ecx` / `mov [rdx],eax` 等写入指令
- NOP（0x90）指令填充：消除伤害逻辑
- 代码注入（Code Injection）基本概念：修改 .text 段指令
- CE Auto Assemble 初步：enable/disable 脚本结构
- 内存保护属性：PAGE_EXECUTE_READWRITE 的必要性

**学习目标：**
1. 能使用 "Find out what writes" 定位修改 HP 的汇编指令
2. 能用 NOP 替换伤害指令使 HP 不再减少
3. 能理解代码注入的 enable/disable 框架（保存原始字节 → 写入跳转 → 恢复）

**任务：**
1. 进入 Tutorial Step 5：HP = 100，每次 "Hit me" 减少
2. 用 Day 27 方法找到 HP 地址，加入地址列表
3. 右键地址 → "Find out what writes to this address" → 附加调试器
4. 点击 "Hit me"，CE 弹出指令列表，记录写入指令（如 `sub [rsi+0x18],eax`）
5. 选中该指令 → 点击 "Replace with code that does nothing"（NOP）
6. 验证 HP 不再减少，点击 "Next" 通过 Step 5；然后用 Auto Assemble 脚本重做一遍

**Demo：**

```
=== Step 5: 代码注入 NOP ===

1. 找到 HP 地址: 0x00D3A4C0
2. 右键 → "Find out what writes to this address"
3. 弹出确认框 → 点击 Yes（CE 附加为调试器）
4. 回到 Tutorial → 点击 [Hit me]
5. CE 弹出指令:
   00401050 - 29 46 18        - sub [rsi+18],eax    ← 这就是伤害指令

6. 选中该指令 → 点击右下角 [Replace with code that does nothing]
   → 指令变为: 90 90 90 (3个NOP，因为原指令3字节)

7. 回到 Tutorial → 点击 [Hit me] → HP 不变！→ 点击 [Next]

=== Auto Assemble 脚本版本 ===

[ENABLE]
00401050:
nop
nop
nop

[DISABLE]
00401050:
sub [rsi+18],eax

// 菜单: Table → Auto Assemble → 粘贴上述脚本 → Execute
// 这样可随时开关，比手动 NOP 更规范
```

**验证手段：**
- [ ] NOP 后连续点击 "Hit me" 10 次，HP 始终为 100
- [ ] 能写出对应的 Auto Assemble [ENABLE]/[DISABLE] 脚本
- [ ] 能解释 NOP 填充字节数必须等于原指令长度的原因

**可视化工具：**
- Cheat Engine Memory Viewer（反汇编窗口，高亮显示被 NOP 的指令）
- x64dbg（可选：附加同一进程，在 0x00401050 处观察字节变化）

---

### Day 30：Step 6（指针：[base+offset]，指针扫描）

**知识范围：**
- 动态内存分配导致地址每次重启变化（堆 vs 静态数据段）
- 指针概念：某地址存储的值是另一个地址（`[base+offset]` 寻址）
- "Find out what accesses this address" 读取指令中的偏移提取
- Pointer Scan：从目标地址反向搜索所有指向它的指针链
- 基地址（Green Address）：.data/.rdata 段中的静态地址
- 多级指针：`[[[base+off1]+off2]+off3]` 的解引用链

**学习目标：**
1. 能解释为什么堆上对象地址每次运行都不同，而指针链可以稳定定位
2. 能使用 Pointer Scan 找到 base+offset 形式的稳定地址
3. 能在 CE 中手动添加指针地址并验证其正确性

**任务：**
1. 进入 Tutorial Step 6：找到 HP 地址（如 0x01A7F320），注意每次重启地址不同
2. 右键 HP 地址 → "Find out what accesses this address" → 点击 "Change value"
3. 观察访问指令：`mov eax,[rsi+18]`，记录偏移 0x18 和 rsi 的值
4. 对 rsi 的值（即对象基址）再做一次 "Find what accesses"，追溯指针
5. 使用 Pointer Scan：右键地址 → Pointer scan → 设置 Max Level = 4 → 开始
6. 重启 Tutorial，用 Pointer Scan 结果中的绿色地址 + 偏移验证定位

**Demo：**

```
=== Step 6: 指针扫描 ===

1. 找到 HP 动态地址: 0x01A7F320 (每次重启不同)
2. 右键 → "Find out what accesses this address"
3. 点击 [Change value] → CE 显示:
   004010A0 - 8B 46 18     - mov eax,[rsi+18]
   // rsi = 0x01A7F308, 偏移 = 0x18
   // 所以 HP 在 [rsi+0x18]

4. 现在找 rsi 从哪来:
   对 0x01A7F308 做 "Find what writes to this address"
   → 发现: mov [0x00408030], rsi  (写入静态地址!)

5. 静态基址: 0x00408030 (绿色，不会变)
   最终指针: [[0x00408030]+0x18] = HP

6. CE 手动添加:
   - Add Address Manually → 勾选 Pointer
   - Base Address: 0x00408030
   - Offset 1: 18
   - 验证显示的值 == 当前 HP

=== Pointer Scan 自动化 ===
右键动态地址 → Pointer Scan for this address
- Max Level: 4
- Max Offset: 4096 (0x1000)
- 点击 OK → 生成 .ptr 文件
- 重启 Tutorial → Pointer Scan → Rescan → 输入新地址
- 筛选出绿色基址开头的结果
```

**验证手段：**
- [ ] 关闭 Tutorial 重新打开，用找到的指针表达式仍能正确定位 HP
- [ ] 能在 CE 中手动添加指针地址并显示正确值
- [ ] 能画出 [base+offset] 的内存解引用示意图

**可视化工具：**
- Cheat Engine Pointer Scan 结果窗口（绿色/黑色地址区分）
- Cheat Engine Memory Viewer（查看 0x00408030 处存储的指针值）

---

### Day 31：Step 7（高级代码注入，Auto Assemble）

**知识范围：**
- 代码注入完整框架：alloc → 跳转 → 原始指令 → 跳回
- Auto Assemble 脚本语法：alloc/dealloc/registersymbol/createthread
- 汇编级条件判断：cmp + jge/jle 实现 "HP < 阈值才扣血" 逻辑
- 自定义脚本：实现 "血量不减反增" 的注入代码
- 注入点选择：为什么选写入指令而非读取指令
- 脚本的 [ENABLE]/[DISABLE] 对称性与原始字节保存

**学习目标：**
1. 能编写完整的 Auto Assemble 脚本实现自定义注入逻辑
2. 能理解 alloc/jmp/原始指令/jmp back 的四段式注入结构
3. 能在注入代码中加入条件判断（如 cmp + jge）

**任务：**
1. 进入 Tutorial Step 7：要求用代码注入使 HP 每次不减反增
2. 找到 HP 地址，用 "Find what writes" 定位写入指令
3. 记录原始指令及其地址、字节长度
4. 编写 Auto Assemble 脚本：alloc 新内存 → 写入自定义逻辑 → 跳转
5. 自定义逻辑：`add [rsi+18], 5`（每次增加 5 而非减少）
6. 执行脚本，验证每次 "Hit me" HP 增加，通过 Step 7

**Demo：**

```
=== Step 7: 高级代码注入 Auto Assemble 脚本 ===

// 假设原始指令在 0x00401050: sub [rsi+18],eax (3字节: 29 46 18)

[ENABLE]
alloc(newmem, 2048)
label(return)
label(originalcode)

newmem:
  // 自定义逻辑: 不减反增
  add [rsi+18], 5
  jmp return

originalcode:
  sub [rsi+18], eax    // 保留原始指令（本例不用）
  jmp return

00401050:
  jmp newmem
  nop                   // 填充对齐
return:

[DISABLE]
00401050:
  sub [rsi+18], eax    // 恢复原始指令
dealloc(newmem)

// 执行: Table → Auto Assemble → 粘贴 → Execute
// 效果: 每次点击 "Hit me"，HP +5 而非 -X
// 验证: HP 从 100 → 105 → 110 → ... → 点击 Next 通过
```

**验证手段：**
- [ ] 执行脚本后每次 "Hit me" HP 增加 5，Tutorial Step 7 通过
- [ ] 执行 [DISABLE] 脚本后 HP 恢复正常减少行为
- [ ] 能独立解释 alloc → jmp → logic → jmp return 的完整流程

**可视化工具：**
- Cheat Engine Memory Viewer（查看 alloc 分配的新内存区域内容）
- Cheat Engine Auto Assemble 编辑器（脚本语法高亮）

---

### Day 32：限时重做全部步骤（30 分钟）

**知识范围：**
- CE 操作肌肉记忆：进程附加、扫描、过滤、锁定、NOP、指针、注入
- 时间压力下的决策：何时用精确搜索 vs 未知值搜索
- 常见错误排查：Value Type 选错、对齐问题、多地址干扰
- 工作流优化：快捷键使用（Ctrl+F 搜索、Ctrl+B 新标签）
- 笔记模板：记录地址、偏移、指令的标准格式
- 自测评估：哪些步骤耗时最多，针对性加强

**学习目标：**
1. 能在 30 分钟内独立完成 CE Tutorial Step 1-7 全部步骤
2. 能形成标准化的逆向笔记记录格式
3. 能识别并快速排除常见搜索错误（类型选错、对齐偏移）

**任务：**
1. 关闭所有 CE 窗口，重新打开 Tutorial，计时开始
2. Step 1-2：精确搜索 + 锁定（目标 3 分钟内）
3. Step 3-4：未知值 + 浮点（目标 7 分钟内）
4. Step 5：NOP 代码注入（目标 5 分钟内）
5. Step 6：指针扫描找到稳定地址（目标 8 分钟内）
6. Step 7：Auto Assemble 高级注入（目标 7 分钟内）；记录总耗时和卡点

**Demo：**

```
=== 30 分钟限时挑战记录模板 ===

开始时间: __:__
Step 1-2 完成: __:__ (目标 <=3min)
  - 搜索类型: 4 Bytes / Exact Value
  - 卡点: 无 / ___

Step 3-4 完成: __:__ (目标 <=7min)
  - Step 3 策略: Unknown → Decreased x3 → Unchanged x1
  - Step 4 类型: HP=Float, Ammo=Double
  - 卡点: 无 / ___

Step 5 完成: __:__ (目标 <=5min)
  - 写入指令: ___
  - NOP 字节数: ___
  - 卡点: 无 / ___

Step 6 完成: __:__ (目标 <=8min)
  - 指针表达式: [___+___]
  - 基地址(绿色): ___
  - 卡点: 无 / ___

Step 7 完成: __:__ (目标 <=7min)
  - 注入脚本核心逻辑: ___
  - 卡点: 无 / ___

总耗时: __:__ / 30:00
评价: 通过 / 未通过（记录最慢步骤）
```

**验证手段：**
- [ ] 总耗时 <= 30 分钟，所有 Step 显示 Done
- [ ] 笔记模板完整记录了每步的地址、指令、偏移
- [ ] 能指出自己最薄弱的步骤并说明改进方案

**可视化工具：**
- 手机/电脑计时器（严格 30 分钟倒计时）
- Markdown 笔记（Obsidian / Notion 记录操作日志）

---

### 第 5 周验收标准

- [ ] 无需参考任何资料，独立完成 CE Tutorial Step 1-7（<=30 分钟）
- [ ] 能口头解释：精确搜索 vs 未知值搜索、NOP 注入、指针链、Auto Assemble 四段式结构
- [ ] 能编写包含 [ENABLE]/[DISABLE] 的完整 Auto Assemble 脚本
- [ ] 笔记中记录了所有关键地址、指令、偏移量，格式统一

---

## 第 6 周：Cheat Engine 进阶 + 游戏实战（Day 33-38）

---

### Day 33：Step 8（多级指针，4 层偏移链）

**知识范围：**
- 多级指针解引用：`[[[[base+o1]+o2]+o3]+o4]` 的逐层读取
- Pointer Scan 高级参数：Max Level、Max Offset、Must end with specific offsets
- 指针链验证：重启后每一层是否仍然有效
- 指针重定位（Relocation）：为什么多级指针比单级更稳定
- CE Pointer Scan 的 .ptr 文件管理与 Rescan 策略
- 常见陷阱：偏移为负数、指针链中间层为 NULL

**学习目标：**
1. 能使用 Pointer Scan 找到 4 层偏移的指针链并在重启后验证
2. 能手动在 CE 中添加多级指针地址
3. 能解释多级指针在大型程序中为何比单级指针更可靠

**任务：**
1. 进入 Tutorial Step 8：找到 HP 的动态地址
2. 执行 Pointer Scan：Max Level = 5, Max Offset = 0x2000
3. 得到结果后关闭 Tutorial，重新打开
4. 重新找到 HP 新地址，在 Pointer Scan 窗口执行 Rescan
5. 重复 Rescan 2-3 次，直到结果 < 20 条
6. 选择绿色基址开头的结果，手动添加 4 级指针验证

**Demo：**

```
=== Step 8: 多级指针扫描 ===

1. 找到 HP 地址: 0x0234ABCD (动态)
2. 右键 → Pointer Scan for this address
   - Max Level: 5
   - Max Offset: 8192 (0x2000)
   - 点击 OK → 保存为 step8.ptr
   - 结果: 约 5000 条

3. 关闭 Tutorial → 重新打开 → 找到新 HP 地址: 0x0345DCBA
4. 回到 Pointer Scan 窗口:
   - Pointer Scanner → Rescan Memory
   - 输入新地址: 0x0345DCBA
   - 结果缩减: ~200 条

5. 再重启一次 → Rescan → 结果: ~15 条
6. 筛选: 基址为绿色(静态)的结果

7. 手动添加指针:
   Add Address Manually → 勾选 Pointer → 点击 Add Offset x4
   - Offset 4: 0x18
   - Offset 3: 0x0
   - Offset 2: 0x14
   - Offset 1: 0x0C
   - Base: "Tutorial-x86_64.exe"+256780
   验证: 显示值 == 当前 HP

=== 指针链解引用过程 ===
[base+0x0C] → 得到 ptr1
[ptr1+0x14] → 得到 ptr2
[ptr2+0x0]  → 得到 ptr3
[ptr3+0x18] → 最终 HP 值
```

**验证手段：**
- [ ] 重启 Tutorial 3 次，指针表达式每次都能正确定位 HP
- [ ] 能在 CE 中手动添加 4 级指针并显示正确值
- [ ] 能画出 4 层指针解引用的内存链路图

**可视化工具：**
- Cheat Engine Pointer Scanner 窗口（Rescan 过滤过程）
- 纸笔/draw.io（绘制多级指针解引用链路图）

---

### Day 34：Step 9（DLL 注入概念）— Tutorial 完成

**知识范围：**
- DLL 注入基本原理：CreateRemoteThread + LoadLibrary
- CE 的 DLL 注入功能：Table → Auto Assemble → 注入自定义 DLL
- 共享内存与进程间通信基础
- Tutorial Step 9 要求：注入代码改变共享变量
- CE Lua 脚本引擎：ce_alloc、memrec、writeBytes API
- 完整 Tutorial 通关后的知识图谱总结

**学习目标：**
1. 能理解 DLL 注入的最小工作流程（LoadLibrary 在目标进程执行）
2. 能使用 CE 的 Auto Assemble 完成 Step 9 的注入要求
3. 能总结 CE Tutorial 9 步涵盖的所有逆向技能点

**任务：**
1. 进入 Tutorial Step 9：阅读要求（修改共享内存中的值）
2. 找到目标地址，分析写入/访问指令
3. 使用 Auto Assemble 编写注入脚本（alloc + 修改逻辑）
4. 如果 Step 9 需要 DLL 注入，使用 CE 的 Inject DLL 功能
5. 通过 Step 9，完成全部 Tutorial
6. 用思维导图总结 9 个 Step 对应的技能树

**Demo：**

```
=== Step 9: 注入完成 Tutorial ===

// Step 9 通常要求: 通过注入修改一个由 DLL 控制的值
// 使用 Auto Assemble 方式:

[ENABLE]
alloc(inject, 2048)
label(return)

inject:
  mov [shared_addr], 1    // 设置标志位
  jmp return

target_addr:
  jmp inject
  nop
  nop
return:

[DISABLE]
target_addr:
  // 恢复原始字节
  db XX XX XX XX XX
dealloc(inject)

=== CE Tutorial 技能总结 ===

Step 1: CE 基本操作
Step 2: 精确值搜索 (int)
Step 3: 未知初始值搜索
Step 4: 浮点数搜索 (float/double)
Step 5: 代码注入 (NOP)
Step 6: 单级指针 [base+offset]
Step 7: 高级代码注入 (Auto Assemble)
Step 8: 多级指针 (4级偏移链)
Step 9: DLL 注入 / 综合应用

=== CE Lua 脚本示例 ===
-- Table → Lua Engine
local al = getAddressList()
local mr = al.getMemoryRecordByDescription("HP")
mr.Value = "99999"
mr.Active = true  -- 锁定
```

**验证手段：**
- [ ] Tutorial 全部 9 步显示完成
- [ ] 能画出 9 步对应的技能树思维导图
- [ ] 能解释 DLL 注入与 Auto Assemble 注入的区别

**可视化工具：**
- XMind / draw.io（绘制 CE Tutorial 技能树）
- Cheat Engine Lua Engine 窗口（脚本交互）

---

### Day 35：植物大战僵尸 — 阳光值搜索

**知识范围：**
- 真实游戏逆向与 Tutorial 的差异：多线程、ASLR、反调试
- 阳光值（Sun）的内存特征：整数、频繁变化、有上限
- 搜索策略：精确值 → 变化过滤 → 排除 UI 显示地址
- 多结果甄别：锁定测试、观察哪个地址真正影响游戏逻辑
- 植物大战僵尸的进程名与模块结构（PlantsVsZombies.exe）
- 基址偏移的稳定性：游戏版本更新对地址的影响

**学习目标：**
1. 能在植物大战僵尸中搜索并锁定阳光值为任意数
2. 能区分 UI 显示地址与真实逻辑地址
3. 能找到阳光值的基址指针表达式

**任务：**
1. 启动植物大战僵尸（任意版本），进入关卡开始游戏
2. CE 附加进程，记录当前阳光值（如 50）
3. 收集一个阳光（变为 75），用 Next Scan 过滤
4. 花费阳光种植物（减少），再次 Next Scan，直到剩 1-3 个地址
5. 逐个锁定测试：哪个地址锁定后游戏真正不扣阳光
6. 对正确地址执行 "Find what accesses"，追溯基址指针

**Demo：**

```
=== 植物大战僵尸: 阳光值搜索 ===

1. 启动游戏 → 进入 Adventure 1-1
2. CE 附加: PlantsVsZombies.exe (或 PopCapGame1.exe)
3. 当前阳光: 50

搜索流程:
- Value Type: 4 Bytes
- 输入 50 → First Scan → ~200 结果
- 收集阳光 → 变为 75 → Next Scan "75" → ~15 结果
- 种植豌豆射手(100阳光) → 变为 25 → Next Scan "25" → ~3 结果
- 再收集 → 变为 50 → Next Scan "50" → 1-2 结果

验证:
- 双击地址 → 锁定 → 值改为 9990
- 游戏中种植物 → 阳光不减 → 正确!
- (如果种植物仍扣阳光 → 这是 UI 地址，试下一个)

追溯基址:
- 右键正确地址 → Find what accesses this address
- 游戏中操作 → 出现指令:
  00413B2C - 89 86 A0 55 00 00 - mov [esi+000055A0],eax
- 偏移: 0x55A0, 基址来自 esi
- 对 esi 值继续追溯 → 找到静态基址

最终: ["PlantsVsZombies.exe"+325770]+55A0 = 阳光值
```

**验证手段：**
- [ ] 阳光值锁定为 9990 后，连续种植 5 个植物阳光不减
- [ ] 重启游戏后，用基址指针表达式仍能定位阳光值
- [ ] 能区分 UI 显示地址和真实逻辑地址的判断方法

**可视化工具：**
- Cheat Engine（游戏 + CE 双屏对照）
- Process Hacker（确认进程架构 x86/x64，选择正确 CE 版本）

---

### Day 36：指针扫描找基址 + 冷却计时器

**知识范围：**
- 植物大战僵尸中的冷却计时器（植物卡片冷却）内存布局
- 浮点计时器 vs 整数计时器的搜索策略
- Pointer Scan 在真实程序中的应用（比 Tutorial 结果多得多）
- Rescan 策略：多次重启 + 缩小范围
- 冷却值锁定为 0 实现无冷却
- 数组结构初步：多个植物卡片的冷却可能连续存储

**学习目标：**
1. 能搜索并锁定植物卡片冷却计时器
2. 能用 Pointer Scan + 多次 Rescan 找到稳定基址
3. 能识别连续存储的数组结构（多个冷却值相邻）

**任务：**
1. 在游戏中种植一个植物，观察卡片进入冷却状态
2. CE 中搜索冷却值（可能是浮点秒数或整数 tick）
3. 冷却进行中值在变化 → 用 "Changed value" 反复过滤
4. 冷却结束后值不变 → 用 "Unchanged value" 进一步过滤
5. 锁定冷却为 0，验证植物可立即再次种植
6. 对冷却地址做 Pointer Scan，重启游戏 Rescan 找基址

**Demo：**

```
=== 冷却计时器搜索 ===

1. 种植豌豆射手 → 卡片进入冷却 (约 7.5 秒)
2. CE 搜索策略:
   - 先试 Float: 输入 7.5 → First Scan
   - 如果结果太多: 等 1 秒 → 输入 6.5 → Next Scan
   - 或者: Scan Type = "Changed value" 反复 Next Scan

3. 冷却结束 → "Unchanged value" → 过滤

4. 找到地址后:
   - 锁定为 0 → 卡片立即亮起 → 可再次种植!

5. 观察相邻内存:
   - 右键地址 → Browse this memory region
   - 观察附近是否有其他植物的冷却值（连续排列）
   - 例如: [addr+0] = 豌豆冷却, [addr+4] = 向日葵冷却...

=== Pointer Scan 找基址 ===

右键冷却地址 → Pointer Scan:
- Max Level: 5
- Max Offset: 0x2000
- 保存为 pvz_cooldown.ptr

重启游戏 → 重新找到冷却地址 → Rescan
再重启 → Rescan
→ 最终得到: ["PlantsVsZombies.exe"+325770]+XXX+YYY

=== 无冷却 Auto Assemble ===
[ENABLE]
cooldown_write_addr:
  mov [esi+0x5C], 0    // 强制冷却为0
  nop
  nop

[DISABLE]
cooldown_write_addr:
  // 恢复原始指令
```

**验证手段：**
- [ ] 锁定冷却为 0 后，同一植物可连续种植无等待
- [ ] 重启游戏后指针表达式仍有效
- [ ] 能在 Memory Viewer 中观察到多个冷却值的数组排列

**可视化工具：**
- Cheat Engine Memory Viewer（观察冷却数组的连续内存布局）
- Cheat Engine Structure Dissect（数据结构解析工具）

---

### Day 37：Memory View — 分析写入指令上下文，识别函数/this

**知识范围：**
- Memory View 窗口完整功能：反汇编、十六进制、寄存器状态
- 函数识别：push ebp / mov ebp,esp 序言（x86）或 sub rsp,XX（x64）
- this 指针识别：x86 的 ecx（thiscall）/ x64 的 rcx
- 调用约定判断：stdcall / cdecl / thiscall / fastcall
- 指令上下文分析：写入指令所在的函数边界、参数、局部变量
- 交叉引用（Cross Reference）：谁调用了这个函数

**学习目标：**
1. 能在 Memory View 中识别函数边界（序言/尾声）
2. 能通过寄存器使用判断 this 指针和调用约定
3. 能从一条写入指令向上追溯到完整函数结构

**任务：**
1. 在 CE 中找到阳光值的写入指令（Day 35 的结果）
2. 在 Memory View 中定位该指令，向上滚动找函数序言
3. 识别函数起始地址（push ebp 或 sub rsp）
4. 观察函数中 ecx/rcx 的使用，判断是否为 thiscall
5. 记录函数参数数量和局部变量偏移
6. 用 "Find what accesses" 的调用栈追溯调用者

**Demo：**

```
=== Memory View 函数分析 ===

1. CE Memory View → Ctrl+G → 输入写入指令地址 (如 0x00413B2C)

2. 向上滚动找函数序言:
   00413B00 - 55              - push ebp          ← 函数开始
   00413B01 - 8B EC           - mov ebp,esp
   00413B03 - 83 EC 08        - sub esp,08        ← 2个局部变量
   00413B06 - 56              - push esi
   00413B07 - 8B F1           - mov esi,ecx       ← ecx = this!
   ...
   00413B2C - 89 86 A0 55 00 00 - mov [esi+000055A0],eax  ← 我们的目标
   ...
   00413B50 - 5E              - pop esi
   00413B51 - 8B E5           - mov esp,ebp
   00413B53 - 5D              - pop ebp
   00413B54 - C3              - ret               ← 函数结束

3. 分析:
   - 函数起始: 0x00413B00
   - 调用约定: thiscall (mov esi,ecx → ecx 是 this)
   - this 偏移 0x55A0 处存储阳光值
   - 局部变量: [ebp-4], [ebp-8]

4. 追溯调用者:
   右键函数起始地址 → "Find what accesses this address"
   或: 在函数入口下断点 → 触发 → 查看调用栈

=== 关键识别模式 ===
x86 thiscall:  mov esi,ecx / mov edi,ecx (函数开头)
x64:          mov [rsp+8],rcx / mov rbx,rcx
this 偏移:    [esi+0xNNN] / [rbx+0xNNN] 形式的访问
```

**验证手段：**
- [ ] 能正确标出函数起始/结束地址和所有局部变量
- [ ] 能判断调用约定并指出 this 指针所在寄存器
- [ ] 能列出 this 对象中已知的字段偏移（如 +0x55A0 = 阳光）

**可视化工具：**
- Cheat Engine Memory Viewer（反汇编 + 寄存器面板）
- IDA Free / Ghidra（可选：加载同一 exe 对比函数识别结果）

---

### Day 38：Auto Assemble 脚本：锁定多个值

**知识范围：**
- 综合 Auto Assemble 脚本：同时锁定阳光、冷却、HP 等多个值
- 脚本中的符号定义：registersymbol / unregistersymbol
- 条件注入：cmp + jmp 实现选择性修改
- 脚本错误处理：try/except 在 CE Lua 中的使用
- 保存 CT 表（Cheat Table）：将脚本和地址打包分享
- 实战脚本调试：注入失败时的常见原因和排查

**学习目标：**
1. 能编写一个同时锁定 3 个以上值的综合 Auto Assemble 脚本
2. 能将所有成果保存为 .CT 文件并重新加载验证
3. 能调试注入脚本失败的情况（地址变化、字节不匹配）

**任务：**
1. 整理前几天的成果：阳光地址、冷却地址、写入指令
2. 编写综合脚本：锁定阳光 9990 + 所有冷却为 0
3. 使用 registersymbol 使脚本可复用
4. 保存为 .CT 文件，关闭 CE 后重新加载验证
5. 故意修改脚本中的地址制造错误，练习排错
6. 编写 CE Lua 脚本实现一键开关所有功能

**Demo：**

```
=== 综合 Auto Assemble 脚本 ===

[ENABLE]
// === 阳光锁定 ===
alloc(sun_hook, 2048)
registersymbol(sun_hook)
label(sun_return)

sun_hook:
  mov eax, 9990
  mov [esi+000055A0], eax
  jmp sun_return

"PlantsVsZombies.exe"+13B2C:
  jmp sun_hook
  nop
sun_return:

// === 冷却锁定 ===
alloc(cd_hook, 2048)
registersymbol(cd_hook)
label(cd_return)

cd_hook:
  mov [esi+5C], 0       // 强制冷却为0
  jmp cd_return

"PlantsVsZombies.exe"+1A4F0:
  jmp cd_hook
  nop
  nop
cd_return:

[DISABLE]
"PlantsVsZombies.exe"+13B2C:
  db 89 86 A0 55 00 00   // 恢复原始字节
unregistersymbol(sun_hook)
dealloc(sun_hook)

"PlantsVsZombies.exe"+1A4F0:
  db 89 46 5C            // 恢复原始字节
unregistersymbol(cd_hook)
dealloc(cd_hook)

=== CE Lua 一键脚本 ===
-- Table → Lua Engine
function toggleAll()
  local al = getAddressList()
  for i = 0, al.Count-1 do
    al[i].Active = not al[i].Active
  end
end
-- 绑定快捷键: Ctrl+Shift+A
createHotkey(toggleAll, VK_CONTROL, VK_SHIFT, ord('A'))
```

**验证手段：**
- [ ] 执行脚本后阳光锁定 9990 且所有植物无冷却
- [ ] 保存 .CT 文件后重启 CE 加载，功能正常
- [ ] 能诊断并修复一个故意制造的脚本错误

**可视化工具：**
- Cheat Engine Cheat Table 管理器（组织多个脚本和地址）
- 文本编辑器（VS Code + CE 语法高亮插件编写脚本）

---

### 第 6 周验收标准

- [ ] 在植物大战僵尸中实现：阳光锁定 + 无冷却 + 基址指针，重启后仍有效
- [ ] 能在 Memory View 中识别函数边界、this 指针、调用约定
- [ ] 能编写包含多个注入点的综合 Auto Assemble 脚本并保存为 .CT
- [ ] 完成 CE Tutorial 全部 9 步 + 游戏实战，形成完整笔记

---

## 第 7 周：IDA/Ghidra 静态分析入门（Day 39-44）

---

### Day 39：安装 Ghidra + IDA Free，界面导览

**知识范围：**
- Ghidra 安装（JDK 17+ 依赖）与项目创建流程
- IDA Free 安装与基本限制（Free 版无 Hex-Rays 反编译，用 Ghidra 补充）
- Ghidra 核心窗口：Listing、Decompiler、Symbol Tree、Function Graph
- IDA 核心窗口：IDA View-A、Hex View、Imports、Functions
- PE 文件加载选项：基址、架构选择、分析等待
- 导航快捷键：G（跳转）、X（交叉引用）、N（重命名）

**学习目标：**
1. 能完成 Ghidra 和 IDA Free 的安装并成功加载一个 PE 文件
2. 能说出 Ghidra 和 IDA 各自 5 个核心窗口的功能
3. 能使用基本导航快捷键在两个工具中跳转和重命名

**任务：**
1. 下载安装 JDK 17+，然后安装 Ghidra 最新版，创建第一个项目
2. 下载 IDA Free，安装并注册（免费许可）
3. 用 Ghidra 打开一个简单 exe（如自写 Hello World 或植物大战僵尸）
4. 等待自动分析完成，浏览 Listing 窗口、Symbol Tree、Decompiler
5. 用 IDA Free 打开同一文件，对比 Functions 窗口和 Imports 窗口
6. 练习：G（跳转地址）、X（查看交叉引用）、N（重命名函数）

**Demo：**

```
=== Ghidra 安装 (Windows) ===

1. 下载 JDK 17+: https://adoptium.net/
   - 安装后确认: java -version → openjdk 17.x

2. 下载 Ghidra: https://ghidra-sre.org/
   - 解压到 C:\Tools\ghidra\
   - 运行 ghidraRun.bat

3. 创建项目:
   - File → New Project → Non-Shared Project
   - 选择目录: C:\ghidra_projects\
   - 项目名: reverse_practice

4. 导入文件:
   - File → Import File → 选择目标 exe
   - Format: Portable Executable (PE)
   - Language: x86:LE:64:default (或 x86:LE:32)
   - 点击 OK → 双击文件打开 CodeBrowser

5. 自动分析:
   - 弹出 "Analyze?" → Yes → 保持默认选项 → Analyze
   - 等待右下角进度条完成 (大文件可能需 5-10 分钟)

=== IDA Free 安装 ===

1. 下载: https://hex-rays.com/ida-free/
2. 安装 → 选择 x64 版本
3. 打开 → File → Open → 选择同一 exe
4. 等待 "The initial autoanalysis has been finished"

=== 基本导航 ===
Ghidra:
  - Ctrl+G: 跳转到地址
  - 双击函数名: 进入函数
  - 右键 → Rename: 重命名
  - Window → Decompile: 打开反编译窗口

IDA:
  - G: 跳转地址
  - N: 重命名当前符号
  - X: 查看交叉引用
  - Space: 切换图形/文本视图
```

**验证手段：**
- [ ] Ghidra 和 IDA 均能成功加载 PE 文件并完成自动分析
- [ ] 能在两个工具中找到 main/WinMain 函数并查看反汇编
- [ ] 能使用 G/X/N 快捷键完成跳转、交叉引用、重命名操作

**可视化工具：**
- Ghidra CodeBrowser（Listing + Decompiler 双面板布局）
- IDA Free（IDA View-A 图形视图 + Functions 窗口）

---

### Day 40：字符串引用 → 定位验证函数

**知识范围：**
- 字符串在 PE 中的存储：.rdata 段、ASCII vs Unicode (wchar_t)
- Ghidra String Table：Search → For Strings / Defined Strings
- IDA Strings 窗口：View → Open Subviews → Strings
- 从字符串到引用：找到 "Registration Failed" → 交叉引用 → 验证函数
- 关键字符串模式：成功/失败提示、格式串 "%d-%d"、错误消息
- 字符串加密/混淆的初步识别（看不到明文字符串时的应对）

**学习目标：**
1. 能通过 "Success/Failed" 类字符串定位程序验证逻辑入口
2. 能在 Ghidra 和 IDA 中分别使用字符串搜索 + 交叉引用
3. 能识别字符串被加密/混淆的情况并知道下一步方向

**任务：**
1. 准备一个 crackme（如 crackmes.one 上难度 1 的注册验证程序）
2. Ghidra 中：Search → For Strings → 过滤 "success/fail/correct/wrong"
3. 双击关键字符串 → 在 Listing 中查看 → References → Show References
4. 跟踪引用到验证函数，观察函数结构
5. IDA 中重复：View → Strings → 双击 → X（交叉引用）
6. 记录验证函数地址，为后续反编译做准备

**Demo：**

```
=== Ghidra 字符串定位 ===

1. 打开 crackme.exe → 等待分析完成
2. Search → For Strings
   - 过滤: "success" → 找到 "Registration Successful!" @ 0x402000
   - 过滤: "fail"    → 找到 "Invalid Serial" @ 0x402020

3. 双击 "Registration Successful!" → 跳转到 .rdata 段
4. 右键该字符串地址 → References → Show References to
   → 显示: 0x401234 处引用了此字符串

5. 双击 0x401234 → 跳转到验证函数:
   00401200  push ebp
   00401201  mov ebp,esp
   ...
   00401234  push 0x402000     ; "Registration Successful!"
   00401239  call MessageBoxA
   ...

6. 这就是验证函数! 重命名为 verify_serial (右键 → Rename)

=== IDA 字符串定位 ===

1. View → Open Subviews → Strings (或 Shift+F12)
2. Ctrl+F 过滤: "success"
3. 双击结果 → 跳转到字符串位置
4. 按 X → 显示交叉引用:
   Direction  Type  Address         Text
   Up         r     sub_401200+34   push offset aRegistration

5. 双击 sub_401200 → 进入验证函数
6. 按 N → 重命名为 verify_serial

=== 常见关键字符串模式 ===
- "Congratulations" / "Well done" / "Success"
- "Invalid" / "Wrong" / "Failed" / "Try again"
- "%s-%s-%s" (序列号格式提示)
- "Enter serial" / "Register"
```

**验证手段：**
- [ ] 能通过字符串引用找到验证函数并正确重命名
- [ ] 能在 Ghidra 和 IDA 中分别完成字符串 → 交叉引用 → 函数的流程
- [ ] 能识别至少 3 种常见的验证相关字符串模式

**可视化工具：**
- Ghidra String Table + References 窗口
- IDA Strings 窗口 + Cross References 对话框

---

### Day 41：反编译器输出阅读（Ghidra Decompile / IDA F5）

**知识范围：**
- 反编译器工作原理：机器码 → 中间表示 → 高级语言重构
- Ghidra Decompiler 窗口：C 风格伪代码输出
- IDA F5（Hex-Rays，Free 版无此功能，用 Ghidra 替代）
- 反编译输出阅读技巧：忽略类型转换噪声、关注控制流
- 常见反编译伪影：__cdecl、undefined4、DAT_xxx、FUN_xxx
- 手动修正类型：Set Variable Type / Retype 提高可读性

**学习目标：**
1. 能阅读 Ghidra 反编译输出并理解程序逻辑流程
2. 能识别反编译伪影并手动修正变量类型提高可读性
3. 能从反编译代码中识别 if-else 验证逻辑

**任务：**
1. 在 Ghidra 中打开 Day 40 找到的验证函数
2. 查看 Decompiler 窗口的 C 伪代码输出
3. 识别关键逻辑：输入比较、数学变换、跳转条件
4. 手动修正变量类型：将 undefined4 改为 int/char* 等
5. 重命名变量：local_8 → user_input, local_4 → is_valid
6. 用修正后的伪代码描述验证算法的完整逻辑

**Demo：**

```
=== Ghidra 反编译输出阅读 ===

// 原始反编译输出 (噪声较多):
undefined4 FUN_00401200(undefined4 param_1, undefined4 param_2)
{
  int iVar1;
  undefined4 uVar2;
  char local_108 [256];
  char local_8 [4];

  FUN_00401050(param_2, local_108);
  iVar1 = FUN_00401080(local_108, "ABCD-1234");
  if (iVar1 == 0) {
    uVar2 = FUN_00401090(param_1, "Success", local_8, 0);
  }
  else {
    uVar2 = FUN_00401090(param_1, "Failed", local_8, 0);
  }
  return uVar2;
}

// 手动修正后 (重命名 + 类型修正):
int verify_serial(HWND hwnd, char *serial_input)
{
  int cmp_result;
  char buffer[256];

  get_text(hwnd, buffer);                    // 获取用户输入
  cmp_result = strcmp(buffer, "ABCD-1234");  // 比较序列号
  if (cmp_result == 0) {
    MessageBoxA(hwnd, "Success", buffer, 0); // 正确
  }
  else {
    MessageBoxA(hwnd, "Failed", buffer, 0);  // 错误
  }
  return 0;
}

=== 修正操作 ===
1. 右键 FUN_00401200 → Rename Function → verify_serial
2. 右键 param_1 → Rename Variable → hwnd
3. 右键 param_2 → Rename Variable → serial_input
4. 右键 FUN_00401050 → Rename → get_text (推断是 GetWindowText)
5. 右键 FUN_00401080 → Rename → my_strcmp
6. 右键 local_108 → Set Variable Type → char[256]

=== 阅读技巧 ===
- 忽略 (undefined4) 强制转换，关注实际逻辑
- if/else 结构 = 验证成功/失败分支
- 函数调用参数 = API 参数 (对照 MSDN)
- 返回值 0 == 0 通常表示 strcmp 相等
```

**验证手段：**
- [ ] 能将反编译伪代码修正为可读的 C 代码并正确描述逻辑
- [ ] 能识别验证函数中的关键比较操作和成功/失败分支
- [ ] 能说出至少 3 种常见反编译伪影及其含义

**可视化工具：**
- Ghidra Decompiler 窗口（修正前后对比）
- Ghidra Function Graph（控制流图可视化 if-else 分支）

---

### Day 42：编译器指纹识别（MSVC/MinGW/Delphi）

**知识范围：**
- MSVC 特征：CRT 启动函数、SEH 结构、`__security_check_cookie`
- MinGW (GCC) 特征：`__mingw_CRTStartup`、GCC 异常处理表
- Delphi 特征：TForm 类、VCL 命名空间、`TApplication.Initialize`
- 入口点（Entry Point）分析：不同编译器的启动代码差异
- 导入表特征：MSVC 用 kernel32+msvcrt，Delphi 用 user32+gdi32+VCL
- 字符串和节区名特征：.rsrc vs .rdata、Borland 节区名

**学习目标：**
1. 能通过入口点代码和导入表判断程序的编译器类型
2. 能识别 MSVC、MinGW、Delphi 三种编译器的典型指纹
3. 能根据编译器类型选择对应的逆向分析策略

**任务：**
1. 准备 3 个样本：MSVC 编译的 exe、MinGW 编译的 exe、Delphi 编译的 exe
2. 在 Ghidra 中分别打开，查看 Entry Point 的反汇编
3. 对比三者的启动代码差异，记录特征指令
4. 查看 Import Table：记录各编译器特有的 DLL 导入
5. 查看节区（Sections）：记录名称和属性差异
6. 制作编译器指纹对照表

**Demo：**

```
=== 编译器指纹对照 ===

// MSVC 入口点特征:
00401000  push ebp
00401001  mov ebp,esp
00401003  push 0xFFFFFFFF
00401005  push 0x004020A0      ; SEH handler
0040100A  push dword ptr fs:[0]
0040100D  mov dword ptr fs:[0],esp
// 关键: __security_check_cookie, __CRTDLL_INIT
// 导入: msvcrt.dll, kernel32.dll
// 节区: .text, .rdata, .data, .rsrc

// MinGW (GCC) 入口点特征:
00401000  push ebp
00401001  mov ebp,esp
00401003  push edi
00401004  push esi
00401005  push ebx
00401006  sub esp, 0x2C
00401009  call 0x00401200      ; __mingw_CRTStartup
// 关键: __mingw_CRTStartup, _Jv_RegisterClasses
// 导入: msvcrt.dll, mingw32.dll (有时)
// 节区: .text, .data, .rdata, .bss, .idata, .CRT

// Delphi 入口点特征:
004523B4  push ebp
004523B5  mov ebp,esp
004523B7  push ebx
004523B8  mov ebx, 0x004523B4
004523BD  cmp eax, 0x1000
// 关键: TApplication.Initialize, TForm1, Borland
// 导入: borlndmm.dll (有时), user32.dll
// 节区: .text, .itext, .data, .bss, .idata, .rsrc, .reloc

=== Ghidra 中查看方法 ===
1. Entry Point: Symbol Tree → Entry Points → 双击
2. Imports:  Window → Symbol Tree → Imports 展开
3. Sections: Window → Memory Map
4. Strings:  Search → For Strings (Delphi 有大量 "TForm" 字符串)

=== 快速判断脚本 (Ghidra Python) ===
# Window → Script Manager → 新建 Python 脚本
from ghidra.program.model.symbol import SymbolType

names = []
for sym in currentProgram.getSymbolTable().getAllSymbols(True):
    names.append(sym.getName())

if any("mingw" in i.lower() for i in names):
    print("Compiler: MinGW/GCC")
elif any("borland" in i.lower() or "TForm" in i for i in names):
    print("Compiler: Delphi/Borland")
else:
    print("Compiler: Likely MSVC")
```

**验证手段：**
- [ ] 给定一个未知 exe，能在 2 分钟内判断其编译器类型
- [ ] 能列出 MSVC/MinGW/Delphi 各 3 个以上识别特征
- [ ] 编译器指纹对照表完成并保存到笔记

**可视化工具：**
- Ghidra Memory Map 窗口（节区对比）
- PE-bear / CFF Explorer（查看 PE 头和节区原始信息）

---

### Day 43：FLIRT 签名 / Function ID — 减少噪声

**知识范围：**
- 库函数识别问题：静态链接的 CRT/MFC 函数被误认为用户代码
- IDA FLIRT（Fast Library Identification and Recognition Technology）原理
- Ghidra Function ID (FID) 数据库：预置签名匹配
- 签名匹配流程：函数字节模式 → 哈希 → 数据库比对 → 命名
- 手动应用签名：IDA sig 文件 / Ghidra FID 文件
- 识别后效果：sub_XXXXX → printf / malloc / strcpy

**学习目标：**
1. 能在 IDA 中应用 FLIRT 签名批量识别库函数
2. 能在 Ghidra 中使用 Function ID 或手动标记库函数
3. 能评估签名覆盖率，对未识别函数手动判断是否为库函数

**任务：**
1. 用 IDA Free 打开一个静态链接 CRT 的 MSVC 程序
2. File → Load File → FLIRT Signature File → 选择 vc14_32.sig
3. 观察 Functions 窗口：大量 sub_XXXXX 被自动命名为库函数
4. 在 Ghidra 中打开同一文件：Analysis → Function ID
5. 对比两个工具的识别结果
6. 对剩余未识别函数，通过字符串引用和 API 调用手动判断

**Demo：**

```
=== IDA FLIRT 签名应用 ===

1. 打开静态链接的 crackme.exe
2. 初始状态: Functions 窗口有 200+ 个 sub_XXXXX

3. File → Load File → FLIRT Signature File
   - 选择: C:\IDA\sig\vc14_32.sig (MSVC 2015-2022 x86)
   - 或: mingw32_gcc_12.sig (MinGW)

4. 应用后: Functions 窗口变化:
   sub_401000 → _printf
   sub_401200 → _malloc
   sub_401500 → _strcmp
   sub_401800 → ___security_check_cookie
   ... (约 150 个被识别)

5. 剩余 ~50 个 sub_XXXXX = 真正的用户代码

=== Ghidra Function ID ===

1. 打开同一文件
2. Analysis → Auto Analyze → 勾选 "Function ID"
   或: Window → Function ID → Apply

3. Ghidra 内置 FID 数据库包含:
   - VS2015/2017/2019 x86/x64 CRT
   - GCC 4.x-12.x
   - 常见开源库

4. 手动补充:
   - 找到未识别函数 → 查看字符串引用
   - 如果引用了 "%s\n" 且调用 WriteFile → 可能是 printf
   - 右键 → Rename → printf (手动标记)

=== 常用 FLIRT 签名文件位置 ===
IDA: C:\Program Files\IDA Free\sig\
  - vc14_32.sig    (MSVC x86)
  - vc14_64.sig    (MSVC x64)
  - mingw32_gcc.sig (MinGW)

=== 效果对比 ===
Before: 200 functions, 180 unnamed
After:  200 functions, 30 unnamed  ← 只需分析这30个!
```

**验证手段：**
- [ ] 应用 FLIRT/FID 后，未命名函数数量减少 70% 以上
- [ ] 能说出 FLIRT 签名的匹配原理（字节模式 + 哈希）
- [ ] 能对 3 个未识别函数手动判断其功能

**可视化工具：**
- IDA Functions 窗口（签名应用前后对比）
- Ghidra Symbol Tree → Functions（识别结果浏览）

---

### Day 44：纯静态完成 2 个难度 1 Crackme

**知识范围：**
- crackmes.one 平台使用：搜索、筛选难度、下载
- 纯静态分析流程：字符串 → 交叉引用 → 反编译 → 算法理解
- 常见难度 1 验证模式：硬编码比较、简单数学变换、异或
- Keygen 编写：理解算法后用 Python/C 生成合法序列号
- Patch 方法：修改 jnz→jz / je→jne 绕过验证
- 分析报告撰写：函数地址、算法描述、keygen 代码

**学习目标：**
1. 能独立完成 2 个难度 1 crackme 的纯静态分析
2. 能为每个 crackme 编写 keygen 或 patch
3. 能撰写包含地址、算法、解决方案的分析报告

**任务：**
1. 访问 https://crackmes.one，筛选 Difficulty = 1，下载 2 个
2. Crackme 1：Ghidra 打开 → 字符串定位 → 反编译 → 理解验证逻辑
3. 为 Crackme 1 编写 Python keygen
4. Crackme 2：重复流程（可能是不同编译器/不同验证模式）
5. 为 Crackme 2 编写 patch（修改条件跳转）
6. 撰写分析报告（Markdown 格式，含截图和代码）

**Demo：**

```python
# === Crackme 1: 硬编码比较 ===
# Ghidra 反编译: if (strcmp(input, "S3CR3T-K3Y-2024") == 0) return 1;
# Keygen:
print("S3CR3T-K3Y-2024")


# === Crackme 2: 简单数学变换 ===
# Ghidra 反编译:
# int verify(char *input) {
#     int sum = 0;
#     for (int i = 0; input[i]; i++) sum += input[i] * (i + 1);
#     return sum == 1234;
# }

# Keygen (暴力构造):
target = 1234
key = []
remaining = target
for i in range(7, 0, -1):
    c = remaining // i
    c = max(65, min(90, c))   # 限制在 'A'..'Z'
    key.append(chr(c))
    remaining -= c * i
result = "".join(reversed(key))
actual = sum(ord(c) * (i + 1) for i, c in enumerate(result))
print("Key:", result, "Sum:", actual, "Target:", target)

# Patch 方法 (十六进制编辑):
# 找到: 74 0A (je +0x0A → 跳转到 "Failed")
# 改为: EB 0A (jmp 无条件到 "Success")
# 工具: HxD / Ghidra → 右键 → Patch Instruction
```

**验证手段：**
- [ ] 2 个 crackme 均成功通过验证（keygen 或 patch）
- [ ] 分析报告包含：函数地址、反编译代码、算法描述、解决方案
- [ ] 能在 30 分钟内完成一个难度 1 crackme 的全流程

**可视化工具：**
- Ghidra Decompiler + Function Graph（验证逻辑可视化）
- crackmes.one 网站（提交解决方案、查看他人 writeup）

---

### 第 7 周验收标准

- [ ] Ghidra 和 IDA Free 均安装完毕，能流畅加载和分析 PE 文件
- [ ] 能通过字符串引用 + 反编译 + 编译器识别完成静态分析全流程
- [ ] 独立完成 2 个难度 1 crackme，有 keygen/patch + 分析报告
- [ ] 能使用 FLIRT/FID 签名将库函数噪声降低 70%

---

## 第 8 周：静态分析进阶（Day 45-50）

---

### Day 45：Win32 消息循环逆向

**知识范围：**
- Win32 程序结构：WinMain → RegisterClass → CreateWindow → Message Loop
- 消息循环反编译识别：GetMessage/TranslateMessage/DispatchMessage 三件套
- WndProc 回调函数定位：通过 WNDCLASS.lpfnWndProc 字段
- 消息分发：switch(msg) 中的 WM_COMMAND / WM_PAINT / WM_DESTROY
- 对话框程序：DialogBox → DialogProc 模式
- 控件 ID 与按钮事件的对应关系

**学习目标：**
1. 能在反编译器中识别 Win32 消息循环和 WndProc
2. 能通过 WM_COMMAND + 控件 ID 定位按钮点击处理逻辑
3. 能区分窗口程序和对话框程序的逆向入口点

**任务：**
1. 用 MSVC 或 MinGW 编译一个简单 Win32 窗口程序（含按钮）
2. Ghidra 打开，找到 WinMain → 识别 RegisterClassEx 和 CreateWindowEx
3. 定位消息循环：GetMessageW + TranslateMessage + DispatchMessageW
4. 找到 WndProc：通过 WNDCLASSEX 结构体的 lpfnWndProc 字段
5. 在 WndProc 中定位 WM_COMMAND 处理 → 按钮 ID → 验证逻辑
6. 对比：用对话框实现的程序，找 DialogBoxParam → DialogProc

**Demo：**

```c
// === 自写 Win32 程序 (用于逆向练习) ===
// compile: cl /W4 win32_demo.c /link user32.lib

#include <windows.h>

#define IDC_BTN_CHECK 1001

LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    switch (msg) {
    case WM_COMMAND:
        if (LOWORD(wParam) == IDC_BTN_CHECK) {
            char buf[256];
            GetWindowTextA(GetDlgItem(hwnd, 1002), buf, 256);
            if (strcmp(buf, "SECRET") == 0)
                MessageBoxA(hwnd, "Correct!", "Info", MB_OK);
            else
                MessageBoxA(hwnd, "Wrong!", "Info", MB_OK);
        }
        break;
    case WM_DESTROY:
        PostQuitMessage(0);
        break;
    }
    return DefWindowProcA(hwnd, msg, wParam, lParam);
}

int WINAPI WinMain(HINSTANCE hInst, HINSTANCE hPrev, LPSTR cmd, int show) {
    WNDCLASSEXA wc = {sizeof(wc), 0, WndProc, 0, 0, hInst, 0, 0, 0, 0, "MyClass", 0};
    RegisterClassExA(&wc);
    HWND hwnd = CreateWindowExA(0, "MyClass", "Crackme", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 400, 300, 0, 0, hInst, 0);
    CreateWindowA("BUTTON", "Check", WS_CHILD|WS_VISIBLE, 10, 10, 80, 30, hwnd,
        (HMENU)IDC_BTN_CHECK, hInst, 0);
    ShowWindow(hwnd, show);
    MSG msg;
    while (GetMessageA(&msg, 0, 0, 0)) {
        TranslateMessage(&msg);
        DispatchMessageA(&msg);
    }
    return (int)msg.wParam;
}
```

```
=== Ghidra 中的识别 ===

// WinMain 反编译:
int WinMain(HINSTANCE hInstance, ...) {
    WNDCLASSEXA wc;
    wc.lpfnWndProc = FUN_00401000;  // ← 这就是 WndProc!
    RegisterClassExA(&wc);
    HWND hwnd = CreateWindowExA(...);
    while (GetMessageA(&msg, 0, 0, 0) != 0) {
        TranslateMessage(&msg);
        DispatchMessageA(&msg);
    }
}

// WndProc (FUN_00401000) 反编译:
LRESULT FUN_00401000(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    if (msg == 0x111) {  // WM_COMMAND = 0x111
        if ((wParam & 0xFFFF) == 0x3E9) {  // 1001 = IDC_BTN_CHECK
            GetWindowTextA(...);
            strcmp(...);
        }
    }
}

// 识别要点:
// msg == 0x111 → WM_COMMAND
// wParam & 0xFFFF == 控件ID
// 0x0002 → WM_DESTROY
// 0x0010 → WM_CLOSE
```

**验证手段：**
- [ ] 能在 Ghidra 中从 WinMain 追溯到 WndProc 再到验证逻辑
- [ ] 能识别消息循环三件套和 WM_COMMAND 分发结构
- [ ] 能说出 WNDCLASSEX 结构体中 lpfnWndProc 的偏移位置

**可视化工具：**
- Ghidra Decompiler（WinMain + WndProc 反编译对照）
- Spy++（运行时观察 Windows 消息流，辅助理解）

---

### Day 46：MFC 程序识别

**知识范围：**
- MFC 程序特征：AfxWinMain、CWinApp、消息映射宏（BEGIN_MESSAGE_MAP）
- MFC 消息映射表：静态结构体数组，替代 switch-case
- 虚函数表在 MFC 中的角色：CDialog::OnInitDialog 等
- MFC 控件绑定：DDX_Control / GetDlgItem
- MFC 字符串资源：String Table 中的提示信息
- 静态链接 MFC vs 动态链接 MFC（mfc140.dll）的逆向差异

**学习目标：**
1. 能快速判断一个程序是否使用 MFC 框架
2. 能定位 MFC 消息映射表并找到按钮处理函数
3. 能识别 MFC 对话框类的 OnInitDialog 和 DoDataExchange

**任务：**
1. 用 Visual Studio 创建一个 MFC 对话框项目（或下载 MFC crackme）
2. Ghidra 打开，通过导入表（mfc140u.dll）或字符串（"CDialog"）确认 MFC
3. 找到消息映射表：搜索 AfxMsg 或 Message Map 相关结构
4. 定位按钮处理函数：通过消息映射表中的控件 ID
5. 找到 OnInitDialog：虚函数表或字符串引用
6. 对比 MFC 与纯 Win32 程序的逆向入口差异

**Demo：**

```
=== MFC 程序识别特征 ===

// 导入表特征:
mfc140u.dll:
  - AfxWinMain
  - CDialog::DoModal
  - CWnd::GetDlgItem
  - AfxMessageBox

// 字符串特征:
"CDialog"
"OnInitDialog"
"IDD_MAIN_DIALOG"
"IDC_BTN_VERIFY"

// 消息映射表结构 (反编译):
struct AFX_MSGMAP_ENTRY {
    UINT nMessage;      // 0x111 = WM_COMMAND
    UINT nCode;         // BN_CLICKED = 0
    UINT nID;           // 控件ID: 1001
    UINT nLastID;
    UINT nSig;          // 签名类型
    void* pfn;          // 处理函数指针 ← 目标!
};

=== Ghidra 中定位 MFC 处理函数 ===

1. 搜索字符串 "IDC_BTN_VERIFY" 或控件 ID 常量
2. 找到消息映射表 (通常在 .rdata):
   00405000: 11 01 00 00  00 00 00 00  E9 03 00 00  ...
             WM_COMMAND   BN_CLICKED   ID=1001
   00405014: XX XX XX XX  ← pfn = 处理函数地址

3. 跳转到处理函数:
   void CMainDlg::OnBtnVerify() {
       CString str;
       GetDlgItemText(0x3EA, str);
       if (str == _T("MFC-KEY")) {
           AfxMessageBox(_T("Correct!"));
       }
   }

4. OnInitDialog 定位:
   - 搜索字符串 "OnInitDialog"
   - 或: 虚函数表中第 N 个槽位
   - 或: 搜索 WM_INITDIALOG (0x0110) 处理

=== MFC vs Win32 对比 ===
Win32: WinMain → WndProc → switch(msg) → case WM_COMMAND
MFC:   AfxWinMain → CWinApp::Run → 消息映射表 → pfn 处理函数
```

**验证手段：**
- [ ] 能在 1 分钟内判断程序是否为 MFC 并说出 3 个依据
- [ ] 能通过消息映射表定位按钮处理函数
- [ ] 能区分静态链接 MFC 和动态链接 MFC 的逆向策略差异

**可视化工具：**
- Ghidra（MFC 消息映射表结构解析）
- Resource Hacker（查看 MFC 程序的对话框资源和控件 ID）

---

### Day 47：Crackme 难度 2：序列号算法（数学变换）

**知识范围：**
- 常见序列号算法：累加和、异或链、仿射变换、模运算
- 反编译代码中的数学模式识别：循环 + 累加 + 比较
- 逆运算推导：从验证条件反推合法输入
- 多段序列号：分段验证（如 XXXX-YYYY-ZZZZ 各段独立校验）
- 约束求解：当算法不可逆时用暴力/约束满足求解
- Keygen 编写规范：输入验证 + 算法实现 + 自校验

**学习目标：**
1. 能分析包含数学变换的序列号验证算法
2. 能从验证逻辑推导出 keygen 算法（逆运算或暴力搜索）
3. 能编写可运行的 Python keygen 并验证正确性

**任务：**
1. 从 crackmes.one 下载一个难度 2 的数学变换 crackme
2. Ghidra 反编译验证函数，识别数学变换逻辑
3. 在纸上/笔记中画出算法流程图
4. 推导逆运算或设计暴力搜索策略
5. 编写 Python keygen
6. 运行 keygen 生成序列号，在 crackme 中验证通过

**Demo：**

```python
#!/usr/bin/env python3
"""
Crackme Keygen - 数学变换序列号
算法: 对输入每个字符 c[i], 计算 sum += (c[i] ^ (i*7)) * (i+3)
验证: sum % 997 == 42 且 len == 8
"""
import string

def verify(key):
    if len(key) != 8:
        return False
    total = 0
    for i, c in enumerate(key):
        total += (ord(c) ^ (i * 7)) * (i + 3)
    return total % 997 == 42

def keygen():
    charset = string.ascii_uppercase + string.digits
    prefix = "ABCDEFG"
    prefix_sum = sum((ord(c) ^ (i * 7)) * (i + 3) for i, c in enumerate(prefix))
    # 第8个字符 (i=7): (ord(c) ^ 49) * 10
    for c in charset:
        if (prefix_sum + (ord(c) ^ 49) * 10) % 997 == 42:
            key = prefix + c
            assert verify(key)
            return key
    return None

if __name__ == "__main__":
    key = keygen()
    print("[+] Valid serial:", key)
    print("[+] Verification:", verify(key))
```

```
=== Ghidra 反编译分析过程 ===

// 原始反编译:
int FUN_00401100(char *param_1) {
    int local_8 = 0;
    int local_4 = 0;
    while (param_1[local_4] != '\0') {
        local_8 += (param_1[local_4] ^ (local_4 * 7)) * (local_4 + 3);
        local_4++;
    }
    if (local_4 != 8) return 0;
    return (local_8 % 0x3E5) == 0x2A;  // 997, 42
}

// 分析步骤:
// 1. 循环遍历输入字符串
// 2. 每个字符: XOR (index*7), 乘以 (index+3), 累加
// 3. 长度必须为 8
// 4. 总和 mod 997 必须等于 42
```

**验证手段：**
- [ ] Keygen 输出的序列号在 crackme 中验证通过
- [ ] 能用自然语言完整描述验证算法的每一步
- [ ] 能解释为什么选择暴力搜索/逆运算/约束求解

**可视化工具：**
- Ghidra Decompiler（算法代码）+ 纸笔流程图
- Python IDE（VS Code / PyCharm 运行 keygen）

---

### Day 48：Crackme 难度 2：反调试（IsDebuggerPresent, rdtsc）

**知识范围：**
- IsDebuggerPresent：读取 PEB.BeingDebugged 字段
- CheckRemoteDebuggerPresent：通过 NtQueryInformationProcess
- rdtsc 时间检测：两次读取时间戳差值判断单步执行
- INT 2D / INT 3 异常反调试：调试器吞掉异常
- 静态分析中识别反调试：导入表 + API 调用模式
- 绕过策略：NOP / patch 返回值 / 修改条件跳转

**学习目标：**
1. 能在静态分析中识别至少 3 种反调试技术
2. 能提出每种反调试的绕过方案（patch 点）
3. 能分析一个包含反调试的 crackme 并成功绕过

**任务：**
1. 下载包含反调试的难度 2 crackme
2. Ghidra 中查看导入表：搜索 IsDebuggerPresent / CheckRemoteDebuggerPresent
3. 定位反调试调用点，分析其后的条件跳转
4. 搜索 rdtsc 指令（0F 31），分析时间比较逻辑
5. 确定 patch 方案：修改跳转 / NOP 反调试调用
6. 用十六进制编辑器或 Ghidra Patch 功能实施 patch，验证通过

**Demo：**

```
=== 反调试识别与绕过 ===

// 1. IsDebuggerPresent 检测:
00401050  call IsDebuggerPresent
00401055  test eax, eax
00401057  jnz 0x00401090      ; 检测到调试器 → 退出
// Patch: 将 jnz (75 XX) 改为 nop nop (90 90)

// 2. rdtsc 时间检测:
00401060  rdtsc               ; 读取时间戳 → edx:eax
00401062  mov [ebp-4], eax   ; 保存起始时间
00401065  ...                 ; 被保护的代码
00401080  rdtsc               ; 再次读取
00401082  sub eax, [ebp-4]   ; 计算差值
00401085  cmp eax, 0x1000    ; 阈值: 4096 cycles
0040108A  jg 0x00401090      ; 超时 → 检测到调试器
// Patch: 将 jg (7F XX) 改为 nop nop

// 3. INT 2D 异常检测:
00401070  int 2D              ; 内核调试器异常
00401072  nop                 ; 调试器会跳过下一字节
```

```python
#!/usr/bin/env python3
"""Patch 反调试跳转"""
with open("crackme.exe", "rb") as f:
    data = bytearray(f.read())

# Patch 1: IsDebuggerPresent 后的 jnz → nop
offset1 = 0x1057  # 示例偏移 (需根据实际 PE 节区计算)
if data[offset1] == 0x75:  # jnz
    data[offset1] = 0x90
    data[offset1 + 1] = 0x90
    print("[+] Patched jnz at 0x%X" % offset1)

# Patch 2: rdtsc 后的 jg → nop
offset2 = 0x108A
if data[offset2] == 0x7F:  # jg
    data[offset2] = 0x90
    data[offset2 + 1] = 0x90
    print("[+] Patched jg at 0x%X" % offset2)

with open("crackme_patched.exe", "wb") as f:
    f.write(data)
print("[+] Saved: crackme_patched.exe")
```

```
=== Ghidra 中的识别 ===
1. Window → Symbol Tree → Imports → 搜索 "IsDebugger"
2. 双击 → 交叉引用 (X) → 找到调用点
3. 在 Listing 中搜索: Search → Program Text → "rdtsc"
4. 或 Search → Bytes → "0F 31" (rdtsc 机器码)
```

**验证手段：**
- [ ] 能识别 crackme 中所有反调试点并说明其原理
- [ ] Patch 后的程序在调试器下正常运行且验证通过
- [ ] 能解释 rdtsc 时间检测的原理和阈值选择逻辑

**可视化工具：**
- Ghidra（反调试代码定位 + Patch Instruction 功能）
- x64dbg（动态验证：附加后观察反调试是否被触发）

---

### Day 49：IDAPython / Ghidra 脚本基础

**知识范围：**
- IDAPython 环境：idaapi、idautils、idc 模块
- Ghidra 脚本环境：Java/Python (Jython)、Flat Program API
- 自动化任务：批量重命名、搜索特征码、导出函数列表
- 常用 API：获取函数列表、遍历指令、读取字节、设置注释
- 脚本调试：print 输出、日志窗口
- 实用场景：自动标注所有 API 调用、统计函数数量

**学习目标：**
1. 能编写 IDAPython/Ghidra Python 脚本遍历所有函数
2. 能实现自动搜索特定字节模式并标注结果
3. 能将分析结果导出为 JSON/CSV 文件

**任务：**
1. Ghidra：Window → Script Manager → 新建 Python 脚本
2. 编写脚本：遍历所有函数，打印名称和地址
3. 编写脚本：搜索所有 `call IsDebuggerPresent` 的位置
4. 编写脚本：导出所有字符串及其交叉引用到 CSV
5. IDA（如有）：File → Script File → 运行 IDAPython 脚本
6. 修改脚本：自动为所有未命名函数添加注释（基于调用的 API）

**Demo：**

```python
# === Ghidra Python 脚本: 函数遍历 + 反调试搜索 ===
# 运行: Window → Script Manager → 选择 → Run
import csv, os

print("=== Function List ===")
fm = currentProgram.getFunctionManager()
count = 0
for func in fm.getFunctions(True):
    print("  %s : %s" % (func.getEntryPoint(), func.getName()))
    count += 1
print("Total: %d functions" % count)

print("\n=== Anti-Debug Calls ===")
anti = ["IsDebuggerPresent", "CheckRemoteDebuggerPresent",
        "NtQueryInformationProcess", "OutputDebugStringA"]
st = currentProgram.getSymbolTable()
for sym in st.getAllSymbols(True):
    if any(a in sym.getName() for a in anti):
        for ref in sym.getReferences():
            print("  [!] %s calls %s" % (ref.getFromAddress(), sym.getName()))

# 导出字符串到 CSV
out = os.path.join(os.path.expanduser("~"), "strings_xref.csv")
with open(out, "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["Address", "String", "Referenced_By"])
    for d in currentProgram.getListing().getDefinedData(True):
        if "string" in d.getDataType().getName().lower():
            try:
                refs = [str(r.getFromAddress()) for r in d.getReferenceIteratorTo()]
                w.writerow([str(d.getAddress()), str(d.getValue()), "; ".join(refs)])
            except Exception:
                pass
print("[+] Exported:", out)
```

```python
# === IDAPython 脚本 (IDA Free) ===
# 运行: File → Script File → 选择
import idautils, idc, json

functions = []
for ea in idautils.Functions():
    end = idc.get_func_attr(ea, idc.FUNCATTR_END)
    functions.append({
        "address": hex(ea),
        "name": idc.get_func_name(ea),
        "size": (end - ea) if end != idc.BADADDR else 0
    })
print("[*] Found %d functions" % len(functions))

# 搜索 rdtsc (0F 31)
ea = idc.find_binary(0, idc.SEARCH_DOWN, "0F 31")
while ea != idc.BADADDR:
    print("[!] rdtsc at: %s" % hex(ea))
    ea = idc.find_binary(ea + 1, idc.SEARCH_DOWN, "0F 31")

with open("functions.json", "w") as f:
    json.dump(functions, f, indent=2)
print("[+] Exported functions.json")
```

**验证手段：**
- [ ] 脚本成功运行并输出函数列表和反调试调用位置
- [ ] CSV/JSON 导出文件内容正确且可用 Excel 打开
- [ ] 能修改脚本添加新的搜索模式（如搜索特定字符串引用）

**可视化工具：**
- Ghidra Script Manager + Console 窗口（脚本输出）
- VS Code（编写和调试 Python 脚本）

---

### Day 50：Crackme 难度 3（多步验证）

**知识范围：**
- 多步验证结构：用户名 → 序列号 → 校验和 / 多阶段变换
- 函数调用图（Call Graph）：从 main 展开的验证调用链
- 条件编译和死代码：干扰分析的无用分支
- 组合算法：哈希 + 加密 + 编码的串联
- 分析策略：自顶向下（从 main 开始）vs 自底向上（从字符串开始）
- 完整分析报告：包含调用图、算法链、keygen

**学习目标：**
1. 能分析包含 3 步以上验证链的 crackme
2. 能绘制完整的函数调用图并标注每步功能
3. 能编写多步 keygen 或确定最优 patch 点

**任务：**
1. 下载难度 3 crackme（多步验证：name + serial + 校验和）
2. Ghidra 中从 main/WinMain 开始，绘制调用图
3. 逐步分析每个验证函数：记录算法和约束条件
4. 确定最优攻击点：patch 哪个跳转能绕过所有验证
5. 编写完整 keygen（满足所有步骤的约束）
6. 撰写完整分析报告（含调用图、每步算法、最终方案）

**Demo：**

```python
#!/usr/bin/env python3
"""
Crackme 难度 3 Keygen - 多步验证
Step 1: name 长度 >= 4, 只含字母数字
Step 2: serial = MD5(name)[:8].upper() + "-" + hex(sum(ord(c) for c in name))
Step 3: checksum = XOR of all serial chars, must equal 0x42
"""
import hashlib

def keygen(name):
    assert len(name) >= 4 and name.isalnum()
    md5_part = hashlib.md5(name.encode()).hexdigest()[:8].upper()
    sum_part = hex(sum(ord(c) for c in name))[2:]
    serial_base = "%s-%s" % (md5_part, sum_part)

    cur = 0
    for c in serial_base:
        cur ^= ord(c)
    needed = cur ^ 0x42
    if 32 <= needed <= 126:
        serial = serial_base + chr(needed)
    else:
        last = ord(serial_base[-1]) ^ cur ^ 0x42
        serial = serial_base[:-1] + chr(last)

    verify = 0
    for c in serial:
        verify ^= ord(c)
    assert verify == 0x42
    return serial

if __name__ == "__main__":
    name = "Reverser01"
    print("[+] Name:  ", name)
    print("[+] Serial:", keygen(name))
```

```
=== 分析流程 ===

1. Ghidra 打开 → 找到 main → 反编译
2. 识别调用链:
   main()
   +-- get_user_input()        // 获取 name + serial
   +-- validate_name()         // Step 1: 长度+字符集检查
   +-- generate_expected()     // Step 2: 计算期望 serial
   |   +-- md5_hash()
   |   +-- calc_sum()
   +-- verify_checksum()       // Step 3: XOR 校验

3. 最优 patch 点:
   - 方案A: patch main 中 call validate → nop (绕过全部)
   - 方案B: patch 最终 jnz → jmp (只改一个字节)
   - 选择方案B: 最小修改，最稳定

4. 报告结构:
   - 程序信息 (编译器、架构、保护)
   - 调用图 (ASCII 或 draw.io)
   - 每步算法详解
   - Keygen 代码
   - Patch 方案
```

**验证手段：**
- [ ] Keygen 生成的 name+serial 在 crackme 中验证通过
- [ ] 分析报告包含完整调用图和每步算法描述
- [ ] 能在 45 分钟内完成一个难度 3 crackme 的分析

**可视化工具：**
- Ghidra Function Graph（调用关系可视化）
- draw.io / Mermaid（绘制多步验证流程图）

---

### 第 8 周验收标准

- [ ] 能分析 Win32 消息循环和 MFC 消息映射，定位事件处理函数
- [ ] 能识别并绕过至少 3 种反调试技术
- [ ] 能使用 Ghidra/IDA 脚本自动化分析任务
- [ ] 独立完成 1 个难度 2 + 1 个难度 3 crackme，有完整报告和 keygen

---

## 第 9 周：C++ 对象模型恢复（Day 51-56）

---

### Day 51：MSVC vtable 布局理论（单继承/多继承/虚继承）

**知识范围：**
- 虚函数表（vtable）本质：函数指针数组，编译器生成在 .rdata
- 单继承 vtable 布局：子类 vtable 前 N 项与父类相同
- 多继承 vtable 布局：对象中有多个 vptr，指向不同 vtable
- 虚继承：vbtable（virtual base table）和虚基类偏移
- MSVC 特有：RTTI（Complete Object Locator）链接到 vtable
- vtable 在内存中的位置：.rdata 段，只读，以 `??_7ClassName@@6B@` 命名

**学习目标：**
1. 能画出单继承和多继承的 vtable 内存布局图
2. 能解释 vptr 在对象中的位置（偏移 0 或特定偏移）
3. 能说出 MSVC RTTI 结构与 vtable 的关联方式

**任务：**
1. 编写 C++ 示例：Base(2 virtual) → Derived(override 1 + add 1)
2. 用 MSVC 编译（cl /EHsc），在 Ghidra 中打开
3. 找到 vtable：搜索 .rdata 中的函数指针数组
4. 验证：vtable[0] = Base::func1, vtable[1] = Derived::func2...
5. 编写多继承示例（Base1 + Base2 → Derived），观察双 vptr
6. 绘制内存布局图：对象结构 + vtable 指向关系

**Demo：**

```cpp
// === vtable_demo.cpp ===
// 编译: cl /EHsc vtable_demo.cpp
#include <cstdio>

class Base {
public:
    virtual void func1() { printf("Base::func1\n"); }
    virtual void func2() { printf("Base::func2\n"); }
    int base_field = 10;
};

class Derived : public Base {
public:
    void func1() override { printf("Derived::func1\n"); }
    virtual void func3() { printf("Derived::func3\n"); }
    int derived_field = 20;
};

class Base2 {
public:
    virtual void funcA() { printf("Base2::funcA\n"); }
    int base2_field = 30;
};

class MultiDerived : public Base, public Base2 {
public:
    void func1() override { printf("MultiDerived::func1\n"); }
    void funcA() override { printf("MultiDerived::funcA\n"); }
    int multi_field = 40;
};

int main() {
    Derived d;  d.func1(); d.func2(); d.func3();
    MultiDerived md; md.func1(); md.funcA();
    return 0;
}
```

```
=== Ghidra 中的 vtable 布局 ===

// 单继承 - Derived 对象内存布局:
// Offset 0x00: vptr → Derived_vtable
// Offset 0x04: base_field (int = 10)
// Offset 0x08: derived_field (int = 20)

// Derived_vtable (在 .rdata):
// [0] = &Derived::func1   (override)
// [1] = &Base::func2      (inherited)
// [2] = &Derived::func3   (new)

// 多继承 - MultiDerived 对象内存布局:
// Offset 0x00: vptr1 → MultiDerived_vtable_for_Base
// Offset 0x04: base_field
// Offset 0x08: vptr2 → MultiDerived_vtable_for_Base2  ← 第二个 vptr!
// Offset 0x0C: base2_field
// Offset 0x10: multi_field

// MSVC RTTI: vtable[-1] = pointer to Complete Object Locator
// 包含: 类名字符串 "class Derived" (type descriptor)

=== 在 Ghidra 中查找 vtable ===
1. 搜索字符串: "class Derived" 或 ".?AVDerived@@"
2. 找到 RTTI Type Descriptor → 引用它的 Complete Object Locator
3. COL 被 vtable 引用 → vtable 就在 COL 指针的下一个位置
4. 或: 在构造函数中找 mov [ecx], offset vtable
```

**验证手段：**
- [ ] 能画出单继承和多继承的对象内存布局图（含 vptr 位置）
- [ ] 能在 Ghidra 中找到 vtable 并验证其函数指针内容
- [ ] 能解释 MSVC RTTI 如何链接到 vtable

**可视化工具：**
- draw.io / Excalidraw（绘制 vtable 和对象布局图）
- Ghidra Memory Map（.rdata 段中 vtable 位置）

---

### Day 52：在 IDA/Ghidra 中识别 vtable + 构造函数

**知识范围：**
- 构造函数识别模式：`mov [ecx/rcx], offset vtable` 是第一条指令
- vtable 引用特征：.rdata 中的函数指针数组被构造函数引用
- 虚函数调用反编译：`call dword ptr [eax+0x08]`（通过 vtable 间接调用）
- Ghidra 自动 vtable 识别：Analysis → 勾选 "Demangler" + "VTable"
- IDA 的 vtable 插件：Edit → Plugins → Class Informer（如有）
- 析构函数识别：调用 delete / 释放资源 + 被 vtable 引用

**学习目标：**
1. 能通过 `mov [ecx], offset vtable` 模式定位构造函数
2. 能识别虚函数调用的反汇编模式（间接 call）
3. 能在 Ghidra 中手动创建 vtable 数据结构

**任务：**
1. 用 Day 51 的编译产物，Ghidra 打开
2. 搜索构造函数：找引用 vtable 地址的 `mov [ecx], ...` 指令
3. 确认构造函数：函数开头设置 vptr + 初始化成员变量
4. 找到虚函数调用点：`call [reg+offset]` 模式
5. 在 Ghidra 中创建 vtable 结构：Data → Create Array of pointers
6. 标注每个 vtable 槽位对应的函数名

**Demo：**

```
=== 构造函数识别 ===

// Ghidra 反编译 - 构造函数:
void Derived_Constructor(Derived *this) {
    Base_Constructor((Base *)this);
    *this = &PTR_Derived_vtable;     // mov [ecx], 0x00405000
    this->derived_field = 20;        // mov [ecx+0x08], 0x14
}

// 反汇编:
00401100  55              push ebp
00401101  8B EC           mov ebp,esp
00401103  51              push ecx
00401104  8B C9           mov ecx,ecx       ; this
00401106  E8 00401000     call Base_Constructor
0040110B  C7 01 00 50 40 00  mov dword ptr [ecx],0x00405000  ← vtable!
00401111  C7 41 08 14 00 00 00  mov dword ptr [ecx+0x08],0x14
00401118  8B E5           mov esp,ebp
0040111A  5D              pop ebp
0040111B  C3              ret

=== 虚函数调用识别 ===

// 调用点反汇编:
00401200  8B 01           mov eax,[ecx]      ; eax = vptr
00401202  8B 40 04        mov eax,[eax+0x04] ; eax = vtable[1] = func2
00401205  FF D0           call eax           ; 间接调用!

// Ghidra 反编译:
(*this->vtable[1])(this);  // 虚函数调用

=== Ghidra 中创建 vtable 结构 ===
1. 跳转到 vtable 地址 (0x00405000)
2. 选中 3 个指针大小的数据 (12 bytes for x86)
3. 右键 → Data → Create Array (Element: pointer, Count: 3)
4. 逐个设置引用:
   - [0] → Derived::func1
   - [1] → Base::func2
   - [2] → Derived::func3
5. 重命名: 右键 → Rename → "Derived_vtable"
```

**验证手段：**
- [ ] 能正确识别构造函数并指出 vtable 赋值指令
- [ ] 能识别虚函数调用的 `call [reg+offset]` 模式
- [ ] 能在 Ghidra 中创建并标注 vtable 数组结构

**可视化工具：**
- Ghidra Listing（构造函数反汇编 + vtable 数据）
- Ghidra Function Graph（构造函数 → 基类构造 → vtable 设置）

---

### Day 53：从开源 Release 二进制恢复 1 个类的 vtable

**知识范围：**
- 实战场景：无源码、无符号、只有 Release 编译的二进制
- 选择目标：开源项目（如 Notepad++、7-Zip）的 Release exe
- vtable 定位策略：构造函数模式搜索 + RTTI 字符串
- 函数签名推断：通过参数数量和类型猜测虚函数原型
- 与源码对照验证：GitHub 源码 vs 逆向结果的比对方法
- 恢复质量评估：哪些信息可恢复，哪些永久丢失

**学习目标：**
1. 能从无符号 Release 二进制中恢复一个完整类的 vtable
2. 能通过 RTTI 字符串确认类名
3. 能与开源代码对照验证恢复结果的正确性

**任务：**
1. 选择一个开源项目（如 7-Zip 的 7zFM.exe），下载 Release 二进制
2. Ghidra 打开，搜索 RTTI 字符串（".?AV" 前缀）
3. 选择一个有 3-5 个虚函数的类（如 ISequentialInStream）
4. 通过 RTTI → COL → vtable 链路定位 vtable
5. 逐个分析 vtable 中的函数，推断其功能
6. 对照 GitHub 源码验证：函数顺序、参数、功能是否匹配

**Demo：**

```
=== 从 7zFM.exe 恢复 vtable ===

1. Ghidra 打开 7zFM.exe → 等待分析完成

2. 搜索 RTTI:
   Search → For Strings → 过滤 ".?AV"
   结果:
   - ".?AVIInStream@@" @ 0x004A2000
   - ".?AVCFileInStream@@" @ 0x004A2100
   - ".?AVISequentialStream@@" @ 0x004A2200

3. 选择 CFileInStream:
   - 双击 ".?AVCFileInStream@@" → Type Descriptor
   - 找引用 → Complete Object Locator
   - 找 COL 引用 → vtable 地址: 0x004A3000

4. vtable 内容 (0x004A3000):
   [0] = 0x00415000  → Read()   (参数: buf, size, processed)
   [1] = 0x00415100  → Seek()   (参数: offset, origin, newPos)
   [2] = 0x00415200  → Close()  (参数: 无)
   [3] = 0x00415300  → GetSize()(参数: size*)

5. 对照源码 (GitHub 7-Zip/CPP/Common/FileStreams.h):
   class CFileInStream : public IInStream {
       STDMETHOD(Read)(void *data, UInt32 size, UInt32 *processedSize);
       STDMETHOD(Seek)(Int64 offset, UInt32 seekOrigin, UInt64 *newPosition);
       STDMETHOD(Close)();
       STDMETHOD(GetSize)(UInt64 *size);
   };
   // 完全匹配!

=== RTTI → vtable 链路 ===
Type Descriptor (".?AVCFileInStream@@")
    ^ 引用
Complete Object Locator
    ^ 引用 (vtable[-1])
vtable (函数指针数组)
    ^ 赋值
Constructor: mov [ecx], offset vtable
```

**验证手段：**
- [ ] 恢复的 vtable 函数顺序与源码完全一致
- [ ] 能通过 RTTI 字符串正确识别类名
- [ ] 能推断出每个虚函数的参数数量和大致功能

**可视化工具：**
- Ghidra（RTTI 链路追踪 + vtable 标注）
- GitHub 源码浏览器（对照验证）

---

### Day 54：this 指针追踪 + 字段推断

**知识范围：**
- this 指针传播：构造函数返回 → 局部变量 → 函数参数
- 字段偏移提取：`[ecx+0x04]`、`[ecx+0x08]` 等模式收集
- 字段类型推断：通过操作指令判断（浮点运算 → float，比较 → int）
- 跨函数字段追踪：同一偏移在多个函数中的使用
- 字段语义推断：结合 API 调用（如 SetWindowText → 可能是标题）
- Ghidra 结构体编辑器：Create Structure + 逐步添加字段

**学习目标：**
1. 能收集一个对象的所有字段偏移并推断类型
2. 能跨多个函数追踪同一 this 指针的字段访问
3. 能根据使用上下文推断字段的语义（HP/坐标/名称等）

**任务：**
1. 选择 Day 53 中恢复的类（或游戏中的对象）
2. 找到构造函数，记录所有 `[ecx+offset] = value` 初始化
3. 找到所有成员函数，收集 `[ecx+offset]` 的读写模式
4. 对每个偏移推断类型：int/float/pointer/array
5. 根据使用上下文推断语义：如 `[ecx+0x10]` 被传给 DrawText → 名称
6. 在 Ghidra 中创建结构体定义并应用到所有函数

**Demo：**

```
=== this 指针字段收集 ===

// 构造函数:
void Player_Constructor(Player *this) {
    *(void**)this = &Player_vtable;     // +0x00: vptr
    this->hp = 100;                     // +0x04: int
    this->mp = 50;                      // +0x08: int
    this->x = 0.0f;                     // +0x0C: float
    this->y = 0.0f;                     // +0x10: float
    this->name_ptr = alloc(32);         // +0x14: char*
    this->state = 0;                    // +0x18: int (enum)
}

// 反汇编中的字段访问模式:
// 函数A (Update):
00401200  8B 49 04        mov ecx,[ecx+0x04]   ; 读取 hp
00401203  83 F9 00        cmp ecx,0            ; hp <= 0?
00401206  7E 10           jle dead_code        ; → 死亡逻辑

// 函数B (Render):
00401300  D9 41 0C        fld [ecx+0x0C]       ; 读取 x (float!)
00401303  D9 41 10        fld [ecx+0x10]       ; 读取 y (float!)
00401306  E8 DrawSprite   call DrawSprite      ; 用 x,y 绘制

// 函数C (SetName):
00401400  8B 41 14        mov eax,[ecx+0x14]   ; name_ptr
00401403  50              push eax
00401404  E8 strcpy       call strcpy

=== 字段推断表 ===
Offset  Type      Inferred From           Semantic
+0x00   void*     vtable assignment       vptr
+0x04   int       cmp with 0, sub         HP
+0x08   int       cmp with 0, sub         MP
+0x0C   float     fld instruction         X coordinate
+0x10   float     fld instruction         Y coordinate
+0x14   char*     passed to strcpy        Name pointer
+0x18   int       compared to 0,1,2       State enum

=== Ghidra 中创建结构体 ===
1. Data Type Manager → 右键 → New → Structure
2. 名称: Player
3. 添加字段:
   - 0x00: pointer (vtable)
   - 0x04: int (hp)
   - 0x08: int (mp)
   - 0x0C: float (x)
   - 0x10: float (y)
   - 0x14: pointer to char (name)
   - 0x18: int (state)
4. 应用: 右键函数参数 → Set Data Type → Player
```

**验证手段：**
- [ ] 结构体定义包含至少 5 个字段且类型推断正确
- [ ] 应用结构体后反编译代码可读性显著提升
- [ ] 能解释每个字段类型的推断依据

**可视化工具：**
- Ghidra Structure Editor（结构体定义和字段编辑）
- Ghidra Decompiler（应用结构体前后的反编译对比）

---

### Day 55：在 IDA/Ghidra 中创建结构体定义

**知识范围：**
- Ghidra Data Type Manager：创建/编辑/应用 Structure
- IDA Struct 窗口：Insert → Structure → Add Member
- 结构体应用：函数参数类型、局部变量类型、全局变量类型
- 数组字段：固定大小数组（char name[32]）的定义
- 嵌套结构体：结构体中包含另一个结构体
- 结构体传播：一处定义，所有引用自动更新

**学习目标：**
1. 能在 Ghidra 中创建包含多种字段类型的完整结构体
2. 能将结构体应用到函数参数并观察反编译输出变化
3. 能处理数组字段和嵌套结构体的定义

**任务：**
1. 基于 Day 54 的字段推断，在 Ghidra 中创建 Player 结构体
2. 添加各种类型字段：int、float、pointer、char array
3. 将结构体应用到构造函数和所有成员函数的 this 参数
4. 观察反编译输出：从 `[ecx+0x04]` 变为 `this->hp`
5. 创建嵌套结构体：Vec2 {float x, y} 并嵌入 Player
6. 导出结构体定义为 C 头文件格式

**Demo：**

```
=== Ghidra 结构体创建步骤 ===

1. Window → Data Type Manager
2. 展开项目名 → 右键 → New → Structure
3. 名称: Player, Size: 0x38 (自动计算)

4. 添加字段:
   Offset  Name        Type
   0x00    vtable      pointer
   0x04    hp          int
   0x08    mp          int
   0x0C    pos         Vec2 (嵌套结构体)
   0x14    name        char[32]
   0x34    state       int

5. 创建 Vec2:
   New → Structure → Name: Vec2
   0x00  x  float
   0x04  y  float

=== 应用结构体 ===

// 方法1: 函数参数
右键函数 → Edit Function Signature → 参数类型改为 Player*

// 方法2: 寄存器
在函数中右键 ecx → Set Variable Type → Player*

// 效果对比:
// Before:
if (*(int *)(param_1 + 0x04) <= 0) { ... }
// After:
if (this->hp <= 0) { ... }

// Before:
*(float *)(param_1 + 0x0c) = *(float *)(param_1 + 0x0c) + 1.0;
// After:
this->pos.x = this->pos.x + 1.0;

=== 导出为 C 头文件 ===
struct Vec2 {
    float x;    // +0x00
    float y;    // +0x04
};
struct Player {
    void* vtable;     // +0x00
    int hp;           // +0x04
    int mp;           // +0x08
    struct Vec2 pos;  // +0x0C
    char name[32];    // +0x14
    int state;        // +0x34
};
// sizeof(Player) = 0x38
```

**验证手段：**
- [ ] 应用结构体后反编译代码显示 `this->hp` 而非 `[ecx+0x04]`
- [ ] 嵌套结构体正确显示为 `this->pos.x`
- [ ] 导出的 C 头文件可被 MSVC 编译通过

**可视化工具：**
- Ghidra Data Type Manager（结构体编辑和应用）
- Ghidra Decompiler（应用前后对比，可读性提升）

---

### Day 56：综合练习：恢复 3 个有继承关系的类

**知识范围：**
- 继承层次恢复：从 vtable 相似性判断父子关系
- 虚函数覆盖识别：子类 vtable 中替换了父类的函数指针
- 多态调用分析：基类指针调用虚函数，实际执行子类版本
- 完整类层次图：Base → Derived1, Derived2 的树形结构
- 字段继承：子类对象包含父类所有字段 + 自己的字段
- 综合报告：类图 + 结构体 + vtable + 成员函数列表

**学习目标：**
1. 能从一个二进制中恢复 3 个有继承关系的类
2. 能正确判断继承方向和虚函数覆盖关系
3. 能输出完整的类图（UML 风格）和结构体定义

**任务：**
1. 使用 Day 51 的多继承示例编译产物（或新的开源目标）
2. 找到所有 vtable（搜索 RTTI 或构造函数模式）
3. 通过 vtable 内容相似性判断继承关系
4. 为每个类创建结构体定义（含继承的字段）
5. 恢复所有虚函数和成员函数，标注功能
6. 绘制 UML 类图，撰写综合恢复报告

**Demo：**

```
=== 继承关系判断 ===

// vtable_Base: [func1_base, func2_base]
// vtable_Derived: [func1_derived, func2_base, func3_derived]
//                  ^ 覆盖了!      ^ 继承的     ^ 新增的

// 判断规则:
// 1. 子类 vtable 前 N 项与父类相同 → 单继承
// 2. 某项被替换 → override
// 3. 末尾新增 → 子类添加的虚函数
// 4. 对象大小: 子类 >= 父类 (包含父类所有字段)

=== 综合恢复结果 ===

// === Base ===  vtable @ 0x00405000
//   [0] Base::func1() @ 0x00401000
//   [1] Base::func2() @ 0x00401050
// struct Base { void* vtable; int base_val; };  // size 0x08

// === Derived : Base ===  vtable @ 0x00405020
//   [0] Derived::func1() @ 0x00401100  (override)
//   [1] Base::func2()    @ 0x00401050  (inherited)
//   [2] Derived::func3() @ 0x00401150  (new)
// struct Derived { void* vtable; int base_val; int derived_val; };  // 0x0C

// === MultiDerived : Base, Base2 ===
// vtable1 @ 0x00405040 (Base part):  [0] MD::func1  [1] Base::func2
// vtable2 @ 0x00405060 (Base2 part): [0] MD::funcA
// struct MultiDerived {
//     void* vtable1; int base_val;
//     void* vtable2; int base2_val;
//     int multi_val;
// };  // 0x14
```

```
// === UML 类图 (Mermaid) ===
// classDiagram
//     Base <|-- Derived
//     Base <|-- MultiDerived
//     Base2 <|-- MultiDerived
//     Base : +func1()*
//     Base : +func2()*
//     Base : +int base_val
//     Derived : +func1()*
//     Derived : +func3()*
//     Derived : +int derived_val
//     MultiDerived : +func1()*
//     MultiDerived : +funcA()*
//     MultiDerived : +int multi_val
```

**验证手段：**
- [ ] 恢复的 3 个类继承关系与源码一致
- [ ] 每个类的 vtable、结构体、成员函数均正确标注
- [ ] UML 类图完整且可在 Mermaid 渲染器中显示

**可视化工具：**
- Ghidra（多 vtable 对照 + 结构体定义）
- Mermaid / PlantUML（UML 类图渲染）

---

### 第 9 周验收标准

- [ ] 能画出 MSVC 单继承/多继承/虚继承的 vtable 布局图
- [ ] 能从无符号二进制中恢复至少 3 个类的完整定义
- [ ] 能在 Ghidra 中创建结构体并显著提升反编译可读性
- [ ] 综合报告包含：类图 + vtable + 结构体 + 成员函数列表

---

## 第 10 周：动态追踪 + 结构体实战（Day 57-62）

---

### Day 57：x64dbg + IDA/Ghidra 联动工作流

**知识范围：**
- x64dbg 界面：CPU 窗口（反汇编）、寄存器、堆栈、内存转储
- 静态 + 动态联动：Ghidra 找函数地址 → x64dbg 下断点验证
- 断点类型：软件断点（INT 3）、硬件断点、内存断点
- 地址映射：ASLR 下基址偏移计算（实际地址 = 基址 + RVA）
- x64dbg 脚本：自动下断点、记录寄存器、条件断点
- 调试符号加载：PDB 文件（如有）与 Ghidra 分析互补

**学习目标：**
1. 能建立 Ghidra 静态分析 → x64dbg 动态验证的标准工作流
2. 能处理 ASLR 下的地址映射（Ghidra 基址 vs 实际加载基址）
3. 能使用条件断点过滤大量触发，只关注目标调用

**任务：**
1. 用 Ghidra 分析一个目标程序，记录关键函数 RVA
2. x64dbg 打开同一程序，记录实际加载基址
3. 计算实际断点地址：实际地址 = x64dbg 基址 + Ghidra RVA
4. 在关键函数处下断点，运行程序触发
5. 观察寄存器状态：this 指针（ecx/rcx）、参数、返回值
6. 使用条件断点：只在特定参数值时中断

**Demo：**

```
=== Ghidra + x64dbg 联动 ===

// Ghidra 分析结果:
// 验证函数 RVA: 0x1200 (Ghidra 基址 0x00400000)
// 构造函数 RVA: 0x1100
// 虚函数调用 RVA: 0x1300

// x64dbg 中:
// 1. 打开目标 exe → 记录模块基址
//    模块窗口: target.exe → Base = 0x00A50000 (ASLR)

// 2. 计算实际地址:
//    验证函数: 0x00A50000 + 0x1200 = 0x00A51200
//    构造函数: 0x00A50000 + 0x1100 = 0x00A51100

// 3. 下断点:
//    Ctrl+G → 输入 0x00A51200 → F2 (设置断点)

// 4. 运行 (F9) → 触发断点 → 观察:
//    ECX = 0x0234ABCD  ← this 指针!
//    [ESP+4] = 参数1
//    [ESP+8] = 参数2

// 5. 条件断点:
//    右键断点 → Edit → Condition:
//    "ecx == 0x0234ABCD"  (只在特定对象时中断)
//    或: "[esp+4] == 0x64" (参数为100时)

=== x64dbg 脚本自动化 ===
bp 0x00A51200
log "verify called, this={ecx}"
bpcnd 0x00A51200 "[ecx+4] < 50"

=== 地址映射速查 ===
Ghidra ImageBase: 通常 0x00400000 (x86) 或 0x140000000 (x64)
x64dbg 实际基址: 运行时确定 (ASLR)
RVA = Ghidra地址 - Ghidra ImageBase
实际地址 = x64dbg基址 + RVA
```

**验证手段：**
- [ ] 能在 x64dbg 中成功断在 Ghidra 分析出的目标函数
- [ ] 能正确计算 ASLR 下的实际地址
- [ ] 能使用条件断点过滤非目标调用

**可视化工具：**
- x64dbg CPU 窗口（反汇编 + 寄存器 + 堆栈三联视图）
- Ghidra（静态分析参考，双屏对照）

---

### Day 58：硬件写断点找写入函数

**知识范围：**
- 硬件断点原理：DR0-DR3 调试寄存器，CPU 级别监控
- 写断点（Hardware Breakpoint on Write）：内存被写入时触发
- 与软件断点的区别：不修改代码字节，更隐蔽
- x64dbg 中设置：内存窗口 → 右键 → Breakpoint → Hardware Write
- 应用场景：找到谁修改了 HP/金币/状态字段
- 断点命中后的分析：调用栈回溯、寄存器状态、写入值

**学习目标：**
1. 能使用硬件写断点定位修改目标字段的函数
2. 能通过调用栈回溯找到完整的修改链路
3. 能区分直接写入和通过指针间接写入

**任务：**
1. 在 x64dbg 中附加目标程序（游戏或 crackme）
2. 找到目标字段地址（如 HP 地址 0x0234ABCD+0x04）
3. 在内存窗口中定位该地址 → 右键 → Hardware Breakpoint → Write
4. 触发修改（游戏中受伤），断点命中
5. 查看当前指令：`mov [ecx+04], eax` → 这就是写入函数
6. 查看调用栈（Call Stack）：追溯谁调用了写入函数

**Demo：**

```
=== x64dbg 硬件写断点 ===

1. 附加进程 → 找到 HP 地址: 0x0234ABD4 (对象基址+0x04)

2. 设置硬件写断点:
   - 底部 "Dump" 窗口 → Ctrl+G → 输入 0x0234ABD4
   - 选中该 4 字节 → 右键 → Breakpoint → Hardware, Write
   - 或: Debug → Hardware Breakpoints → Add
     Address: 0x0234ABD4, Size: 4, Type: Write

3. 运行 (F9) → 游戏中角色受伤 → 断点命中!

4. 当前指令 (CPU 窗口高亮):
   00A51234  89 41 04        mov [ecx+04], eax
   // ecx = 0x0234ABD0 (对象基址)
   // eax = 85 (新 HP 值，原来是 100，受了 15 伤害)

5. 寄存器状态:
   ECX = 0234ABD0  (this / 对象指针)
   EAX = 00000055  (85 = 新HP)
   EDX = 0000000F  (15 = 伤害值)

6. 调用栈 (View → Call Stack):
   #0  00A51234  Player::TakeDamage()     ← 当前
   #1  00A51500  Combat::ApplyDamage()    ← 调用者
   #2  00A51800  GameLoop::Update()       ← 主循环

7. 分析:
   - 写入函数: Player::TakeDamage (RVA = 0x1234)
   - this = ECX = 0x0234ABD0
   - 伤害计算: new_hp = old_hp - damage (100 - 15 = 85)

=== 硬件断点限制 ===
- 最多 4 个 (DR0-DR3)
- 大小: 1/2/4/8 字节
- 类型: Execute / Write / ReadWrite
- 优势: 不修改内存，反调试程序检测不到
```

**验证手段：**
- [ ] 硬件写断点成功命中并显示写入指令
- [ ] 能通过调用栈说出完整的修改链路（3 层以上）
- [ ] 能解释硬件断点与软件断点的实现差异

**可视化工具：**
- x64dbg（CPU + Dump + Call Stack 窗口联合分析）
- x64dbg 寄存器窗口（DR0-DR3 调试寄存器状态）

---

### Day 59：从写入函数回溯构造函数，恢复对象

**知识范围：**
- 从写入函数到对象：this 指针 → 对象起始地址
- 构造函数定位：搜索 `mov [reg], offset vtable` + 对象大小推断
- 对象生命周期：new/malloc → 构造 → 使用 → 析构 → delete/free
- 堆分配追踪：在 malloc/new 处下断点，过滤特定大小
- 对象池/数组：批量创建的对象可能连续存储
- 完整恢复流程：写入点 → this → 构造函数 → 所有字段

**学习目标：**
1. 能从任意字段写入点回溯到对象构造函数
2. 能通过构造函数恢复对象的完整字段布局
3. 能确定对象大小和分配方式

**任务：**
1. 从 Day 58 的写入函数获取 this 指针值
2. 在 this 地址处查看 vtable 指针，确认对象类型
3. 搜索构造函数：在 Ghidra 中找引用该 vtable 的 `mov [ecx], ...`
4. 在构造函数入口下断点，重新触发对象创建
5. 单步执行构造函数，记录每个字段的初始化
6. 输出完整对象布局：偏移 + 类型 + 初始值 + 语义

**Demo：**

```
=== 从写入点回溯构造函数 ===

// Day 58 结果:
// 写入指令: mov [ecx+04], eax @ RVA 0x1234
// this (ecx) = 0x0234ABD0

// Step 1: 找 vtable → 确认对象类型
// 在 x64dbg Dump 窗口查看 0x0234ABD0:
// 0234ABD0: 00 50 A5 00  → vtable 指针 = 0x00A55000
// 在 Ghidra 中: RVA = 0x5000 → 对应 Player_vtable

// Step 2: 找构造函数
// Ghidra 中搜索引用 vtable 地址的代码:
// 00401100: mov [ecx], 0x00A55000  ← 构造函数!

// Step 3: x64dbg 中在构造函数下断
// Ctrl+G → 基址+0x1100 → F2
// 重新创建对象 (如: 重新开始游戏) → 断点命中

// Step 4: 单步执行 (F7/F8):
00A51100  mov [ecx], 0xA55000     ; vtable
00A51106  mov [ecx+04], 64        ; hp = 100
00A5110D  mov [ecx+08], 32        ; mp = 50
00A51114  xorps xmm0, xmm0
00A51117  movss [ecx+0C], xmm0    ; x = 0.0
00A5111C  movss [ecx+10], xmm0    ; y = 0.0
00A51121  lea eax, [ecx+14]
00A51124  push 20
00A51126  call memset              ; name[32] = {0}
00A5112B  mov [ecx+34], 0         ; state = 0

// Step 5: 完整对象布局:
// Offset  Size  Type     Init    Name
// 0x00    4     ptr      vtable  vptr
// 0x04    4     int      100     hp
// 0x08    4     int      50      mp
// 0x0C    4     float    0.0     x
// 0x10    4     float    0.0     y
// 0x14    32    char[]   ""      name
// 0x34    4     int      0       state
// Total: 0x38 = 56 bytes

// Step 6: 确认分配:
// 在构造函数调用者处: push 0x38 / call new → 对象大小 = 56
```

**验证手段：**
- [ ] 恢复的对象布局与 Day 55 的静态分析结果一致
- [ ] 能通过构造函数单步确认每个字段的初始值
- [ ] 能确定对象大小和分配方式（new/malloc/栈）

**可视化工具：**
- x64dbg（单步执行 + 内存观察）
- Ghidra（静态对照 + 结构体定义更新）

---

### Day 60：容器识别（数组、链表）

**知识范围：**
- 数组识别：连续内存 + 索引计算 `base + index * element_size`
- 链表识别：`next` 指针字段 + 遍历循环模式
- std::vector 内存布局：{begin, end, capacity_end} 三指针
- std::list / std::map 的 MSVC 实现：_Myhead / _Mysize
- 动态数组 vs 固定数组的区分策略
- 容器元素遍历：在 x64dbg 中观察循环结构

**学习目标：**
1. 能识别常见 C++ 容器（vector/list/map）的内存布局
2. 能在反汇编中识别数组索引和链表遍历模式
3. 能在 x64dbg 内存窗口中手动遍历容器内容

**任务：**
1. 编写包含 vector/list/map 的 C++ 程序，Release 编译
2. Ghidra 打开，定位 vector 对象的三指针结构
3. 在 x64dbg 中查看 vector 实际内存：begin 指向连续元素
4. 识别链表：找 `mov eax,[ecx]` 形式的 next 指针遍历
5. 在内存窗口手动跟随 next 指针遍历整个链表
6. 总结容器识别特征表

**Demo：**

```cpp
// === container_demo.cpp ===
// 编译: cl /EHsc /O2 container_demo.cpp
#include <vector>
#include <list>
struct Item { int id; float val; };
int main() {
    std::vector<Item> vec;
    for (int i = 0; i < 5; i++) vec.push_back({i, i * 1.5f});
    std::list<int> lst;
    for (int i = 0; i < 5; i++) lst.push_back(i * 10);
    int sum = 0;
    for (auto &it : vec) sum += it.id;
    for (auto v : lst) sum += v;
    return sum;
}
```

```
=== std::vector 内存布局 (MSVC) ===

// vector 对象本身 (3 个指针, 12 字节 x86):
struct vector<Item> {
    Item* _Myfirst;   // +0x00 指向第一个元素
    Item* _Mylast;    // +0x04 指向最后一个元素的下一个
    Item* _Myend;     // +0x08 指向容量末尾
};
// 元素数量 = (_Mylast - _Myfirst) / sizeof(Item)

// x64dbg Dump 中:
// vec 对象 @ 0x0019F800:
//   +0x00 = 0x00A60000  (_Myfirst)
//   +0x04 = 0x00A60028  (_Mylast)  → 5 个 Item, 每个 8 字节 = 0x28
//   +0x08 = 0x00A60040  (_Myend)   → 容量 8 个

// 在 0x00A60000 处: 连续 5 个 Item {id, val}

=== std::list 内存布局 (MSVC) ===

// list 对象:
struct list<int> {
    _Node* _Myhead;   // +0x00 哨兵节点
    size_t _Mysize;   // +0x04 元素数量
};
// 每个 _Node: { _Next (+0x00), _Prev (+0x04), _Value (+0x08) }

// 遍历模式 (反汇编):
00401200  8B 01        mov eax,[ecx]    ; node = node->_Next
00401202  3B 46 04     cmp eax,[esi+4]  ; == head?
00401205  74 0A        je done          ; 循环结束
// 跟随: Dump 中读 [node+0] 得到下一个节点地址
```

**验证手段：**
- [ ] 能在 x64dbg 中读出 vector 的全部元素
- [ ] 能手动跟随 list 的 next 指针遍历所有节点
- [ ] 能说出 vector 三指针和 list 哨兵节点的布局

**可视化工具：**
- x64dbg Dump 窗口（容器内存逐字节观察）
- Ghidra Decompiler（容器遍历循环识别）

---

### Day 61：恢复 "角色对象"（HP/MP/坐标/状态）

**知识范围：**
- 综合对象恢复：把前几天的技能串起来
- 多字段交叉验证：同一对象在不同函数中的字段使用
- 状态机识别：state 字段的枚举值（待机/移动/攻击/死亡）
- 坐标字段：float x/y/z 的渲染函数关联
- 对象数组：角色管理器中的角色列表（vector<Character*>）
- 恢复文档：完整的结构体定义 + 字段语义表

**学习目标：**
1. 能完整恢复一个游戏角色对象的所有关键字段
2. 能识别状态机字段的枚举取值
3. 能定位角色对象数组并遍历所有角色

**任务：**
1. 选择目标游戏（植物大战僵尸僵尸对象 / 自写 demo）
2. 用 HP 写入断点定位角色对象 this
3. 回溯构造函数恢复完整字段布局
4. 通过渲染函数确认 x/y 坐标字段
5. 通过状态切换逻辑识别 state 枚举
6. 找到角色管理器，遍历所有角色对象

**Demo：**

```
=== 角色对象完整恢复 ===

// 通过多函数交叉分析得到的 Character 结构:
struct Character {
    void* vtable;     // +0x00  虚函数表
    int   hp;         // +0x04  生命值 (TakeDamage 写)
    int   mp;         // +0x08  魔法值 (CastSpell 写)
    float x;          // +0x0C  X坐标 (Render 读, Move 写)
    float y;          // +0x10  Y坐标 (Render 读, Move 写)
    float z;          // +0x14  Z坐标
    int   state;      // +0x18  状态机
    int   team;       // +0x1C  阵营 (0=玩家, 1=敌人)
    void* target;     // +0x20  当前目标指针
    char  name[32];   // +0x24  名称
};
// sizeof = 0x44

// state 枚举 (通过 switch 分析):
// 0 = IDLE   (待机)
// 1 = MOVE   (移动)
// 2 = ATTACK (攻击)
// 3 = HURT   (受击)
// 4 = DEAD   (死亡)

// 验证 state: x64dbg 中锁定 state=4 → 角色播放死亡动画

=== 角色管理器遍历 ===

// 管理器通常是单例:
// CharacterManager* mgr = [base+0xXXXX];
// std::vector<Character*> roster = mgr->roster;  // +0x10

// 遍历所有角色 (C 伪代码):
Character** begin = *(Character***)(mgr + 0x10);
Character** end   = *(Character***)(mgr + 0x14);
for (Character** p = begin; p < end; p++) {
    Character* c = *p;
    printf("%s hp=%d state=%d\n", c->name, c->hp, c->state);
}
```

**验证手段：**
- [ ] 恢复的 Character 结构体能解释所有观察到的字段访问
- [ ] 能修改 state 字段触发对应的角色动画
- [ ] 能遍历角色数组并读出每个角色的 HP

**可视化工具：**
- x64dbg（多字段动态验证）
- Ghidra Structure Editor（Character 结构体最终定义）

---

### Day 62：外部程序验证（ReadProcessMemory）

**知识范围：**
- 外部读取原理：OpenProcess + ReadProcessMemory（不注入）
- 进程权限：PROCESS_VM_READ | PROCESS_QUERY_INFORMATION
- 指针链外部解析：逐级 ReadProcessMemory 解引用
- 架构匹配：32 位程序读 32 位目标（WoW64 注意事项）
- 偏移基址：模块基址获取（EnumProcessModules / ToolHelp）
- 与 CE 锁定对比：外部只能读，写需 WriteProcessMemory

**学习目标：**
1. 能编写 C/C++ 外部程序读取目标进程的字段值
2. 能正确解析多级指针链（逐级 RPM）
3. 能处理模块基址 + 偏移的地址计算

**任务：**
1. 用 Day 61 恢复的指针链（base+offset）
2. 编写 C++ 程序：OpenProcess 获取句柄
3. 获取目标模块基址（CreateToolhelp32Snapshot）
4. 逐级 ReadProcessMemory 解析指针链
5. 读出最终字段值（HP/坐标）并打印
6. 扩展：循环读取实现实时血量监视器

**Demo：**

```cpp
// === external_reader.cpp ===
// 编译: cl /EHsc external_reader.cpp
#include <windows.h>
#include <tlhelp32.h>
#include <cstdio>

DWORD GetModuleBase(DWORD pid, const wchar_t* modName) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, pid);
    MODULEENTRY32W me = { sizeof(me) };
    DWORD base = 0;
    if (Module32FirstW(snap, &me)) {
        do {
            if (_wcsicmp(me.szModule, modName) == 0) {
                base = (DWORD)me.modBaseAddr;
                break;
            }
        } while (Module32NextW(snap, &me));
    }
    CloseHandle(snap);
    return base;
}

DWORD FindPID(const wchar_t* name) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    PROCESSENTRY32W pe = { sizeof(pe) };
    DWORD pid = 0;
    if (Process32FirstW(snap, &pe)) {
        do {
            if (_wcsicmp(pe.szExeFile, name) == 0) { pid = pe.th32ProcessID; break; }
        } while (Process32NextW(snap, &pe));
    }
    CloseHandle(snap);
    return pid;
}

template<typename T>
T Read(HANDLE h, DWORD addr) {
    T v = {};
    ReadProcessMemory(h, (LPCVOID)addr, &v, sizeof(T), nullptr);
    return v;
}

int main() {
    DWORD pid = FindPID(L"game.exe");
    HANDLE h = OpenProcess(PROCESS_VM_READ | PROCESS_QUERY_INFORMATION, FALSE, pid);
    DWORD base = GetModuleBase(pid, L"game.exe");

    // 指针链: [[base+0x325770]+0x10]+0x04 = HP
    DWORD ptr1 = Read<DWORD>(h, base + 0x325770);
    DWORD ptr2 = Read<DWORD>(h, ptr1 + 0x10);
    int   hp   = Read<int>(h, ptr2 + 0x04);
    float x    = Read<float>(h, ptr2 + 0x0C);
    float y    = Read<float>(h, ptr2 + 0x10);

    printf("HP = %d\n", hp);
    printf("Pos = (%.2f, %.2f)\n", x, y);

    CloseHandle(h);
    return 0;
}
```

**验证手段：**
- [ ] 外部程序读出的 HP 与游戏内显示一致
- [ ] 能正确解析至少 2 级指针链
- [ ] 能处理目标进程重启后基址变化的情况

**可视化工具：**
- Visual Studio / VS Code（编译运行外部读取器）
- Cheat Engine（对照验证读取结果正确性）

---

### 第 10 周验收标准

- [ ] 能建立 Ghidra 静态 + x64dbg 动态的联动分析工作流
- [ ] 能用硬件断点 + 构造函数回溯完整恢复一个角色对象
- [ ] 能识别 vector/list 容器并遍历元素
- [ ] 能编写外部 ReadProcessMemory 程序读取恢复的字段

---

## 第 11 周：DLL 注入（Day 63-68）

---

### Day 63：CreateRemoteThread + LoadLibrary 注入

**知识范围：**
- 经典注入三件套：VirtualAllocEx + WriteProcessMemory + CreateRemoteThread
- LoadLibrary 作为线程入口：参数为 DLL 路径字符串
- 远程线程执行流程：目标进程加载 DLL → DllMain 执行
- 权限要求：PROCESS_CREATE_THREAD | VM_OPERATION | VM_WRITE
- DllMain 中的初始化逻辑：DLL_PROCESS_ATTACH
- 注入失败排查：路径编码、架构匹配（x86 DLL 注入 x86 进程）

**学习目标：**
1. 能编写经典的 CreateRemoteThread + LoadLibrary 注入器
2. 能编写一个带 DllMain 的测试 DLL
3. 能排查注入失败的常见原因

**任务：**
1. 编写测试 DLL：DllMain 中弹窗或写日志确认加载成功
2. 编写注入器：OpenProcess → VirtualAllocEx → WriteProcessMemory
3. CreateRemoteThread 以 LoadLibraryW 为入口，参数为 DLL 路径
4. 注入到目标进程，验证 DllMain 执行
5. 用 Process Hacker 确认 DLL 出现在目标模块列表
6. 练习排错：故意用错架构/路径，观察失败现象

**Demo：**

```cpp
// === test_dll.cpp (测试 DLL) ===
// 编译: cl /LD test_dll.cpp /link user32.lib
#include <windows.h>
BOOL APIENTRY DllMain(HMODULE h, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        DisableThreadLibraryCalls(h);
        MessageBoxA(NULL, "DLL injected!", "Success", MB_OK);
    }
    return TRUE;
}
```

```cpp
// === injector.cpp (经典注入器) ===
// 编译: cl /EHsc injector.cpp
#include <windows.h>
#include <cstdio>

int wmain(int argc, wchar_t** argv) {
    if (argc < 3) { wprintf(L"Usage: injector <pid> <dll_path>\n"); return 1; }
    DWORD pid = _wtoi(argv[1]);
    const wchar_t* dllPath = argv[2];
    size_t pathSize = (wcslen(dllPath) + 1) * sizeof(wchar_t);

    HANDLE hProc = OpenProcess(
        PROCESS_CREATE_THREAD | PROCESS_VM_OPERATION |
        PROCESS_VM_WRITE | PROCESS_VM_READ | PROCESS_QUERY_INFORMATION,
        FALSE, pid);
    if (!hProc) { printf("OpenProcess failed: %lu\n", GetLastError()); return 1; }

    // 1. 在目标进程分配内存
    LPVOID remoteBuf = VirtualAllocEx(hProc, NULL, pathSize,
                                      MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    // 2. 写入 DLL 路径
    WriteProcessMemory(hProc, remoteBuf, dllPath, pathSize, NULL);

    // 3. 获取 LoadLibraryW 地址 (kernel32 基址跨进程一致)
    HMODULE k32 = GetModuleHandleW(L"kernel32.dll");
    FARPROC loadLib = GetProcAddress(k32, "LoadLibraryW");

    // 4. 创建远程线程
    HANDLE hThread = CreateRemoteThread(hProc, NULL, 0,
        (LPTHREAD_START_ROUTINE)loadLib, remoteBuf, 0, NULL);
    if (!hThread) { printf("CreateRemoteThread failed: %lu\n", GetLastError()); return 1; }

    WaitForSingleObject(hThread, INFINITE);
    printf("[+] Injection done!\n");

    VirtualFreeEx(hProc, remoteBuf, 0, MEM_RELEASE);
    CloseHandle(hThread);
    CloseHandle(hProc);
    return 0;
}
```

**验证手段：**
- [ ] 注入后目标进程弹出 "DLL injected!" 消息框
- [ ] Process Hacker 中能看到 test_dll 出现在目标模块列表
- [ ] 能排查并修复一次故意制造的注入失败

**可视化工具：**
- Process Hacker（模块列表验证 DLL 已加载）
- Visual Studio（编译 DLL 和注入器）

---

### Day 64：Manual Map 理论（6 步骤）

**知识范围：**
- Manual Map 动机：绕过 LoadLibrary 的模块记录（无 PEB 模块链表）
- 步骤 1：在目标进程分配内存（按 PE SizeOfImage）
- 步骤 2：复制 PE 头 + 各节区到目标内存（按节区 RVA）
- 步骤 3：处理重定位（Base Relocation），修正绝对地址
- 步骤 4：解析导入表（IAT），填充目标进程中 API 地址
- 步骤 5：调用 DllMain（TLS 回调 + DLL_PROCESS_ATTACH）
- 步骤 6：清理 PE 头（可选，抹除 MZ/PE 特征）

**学习目标：**
1. 能完整描述 Manual Map 的 6 个步骤及其目的
2. 能解释为什么 Manual Map 能绕过模块检测
3. 能说出重定位和导入表处理的必要性

**任务：**
1. 复习 PE 结构：DOS Header / NT Headers / Section Table
2. 理解步骤 1-2：内存分配与节区映射（VA vs Raw 偏移）
3. 理解步骤 3：Base Relocation 表的处理逻辑
4. 理解步骤 4：Import Directory 与 IAT 填充
5. 理解步骤 5：DllMain 调用方式（远程线程或 hijack）
6. 画出 Manual Map 完整流程图

**Demo：**

```
=== Manual Map 6 步骤详解 ===

步骤 1: 分配内存
  VirtualAllocEx(hProc, NULL, ntHeaders->OptionalHeader.SizeOfImage,
                 MEM_COMMIT|MEM_RESERVE, PAGE_EXECUTE_READWRITE)
  // 分配整个映像大小的内存

步骤 2: 映射节区
  // 先复制 PE 头 (SizeOfHeaders)
  WriteProcessMemory(dst, localBase, SizeOfHeaders)
  // 再逐节区复制 (按 VirtualAddress 和 SizeOfRawData)
  for each section:
      WriteProcessMemory(dst + sec.VirtualAddress,
                         localBase + sec.PointerToRawData,
                         sec.SizeOfRawData)

步骤 3: 处理重定位
  // 实际基址 delta = dst - 原 ImageBase
  IMAGE_BASE_RELOCATION* reloc = DataDirectory[IMAGE_DIRECTORY_ENTRY_BASERELOC]
  for each reloc block:
      for each entry:
          if type == IMAGE_REL_BASED_HIGHLOW:
              *(DWORD*)(dst + block + offset) += delta

步骤 4: 解析导入表
  IMAGE_IMPORT_DESCRIPTOR* imp = DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT]
  for each dll:
      HMODULE h = GetModuleHandle(dllName)  // 目标进程中
      for each thunk:
          IAT[i] = GetProcAddress(h, funcName)

步骤 5: 调用 DllMain
  // 入口点 = dst + AddressOfEntryPoint
  DllMain(dst, DLL_PROCESS_ATTACH, NULL)
  // 通过 CreateRemoteThread 或线程劫持执行

步骤 6: 抹除头 (可选)
  // 用 0 覆盖前 0x1000 字节, 隐藏 MZ/PE 特征
  VirtualProtect 改为 PAGE_NOACCESS 或清零

=== 为什么能绕过检测 ===
LoadLibrary: 会在 PEB.Ldr 模块链表记录 DLL → 易被枚举检测
Manual Map:  不经过 LoadLibrary → 模块链表无记录 → 隐蔽
```

**验证手段：**
- [ ] 能不看资料说出 Manual Map 的 6 个步骤
- [ ] 能解释重定位和导入表处理的原因
- [ ] 能画出完整的 Manual Map 流程图

**可视化工具：**
- draw.io（Manual Map 流程图）
- PE-bear（观察 PE 节区表、重定位表、导入表结构）

---

### Day 65：实现 Manual Map 注入器（C/C++）

**知识范围：**
- 本地解析 PE：在注入器进程中读取 DLL 文件并解析头
- 远程写入：分步骤把解析结果写入目标进程
- 远程执行 DllMain：shellcode 或 CreateRemoteThread
- 错误处理：每步检查返回值，失败时清理
- 架构匹配：x64 注入器只能 manual map x64 DLL 到 x64 进程
- 调试技巧：用 x64dbg 观察目标进程内存中的映像

**学习目标：**
1. 能实现一个可工作的 Manual Map 注入器
2. 能正确处理重定位和导入表
3. 能用调试器验证注入后的内存映像

**任务：**
1. 实现 PE 解析：读取 DLL 到本地内存，解析 NT Headers
2. 实现节区映射：分配 + 复制头和各节区
3. 实现重定位处理：遍历 Base Relocation 表
4. 实现导入表解析：填充 IAT
5. 实现 DllMain 调用：CreateRemoteThread 执行入口点
6. 用 x64dbg 验证目标进程中的映像布局

**Demo：**

```cpp
// === manual_map.cpp (核心框架) ===
// 编译: cl /EHsc manual_map.cpp
#include <windows.h>
#include <cstdio>

using DllMain_t = BOOL(WINAPI*)(HINSTANCE, DWORD, LPVOID);

bool ManualMap(HANDLE hProc, const wchar_t* dllPath) {
    // 读取 DLL 文件到本地
    HANDLE hFile = CreateFileW(dllPath, GENERIC_READ, FILE_SHARE_READ,
                               NULL, OPEN_EXISTING, 0, NULL);
    DWORD fileSize = GetFileSize(hFile, NULL);
    BYTE* localBase = (BYTE*)VirtualAlloc(NULL, fileSize,
                                          MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    DWORD rd; ReadFile(hFile, localBase, fileSize, &rd, NULL);
    CloseHandle(hFile);

    auto* dosHdr = (IMAGE_DOS_HEADER*)localBase;
    auto* ntHdr = (IMAGE_NT_HEADERS*)(localBase + dosHdr->e_lfanew);
    SIZE_T imageSize = ntHdr->OptionalHeader.SizeOfImage;

    // 步骤1: 分配远程内存
    BYTE* remoteBase = (BYTE*)VirtualAllocEx(hProc, NULL, imageSize,
        MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);

    // 步骤2: 复制头 + 节区
    WriteProcessMemory(hProc, remoteBase, localBase,
                       ntHdr->OptionalHeader.SizeOfHeaders, NULL);
    auto* sec = IMAGE_FIRST_SECTION(ntHdr);
    for (WORD i = 0; i < ntHdr->FileHeader.NumberOfSections; i++, sec++) {
        WriteProcessMemory(hProc, remoteBase + sec->VirtualAddress,
            localBase + sec->PointerToRawData, sec->SizeOfRawData, NULL);
    }

    // 步骤3: 重定位
    ptrdiff_t delta = (ptrdiff_t)(remoteBase - ntHdr->OptionalHeader.ImageBase);
    auto* relocDir = &ntHdr->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_BASERELOC];
    auto* reloc = (IMAGE_BASE_RELOCATION*)(localBase + relocDir->VirtualAddress);
    while (reloc->VirtualAddress) {
        int count = (reloc->SizeOfBlock - sizeof(IMAGE_BASE_RELOCATION)) / sizeof(WORD);
        WORD* entries = (WORD*)(reloc + 1);
        for (int i = 0; i < count; i++) {
            if ((entries[i] >> 12) == IMAGE_REL_BASED_HIGHLOW) {
                DWORD patchAddr = (DWORD)(remoteBase + reloc->VirtualAddress + (entries[i] & 0xFFF));
                DWORD val; ReadProcessMemory(hProc, (LPCVOID)patchAddr, &val, 4, NULL);
                val += (DWORD)delta;
                WriteProcessMemory(hProc, (LPVOID)patchAddr, &val, 4, NULL);
            }
        }
        reloc = (IMAGE_BASE_RELOCATION*)((BYTE*)reloc + reloc->SizeOfBlock);
    }

    // 步骤4: 导入表 (简化: 在本地解析后写 IAT)
    auto* impDir = &ntHdr->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    auto* imp = (IMAGE_IMPORT_DESCRIPTOR*)(localBase + impDir->VirtualAddress);
    while (imp->Name) {
        const char* dllName = (const char*)(localBase + imp->Name);
        HMODULE hMod = GetModuleHandleA(dllName);
        auto* thunk = (IMAGE_THUNK_DATA*)(localBase + imp->FirstThunk);
        DWORD iatRva = imp->FirstThunk;
        int idx = 0;
        while (thunk->u1.AddressOfData) {
            auto* byName = (IMAGE_IMPORT_BY_NAME*)(localBase + thunk->u1.AddressOfData);
            FARPROC func = GetProcAddress(hMod, byName->Name);
            WriteProcessMemory(hProc, remoteBase + iatRva + idx * sizeof(DWORD),
                               &func, sizeof(DWORD), NULL);
            thunk++; idx++;
        }
        imp++;
    }

    // 步骤5: 调用 DllMain
    DllMain_t entry = (DllMain_t)(remoteBase + ntHdr->OptionalHeader.AddressOfEntryPoint);
    HANDLE hThread = CreateRemoteThread(hProc, NULL, 0,
        (LPTHREAD_START_ROUTINE)entry, remoteBase, 0, NULL);
    WaitForSingleObject(hThread, INFINITE);
    CloseHandle(hThread);

    VirtualFree(localBase, 0, MEM_RELEASE);
    return true;
}
```

**验证手段：**
- [ ] Manual Map 注入器成功加载测试 DLL（DllMain 执行）
- [ ] x64dbg 中能看到目标内存中的 PE 映像
- [ ] 模块列表中不出现注入的 DLL（验证隐蔽性）

**可视化工具：**
- x64dbg（观察目标进程内存映像）
- PE-bear（对照 PE 结构调试解析逻辑）

---

### Day 66：注入检测与规避（PEB unlink、模块隐藏）

**知识范围：**
- 检测手段：枚举 PEB.Ldr 模块链表（InLoadOrder/InMemoryOrder/InInitOrder）
- 检测手段：VAD（Virtual Address Descriptor）树扫描
- 检测手段：内存特征扫描（MZ/PE 头）
- 规避：PEB unlink（从三条链表中摘除节点）
- 规避：抹除 PE 头（清除 MZ/PE 魔数）
- 规避：修改内存保护属性，隐藏可执行页

**学习目标：**
1. 能说出至少 3 种注入检测手段
2. 能实现 PEB unlink 隐藏模块
3. 能理解每种规避手段对抗的检测方式

**任务：**
1. 编写检测程序：枚举目标进程 PEB 模块链表
2. 理解 PEB.Ldr 三条链表的结构（LIST_ENTRY）
3. 实现 PEB unlink：在注入 DLL 中摘除自身节点
4. 实现 PE 头抹除：注入后清零前 0x1000 字节
5. 对比测试：检测程序能否发现隐藏前后的模块
6. 总结检测 vs 规避对抗表

**Demo：**

```cpp
// === 在注入 DLL 中实现 PEB unlink + 抹头 ===
#include <windows.h>
#include <winternl.h>

struct LDR_ENTRY {
    LIST_ENTRY InLoadOrder;
    LIST_ENTRY InMemoryOrder;
    LIST_ENTRY InInitOrder;
    PVOID DllBase;
    // ...
};

void UnlinkFromPEB(HMODULE self) {
    PEB* peb = (PEB*)__readfsdword(0x30);   // x86; x64 用 __readgsqword(0x60)
    PEB_LDR_DATA* ldr = peb->Ldr;

    // 遍历 InLoadOrderModuleList 找到自身并摘除
    LIST_ENTRY* head = &ldr->InLoadOrderModuleList;
    for (LIST_ENTRY* e = head->Flink; e != head; e = e->Flink) {
        LDR_ENTRY* entry = CONTAINING_RECORD(e, LDR_ENTRY, InLoadOrder);
        if (entry->DllBase == self) {
            // 从三条链表摘除
            entry->InLoadOrder.Blink->Flink = entry->InLoadOrder.Flink;
            entry->InLoadOrder.Flink->Blink = entry->InLoadOrder.Blink;
            entry->InMemoryOrder.Blink->Flink = entry->InMemoryOrder.Flink;
            entry->InMemoryOrder.Flink->Blink = entry->InMemoryOrder.Blink;
            entry->InInitOrder.Blink->Flink = entry->InInitOrder.Flink;
            entry->InInitOrder.Flink->Blink = entry->InInitOrder.Blink;
            break;
        }
    }
}

void EraseHeader(HMODULE self) {
    DWORD oldProt;
    VirtualProtect(self, 0x1000, PAGE_READWRITE, &oldProt);
    SecureZeroMemory(self, 0x1000);   // 抹除 MZ/PE 头
    VirtualProtect(self, 0x1000, oldProt, &oldProt);
}

BOOL APIENTRY DllMain(HMODULE h, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        UnlinkFromPEB(h);
        EraseHeader(h);
    }
    return TRUE;
}
```

```
=== 检测 vs 规避对抗表 ===
检测手段              | 规避手段
---------------------|---------------------------
PEB 模块链表枚举      | PEB unlink (摘除节点)
VAD 树扫描           | 难以完全规避 (内核可见)
MZ/PE 头特征扫描      | 抹除 PE 头
可执行内存页扫描      | 修改保护属性 / 分离代码数据
NtQueryVirtualMemory | 需内核级隐藏
```

**验证手段：**
- [ ] 检测程序能枚举出普通注入的 DLL
- [ ] PEB unlink + 抹头后检测程序找不到该模块
- [ ] 能说出 PEB 三条链表的名称和用途

**可视化工具：**
- Process Hacker（隐藏前后模块列表对比）
- x64dbg（观察 PEB.Ldr 链表内存结构）

---

### Day 67：Rust 注入器（windows-rs crate）

**知识范围：**
- Rust 系统编程优势：内存安全、无 UB、错误处理清晰
- windows-rs crate：微软官方 Windows API 绑定
- Cargo 项目配置：features 启用 Win32 子系统 API
- Result<T> 错误处理：替代 GetLastError 模式
-  unsafe 块：调用 Win32 FFI 的必要性
- Rust vs C 注入器对比：可读性和安全性

**学习目标：**
1. 能用 windows-rs 编写 CreateRemoteThread 注入器
2. 能正确配置 Cargo.toml 的 Win32 features
3. 能体会 Rust 在系统编程中的错误处理优势

**任务：**
1. 创建 Cargo 项目，配置 windows-rs 依赖和 features
2. 实现 FindPID 和 OpenProcess（Result 错误处理）
3. 实现 VirtualAllocEx + WriteProcessMemory
4. 实现 CreateRemoteThread + LoadLibraryW
5. 编译运行，注入测试 DLL
6. 对比 Rust 与 C 版本的代码差异

**Demo：**

```toml
# === Cargo.toml ===
[package]
name = "rust_injector"
version = "0.1.0"
edition = "2021"

[dependencies.windows]
version = "0.58"
features = [
    "Win32_Foundation",
    "Win32_System_Threading",
    "Win32_System_Memory",
    "Win32_System_Diagnostics_ToolHelp",
    "Win32_System_LibraryLoader",
]
```

```rust
// === src/main.rs ===
use std::ffi::OsStr;
use std::os::windows::ffi::OsStrExt;
use windows::core::Result;
use windows::Win32::Foundation::CloseHandle;
use windows::Win32::System::Diagnostics::ToolHelp::*;
use windows::Win32::System::LibraryLoader::{GetModuleHandleW, GetProcAddress};
use windows::Win32::System::Memory::*;
use windows::Win32::System::Threading::*;

fn find_pid(name: &str) -> Result<u32> {
    unsafe {
        let snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)?;
        let mut pe = PROCESSENTRY32W { dwSize: std::mem::size_of::<PROCESSENTRY32W>() as u32, ..Default::default() };
        let mut pid = 0u32;
        if Process32FirstW(snap, &mut pe).is_ok() {
            loop {
                let exe = String::from_utf16_lossy(&pe.szExeFile);
                if exe.trim_end_matches('\0').eq_ignore_ascii_case(name) {
                    pid = pe.th32ProcessID;
                    break;
                }
                if Process32NextW(snap, &mut pe).is_err() { break; }
            }
        }
        let _ = CloseHandle(snap);
        Ok(pid)
    }
}

fn main() -> Result<()> {
    let pid = find_pid("game.exe").unwrap();
    let dll_path: Vec<u16> = OsStr::new("C:\\test_dll.dll")
        .encode_wide().chain(std::iter::once(0)).collect();
    let buf_size = dll_path.len() * 2;

    unsafe {
        let hproc = OpenProcess(
            PROCESS_CREATE_THREAD | PROCESS_VM_OPERATION |
            PROCESS_VM_WRITE | PROCESS_VM_READ | PROCESS_QUERY_INFORMATION,
            false, pid)?;

        let remote = VirtualAllocEx(hproc, None, buf_size,
                                    MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE)?;
        let mut written = 0;
        WriteProcessMemory(hproc, remote, dll_path.as_ptr() as _, buf_size, Some(&mut written))?;

        let k32 = GetModuleHandleW(windows::core::w!("kernel32.dll"))?;
        let load_lib = GetProcAddress(k32, windows::core::s!("LoadLibraryW")).unwrap();

        let hthread = CreateRemoteThread(hproc, None, 0,
            Some(std::mem::transmute(load_lib)), Some(remote as _), 0, None)?;
        let _ = WaitForSingleObject(hthread, u32::MAX);

        println!("[+] Injection done!");
        let _ = CloseHandle(hthread);
        let _ = CloseHandle(hproc);
    }
    Ok(())
}
```

**验证手段：**
- [ ] Rust 注入器成功编译并注入测试 DLL
- [ ] 能正确配置 windows-rs 的 features
- [ ] 能对比说出 Rust 相对 C 的 2 个安全性优势

**可视化工具：**
- VS Code + rust-analyzer（Rust 开发）
- Process Hacker（验证注入结果）

---

### Day 68：综合实战：注入 + 读取恢复的对象字段

**知识范围：**
- 综合应用：把对象恢复（第10周）和注入（第11周）结合
- 注入 DLL 内部读取：DLL 在目标进程内，直接用指针访问
- 内部 vs 外部读取：注入后无需 RPM，直接解引用
- 实时数据导出：DLL 内开线程，定期写文件/共享内存
- 模块化设计：注入器 + 功能 DLL 分离
- 完整工作流复盘：搜索 → 恢复 → 注入 → 利用

**学习目标：**
1. 能编写注入 DLL 直接读取恢复的对象字段
2. 能实现 DLL 内部线程持续导出数据
3. 能完成从对象恢复到注入利用的完整链路

**任务：**
1. 复用第 10 周恢复的 Character 结构体和指针链
2. 编写功能 DLL：内部解析指针链，读取 HP/坐标
3. DLL 内创建线程，每秒打印/写出角色数据
4. 用 Day 63/65 的注入器注入功能 DLL
5. 验证读出的数据与游戏内一致
6. 撰写完整实战报告（搜索→恢复→注入→利用）

**Demo：**

```cpp
// === feature_dll.cpp (注入后内部读取) ===
// 编译: cl /LD feature_dll.cpp
#include <windows.h>
#include <cstdio>

struct Character {
    void* vtable;
    int hp;        // +0x04
    int mp;        // +0x08
    float x;       // +0x0C
    float y;       // +0x10
};

DWORD WINAPI DataThread(LPVOID param) {
    HMODULE base = (HMODULE)param;   // 模块基址
    FILE* f = fopen("C:\\dump\\chars.txt", "w");
    while (true) {
        // 内部直接解引用 (无需 ReadProcessMemory!)
        DWORD ptr1 = *(DWORD*)((BYTE*)base + 0x325770);
        if (ptr1) {
            DWORD ptr2 = *(DWORD*)(ptr1 + 0x10);
            if (ptr2) {
                Character* c = (Character*)(ptr2);
                if (f) {
                    fprintf(f, "HP=%d MP=%d Pos=(%.1f,%.1f)\n",
                            c->hp, c->mp, c->x, c->y);
                    fflush(f);
                }
            }
        }
        Sleep(1000);
    }
    return 0;
}

BOOL APIENTRY DllMain(HMODULE h, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        DisableThreadLibraryCalls(h);
        CreateThread(NULL, 0, DataThread, h, 0, NULL);
    }
    return TRUE;
}
```

```
=== 完整工作流复盘 ===

第5-6周: CE 搜索定位 HP 地址 + 指针链
第9-10周: Ghidra/x64dbg 恢复 Character 结构体
第11周:  注入器把 feature_dll 注入游戏
本周:    DLL 内部直接读取所有角色数据

内部读取优势:
- 无需 OpenProcess / ReadProcessMemory
- 直接指针解引用, 速度快
- 可调用游戏内部函数 (后续 Hook 铺垫)
```

**验证手段：**
- [ ] 注入后 dump 文件持续输出正确的角色数据
- [ ] 数据与游戏内实时状态一致
- [ ] 完整实战报告涵盖搜索→恢复→注入→利用全流程

**可视化工具：**
- Process Hacker（确认 DLL 注入）
- 文本编辑器（查看实时导出的角色数据）

---

### 第 11 周验收标准

- [ ] 能编写 CreateRemoteThread + LoadLibrary 经典注入器
- [ ] 能说出 Manual Map 的 6 个步骤并实现核心逻辑
- [ ] 能实现 PEB unlink + 抹头的模块隐藏
- [ ] 能用 Rust（windows-rs）编写注入器
- [ ] 完成注入 + 内部读取恢复对象的综合实战

---

## 第 12 周：Hook 技术（Day 69-74）

---

### Day 69：IAT Hook 原理 + 实现

**知识范围：**
- IAT（Import Address Table）：PE 导入表中存储 API 地址的数组
- IAT Hook 原理：把 IAT 中的 API 地址替换为自己的函数
- 作用范围：只影响通过 IAT 调用的模块（每个模块独立 IAT）
- 实现步骤：定位 IAT → 修改保护属性 → 替换函数指针
- 优点：简单稳定；缺点：无法 hook 直接调用/GetProcAddress 调用
- 与 Inline Hook 的对比：IAT 改数据，Inline 改代码

**学习目标：**
1. 能解释 IAT Hook 的原理和作用范围限制
2. 能实现一个 IAT Hook（如 hook MessageBoxA）
3. 能说出 IAT Hook 的局限性

**任务：**
1. 复习 PE 导入表结构：IMAGE_IMPORT_DESCRIPTOR + IAT
2. 编写目标程序：调用 MessageBoxA
3. 编写 Hook：遍历 IAT 找到 MessageBoxA 的 thunk
4. 修改内存保护，替换为自定义函数指针
5. 自定义函数中调用原函数（保存原始指针）
6. 验证：触发 MessageBoxA 时先经过自定义逻辑

**Demo：**

```cpp
// === iat_hook.cpp ===
// 编译: cl /EHsc iat_hook.cpp /link user32.lib
#include <windows.h>
#include <cstdio>

// 原始函数指针
using MsgBox_t = int(WINAPI*)(HWND, LPCSTR, LPCSTR, UINT);
MsgBox_t g_origMessageBoxA = NULL;

// 自定义函数
int WINAPI HookedMessageBoxA(HWND hwnd, LPCSTR text, LPCSTR cap, UINT type) {
    printf("[Hook] MessageBoxA intercepted: %s\n", text);
    // 修改内容后调用原函数
    return g_origMessageBoxA(hwnd, "HOOKED!", cap, type);
}

// IAT Hook 核心
bool IATHook(const char* targetApi, void* hookFunc, void** origOut) {
    BYTE* base = (BYTE*)GetModuleHandleA(NULL);
    auto* dosHdr = (IMAGE_DOS_HEADER*)base;
    auto* ntHdr = (IMAGE_NT_HEADERS*)(base + dosHdr->e_lfanew);
    auto* impDir = &ntHdr->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    auto* imp = (IMAGE_IMPORT_DESCRIPTOR*)(base + impDir->VirtualAddress);

    while (imp->Name) {
        auto* thunk = (IMAGE_THUNK_DATA*)(base + imp->FirstThunk);
        auto* origThunk = (IMAGE_THUNK_DATA*)(base + imp->OriginalFirstThunk);
        while (origThunk->u1.AddressOfData) {
            if (!(origThunk->u1.Ordinal & IMAGE_ORDINAL_FLAG)) {
                auto* byName = (IMAGE_IMPORT_BY_NAME*)(base + origThunk->u1.AddressOfData);
                if (strcmp(byName->Name, targetApi) == 0) {
                    // 找到目标, 替换 IAT 项
                    DWORD oldProt;
                    VirtualProtect(&thunk->u1.Function, sizeof(DWORD), PAGE_READWRITE, &oldProt);
                    *origOut = (void*)thunk->u1.Function;       // 保存原始
                    thunk->u1.Function = (DWORD)hookFunc;        // 替换为 hook
                    VirtualProtect(&thunk->u1.Function, sizeof(DWORD), oldProt, &oldProt);
                    return true;
                }
            }
            thunk++; origThunk++;
        }
        imp++;
    }
    return false;
}

int main() {
    IATHook("MessageBoxA", HookedMessageBoxA, (void**)&g_origMessageBoxA);
    printf("IAT Hook installed. Calling MessageBoxA...\n");
    MessageBoxA(NULL, "Hello", "Test", MB_OK);  // 会被 hook
    return 0;
}
```

**验证手段：**
- [ ] 触发 MessageBoxA 时控制台打印拦截信息且弹窗内容被改
- [ ] 能解释 IAT Hook 只影响当前模块 IAT 的原因
- [ ] 能说出 IAT Hook 无法 hook 哪些调用方式

**可视化工具：**
- PE-bear（观察 IAT 结构）
- x64dbg（观察 IAT 项被替换前后的值）

---

### Day 70：Inline Hook 原理（JMP + trampoline）

**知识范围：**
- Inline Hook 原理：在目标函数开头写入 JMP 跳转到 hook
- Trampoline（跳板）：保存被覆盖的原始指令 + 跳回原函数
- 指令边界问题：必须覆盖完整指令（不能截断）
- 长度解码：需要反汇编引擎计算指令长度（如 LDE / Zydis）
- 相对跳转计算：JMP rel32 的偏移 = 目标 - (当前+5)
- 与 IAT Hook 对比：Inline 能 hook 任意函数（含非导出）

**学习目标：**
1. 能解释 Inline Hook 的 JMP + trampoline 机制
2. 能手动计算 JMP rel32 偏移
3. 能理解 trampoline 的作用和指令边界问题

**任务：**
1. 理解 Inline Hook 三步：覆盖开头 / 建 trampoline / 跳回
2. 手动计算一个 JMP rel32 的偏移值
3. 理解为什么需要长度解码引擎（指令边界）
4. 编写最简 Inline Hook（固定 5 字节覆盖）
5. 实现 trampoline：复制原始指令 + JMP 回原函数+5
6. 用 x64dbg 观察 hook 前后的指令字节

**Demo：**

```
=== Inline Hook 原理图解 ===

原始函数:
  0x1000:  push ebp          \
  0x1001:  mov ebp,esp        } 被覆盖的前 5+ 字节
  0x1003:  sub esp,0x10      /
  0x1006:  ...               ← 剩余原始代码

Hook 后:
  0x1000:  jmp HookFunc      ← 5 字节 JMP (E9 rel32)
  0x1005:  nop               ← 填充 (如果原指令 > 5 字节)
  0x1006:  ...               ← 剩余原始代码

Trampoline (跳板):
  0x2000:  push ebp          \ 复制的原始指令
  0x2001:  mov ebp,esp        }
  0x2003:  sub esp,0x10      /
  0x2006:  jmp 0x1006        ← 跳回原函数被覆盖处之后

HookFunc:
  // 自定义逻辑
  // 调用原函数 = 调用 trampoline
```

```cpp
// === 最简 Inline Hook (x86, 固定覆盖 5 字节) ===
#include <windows.h>
#include <cstring>
#include <cstdio>

BYTE g_origBytes[5];
BYTE* g_target = NULL;
BYTE g_trampoline[16];

void InstallInlineHook(void* target, void* hook) {
    g_target = (BYTE*)target;
    // 1. 保存原始 5 字节
    memcpy(g_origBytes, g_target, 5);

    // 2. 构建 trampoline: 原始指令 + jmp 回 target+5
    memcpy(g_trampoline, g_origBytes, 5);
    g_trampoline[5] = 0xE9;  // jmp rel32
    DWORD backRel = (DWORD)(g_target + 5) - (DWORD)(g_trampoline + 5) - 5;
    memcpy(g_trampoline + 6, &backRel, 4);
    DWORD op;
    VirtualProtect(g_trampoline, 16, PAGE_EXECUTE_READWRITE, &op);

    // 3. 在目标处写 jmp hook
    VirtualProtect(g_target, 5, PAGE_EXECUTE_READWRITE, &op);
    g_target[0] = 0xE9;
    DWORD rel = (DWORD)hook - (DWORD)g_target - 5;
    memcpy(g_target + 1, &rel, 4);
    VirtualProtect(g_target, 5, op, &op);
}

// JMP rel32 偏移计算示例:
// 当前指令地址 = 0x1000, 指令长 5, 目标 = 0x2000
// rel32 = 0x2000 - (0x1000 + 5) = 0x0FFB
```

**验证手段：**
- [ ] 能手动算出给定地址的 JMP rel32 偏移
- [ ] 能解释 trampoline 为什么必须复制完整指令
- [ ] x64dbg 中能看到目标函数开头的 E9 JMP

**可视化工具：**
- x64dbg（观察 hook 前后指令字节变化）
- 纸笔（画 JMP + trampoline 跳转流程图）

---

### Day 71：MinHook 库实践

**知识范围：**
- MinHook：轻量级开源 x86/x64 hook 库
- 优势：自动处理长度解码、trampoline、多线程安全
- API：MH_Initialize / MH_CreateHook / MH_EnableHook
- 原函数调用：trampoline 自动生成为原函数指针
- 批量启用：MH_EnableHook(MH_ALL_HOOKS)
- 实战：hook 任意 API 或内部函数

**学习目标：**
1. 能集成 MinHook 库并 hook 一个 API
2. 能正确使用 trampoline 调用原函数
3. 能 hook 多个函数并管理生命周期

**任务：**
1. 下载 MinHook（GitHub TsudaKageyu/minhook），编译或获取预编译
2. 包含头文件，链接 lib
3. MH_Initialize 初始化
4. MH_CreateHook 创建 hook（目标 / hook 函数 / 原函数指针）
5. MH_EnableHook 启用
6. 验证 hook 生效，程序退出时 MH_Uninitialize

**Demo：**

```cpp
// === minhook_demo.cpp ===
// 编译: cl /EHsc minhook_demo.cpp MinHook.lib /link user32.lib
#include <windows.h>
#include <cstdio>
#include "MinHook.h"

using MsgBox_t = int(WINAPI*)(HWND, LPCSTR, LPCSTR, UINT);
MsgBox_t fpOrigMessageBoxA = NULL;

int WINAPI DetourMessageBoxA(HWND hwnd, LPCSTR text, LPCSTR cap, UINT type) {
    printf("[MinHook] intercepted: %s\n", text);
    // 通过 trampoline 调用原函数
    return fpOrigMessageBoxA(hwnd, text, "[Hooked]", type);
}

using Sleep_t = void(WINAPI*)(DWORD);
Sleep_t fpOrigSleep = NULL;
void WINAPI DetourSleep(DWORD ms) {
    printf("[MinHook] Sleep(%lu) -> halved\n", ms);
    fpOrigSleep(ms / 2);   // 修改行为: 睡眠减半
}

int main() {
    if (MH_Initialize() != MH_OK) { printf("init failed\n"); return 1; }

    // Hook MessageBoxA
    MH_CreateHook(GetProcAddress(GetModuleHandleA("user32.dll"), "MessageBoxA"),
                  DetourMessageBoxA, (void**)&fpOrigMessageBoxA);
    // Hook Sleep
    MH_CreateHook(GetProcAddress(GetModuleHandleA("kernel32.dll"), "Sleep"),
                  DetourSleep, (void**)&fpOrigSleep);

    MH_EnableHook(MH_ALL_HOOKS);   // 批量启用

    MessageBoxA(NULL, "Hello", "Test", MB_OK);  // 被 hook
    Sleep(1000);                                 // 被 hook, 实际睡 500ms

    MH_DisableHook(MH_ALL_HOOKS);
    MH_Uninitialize();
    return 0;
}
```

**验证手段：**
- [ ] MinHook 成功 hook MessageBoxA 和 Sleep
- [ ] 原函数通过 trampoline 正常调用
- [ ] 能管理多个 hook 的启用/禁用生命周期

**可视化工具：**
- x64dbg（观察 MinHook 生成的 trampoline）
- Visual Studio（编译链接 MinHook）

---

### Day 72：Microsoft Detours 对比

**知识范围：**
- Microsoft Detours：微软官方 hook 库，工业级稳定
- API：DetourTransactionBegin / DetourUpdateThread / DetourAttach
- 事务模型：原子化 hook 安装（多线程安全）
- 与 MinHook 对比：Detours 更重但更可靠，许可限制
- 支持 x86/x64/ARM64，广泛兼容性
- 适用场景：生产环境、需要微软支持的场景

**学习目标：**
1. 能用 Detours 实现 API hook
2. 能理解 Detours 的事务模型
3. 能对比 Detours 与 MinHook 的优劣并选择

**任务：**
1. 获取 Detours（vcpkg 安装或 GitHub 编译）
2. 理解事务模型：Begin → Attach → Commit
3. 编写 Detours hook（MessageBoxA）
4. 理解 DetourUpdateThread 的作用（线程安全）
5. 对比测试：同样的 hook 用 MinHook 和 Detours 各实现一遍
6. 总结两者对比表

**Demo：**

```cpp
// === detours_demo.cpp ===
// 编译: cl /EHsc detours_demo.cpp detours.lib /link user32.lib
#include <windows.h>
#include <cstdio>
#include <detours.h>

using MsgBox_t = int(WINAPI*)(HWND, LPCSTR, LPCSTR, UINT);
MsgBox_t TrueMessageBoxA = MessageBoxA;   // Detours 自动保存原始

int WINAPI HookedMessageBoxA(HWND hwnd, LPCSTR text, LPCSTR cap, UINT type) {
    printf("[Detours] intercepted: %s\n", text);
    return TrueMessageBoxA(hwnd, text, "[Detoured]", type);
}

int main() {
    // 事务开始
    DetourTransactionBegin();
    DetourUpdateThread(GetCurrentThread());   // 更新当前线程, 保证安全
    DetourAttach(&(PVOID&)TrueMessageBoxA, HookedMessageBoxA);
    LONG err = DetourTransactionCommit();      // 原子提交
    if (err != NO_ERROR) { printf("hook failed: %ld\n", err); return 1; }

    MessageBoxA(NULL, "Hello", "Test", MB_OK);   // 被 hook

    // 卸载
    DetourTransactionBegin();
    DetourUpdateThread(GetCurrentThread());
    DetourDetach(&(PVOID&)TrueMessageBoxA, HookedMessageBoxA);
    DetourTransactionCommit();
    return 0;
}
```

```
=== MinHook vs Detours 对比 ===
特性            | MinHook              | Microsoft Detours
---------------|---------------------|---------------------------
许可           | BSD (自由)           | MIT (但有专利条款)
体积           | 轻量 (~几十KB)       | 较重
线程安全       | 基本支持             | 事务模型, 工业级
平台           | x86/x64             | x86/x64/ARM64/IA64
易用性         | 简单 API            | 事务式 API
适用           | 学习/小型项目        | 生产环境/企业级
```

**验证手段：**
- [ ] Detours 成功 hook MessageBoxA 并能卸载
- [ ] 能解释 DetourUpdateThread 的线程安全作用
- [ ] 能说出 MinHook 和 Detours 各自的适用场景

**可视化工具：**
- x64dbg（观察 Detours 的 hook 字节）
- Visual Studio + vcpkg（管理 Detours 依赖）

---

### Day 73：Frida 快速 Hook（Python，5 行）

**知识范围：**
- Frida：动态插桩框架，JS 引擎注入目标进程
- 优势：无需编译，Python + JS 脚本即时 hook
- 安装：pip install frida-tools
- 核心 API：Interceptor.attach / Module.findExportByName
- NativePointer / Memory.read：读写目标内存
- 适用：快速原型、逆向分析、移动端

**学习目标：**
1. 能用 Frida 5 行脚本 hook 一个 API
2. 能读取/修改 hook 点的参数和返回值
3. 能体会 Frida 相对 C hook 的开发效率

**任务：**
1. 安装 frida-tools（pip install frida-tools）
2. 编写 Python 加载器 + JS hook 脚本
3. hook MessageBoxA，打印参数
4. hook 一个函数并修改返回值
5. 附加到运行中的进程（frida -p）
6. 对比 Frida 与 MinHook 的开发效率

**Demo：**

```python
# === frida_hook.py ===
# 运行: python frida_hook.py
import frida

# JS hook 脚本
js = """
// Hook MessageBoxA, 打印参数
var mb = Module.findExportByName("user32.dll", "MessageBoxA");
Interceptor.attach(mb, {
    onEnter: function (args) {
        console.log("[Frida] MessageBoxA text = " + args[1].readAnsiString());
        // 修改标题 (args[2])
        args[2] = Memory.allocAnsiString("[FridaHooked]");
    },
    onLeave: function (retval) {
        console.log("[Frida] returned " + retval);
    }
});

// Hook Sleep, 减半
var sl = Module.findExportByName("kernel32.dll", "Sleep");
Interceptor.attach(sl, {
    onEnter: function (args) {
        var ms = args[0].toInt32();
        console.log("[Frida] Sleep(" + ms + ") -> " + (ms/2));
        args[0] = ptr(ms / 2);
    }
});
"""

# 启动或附加目标进程
session = frida.attach("game.exe")     # 附加到运行中进程
# 或: pid = frida.spawn(["game.exe"]); session = frida.attach(pid); frida.resume(pid)
script = session.create_script(js)
script.load()
print("[+] Frida hooks active. Press Enter to exit.")
input()
```

```bash
# === 命令行快速 hook (frida-tools) ===
# 列出进程
frida-ps

# 附加并加载脚本
frida -n game.exe -l hook.js

# 追踪某模块所有调用 (trace)
frida-trace -n game.exe -i "MessageBoxA"
```

**验证手段：**
- [ ] Frida 脚本成功 hook 并打印 MessageBoxA 参数
- [ ] 能修改 hook 点的参数（如标题）
- [ ] 能用 frida-trace 追踪 API 调用

**可视化工具：**
- Frida CLI（frida / frida-ps / frida-trace）
- VS Code（编写 Python + JS 脚本）

---

### Day 74：综合实战：Hook 内部非导出函数

**知识范围：**
- 非导出函数 hook：无符号，靠 RVA 定位（Ghidra 分析得到）
- 定位方法：模块基址 + RVA = 实际地址
- thiscall hook：x86 的 ecx (this) / x64 的 rcx 处理
- 读取对象字段：hook 内部函数时读取 this 的字段
- 综合链路：静态分析定位 → 动态 hook → 数据利用
- 阶段 1 总复盘：CE → 静态 → 对象恢复 → 注入 → Hook

**学习目标：**
1. 能 hook 一个无导出的内部函数（按 RVA）
2. 能在 hook 中正确处理 thiscall 的 this 指针
3. 能完成阶段 1 的综合实战并复盘

**任务：**
1. 用 Ghidra 分析目标，找到一个内部函数的 RVA（如 Player::Update）
2. 计算实际地址：模块基址 + RVA
3. 用 MinHook 或 Frida hook 该地址
4. 在 hook 中读取 this 指针的字段（HP/坐标）
5. 实现功能：每次 Update 时打印角色状态
6. 撰写阶段 1 综合实战报告 + 技能复盘

**Demo：**

```cpp
// === hook_internal.cpp (MinHook hook 内部函数) ===
#include <windows.h>
#include <cstdio>
#include "MinHook.h"

// Ghidra 分析得知: Player::Update 在 RVA 0x12340, thiscall
// 函数签名: void __thiscall Player::Update(Player* this, float dt)
struct Player {
    void* vtable;
    int hp;       // +0x04
    int mp;       // +0x08
    float x, y;   // +0x0C, +0x10
};

// thiscall: x86 下 this 在 ecx
using Update_t = void(__thiscall*)(Player* self, float dt);
Update_t fpOrigUpdate = NULL;

void __fastcall HookedUpdate(Player* self, void* /*edx*/, float dt) {
    // 读取 this 字段
    printf("[Hook] Update: hp=%d mp=%d pos=(%.1f,%.1f)\n",
           self->hp, self->mp, self->x, self->y);
    // 调用原函数 (thiscall trampoline)
    fpOrigUpdate(self, dt);
}

DWORD WINAPI HookThread(LPVOID) {
    HMODULE base = GetModuleHandleA("game.exe");
    void* target = (BYTE*)base + 0x12340;   // 基址 + RVA

    MH_Initialize();
    MH_CreateHook(target, HookedUpdate, (void**)&fpOrigUpdate);
    MH_EnableHook(target);
    printf("[+] Internal function hooked at %p\n", target);
    return 0;
}

BOOL APIENTRY DllMain(HMODULE h, DWORD r, LPVOID) {
    if (r == DLL_PROCESS_ATTACH) {
        DisableThreadLibraryCalls(h);
        CreateThread(NULL, 0, HookThread, NULL, 0, NULL);
    }
    return TRUE;
}
```

```python
# === Frida 版 (hook 内部函数, 更简洁) ===
import frida
js = """
var base = Module.findBaseAddress("game.exe");
var update = base.add(0x12340);   // 基址 + RVA
Interceptor.attach(update, {
    onEnter: function (args) {
        // x64: this = rcx = args[0]; x86 thiscall: this = ecx
        var self = args[0];
        var hp = self.add(0x04).readS32();
        var x  = self.add(0x0C).readFloat();
        var y  = self.add(0x10).readFloat();
        console.log("Update: hp=" + hp + " pos=(" + x + "," + y + ")");
    }
});
"""
s = frida.attach("game.exe")
s.create_script(js).load()
input()
```

```
=== 阶段 1 技能复盘 ===
第5-6周:  Cheat Engine 内存搜索/指针/注入       (动态入门)
第7-8周:  Ghidra/IDA 静态分析 + crackme        (静态分析)
第9周:    C++ 对象模型 / vtable / 结构体恢复    (对象恢复)
第10周:   x64dbg 动态追踪 + 外部读取            (动静结合)
第11周:   DLL 注入 (经典/Manual Map/Rust)       (代码注入)
第12周:   Hook 技术 (IAT/Inline/MinHook/Frida)  (函数拦截)

完整能力链:
搜索定位 → 静态分析 → 对象恢复 → 注入 → Hook → 数据利用
```

**验证手段：**
- [ ] 成功 hook 内部非导出函数并读取 this 字段
- [ ] 能正确处理 thiscall 的 this 指针（x86/x64）
- [ ] 阶段 1 综合实战报告完成，涵盖完整能力链

**可视化工具：**
- Ghidra（定位内部函数 RVA）+ x64dbg（验证 hook）
- Frida CLI（快速 hook 内部函数）

---

### 第 12 周验收标准

- [ ] 能实现 IAT Hook 和 Inline Hook（含 trampoline）
- [ ] 能用 MinHook 和 Microsoft Detours 分别完成 hook
- [ ] 能用 Frida 5 行脚本快速 hook
- [ ] 完成 hook 内部非导出函数的综合实战
- [ ] 阶段 1 总复盘报告完成，能力链完整闭环
