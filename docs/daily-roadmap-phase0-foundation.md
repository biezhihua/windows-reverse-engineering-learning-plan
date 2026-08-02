# 阶段 0：公共地基 — 逐日详细计划（第 1-4 周）

> 每天 2-3 小时 | 70% 动手 / 30% 阅读 | 工具：x64dbg + Visual Studio + PE-bear

---

## 第 1 周（Day 1-7）：x86 汇编基础

### Day 1：寄存器与数据表示

#### 知识范围

- x86 通用寄存器：EAX、EBX、ECX、EDX、ESI、EDI、EBP、ESP
- 寄存器子部分：AX = AH + AL，EAX 低 16 位为 AX
- 段寄存器：CS、DS、SS、ES、FS、GS（FS/GS 在 Windows 中的特殊用途）
- 指令指针：EIP（不可直接 MOV）
- 标志寄存器 EFLAGS：CF、ZF、SF、OF、PF、AF
- 数据宽度：BYTE(8bit)、WORD(16bit)、DWORD(32bit)、QWORD(64bit)
- 有符号 vs 无符号表示：补码、符号扩展

#### 学习目标

- [ ] 能画出 8 个通用寄存器的 32/16/8 位层次图
- [ ] 能在 x64dbg 中定位并读出所有通用寄存器的当前值
- [ ] 能解释 EFLAGS 中 CF、ZF、SF、OF 四个标志的含义及触发条件
- [ ] 能手动将十进制 -5 转换为 32 位补码十六进制表示

#### 任务

1. 打开 Visual Studio，创建空项目，写一个最简单的 C 程序（仅 `int x = 42;`），编译为 Debug x86
2. 将生成的 .exe 拖入 x64dbg，按 F9 运行到断点
3. 在寄存器面板中找到 EAX、EBX、ECX、EDX，记录当前值
4. 双击 EAX 寄存器，手动修改值为 `0x0000002A`（即 42），观察变化
5. 在命令栏输入 `er eflags` 查看标志寄存器，记录 CF/ZF/SF/OF 状态
6. 在内存 dump 窗口输入地址 `0x00400000`，观察 PE 文件在内存中的布局
7. 用 HxD 打开同一个 .exe，对比文件偏移与内存地址

#### Demo

```c
// day01_registers.c — 编译为 x86 Debug
#include <stdio.h>

int main(void) {
    int a = 42;
    int b = -5;
    unsigned int c = 0xDEADBEEF;

    printf("a = %d (0x%08X)\n", a, a);
    printf("b = %d (0x%08X)\n", b, b);
    printf("c = %u (0x%08X)\n", c, c);

    // 在 x64dbg 中对此行下断点，观察寄存器
    int sum = a + b;
    printf("sum = %d (0x%08X)\n", sum, sum);
    return 0;
}
```

```asm
; 在 x64dbg 反汇编窗口中应能看到类似：
; mov dword ptr ss:[ebp-4], 2Ah      ; a = 42
; mov dword ptr ss:[ebp-8], FFFFFFFBh ; b = -5 (补码)
; mov dword ptr ss:[ebp-Ch], 0DEADBEEFh ; c
```

x64dbg 命令练习：
```
er eax,0x12345678     ; 修改 EAX
er eflags             ; 查看标志
dump 0x00400000       ; 查看内存
bp 0x00401040         ; 在指定地址下断点
```

#### 验证手段

- [ ] 截图 x64dbg 寄存器面板，标注 EAX/EBX/ECX/EDX/ESI/EDI/EBP/ESP
- [ ] 手写：-5 的 32 位补码推导过程（取反加一）
- [ ] 在 x64dbg 中成功修改 EAX 值并截图
- [ ] 回答：执行 `CMP EAX, EBX` 后若 EAX=5, EBX=5，哪些标志位被设置？

#### 可视化工具

- **x64dbg**：寄存器面板实时观察
- **HxD**：以十六进制查看 .exe 原始字节
- **draw.io**：绘制寄存器层次结构图（EAX → AX → AH/AL）

---

### Day 2：MOV 与算术指令

#### 知识范围

- MOV 指令：寄存器间、寄存器与内存、立即数
- LEA 指令：取有效地址 vs MOV 取值的区别
- 算术指令：ADD、SUB、INC、DEC、NEG
- 乘法：MUL（无符号）、IMUL（有符号）—— 单操作数/双操作数/三操作数形式
- 除法：DIV、IDIV —— EDX:EAX 被除数，商在 EAX，余数在 EDX
- 指令编码基础：Opcode + ModR/M + SIB + 位移 + 立即数
- NOP 指令与对齐

#### 学习目标

- [ ] 能区分 `MOV EAX, [EBX+4]` 和 `LEA EAX, [EBX+4]` 的语义差异
- [ ] 能在 x64dbg 中单步执行 ADD/SUB/MUL/DIV 并预测 EFLAGS 变化
- [ ] 能手动编码 `MOV EAX, 0x12345678` 的机器码（B8 78 56 34 12）
- [ ] 能解释 IMUL 溢出时 CF/OF 的含义

#### 任务

1. 编写包含加减乘除的 C 程序，编译为 x86 Release（观察优化后的汇编）
2. 在 x64dbg 中对 main 函数下断点，逐条 F8 单步
3. 每执行一条算术指令前，先在纸上预测结果和标志位，再验证
4. 在 x64dbg 命令栏手动执行：`a 0x00401000` 进入汇编模式，输入 `mov eax, 5`、`mov ebx, 3`、`imul eax, ebx`
5. 用 HxD 打开 .exe，找到 `B8` 开头的 MOV EAX 指令，验证小端序
6. 对比 Debug 和 Release 编译产物中同一函数的汇编差异

#### Demo

```c
// day02_arithmetic.c
#include <stdio.h>

int main(void) {
    int a = 100;
    int b = 7;

    int sum = a + b;       // ADD
    int diff = a - b;      // SUB
    int prod = a * b;      // IMUL
    int quot = a / b;      // IDIV → EAX=14, EDX=2
    int rem  = a % b;      // IDIV 的余数在 EDX

    printf("sum=%d diff=%d prod=%d quot=%d rem=%d\n",
           sum, diff, prod, quot, rem);

    // 观察溢出
    int big = 0x7FFFFFFF;
    int overflow = big + 1;  // SF=1, OF=1
    printf("overflow = %d (0x%08X)\n", overflow, overflow);
    return 0;
}
```

```asm
; IDIV 的典型模式（x86）：
; mov eax, dword ptr [ebp-4]   ; 被除数 → EAX
; cdq                           ; 符号扩展 EAX → EDX:EAX
; idiv dword ptr [ebp-8]       ; 除以 b
; ; 商 → EAX，余数 → EDX
```

x64dbg 手动汇编练习：
```
a 0x00401000
mov eax, 0x64
mov ebx, 7
imul eax, ebx
nop
```

#### 验证手段

- [ ] 单步执行 IMUL 前后截图，标注 EAX 和 EDX 的变化
- [ ] 手写 `MOV EBX, 0xAABBCCDD` 的机器码并验证（小端：BB DD CC BB AA → `BB DD CC BB AA` 不对，应为 `BB` opcode + `DD CC BB AA`）
- [ ] 解释：为什么 `LEA EAX, [EBX*4+ECX]` 不访问内存？
- [ ] 在 x64dbg 中执行 `0x7FFFFFFF + 1`，截图 OF 和 SF 标志

#### 可视化工具

- **x64dbg**：单步 + 寄存器/标志实时变化
- **HxD**：验证指令编码的字节序
- **draw.io**：绘制 ModR/M 字节结构图（mod[2] | reg[3] | r/m[3]）

---

### Day 3：逻辑指令与条件跳转

#### 知识范围

- 逻辑运算：AND、OR、XOR、NOT、TEST
- XOR 清零惯用法：`XOR EAX, EAX`（为什么比 MOV EAX,0 更短）
- 移位：SHL、SHR、SAR（算术右移）、ROL、ROR
- SHLD/SHRD 双精度移位
- CMP 指令：本质是 SUB 但不保存结果，只影响标志
- TEST 指令：本质是 AND 但不保存结果
- 条件跳转：JE/JNE、JG/JL/JGE/JLE（有符号）、JA/JB/JAE/JBE（无符号）
- 条件设置：SETE、SETNE、SETL 等
- 条件移动：CMOVE、CMOVNE

#### 学习目标

- [ ] 能解释 `TEST EAX, EAX` + `JE` 组合的含义（判断是否为零）
- [ ] 能区分 JG（有符号大于）和 JA（无符号大于）的标志位条件
- [ ] 能用 XOR 实现：清零、交换两寄存器、翻转特定位
- [ ] 能在 x64dbg 中追踪一个 if-else 分支的完整跳转路径

#### 任务

1. 编写含 if/else、switch、三目运算符的 C 代码，编译 x86 Release
2. 在 x64dbg 中反汇编，找到 CMP + Jcc 模式
3. 修改标志位（手动设置 ZF=1）强制改变跳转方向，观察程序行为
4. 用 x64dbg 的 "Follow in Dump" 跟踪跳转目标地址
5. 编写一个 switch-case（5 个分支），观察跳转表（jump table）的实现
6. 在内存 dump 中找到跳转表，验证其结构

#### Demo

```c
// day03_branches.c
#include <stdio.h>

int main(void) {
    int x = 3;

    // if-else → CMP + Jcc
    if (x > 5) {
        printf("big\n");
    } else {
        printf("small\n");
    }

    // switch → 跳转表
    switch (x) {
        case 1: printf("one\n"); break;
        case 2: printf("two\n"); break;
        case 3: printf("three\n"); break;
        case 4: printf("four\n"); break;
        default: printf("other\n"); break;
    }

    // 位操作
    unsigned int flags = 0b1010;
    flags &= ~(1u << 1);   // 清除 bit1 → 0b1000
    flags |= (1u << 0);    // 设置 bit0 → 0b1001
    int is_set = (flags >> 3) & 1;  // 测试 bit3

    printf("flags=0x%X is_set=%d\n", flags, is_set);
    return 0;
}
```

```asm
; 典型 if-else 模式：
; cmp dword ptr [ebp-4], 5
; jle short 0x00401050        ; x <= 5 跳到 else
; ; then 分支
; push offset "big"
; call printf
; jmp short 0x00401060        ; 跳过 else
; ; else 分支 (0x00401050):
; push offset "small"
; call printf

; 跳转表模式：
; mov eax, dword ptr [ebp-4]
; dec eax
; cmp eax, 3
; ja default_case
; jmp dword ptr [eax*4 + 0x00402000]  ; 跳转表基址
```

#### 验证手段

- [ ] 截图 x64dbg 中 CMP + JLE 指令，标注跳转方向
- [ ] 手动修改 ZF 使 JE 跳转方向反转，截图程序输出变化
- [ ] 在内存 dump 中找到 switch 跳转表，画出地址映射关系
- [ ] 回答：`TEST AL, 0x01` + `JZ` 检测什么？（检测最低位是否为 0，即偶数判断）

#### 可视化工具

- **x64dbg**：图形模式查看跳转箭头（Graph 视图）
- **draw.io**：绘制控制流图（CFG），节点为基本块，边为跳转
- **Visual Studio**：查看编译输出的 .asm 列表文件（/FA 选项）

---

### Day 4：栈与 PUSH/POP

#### 知识范围

- 栈的本质：后进先出（LIFO），向低地址增长
- 栈段 SS 与栈指针 ESP 的关系
- PUSH：ESP -= 4，然后写入；POP：读出，然后 ESP += 4
- PUSHAD/POPAD、PUSHFD/POPFD
- 栈帧（Stack Frame）概念预览：EBP 作为帧基址
- 栈对齐：Windows x86 默认 4 字节对齐，x64 为 16 字节
- 栈溢出原理：局部变量过多或递归过深
- Windows 默认栈大小：1MB（用户态）

#### 学习目标

- [ ] 能画出 PUSH/POP 执行前后 ESP 和栈内容的变化图
- [ ] 能在 x64dbg 的 Stack 面板中实时观察栈内容
- [ ] 能解释为什么栈向低地址增长而数据向高地址排列
- [ ] 能计算连续 3 次 PUSH 后 ESP 的偏移量（-12）

#### 任务

1. 编写程序，在 main 中声明 5 个局部变量，编译 x86 Debug
2. 在 x64dbg 中运行，观察 ESP 在函数入口处的变化（`sub esp, 0x...`）
3. 在 Stack 面板中定位 5 个局部变量的地址，验证它们相对于 EBP 的偏移
4. 手动在 x64dbg 命令栏执行 `push 0x41414141`，观察 ESP 变化和栈内容
5. 执行 `pop ebx`，验证 EBX 获得 0x41414141
6. 编写递归函数（如阶乘），在 x64dbg 中观察多层栈帧的堆叠

#### Demo

```c
// day04_stack.c
#include <stdio.h>

int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);  // 递归 → 多层栈帧
}

int main(void) {
    int a = 0x11111111;
    int b = 0x22222222;
    int c = 0x33333333;
    int d = 0x44444444;
    int e = 0x55555555;

    printf("a@%p b@%p c@%p d@%p e@%p\n", &a, &b, &c, &d, &e);
    printf("ESP context: %p\n", &_ReturnAddress());

    int result = factorial(5);
    printf("5! = %d\n", result);
    return 0;
}
```

```asm
; 典型函数序言（Debug 模式）：
; push ebp              ; 保存旧帧基址
; mov ebp, esp          ; 建立新帧
; sub esp, 0x14         ; 为 5 个 int 分配空间 (5*4=0x14)
;
; 栈布局（高 → 低）：
; [ebp+8]   参数 n
; [ebp+4]   返回地址
; [ebp]     旧 EBP        ← 当前 EBP 指向这里
; [ebp-4]   局部变量 a
; [ebp-8]   局部变量 b
; [ebp-C]   局部变量 c
; [ebp-10]  局部变量 d
; [ebp-14]  局部变量 e    ← ESP 指向这里
```

x64dbg 操作：
```
push 0x41414141       ; 观察 ESP 减 4
push 0x42424242
pop ebx               ; EBX = 0x42424242
pop ecx               ; ECX = 0x41414141
```

#### 验证手段

- [ ] 画出 factorial(3) 的完整栈帧图（3 层），标注每层的 EBP、返回地址、参数
- [ ] 在 x64dbg Stack 面板截图，标注局部变量 a-e 的位置
- [ ] 验证：局部变量地址是否连续递减（&a > &b > &c > &d > &e）
- [ ] 回答：如果 `sub esp, 0x100` 分配了 256 字节，连续 PUSH 多少次会覆盖？（64 次 DWORD PUSH）

#### 可视化工具

- **x64dbg**：Stack 面板（右下角）实时显示栈内容
- **draw.io**：绘制栈帧示意图（高地址在上，低地址在下）
- **Visual Studio**：Debug → Windows → Memory 查看栈区域

---

### Day 5：函数调用 CALL/RET 与栈帧

#### 知识范围

- CALL 指令：将 EIP+5（下一条指令地址）压栈，然后跳转到目标
- RET 指令：弹出栈顶到 EIP
- RET N：弹出 EIP 后再 ESP += N（stdcall 清栈用）
- 函数序言（prologue）：`push ebp; mov ebp, esp; sub esp, N`
- 函数尾声（epilogue）：`mov esp, ebp; pop ebp; ret` 或 `leave; ret`
- LEAVE 指令 = MOV ESP, EBP + POP EBP
- 调用约定预览：参数压栈顺序、谁清栈
- 递归调用中栈帧的链式结构
- 帧指针省略（FPO）：Release 模式下 EBP 可作通用寄存器

#### 学习目标

- [ ] 能手动模拟 CALL 执行过程：计算压入的返回地址值
- [ ] 能在 x64dbg 中用调用栈（Call Stack）窗口追踪多层调用
- [ ] 能区分 `RET` 和 `RET 8` 的行为差异
- [ ] 能画出包含 2 个参数的函数调用完整栈图

#### 任务

1. 编写 `add(int a, int b)` 函数，在 main 中调用，编译 x86 Debug
2. 在 x64dbg 中对 add 函数下断点，F8 单步进入 CALL
3. 观察 CALL 执行时栈顶出现的返回地址，验证它指向 CALL 的下一条指令
4. 在 add 的 RET 处单步，观察 EIP 如何回到 main
5. 打开 x64dbg 的 Call Stack 窗口（View → Call Stack），观察调用链
6. 对比 Debug（有 EBP 帧）和 Release（FPO）的反汇编差异

#### Demo

```c
// day05_callret.c
#include <stdio.h>

int add(int a, int b) {
    int local = a + b;
    return local;
}

int multiply(int x, int y) {
    int temp = add(x, y);   // 嵌套调用
    return temp * 2;
}

int main(void) {
    int result = multiply(3, 4);  // → add(3,4)=7 → 7*2=14
    printf("result = %d\n", result);
    return 0;
}
```

```asm
; main 中调用 multiply：
; push 4                  ; 参数 y（从右到左）
; push 3                  ; 参数 x
; call multiply           ; EIP+5 压栈，跳转
; add esp, 8              ; cdecl 调用者清栈
; mov dword ptr [ebp-4], eax  ; 返回值在 EAX

; multiply 函数体：
; push ebp
; mov ebp, esp
; sub esp, 4              ; int temp
; push dword ptr [ebp+0Ch] ; y
; push dword ptr [ebp+8]   ; x
; call add
; add esp, 8
; mov dword ptr [ebp-4], eax
; mov eax, dword ptr [ebp-4]
; shl eax, 1              ; *2 优化为左移
; mov esp, ebp
; pop ebp
; ret
```

x64dbg 关键操作：
```
bp multiply          ; 对函数名下断
; F8 单步到 call add
; 在 Stack 面板观察返回地址
; View → Call Stack 查看调用链
```

#### 验证手段

- [ ] 截图 CALL 执行前后的栈面板，标注返回地址
- [ ] 画出 main → multiply → add 的三层栈帧图
- [ ] 在 x64dbg Call Stack 窗口截图，显示完整调用链
- [ ] 回答：如果 add 函数用 `RET 8` 代替 `RET`，调用者还需要 `ADD ESP, 8` 吗？（不需要，这是 stdcall 模式）

#### 可视化工具

- **x64dbg**：Call Stack 窗口 + Graph 视图看函数边界
- **draw.io**：绘制 CALL/RET 的栈操作时序图
- **Visual Studio**：Debug → Windows → Call Stack（Ctrl+Alt+C）

---

### Day 6：循环结构与数组访问

#### 知识范围

- 循环模式：for → 初始化 + 条件跳转 + 递增 + 回跳
- while → 条件在前；do-while → 条件在后
- LOOP 指令：ECX 减 1，非零则跳转（现代编译器少用）
- 数组访问：`[EBP + EAX*4 - 0x14]`（基址 + 索引*元素大小 + 偏移）
- SIB 字节：Scale-Index-Base 寻址模式
- 结构体成员访问：基址 + 固定偏移
- 编译器循环优化：循环展开、强度削减
- 逆向识别循环：找到回边（back edge）

#### 学习目标

- [ ] 能从反汇编中识别 for/while/do-while 三种循环模式
- [ ] 能解释 `[EBX+EAX*4]` 寻址中各部分的含义
- [ ] 能在 x64dbg 中跟踪一个 10 次循环的完整执行路径
- [ ] 能手动计算 `int arr[5]` 中 `arr[3]` 相对于数组基址的偏移（12 字节）

#### 任务

1. 编写包含 for、while、do-while 三种循环的程序，编译 x86 Release
2. 在 x64dbg 中反汇编，用注释标注每个循环的：初始化、条件、体、递增、回跳
3. 编写数组求和程序，观察 `EAX*4` 缩放索引
4. 在 x64dbg 中用内存断点（bph）监控数组元素的写入
5. 编写结构体数组访问代码，观察 `基址 + 索引*结构体大小 + 成员偏移`
6. 对比 Debug 和 Release 中循环代码的差异（Release 可能展开循环）

#### Demo

```c
// day06_loops.c
#include <stdio.h>

struct Point {
    int x;
    int y;
};

int main(void) {
    int arr[5] = {10, 20, 30, 40, 50};
    int sum = 0;

    // for 循环
    for (int i = 0; i < 5; i++) {
        sum += arr[i];  // [ebp + eax*4 - 0x14]
    }

    // while 循环
    int j = 0;
    while (j < 5) {
        arr[j] *= 2;
        j++;
    }

    // do-while
    int k = 0;
    do {
        arr[k] -= 1;
        k++;
    } while (k < 5);

    // 结构体数组
    struct Point pts[3] = {{1,2}, {3,4}, {5,6}};
    int total = 0;
    for (int i = 0; i < 3; i++) {
        total += pts[i].x + pts[i].y;
        // 访问模式: [base + i*8 + 0] 和 [base + i*8 + 4]
    }

    printf("sum=%d total=%d\n", sum, total);
    return 0;
}
```

```asm
; for 循环典型模式（Release）：
; xor esi, esi              ; i = 0
; loop_start:
; cmp esi, 5
; jge loop_end              ; i >= 5 退出
; mov eax, dword ptr [ebp+esi*4-14h]  ; arr[i]
; add edi, eax              ; sum += arr[i]
; inc esi                   ; i++
; jmp loop_start            ; 回跳
; loop_end:

; 结构体数组访问：
; mov eax, dword ptr [ebp+ecx*8-30h]  ; pts[i].x (偏移+0)
; add eax, dword ptr [ebp+ecx*8-2Ch]  ; pts[i].y (偏移+4)
```

#### 验证手段

- [ ] 在 x64dbg Graph 视图中截图 for 循环的 CFG，标注回边
- [ ] 用内存断点 `bph 0x地址 w` 监控 arr[0] 的写入，截图触发时刻
- [ ] 手写：`arr[3]` 的地址 = 数组基址 + 3×4 = 基址 + 0x0C
- [ ] 识别一段未知反汇编中的循环类型（for/while/do-while），写出等价 C 代码

#### 可视化工具

- **x64dbg**：Graph 视图展示循环的 CFG 结构
- **draw.io**：绘制循环 CFG（入口→条件→体→递增→回边）
- **Visual Studio**：/FA 生成 .asm 文件对比 Debug vs Release 循环代码

---

### Day 7：综合实战 + 第 1 周验收

#### 知识范围

- 综合复习：寄存器、算术、逻辑、分支、栈、CALL/RET、循环
- 逆向工程初步：从纯反汇编还原 C 伪代码
- 函数签名推断：通过参数访问模式推断参数数量和类型
- 局部变量识别：通过 `[EBP-N]` 模式识别局部变量
- 全局变量：通过固定地址访问识别
- 字符串引用：通过 `push offset "string"` 定位关键代码
- x64dbg 实用技巧：搜索字符串、搜索引用、跟随跳转

#### 学习目标

- [ ] 能对一段 50 行以内的反汇编代码还原出等价的 C 伪代码
- [ ] 能通过反汇编推断函数的参数个数和大致类型
- [ ] 能使用 x64dbg 的字符串搜索定位关键逻辑
- [ ] 能独立完成一个简单 crackme 的逆向分析

#### 任务

1. 编写一个"猜数字"程序（含循环、分支、函数调用），编译 x86 Release
2. 删除源码（或另开机器），仅用 x64dbg 逆向还原程序逻辑
3. 使用 x64dbg 的 "Search for → All referenced text strings" 找到提示字符串
4. 从字符串引用跳转到核心逻辑，画出控制流图
5. 在纸上写出还原的 C 伪代码，与原源码对比
6. 完成下方验收标准中的所有项目

#### Demo

```c
// day07_crackme.c — 编译后尝试仅用 x64dbg 逆向
#include <stdio.h>
#include <string.h>

int check_password(const char *input) {
    int key = 0;
    for (int i = 0; input[i] != '\0'; i++) {
        key = key * 31 + input[i];  // 简单哈希
    }
    return key == 0x1A2B3C4D;
}

int main(void) {
    char buf[64];
    printf("Enter password: ");
    scanf("%63s", buf);

    if (check_password(buf)) {
        printf("Access granted!\n");
    } else {
        printf("Access denied.\n");
    }
    return 0;
}
```

逆向分析步骤（x64dbg）：
```
; 1. 搜索字符串
; Search for → All referenced text strings
; 找到 "Access granted!" 和 "Access denied."

; 2. 在 "Access granted!" 引用处下断
; bp 0x引用地址

; 3. 向上追踪到 check_password 的调用
; call check_password
; test eax, eax
; je access_denied

; 4. 进入 check_password 分析哈希算法
; 识别: key = key * 31 + char → imul eax, eax, 1Fh; add eax, cl
```

#### 验证手段

- [ ] 不看源码，仅通过 x64dbg 写出 check_password 的 C 伪代码
- [ ] 画出 day07_crackme 的完整 CFG（main + check_password）
- [ ] 成功通过字符串引用定位到关键判断逻辑
- [ ] 解释 `imul eax, eax, 1Fh` 的含义（key * 31）

#### 可视化工具

- **x64dbg**：字符串引用搜索 + Graph 视图
- **draw.io**：绘制完整程序的控制流图
- **System Informer**：查看进程内存布局，验证代码段地址

---

### 第 1 周验收标准

完成以下全部项目方可进入第 2 周：

- [ ] **寄存器**：能在 x64dbg 中读出/修改任意寄存器，能画出 32/16/8 位层次图
- [ ] **算术/逻辑**：能预测 ADD/SUB/IMUL/AND/OR/XOR/TEST 对 EFLAGS 的影响
- [ ] **分支**：能从反汇编中识别 if-else、switch（跳转表）、三目运算符
- [ ] **栈**：能画出含参数和局部变量的完整栈帧图，理解 ESP/EBP 关系
- [ ] **CALL/RET**：能解释 CALL 压栈的返回地址，能用 Call Stack 追踪调用链
- [ ] **循环**：能识别 for/while/do-while 的汇编模式，理解 SIB 寻址
- [ ] **综合**：能独立逆向一个 50 行以内的 C 程序，还原出正确的伪代码
- [ ] **工具**：熟练使用 x64dbg 的断点、单步、内存查看、字符串搜索功能

---

## 第 2 周（Day 8-13）：调用约定

### Day 8：cdecl 调用约定

#### 知识范围

- cdecl（C Declaration）：C/C++ 默认调用约定
- 参数传递：从右到左压栈（push）
- 栈清理：调用者负责（`ADD ESP, N`）
- 返回值：整数/指针在 EAX，浮点在 ST(0)，64 位整数在 EDX:EAX
- 可变参数函数（printf）必须用 cdecl（因为调用者知道参数个数）
- 函数名修饰：前缀下划线 `_funcname`
- 与 stdcall 的区别：谁清栈
- 在 MSVC 中指定：`__cdecl`

#### 学习目标

- [ ] 能画出 cdecl 调用中参数压栈顺序和栈清理的完整时序
- [ ] 能在反汇编中通过 `ADD ESP, N` 模式识别 cdecl
- [ ] 能解释为什么可变参数函数必须使用 cdecl
- [ ] 能计算 3 个 int 参数调用后 ESP 的恢复量（ADD ESP, 0x0C）

#### 任务

1. 编写含 3 个参数的 cdecl 函数和 printf 调用，编译 x86 Debug
2. 在 x64dbg 中观察参数从右到左的 PUSH 顺序
3. 在 CALL 之后找到 `ADD ESP, 0x0C`，确认调用者清栈
4. 修改为 4 个参数，验证 `ADD ESP, 0x10`
5. 反汇编 printf 调用，确认其 cdecl 特征
6. 用 `dumpbin /disasm` 查看 .obj 文件中的函数名修饰（_前缀）

#### Demo

```c
// day08_cdecl.c
#include <stdio.h>

// 显式声明 cdecl（x86 默认）
int __cdecl add3(int a, int b, int c) {
    return a + b + c;
}

int __cdecl my_printf_demo(const char *fmt, ...) {
    // 可变参数 → 必须 cdecl
    return 0;
}

int main(void) {
    int result = add3(10, 20, 30);
    printf("result = %d\n", result);

    // 观察参数压栈顺序
    int x = add3(1, 2, 3);
    return x;
}
```

```asm
; 调用 add3(10, 20, 30) 的汇编：
; push 30             ; 第 3 个参数先压（从右到左）
; push 20             ; 第 2 个参数
; push 10             ; 第 1 个参数最后压
; call _add3          ; 注意下划线前缀
; add esp, 0Ch        ; 调用者清栈：3 * 4 = 12 = 0x0C
; mov dword ptr [ebp-4], eax  ; 返回值

; add3 函数内部：
; push ebp
; mov ebp, esp
; mov eax, dword ptr [ebp+8]   ; 参数 a（第一个参数在 ebp+8）
; add eax, dword ptr [ebp+0Ch] ; 参数 b
; add eax, dword ptr [ebp+10h] ; 参数 c
; pop ebp
; ret                 ; 注意：没有 RET N，因为 cdecl 不清栈
```

#### 验证手段

- [ ] 截图 x64dbg 中 3 个 PUSH + CALL + ADD ESP 的完整序列
- [ ] 画出调用前、CALL 后、ADD ESP 后三个时刻的栈图
- [ ] 回答：如果忘记 `ADD ESP, 0x0C` 会导致什么？（栈不平衡，最终栈溢出）
- [ ] 用 dumpbin 确认函数名为 `_add3`（带下划线前缀）

#### 可视化工具

- **x64dbg**：Stack 面板观察参数压栈过程
- **draw.io**：绘制 cdecl 调用时序图（PUSH 顺序 + 清栈时机）
- **Visual Studio**：dumpbin /disasm 查看 obj 文件符号名

---

### Day 9：stdcall 调用约定

#### 知识范围

- stdcall（Standard Call）：Windows API 的标准调用约定
- 参数传递：与 cdecl 相同，从右到左压栈
- 栈清理：被调用者负责（`RET N`）
- 函数名修饰：`_funcname@N`（N 为参数字节数）
- WINAPI / CALLBACK 宏展开为 `__stdcall`
- 为什么 Windows API 选 stdcall：减小调用者代码体积（每次调用少一条 ADD ESP）
- 与 cdecl 的对比：RET vs RET N
- 函数指针兼容性：cdecl 和 stdcall 的函数指针不可互换

#### 学习目标

- [ ] 能在反汇编中通过 `RET N` 模式识别 stdcall
- [ ] 能解释 `_MessageBoxA@16` 中 @16 的含义（4 个参数 × 4 字节）
- [ ] 能对比同一函数的 cdecl 和 stdcall 版本的汇编差异
- [ ] 能列出 3 个使用 stdcall 的 Windows API

#### 任务

1. 编写 `__stdcall` 函数，调用 MessageBoxA，编译 x86 Debug
2. 在 x64dbg 中反汇编 MessageBoxA 调用，确认参数顺序
3. 单步进入 MessageBoxA（或到其 RET 处），观察 `RET 10h`
4. 用 dumpbin 查看 stdcall 函数的修饰名（_func@N）
5. 编写同一函数的 cdecl 和 stdcall 两个版本，对比调用处汇编
6. 在 x64dbg 中验证：stdcall 调用后没有 `ADD ESP`

#### Demo

```c
// day09_stdcall.c
#include <windows.h>
#include <stdio.h>

// stdcall：被调用者清栈
int __stdcall add3_std(int a, int b, int c) {
    return a + b + c;
}

// 对比 cdecl
int __cdecl add3_cdecl(int a, int b, int c) {
    return a + b + c;
}

int main(void) {
    // Windows API 都是 stdcall
    MessageBoxA(NULL, "Hello stdcall", "Demo", MB_OK);

    int r1 = add3_std(1, 2, 3);
    int r2 = add3_cdecl(1, 2, 3);
    printf("std=%d cdecl=%d\n", r1, r2);
    return 0;
}
```

```asm
; 调用 MessageBoxA（stdcall）：
; push 0              ; uType = MB_OK
; push offset "Demo"  ; lpCaption
; push offset "Hello" ; lpText
; push 0              ; hWnd = NULL
; call ds:[__imp__MessageBoxA@16]
; ; 注意：CALL 之后没有 ADD ESP！被调用者用 RET 10h 清栈

; add3_std 的 RET：
; ret 0Ch             ; 返回并清理 12 字节参数

; add3_cdecl 的 RET：
; ret                 ; 仅返回，不清栈
; ; 调用处：add esp, 0Ch
```

#### 验证手段

- [ ] 截图 MessageBoxA 调用处，确认无 `ADD ESP`
- [ ] 在 x64dbg 中单步到 MessageBoxA 的 RET，确认是 `RET 10h`
- [ ] 用 dumpbin 确认修饰名为 `_add3_std@12`
- [ ] 列表对比 cdecl vs stdcall：压栈顺序、清栈方、RET 形式、名称修饰

#### 可视化工具

- **x64dbg**：对比 CALL 后的指令（有/无 ADD ESP）
- **draw.io**：并排绘制 cdecl vs stdcall 的栈操作对比图
- **PE-bear**：查看 IAT 中 MessageBoxA 的导入名（带 @16）

---

### Day 10：thiscall 与 C++ 成员函数

#### 知识范围

- thiscall：C++ 非静态成员函数的默认调用约定（x86 MSVC）
- this 指针：通过 ECX 传递（不压栈）
- 其余参数：从右到左压栈（与 cdecl 相同）
- 栈清理：被调用者负责（与 stdcall 相同）
- 虚函数调用：通过 vtable 间接调用（`call [ecx+vtable_offset]`）
- 静态成员函数：无 this，退化为 cdecl
- 构造函数/析构函数的 thiscall
- 多重继承中 this 指针调整（thunk）

#### 学习目标

- [ ] 能在反汇编中通过 `MOV ECX, ...` + `CALL` 模式识别 thiscall
- [ ] 能解释 this 指针在成员函数中如何访问成员变量（`[ECX+offset]`）
- [ ] 能区分静态成员函数和非静态成员函数的调用方式
- [ ] 能画出含 2 个成员变量的对象的内存布局

#### 任务

1. 编写含成员变量和方法的 C++ 类，编译 x86 Debug
2. 在 x64dbg 中观察 this 指针通过 ECX 传递
3. 在成员函数内部观察 `[ECX]`、`[ECX+4]` 访问成员变量
4. 添加虚函数，观察 vtable 指针在对象中的位置（[ECX+0] 是 vptr）
5. 对比静态成员函数和普通成员函数的反汇编
6. 在 x64dbg 中修改 ECX（this 指针）为非法值，观察崩溃

#### Demo

```cpp
// day10_thiscall.cpp
#include <stdio.h>

class Rectangle {
public:
    int width;      // offset +0 (无虚函数时)
    int height;     // offset +4

    Rectangle(int w, int h) : width(w), height(h) {}

    int area(void) {
        // this 在 ECX
        // width = [ECX+0], height = [ECX+4]
        return width * height;
    }

    void scale(int factor) {
        width *= factor;
        height *= factor;
    }

    static int compare(const Rectangle &a, const Rectangle &b) {
        // 静态函数：无 this，cdecl
        return a.area() - b.area();
    }
};

int main(void) {
    Rectangle rect(5, 3);
    int a = rect.area();       // ECX = &rect
    rect.scale(2);             // ECX = &rect
    printf("area = %d\n", a);
    return 0;
}
```

```asm
; 调用 rect.area()：
; lea ecx, dword ptr [ebp-8]   ; ECX = this = &rect
; call Rectangle::area

; area() 内部：
; push ebp
; mov ebp, esp
; mov eax, dword ptr [ecx]     ; this->width (ECX+0)
; imul eax, dword ptr [ecx+4]  ; this->height (ECX+4)
; pop ebp
; ret                          ; thiscall 也清栈（无参数时 RET 无 N）

; 对象内存布局（无虚函数）：
; [ebp-8] = width  (5)
; [ebp-4] = height (3)
; ECX → [ebp-8]
```

#### 验证手段

- [ ] 截图 x64dbg 中 `LEA ECX, [EBP-8]` + `CALL area` 的序列
- [ ] 在 area 内部截图 ECX 值，验证它等于 &rect
- [ ] 画出 Rectangle 对象的内存布局图（标注偏移）
- [ ] 回答：如果添加虚函数，对象布局如何变化？（开头多一个 vptr，成员偏移后移 4 字节）

#### 可视化工具

- **x64dbg**：观察 ECX 传递 this + 成员访问
- **draw.io**：绘制对象内存布局（vptr + 成员变量）
- **Visual Studio**：/d1reportSingleClassLayoutRectangle 查看类布局

---

### Day 11：fastcall 与 x64 调用约定

#### 知识范围

- fastcall（x86 MSVC）：前两个 DWORD 参数用 ECX、EDX 传递
- 剩余参数：从右到左压栈
- 栈清理：被调用者负责（RET N）
- 名称修饰：`@funcname@N`
- x64 调用约定（Microsoft x64）：统一使用一种约定
- x64 参数：RCX、RDX、R8、R9（前 4 个），其余压栈
- x64 影子空间（shadow space）：调用者必须预留 32 字节（4×8）
- x64 栈对齐：CALL 前 RSP 必须 16 字节对齐
- x64 返回值：RAX（整数），XMM0（浮点）

#### 学习目标

- [ ] 能在 x86 反汇编中通过 ECX/EDX 传参识别 fastcall
- [ ] 能画出 x64 调用中 RCX/RDX/R8/R9 + shadow space 的栈布局
- [ ] 能解释 x64 shadow space 的用途（被调用者可保存寄存器参数）
- [ ] 能对比 x86 cdecl 和 x64 约定的 5 个关键差异

#### 任务

1. 编写 `__fastcall` 函数（3 个参数），编译 x86，观察 ECX/EDX + 栈
2. 将同一程序编译为 x64，观察 RCX/RDX/R8 传参
3. 在 x64dbg（x64 模式）中观察 shadow space 的 32 字节预留
4. 编写 6 参数函数（x64），观察前 4 个寄存器 + 2 个栈参数
5. 验证 x64 中 RSP 在 CALL 前的 16 字节对齐
6. 对比 x86 和 x64 的反汇编输出，列表总结差异

#### Demo

```c
// day11_fastcall_x64.c
#include <stdio.h>

// x86 fastcall：前两个参数用 ECX, EDX
int __fastcall fast_add(int a, int b, int c) {
    // a in ECX, b in EDX, c on stack
    return a + b + c;
}

// x64：所有函数统一约定
int add6(int a, int b, int c, int d, int e, int f) {
    // x64: a=RCX, b=RDX, c=R8, d=R9, e=[RSP+28h], f=[RSP+30h]
    return a + b + c + d + e + f;
}

int main(void) {
    int r1 = fast_add(10, 20, 30);
    int r2 = add6(1, 2, 3, 4, 5, 6);
    printf("fast=%d add6=%d\n", r1, r2);
    return 0;
}
```

```asm
; x86 fastcall 调用 fast_add(10, 20, 30)：
; push 30             ; 第 3 个参数压栈
; mov edx, 20         ; 第 2 个参数 → EDX
; mov ecx, 10         ; 第 1 个参数 → ECX
; call @fast_add@12
; ; 无 ADD ESP（被调用者 RET 4 清栈）

; x64 调用 add6(1,2,3,4,5,6)：
; mov dword ptr [rsp+30h], 6   ; 第 6 参数（栈）
; mov dword ptr [rsp+28h], 5   ; 第 5 参数（栈）
; mov r9d, 4                      ; 第 4 参数
; mov r8d, 3                      ; 第 3 参数
; mov edx, 2                      ; 第 2 参数
; mov ecx, 1                      ; 第 1 参数
; call add6
; ; shadow space: [rsp+0] ~ [rsp+18h] 共 32 字节由调用者预留
```

#### 验证手段

- [ ] 截图 x86 中 ECX/EDX 赋值 + PUSH 的序列
- [ ] 截图 x64 中 RCX/RDX/R8/R9 的赋值
- [ ] 在 x64dbg x64 模式中标注 shadow space 的 32 字节区域
- [ ] 列表：x86 cdecl vs x64 Microsoft 的 5 个差异（传参方式、清栈、对齐、影子空间、名称修饰）

#### 可视化工具

- **x64dbg**：x86 和 x64 两种模式分别调试
- **draw.io**：绘制 x64 栈布局图（shadow space + 栈参数 + 返回地址）
- **Visual Studio**：编译 x64 Release 查看优化后的寄存器分配

---

### Day 12：虚函数表（vtable）机制

#### 知识范围

- 虚函数表（vtable）：每个含虚函数的类有一个 vtable
- 虚表指针（vptr）：每个对象开头有一个指向 vtable 的指针
- vtable 结构：函数指针数组，按声明顺序排列
- 虚函数调用：`mov eax, [ecx]; call [eax+offset]`（间接调用）
- 虚析构函数的重要性
- 多态：基类指针调用派生类虚函数
- 多重继承：多个 vptr、多个 vtable
- 虚继承与虚基类表（vbtable）
- RTTI（Run-Time Type Information）：type_info 在 vtable 前

#### 学习目标

- [ ] 能画出含虚函数的对象的内存布局（vptr + 成员）
- [ ] 能在 x64dbg 中跟踪虚函数调用的间接跳转（`call [eax+4]`）
- [ ] 能解释多态调用时 vtable 如何决定实际执行的函数
- [ ] 能在内存 dump 中找到 vtable 并读出函数指针

#### 任务

1. 编写 Base/Derived 类（含虚函数），编译 x86 Debug
2. 在 x64dbg 中观察对象构造时 vptr 的写入
3. 在虚函数调用处单步，跟踪 `mov eax,[ecx]` → `call [eax+N]`
4. 在内存 dump 中定位 vtable，读出所有函数指针地址
5. 用基类指针调用虚函数，验证多态分派
6. 添加第二个虚函数，观察 vtable 中偏移的变化

#### Demo

```cpp
// day12_vtable.cpp
#include <stdio.h>

class Base {
public:
    int base_val;         // offset +4 (vptr 在 +0)

    virtual void speak(void) {
        printf("Base speak\n");
    }
    virtual int getValue(void) {
        return base_val;
    }
    virtual ~Base() {}
};

class Derived : public Base {
public:
    int derived_val;      // offset +8

    void speak(void) override {
        printf("Derived speak\n");
    }
    int getValue(void) override {
        return derived_val;
    }
};

int main(void) {
    Derived d;
    d.base_val = 10;
    d.derived_val = 20;

    Base *ptr = &d;       // 基类指针指向派生类对象
    ptr->speak();         // 多态：调用 Derived::speak
    int v = ptr->getValue();  // 多态：调用 Derived::getValue

    printf("v = %d\n", v);
    return 0;
}
```

```asm
; 虚函数调用 ptr->speak()：
; mov ecx, dword ptr [ebp-0Ch]  ; ECX = this (ptr)
; mov eax, dword ptr [ecx]      ; EAX = vptr (读取 vtable 地址)
; call dword ptr [eax]          ; 调用 vtable[0] = speak
;                                ; 如果是 Derived 对象，跳到 Derived::speak

; ptr->getValue()：
; mov ecx, dword ptr [ebp-0Ch]
; mov eax, dword ptr [ecx]
; call dword ptr [eax+4]        ; 调用 vtable[1] = getValue

; 对象布局（Derived）：
; [+0] vptr → Derived::vtable
; [+4] base_val (10)
; [+8] derived_val (20)

; Derived::vtable 内容：
; [vtable+0] = &Derived::speak
; [vtable+4] = &Derived::getValue
; [vtable+8] = &Derived::~Base (虚析构)
```

x64dbg 操作：
```
; 在 mov eax, [ecx] 处下断
; 执行后 EAX = vtable 地址
; dump EAX 的值 → 看到函数指针数组
; 在 call [eax] 处 F7 进入 → 到达 Derived::speak
```

#### 验证手段

- [ ] 截图 x64dbg 中 vtable 的内存 dump，标注每个函数指针
- [ ] 画出 Base 和 Derived 的 vtable 对比图
- [ ] 验证：将 ptr 改为指向 Base 对象，`call [eax]` 跳转到 Base::speak
- [ ] 回答：为什么虚析构函数很重要？（基类指针 delete 派生类时需要正确分派）

#### 可视化工具

- **x64dbg**：内存 dump 查看 vtable 内容
- **draw.io**：绘制对象 → vptr → vtable → 函数指针的链式结构
- **Visual Studio**：/d1reportAllClassLayout 查看完整类布局

---

### Day 13：调用约定综合 + 第 2 周验收

#### 知识范围

- 综合对比：cdecl / stdcall / thiscall / fastcall / x64
- 逆向中的调用约定识别技巧
- 函数指针与调用约定不匹配的后果（栈破坏）
- 回调函数中的调用约定（WndProc 是 stdcall）
- COM 接口调用：所有方法都是 stdcall（STDMETHODCALLTYPE）
- 变参函数的调用约定限制
- 实际逆向案例：识别未知函数的调用约定

#### 学习目标

- [ ] 能根据反汇编特征快速判断函数的调用约定
- [ ] 能编写一个包含所有调用约定的程序并正确编译运行
- [ ] 能解释调用约定不匹配导致的栈破坏现象
- [ ] 能逆向一个使用回调函数的 Windows 程序（如 EnumWindows）

#### 任务

1. 编写综合程序：包含 cdecl、stdcall、fastcall、thiscall 各一个函数
2. 在 x64dbg 中逐一对比四种调用的反汇编特征
3. 故意用错误的函数指针类型调用（cdecl 指针指向 stdcall 函数），观察崩溃
4. 编写 EnumWindows 回调程序，确认回调是 stdcall
5. 完成下方验收标准
6. 制作调用约定速查表（一页纸）

#### Demo

```c
// day13_conventions.c
#include <windows.h>
#include <stdio.h>

int __cdecl func_cdecl(int a, int b, int c) { return a+b+c; }
int __stdcall func_std(int a, int b, int c) { return a*b*c; }
int __fastcall func_fast(int a, int b, int c) { return a-b-c; }

// 回调函数必须是 stdcall（WINAPI）
BOOL CALLBACK enum_proc(HWND hwnd, LPARAM lParam) {
    char title[256];
    GetWindowTextA(hwnd, title, sizeof(title));
    if (title[0]) printf("Window: %s\n", title);
    return TRUE;
}

int main(void) {
    printf("cdecl:  %d\n", func_cdecl(10, 20, 30));
    printf("std:    %d\n", func_std(2, 3, 4));
    printf("fast:   %d\n", func_fast(100, 30, 20));

    // 调用约定不匹配演示（危险！）
    typedef int (__cdecl *wrong_ptr)(int, int, int);
    wrong_ptr bad = (wrong_ptr)func_std;
    // int crash = bad(1,2,3);  // 取消注释会导致栈不平衡

    EnumWindows(enum_proc, 0);
    return 0;
}
```

```asm
; 调用约定识别速查：
; cdecl:    PUSH 参数 → CALL → ADD ESP, N
; stdcall:  PUSH 参数 → CALL → (无 ADD ESP)，函数内 RET N
; fastcall: MOV ECX/EDX → [PUSH 剩余] → CALL → (无 ADD ESP)
; thiscall: MOV ECX, this → [PUSH 参数] → CALL → (无 ADD ESP)
; x64:     MOV RCX/RDX/R8/R9 → [MOV 栈参数] → CALL → (无 ADD RSP)
```

#### 验证手段

- [ ] 在 x64dbg 中截图四种调用约定的反汇编，各标注关键特征
- [ ] 制作一页纸速查表（参数传递、清栈方、返回值、名称修饰）
- [ ] 成功运行 EnumWindows 回调，确认 CALLBACK = __stdcall
- [ ] 解释：为什么取消注释 `bad(1,2,3)` 会导致程序崩溃？

#### 可视化工具

- **x64dbg**：对比四种调用的反汇编模式
- **draw.io**：制作调用约定对比表格图
- **PE-bear**：查看导入表中 API 函数的调用约定线索

---

### 第 2 周验收标准

完成以下全部项目方可进入第 3 周：

- [ ] **cdecl**：能识别 `ADD ESP, N` 清栈模式，理解可变参数函数的约束
- [ ] **stdcall**：能识别 `RET N` 模式，知道所有 Win32 API 使用此约定
- [ ] **thiscall**：能识别 ECX 传 this，能画出对象内存布局
- [ ] **fastcall**：能识别 ECX/EDX 传前两个参数
- [ ] **x64**：能画出 RCX/RDX/R8/R9 + shadow space 的完整布局
- [ ] **vtable**：能跟踪虚函数间接调用，能在内存中定位 vtable
- [ ] **综合**：给定一段反汇编，能在 30 秒内判断调用约定类型
- [ ] **实战**：能逆向一个使用回调函数的 Win32 程序

---

## 第 3 周（Day 14-20）：PE 文件格式

### Day 14：PE 文件整体结构与 DOS Header

#### 知识范围

- PE（Portable Executable）文件在 Windows 中的核心地位
- PE 文件高层结构：DOS Header → DOS Stub → NT Headers → Sections
- DOS Header（IMAGE_DOS_HEADER）：64 字节
- e_magic：`MZ`（0x5A4D）—— Mark Zbikowski 签名
- e_lfanew：偏移 0x3C 处，指向 NT Headers 的 RVA
- DOS Stub：`This program cannot be run in DOS mode` 消息
- NT Headers = PE Signature + FILE_HEADER + OPTIONAL_HEADER
- PE 签名：`PE\0\0`（0x50450000）
- 为什么需要 DOS Header：历史兼容性

#### 学习目标

- [ ] 能画出 PE 文件的高层结构图（DOS → NT → Sections）
- [ ] 能在 HxD 中定位 e_magic（MZ）和 e_lfanew
- [ ] 能解释 e_lfanew 的作用（跳转到真正的 PE 头）
- [ ] 能用 PE-bear 打开任意 .exe 并识别各部分

#### 任务

1. 用 Visual Studio 编译一个最简单的 "Hello World" x86 程序
2. 用 HxD 打开生成的 .exe，验证前两个字节为 `4D 5A`（MZ）
3. 在 HxD 中跳到偏移 0x3C，读出 e_lfanew 的值（如 0x80）
4. 跳到 e_lfanew 指向的偏移，验证 `50 45 00 00`（PE\0\0）
5. 用 PE-bear 打开同一文件，对比图形化显示与 HxD 原始字节
6. 修改 MZ 为 XX，尝试运行，观察 Windows 报错信息

#### Demo

```c
// day14_hello.c — 生成最简单的 PE 文件
#include <stdio.h>

int main(void) {
    printf("Hello PE format!\n");
    return 0;
}
```

```
HxD 中观察（偏移 / 内容）：
00000000: 4D 5A 90 00 03 00 00 00  MZ......    ← e_magic = "MZ"
0000003C: 80 00 00 00                         ← e_lfanew = 0x80
00000080: 50 45 00 00                         ← "PE\0\0" 签名
00000084: 4C 01 ...                           ← IMAGE_FILE_HEADER 开始

PE-bear 显示：
┌─────────────────────────┐
│ DOS Header (64 bytes)   │  offset 0x00
│ DOS Stub                │  offset 0x40
│ NT Headers              │  offset 0x80 (= e_lfanew)
│   PE Signature          │
│   File Header           │
│   Optional Header       │
│ Section Headers         │
│ .text section           │
│ .rdata section          │
│ .data section           │
│ .rsrc section           │
└─────────────────────────┘
```

Python 脚本验证：
```python
# pe_parse_dos.py
import struct

with open("day14_hello.exe", "rb") as f:
    # 读 DOS Header
    magic = f.read(2)
    assert magic == b'MZ', f"Not MZ: {magic}"

    f.seek(0x3C)
    e_lfanew = struct.unpack('<I', f.read(4))[0]
    print(f"e_lfanew = 0x{e_lfanew:X}")

    # 跳到 NT Headers
    f.seek(e_lfanew)
    pe_sig = f.read(4)
    assert pe_sig == b'PE\x00\x00', f"Not PE: {pe_sig}"
    print("PE signature verified!")
```

#### 验证手段

- [ ] HxD 截图：标注 MZ 签名（偏移 0）和 e_lfanew（偏移 0x3C）
- [ ] PE-bear 截图：显示完整的 PE 结构树
- [ ] 运行 Python 脚本成功解析 DOS Header
- [ ] 回答：如果 e_lfanew 被篡改为 0，Windows 加载器会怎样？（找不到有效 PE 签名，拒绝执行）

#### 可视化工具

- **HxD**：查看原始十六进制字节
- **PE-bear**：图形化 PE 结构浏览
- **draw.io**：绘制 PE 文件高层布局图

---

### Day 15：NT Headers（File Header + Optional Header）

#### 知识范围

- IMAGE_FILE_HEADER（20 字节）：Machine、NumberOfSections、TimeDateStamp、SizeOfOptionalHeader、Characteristics
- Machine 类型：0x14C（x86）、0x8664（x64）
- Characteristics 标志：EXECUTABLE_IMAGE、DLL、32BIT_MACHINE
- IMAGE_OPTIONAL_HEADER：x86 为 224 字节，x64 为 240 字节
- Magic：0x10B（PE32）、0x20B（PE32+）
- AddressOfEntryPoint：程序入口点 RVA
- ImageBase：首选加载基址（x86 默认 0x400000，x64 默认 0x140000000）
- SectionAlignment / FileAlignment：内存/文件对齐
- SizeOfImage / SizeOfHeaders
- Subsystem：CONSOLE(3) / WINDOWS(2)
- DllCharacteristics：ASLR、DEP/NX、High Entropy VA

#### 学习目标

- [ ] 能在 PE-bear 中解读 File Header 的所有字段
- [ ] 能解释 AddressOfEntryPoint 与 main 函数的关系（实际入口是 CRT 启动代码）
- [ ] 能区分 PE32 和 PE32+（x86 vs x64）
- [ ] 能解释 ASLR 和 DEP 标志的安全意义

#### 任务

1. 用 PE-bear 打开 Day 14 的 .exe，逐一查看 File Header 字段
2. 记录 Machine、NumberOfSections、Characteristics 的值
3. 查看 Optional Header：记录 EntryPoint、ImageBase、SectionAlignment
4. 编译 x64 版本，对比 Machine（0x8664）和 Magic（0x20B）
5. 在 x64dbg 中验证：实际加载地址是否等于 ImageBase（无 ASLR 时）
6. 用链接器选项 `/DYNAMICBASE:NO` 关闭 ASLR，对比 DllCharacteristics

#### Demo

```c
// day15_headers.c
#include <windows.h>
#include <stdio.h>

int main(void) {
    // 打印模块基址，验证 ImageBase
    HMODULE hMod = GetModuleHandle(NULL);
    printf("Module base: 0x%p\n", hMod);
    printf("Expected ImageBase: 0x00400000 (x86)\n");

    // 打印入口点地址（本函数地址）
    printf("main() at: 0x%p\n", main);
    return 0;
}
```

```
编译命令（对比实验）：
cl /nologo day15_headers.c /link /DYNAMICBASE:NO /NXCOMPAT
cl /nologo day15_headers.c /link /DYNAMICBASE /NXCOMPAT /HIGHENTROPYVA

PE-bear 中 File Header 字段：
┌──────────────────────────────────────┐
│ Machine:            0x014C (i386)    │
│ NumberOfSections:   4                │
│ TimeDateStamp:      0x65A1B2C3       │
│ SizeOfOptionalHeader: 0xE0 (224)     │
│ Characteristics:    0x0102           │
│   EXECUTABLE_IMAGE | 32BIT_MACHINE   │
└──────────────────────────────────────┘

Optional Header 关键字段：
┌──────────────────────────────────────┐
│ Magic:              0x10B (PE32)     │
│ AddressOfEntryPoint: 0x1000          │
│ ImageBase:          0x00400000       │
│ SectionAlignment:   0x1000           │
│ FileAlignment:      0x200            │
│ SizeOfImage:        0x8000           │
│ Subsystem:          3 (CONSOLE)      │
│ DllCharacteristics: 0x8160           │
│   DYNAMIC_BASE | NX_COMPAT | ...     │
└──────────────────────────────────────┘
```

#### 验证手段

- [ ] PE-bear 截图：标注 File Header 和 Optional Header 的关键字段
- [ ] 运行程序验证 ImageBase（无 ASLR 时应为 0x00400000）
- [ ] 对比 x86 和 x64 的 Optional Header 差异（Magic、ImageBase 大小）
- [ ] 回答：AddressOfEntryPoint 指向 main 吗？（不，指向 CRT 的 mainCRTStartup）

#### 可视化工具

- **PE-bear**：结构化显示所有 Header 字段
- **x64dbg**：验证运行时加载地址
- **draw.io**：绘制 NT Headers 的字段布局图

---

### Day 16：节表（Section Table）与节内容

#### 知识范围

- IMAGE_SECTION_HEADER：每个节 40 字节的描述符
- 节名：8 字节（.text、.rdata、.data、.rsrc、.reloc）
- VirtualSize / VirtualAddress：内存中的大小和 RVA
- SizeOfRawData / PointerToRawData：文件中的大小和偏移
- Characteristics 标志：可读(R)、可写(W)、可执行(X)、含代码、含初始化数据
- 节的内存对齐（SectionAlignment=0x1000）vs 文件对齐（FileAlignment=0x200）
- RVA 到文件偏移的转换公式
- 常见节：.text（代码）、.rdata（只读数据/导入表）、.data（全局变量）、.rsrc（资源）

#### 学习目标

- [ ] 能解释 VirtualAddress 和 PointerToRawData 的区别（内存 vs 文件）
- [ ] 能手动计算 RVA 到文件偏移的转换
- [ ] 能在 HxD 中定位每个节的原始数据
- [ ] 能解释为什么 .text 节是 RX 而 .data 节是 RW

#### 任务

1. 用 PE-bear 查看节表，记录每个节的 VA、RawData、Characteristics
2. 在 HxD 中跳到 .text 节的 PointerToRawData，确认是代码字节
3. 在 HxD 中跳到 .rdata 节，找到字符串常量
4. 手动计算：给定 RVA 0x1040，转换为文件偏移
5. 在 x64dbg 中验证：.text 节内存地址 = ImageBase + VirtualAddress
6. 编写程序在 .data 节放全局变量，在 .rdata 放 const，验证节归属

#### Demo

```c
// day16_sections.c
#include <stdio.h>

// .data 节（可读写）
int global_var = 42;
char global_str[] = "writable string";

// .rdata 节（只读）
const char *const_str = "read-only string";
const int const_arr[] = {1, 2, 3, 4, 5};

// .text 节（代码）
int add(int a, int b) {
    return a + b;
}

int main(void) {
    global_var = 100;  // 写 .data
    printf("%s\n", const_str);  // 读 .rdata
    printf("add = %d\n", add(global_var, const_arr[0]));
    return 0;
}
```

```
RVA → 文件偏移转换：
已知：.text 节 VirtualAddress=0x1000, PointerToRawData=0x400
求：RVA 0x1040 的文件偏移
解：0x1040 - 0x1000 + 0x400 = 0x440

PE-bear 节表：
┌────────┬────────┬────────┬──────────┬──────────┬─────────────┐
│ Name   │ VirtSz │ VirtAddr│ RawSize │ RawAddr  │ Chars       │
├────────┼────────┼────────┼──────────┼──────────┼─────────────┤
│ .text  │ 0x0E00 │ 0x1000 │ 0x0E00   │ 0x0400   │ 60000020 RX │
│ .rdata │ 0x0600 │ 0x2000 │ 0x0600   │ 0x1200   │ 40000040 R  │
│ .data  │ 0x0200 │ 0x3000 │ 0x0200   │ 0x1800   │ C0000040 RW │
│ .rsrc  │ 0x0200 │ 0x4000 │ 0x0200   │ 0x1A00   │ 40000040 R  │
│ .reloc │ 0x0200 │ 0x5000 │ 0x0200   │ 0x1C00   │ 42000040 RW │
└────────┴────────┴────────┴──────────┴──────────┴─────────────┘
```

Python 脚本：
```python
# rva_to_offset.py
def rva_to_file_offset(rva, sections):
    for s in sections:
        if s['va'] <= rva < s['va'] + s['vsize']:
            return rva - s['va'] + s['raw_ptr']
    return None

sections = [
    {'name': '.text',  'va': 0x1000, 'vsize': 0x0E00, 'raw_ptr': 0x0400},
    {'name': '.rdata', 'va': 0x2000, 'vsize': 0x0600, 'raw_ptr': 0x1200},
    {'name': '.data',  'va': 0x3000, 'vsize': 0x0200, 'raw_ptr': 0x1800},
]

print(f"RVA 0x1040 → file offset 0x{rva_to_file_offset(0x1040, sections):X}")
# 输出: RVA 0x1040 → file offset 0x440
```

#### 验证手段

- [ ] PE-bear 截图表，标注每个节的内存/文件地址
- [ ] HxD 截图：.text 节起始处看到代码字节，.rdata 看到字符串
- [ ] 手动计算 3 个 RVA 的文件偏移并验证
- [ ] 在 x64dbg 中确认 .text 内存地址 = 0x00401000（ImageBase + 0x1000）

#### 可视化工具

- **PE-bear**：节表可视化 + 节内容十六进制查看
- **HxD**：按文件偏移查看原始节数据
- **draw.io**：绘制文件布局 vs 内存布局的映射图

---

### Day 17：导入地址表（IAT）与导入表

#### 知识范围

- 导入表（Import Table）：PE 文件依赖的外部函数列表
- IMAGE_IMPORT_DESCRIPTOR：每个 DLL 一个描述符（20 字节）
- OriginalFirstThunk（INT）：导入名称表，指向 IMAGE_THUNK_DATA 数组
- FirstThunk（IAT）：导入地址表，加载后被填充为函数实际地址
- IMAGE_THUNK_DATA：按序号导入（高位标志）或按名称导入（指向 IMAGE_IMPORT_BY_NAME）
- IMAGE_IMPORT_BY_NAME：Hint（2 字节）+ 函数名字符串
- 加载过程：加载器遍历 INT → 解析函数地址 → 写入 IAT
- `__imp_` 前缀：编译器通过 IAT 间接调用（`call [__imp__MessageBoxA@16]`）
- 延迟加载（Delay Load）：首次调用时才解析

#### 学习目标

- [ ] 能画出 INT → IAT → 实际函数地址的解析流程
- [ ] 能在 PE-bear 中查看导入表，列出所有依赖的 DLL 和函数
- [ ] 能在 x64dbg 中观察 IAT 被加载器填充的过程
- [ ] 能解释 `call [0x402000]`（IAT 间接调用）的含义

#### 任务

1. 编写调用 MessageBoxA、printf、CreateFileA 的程序
2. 用 PE-bear 查看 Import Directory，列出所有导入 DLL 和函数
3. 在 HxD 中找到 IMAGE_IMPORT_BY_NAME 结构，读出函数名字符串
4. 在 x64dbg 中运行程序，在入口处查看 IAT 区域（已填充地址）
5. 在 x64dbg 中对 IAT 条目下内存断点，观察何时被调用
6. 用 dumpbin /imports 查看导入信息，与 PE-bear 对比

#### Demo

```c
// day17_imports.c
#include <windows.h>
#include <stdio.h>

int main(void) {
    // 这些函数通过 IAT 调用
    printf("Hello from printf\n");           // msvcrt / ucrtbase
    MessageBoxA(NULL, "Import demo", "PE", MB_OK);  // user32.dll
    HANDLE h = CreateFileA("test.txt",       // kernel32.dll
        GENERIC_READ, 0, NULL, OPEN_EXISTING, 0, NULL);
    if (h != INVALID_HANDLE_VALUE) CloseHandle(h);
    return 0;
}
```

```
PE-bear Import Directory 显示：
┌─────────────────────────────────────────────────────┐
│ DLL: KERNEL32.dll                                   │
│   OriginalFirstThunk: 0x2000 (INT)                  │
│   FirstThunk:         0x2040 (IAT)                  │
│   Functions:                                        │
│     CreateFileA, CloseHandle, GetModuleHandleA...   │
├─────────────────────────────────────────────────────┤
│ DLL: USER32.dll                                     │
│   Functions: MessageBoxA                            │
├─────────────────────────────────────────────────────┤
│ DLL: api-ms-win-crt-stdio-l1-1-0.dll               │
│   Functions: printf, __acrt_iob_func...             │
└─────────────────────────────────────────────────────┘

反汇编中的 IAT 调用：
; call ds:[0x00402040]    ; → IAT[0] → kernel32!CreateFileA
; call ds:[0x00402044]    ; → IAT[1] → user32!MessageBoxA

加载前 IAT 内容：指向 IMAGE_IMPORT_BY_NAME
加载后 IAT 内容：75A12345 (kernel32!CreateFileA 的实际地址)
```

x64dbg 操作：
```
; 在入口处，IAT 已被填充
dump 0x00402040          ; 查看 IAT 内容（函数地址）
; 对 IAT 条目下断
bph 0x00402044 r         ; 当 IAT[MessageBoxA] 被读取时断下
```

#### 验证手段

- [ ] PE-bear 截图：显示完整的导入表（DLL + 函数列表）
- [ ] 在 x64dbg 中 dump IAT 区域，确认包含有效函数地址
- [ ] 画出 INT/IAT 双表结构的解析流程图
- [ ] 回答：为什么需要两个表（INT 和 IAT）？（INT 保留原始名称信息，IAT 被运行时修改）

#### 可视化工具

- **PE-bear**：Import Directory 图形化浏览
- **x64dbg**：内存 dump 查看 IAT 运行时内容
- **draw.io**：绘制 INT → IAT → API 地址的解析流程

---

### Day 18：导出地址表（EAT）

#### 知识范围

- 导出表（Export Table）：DLL 提供给外部使用的函数/变量
- IMAGE_EXPORT_DIRECTORY：40 字节，包含导出信息
- 三个关键数组：AddressOfFunctions、AddressOfNames、AddressOfNameOrdinals
- 按名称导出：Name → Ordinal → Function RVA
- 按序号导出：直接 Ordinal → Function RVA
- 转发导出（Forwarded Export）：导出指向另一个 DLL 的函数
- DLL 基址重定位对导出的影响
- dumpbin /exports 查看导出表
- 常见导出 DLL：kernel32.dll、ntdll.dll、user32.dll

#### 学习目标

- [ ] 能画出 EAT 的三数组结构及按名称查找的流程
- [ ] 能在 PE-bear 中查看 kernel32.dll 的导出表
- [ ] 能解释转发导出的格式（如 `NTDLL.RtlAllocateHeap`）
- [ ] 能编写一个导出函数的 DLL 并验证导出表

#### 任务

1. 编写一个包含 2 个导出函数的 DLL（使用 `__declspec(dllexport)`）
2. 用 PE-bear 查看生成的 DLL 的 Export Directory
3. 记录 AddressOfFunctions、AddressOfNames、AddressOfNameOrdinals 的 RVA
4. 手动跟踪：函数名 → Names 数组 → Ordinal → Functions 数组 → RVA
5. 用 dumpbin /exports 验证
6. 编写调用该 DLL 的 EXE，在 x64dbg 中观察 GetProcAddress 的解析过程

#### Demo

```c
// day18_mylib.c — 编译为 DLL
// cl /LD day18_mylib.c
#include <windows.h>

__declspec(dllexport) int my_add(int a, int b) {
    return a + b;
}

__declspec(dllexport) int my_multiply(int a, int b) {
    return a * b;
}

BOOL WINAPI DllMain(HINSTANCE hinst, DWORD reason, LPVOID reserved) {
    return TRUE;
}
```

```c
// day18_user.c — 调用 DLL 的 EXE
#include <windows.h>
#include <stdio.h>

typedef int (*AddFunc)(int, int);

int main(void) {
    // 静态链接方式
    // extern int my_add(int, int);

    // 动态加载方式
    HMODULE hDll = LoadLibraryA("day18_mylib.dll");
    if (!hDll) { printf("Load failed\n"); return 1; }

    AddFunc pAdd = (AddFunc)GetProcAddress(hDll, "my_add");
    if (pAdd) {
        printf("my_add(3,4) = %d\n", pAdd(3, 4));
    }

    FreeLibrary(hDll);
    return 0;
}
```

```
PE-bear Export Directory (day18_mylib.dll):
┌─────────────────────────────────────────────┐
│ Name:              day18_mylib.dll           │
│ NumberOfFunctions: 2                         │
│ NumberOfNames:     2                         │
│ AddressOfFunctions:      0x3000              │
│ AddressOfNames:          0x3008              │
│ AddressOfNameOrdinals:   0x3010              │
│                                              │
│ Ordinal │ Name        │ RVA                  │
│    1    │ my_add      │ 0x1000               │
│    2    │ my_multiply │ 0x1020               │
└─────────────────────────────────────────────┘

查找 "my_add" 的过程：
1. 在 AddressOfNames 中二分查找 "my_add" → 索引 i=0
2. AddressOfNameOrdinals[i] → ordinal = 0 (基序号偏移)
3. AddressOfFunctions[ordinal] → RVA = 0x1000
4. 实际地址 = DLL 基址 + 0x1000
```

#### 验证手段

- [ ] PE-bear 截图：显示 DLL 的 Export Directory 和三数组
- [ ] 手动跟踪 "my_multiply" 的查找过程，写出每一步
- [ ] dumpbin /exports 输出与 PE-bear 对比一致
- [ ] 在 x64dbg 中单步 GetProcAddress，观察返回值等于 DLL 基址 + RVA

#### 可视化工具

- **PE-bear**：Export Directory 结构化查看
- **x64dbg**：跟踪 GetProcAddress 内部逻辑
- **draw.io**：绘制三数组查找流程图

---

### Day 19：重定位表（Relocation）与 TLS

#### 知识范围

- 基址重定位（Base Relocation）：当 PE 无法加载到首选 ImageBase 时的修复机制
- IMAGE_BASE_RELOCATION：每个重定位块 8 字节（VirtualAddress + SizeOfBlock）
- 重定位条目：16 位（高 4 位=类型，低 12 位=页内偏移）
- 类型 3（HIGHLOW）：32 位绝对地址修复；类型 10（DIR64）：64 位修复
- 重定位过程：delta = 实际基址 - 首选基址，逐个加 delta
- ASLR 与重定位的关系：开启 ASLR 必须有重定位表
- TLS（Thread Local Storage）：每线程独立的数据
- IMAGE_TLS_DIRECTORY：TLS 回调函数数组
- TLS 回调在 EntryPoint 之前执行（反调试技巧）

#### 学习目标

- [ ] 能解释重定位表在 ASLR 下的必要性
- [ ] 能在 PE-bear 中查看重定位表的结构
- [ ] 能编写 TLS 回调程序并验证其在 main 之前执行
- [ ] 能解释重定位条目 `0x3014` 的含义（类型 3，偏移 0x014）

#### 任务

1. 编译带 ASLR 的程序（默认），在 x64dbg 中多次运行，观察基址变化
2. 编译 `/DYNAMICBASE:NO` 版本，确认基址固定为 0x400000
3. 用 PE-bear 查看重定位表，解读重定位条目
4. 编写 TLS 回调程序，在回调中设置全局标志
5. 在 x64dbg 中验证 TLS 回调先于 main 执行
6. 在 x64dbg 中对 TLS 回调地址下断点，观察执行顺序

#### Demo

```c
// day19_tls.c
#include <windows.h>
#include <stdio.h>

// TLS 变量：每个线程有独立副本
__declspec(thread) int tls_counter = 0;

// 全局标志
int tls_callback_ran = 0;

// TLS 回调函数
void NTAPI tls_callback_func(PVOID hModule, DWORD reason, PVOID pReserved) {
    if (reason == DLL_PROCESS_ATTACH) {
        tls_callback_ran = 1;
        // 此处先于 main 执行！
    }
}

// 注册 TLS 回调
#pragma const_seg(".CRT$XLB")
const PIMAGE_TLS_CALLBACK tls_callbacks[] = {
    tls_callback_func,
    NULL
};
#pragma const_seg()

DWORD WINAPI thread_func(LPVOID param) {
    tls_counter = 100;  // 线程 2 的独立副本
    printf("Thread2: tls_counter = %d\n", tls_counter);
    return 0;
}

int main(void) {
    printf("tls_callback_ran = %d (should be 1)\n", tls_callback_ran);
    tls_counter = 1;
    printf("Main: tls_counter = %d\n", tls_counter);

    HANDLE h = CreateThread(NULL, 0, thread_func, NULL, 0, NULL);
    WaitForSingleObject(h, INFINITE);
    CloseHandle(h);

    printf("Main: tls_counter still = %d (unchanged by thread2)\n", tls_counter);
    return 0;
}
```

```
PE-bear Relocation Directory:
┌─────────────────────────────────────────────┐
│ Block 1: VirtualAddress=0x1000, Size=0x0C   │
│   Entry: 0x3014 → Type=3(HIGHLOW), Off=0x14│
│   Entry: 0x3028 → Type=3(HIGHLOW), Off=0x28│
│   Entry: 0x0000 → padding                   │
├─────────────────────────────────────────────┤
│ Block 2: VirtualAddress=0x2000, Size=0x08   │
│   Entry: 0x3004 → Type=3(HIGHLOW), Off=0x04│
└─────────────────────────────────────────────┘

重定位修复示例：
首选基址: 0x00400000
实际基址: 0x00A30000 (ASLR)
delta = 0x00A30000 - 0x00400000 = 0x00630000
修复: [0x00A31014] += 0x00630000
```

#### 验证手段

- [ ] 多次运行 ASLR 程序，记录 3 次不同的基址
- [ ] PE-bear 截图：重定位表条目及解读
- [ ] 运行 TLS 程序，确认输出 "tls_callback_ran = 1"
- [ ] 在 x64dbg 中验证 TLS 回调地址在 main 之前被调用

#### 可视化工具

- **PE-bear**：Relocation Directory + TLS Directory 查看
- **x64dbg**：多次运行观察 ASLR 基址变化，TLS 回调断点
- **draw.io**：绘制重定位修复过程图

---

### Day 20：PE 综合实战 + 第 3 周验收

#### 知识范围

- PE 文件完整结构回顾：DOS → NT → Sections → Directories
- Data Directory：16 个目录项（Export、Import、Resource、Reloc、TLS 等）
- 资源节（.rsrc）：图标、对话框、版本信息的树形结构
- 绑定导入（Bound Import）：加速加载
- 调试目录（Debug Directory）：PDB 路径
- PE 文件与内存映射的完整对应关系
- 手动构建最小 PE 文件的思路
- 实际恶意软件分析中的 PE 分析技巧

#### 学习目标

- [ ] 能独立用 PE-bear + HxD 完整分析一个未知 PE 文件
- [ ] 能列出 PE 文件的所有 Data Directory 并解释其用途
- [ ] 能从 PE 文件中提取 PDB 路径和编译时间戳
- [ ] 能手动计算任意 RVA 对应的文件偏移

#### 任务

1. 选取一个系统 DLL（如 C:\Windows\System32\user32.dll），用 PE-bear 完整分析
2. 记录：节数量、导入 DLL 列表、导出函数数量、是否有重定位表
3. 在 HxD 中找到 .rsrc 节，识别图标或版本信息
4. 在 .rdata 中搜索 PDB 路径字符串
5. 手动计算 5 个不同 RVA 的文件偏移
6. 完成下方验收标准

#### Demo

```python
# day20_pe_analyzer.py — 简易 PE 分析脚本
import struct
import sys

def analyze_pe(filepath):
    with open(filepath, "rb") as f:
        # DOS Header
        f.seek(0)
        magic = f.read(2)
        if magic != b'MZ':
            print("Not a PE file"); return

        f.seek(0x3C)
        pe_offset = struct.unpack('<I', f.read(4))[0]

        # NT Headers
        f.seek(pe_offset)
        pe_sig = f.read(4)
        if pe_sig != b'PE\x00\x00':
            print("Invalid PE signature"); return

        # File Header
        machine = struct.unpack('<H', f.read(2))[0]
        num_sections = struct.unpack('<H', f.read(2))[0]
        timestamp = struct.unpack('<I', f.read(4))[0]
        f.read(8)  # skip SymbolTable ptr + count
        opt_hdr_size = struct.unpack('<H', f.read(2))[0]
        characteristics = struct.unpack('<H', f.read(2))[0]

        print(f"Machine: 0x{machine:04X} ({'x86' if machine==0x14C else 'x64'})")
        print(f"Sections: {num_sections}")
        print(f"Timestamp: 0x{timestamp:08X}")
        print(f"Characteristics: 0x{characteristics:04X}")
        is_dll = bool(characteristics & 0x2000)
        print(f"Type: {'DLL' if is_dll else 'EXE'}")

        # Optional Header
        opt_magic = struct.unpack('<H', f.read(2))[0]
        print(f"Optional Magic: 0x{opt_magic:04X} ({'PE32' if opt_magic==0x10B else 'PE32+'})")

        f.read(2)  # linker version
        f.read(12) # sizes
        entry_rva = struct.unpack('<I', f.read(4))[0]
        print(f"EntryPoint RVA: 0x{entry_rva:X}")

        if opt_magic == 0x10B:  # PE32
            f.read(4)
            image_base = struct.unpack('<I', f.read(4))[0]
        else:  # PE32+
            f.read(4)
            image_base = struct.unpack('<Q', f.read(8))[0]
        print(f"ImageBase: 0x{image_base:X}")

        # Section Headers
        section_offset = pe_offset + 24 + opt_hdr_size
        f.seek(section_offset)
        print(f"\n{'Name':<8} {'VirtAddr':<10} {'VirtSize':<10} {'RawAddr':<10} {'RawSize':<10}")
        for i in range(num_sections):
            name = f.read(8).rstrip(b'\x00').decode('ascii', errors='replace')
            vsize = struct.unpack('<I', f.read(4))[0]
            vaddr = struct.unpack('<I', f.read(4))[0]
            raw_size = struct.unpack('<I', f.read(4))[0]
            raw_ptr = struct.unpack('<I', f.read(4))[0]
            f.read(16)  # skip rest
            print(f"{name:<8} 0x{vaddr:<8X} 0x{vsize:<8X} 0x{raw_ptr:<8X} 0x{raw_size:<8X}")

if __name__ == "__main__":
    analyze_pe(sys.argv[1] if len(sys.argv) > 1 else "day14_hello.exe")
```

```
示例输出（day14_hello.exe）：
Machine: 0x014C (x86)
Sections: 5
Timestamp: 0x65A1B2C3
Characteristics: 0x0102
Type: EXE
Optional Magic: 0x10B (PE32)
EntryPoint RVA: 0x1230
ImageBase: 0x00400000

Name     VirtAddr   VirtSize   RawAddr    RawSize
.text    0x1000     0x1234     0x400      0x1400
.rdata   0x3000     0x0ABC     0x1800     0x0C00
.data    0x4000     0x0123     0x2400     0x0200
.rsrc    0x5000     0x0100     0x2600     0x0200
.reloc   0x6000     0x0080     0x2800     0x0200
```

#### 验证手段

- [ ] 用 PE-bear 完整分析 user32.dll，记录关键信息
- [ ] Python 脚本成功解析至少 2 个不同的 PE 文件
- [ ] 手动计算 5 个 RVA → 文件偏移，全部正确
- [ ] 找到目标 PE 的 PDB 路径和编译时间戳

#### 可视化工具

- **PE-bear**：完整 PE 结构浏览
- **HxD**：原始字节验证
- **draw.io**：绘制完整 PE 文件结构图（所有部分）
- **System Informer**：查看已加载模块的内存映射

---

### 第 3 周验收标准

完成以下全部项目方可进入第 4 周：

- [ ] **DOS Header**：能定位 MZ 签名和 e_lfanew，解释其历史意义
- [ ] **NT Headers**：能解读 File Header 和 Optional Header 的所有关键字段
- [ ] **节表**：能进行 RVA ↔ 文件偏移转换，理解内存/文件对齐
- [ ] **IAT**：能画出 INT/IAT 双表结构，解释加载器解析流程
- [ ] **EAT**：能跟踪按名称导出的三数组查找过程
- [ ] **重定位**：能解释 ASLR 下重定位的必要性，解读重定位条目
- [ ] **TLS**：能编写 TLS 回调程序，理解其先于 main 执行的特性
- [ ] **综合**：能用 PE-bear + HxD + 脚本独立分析任意 PE 文件

---

## 第 4 周（Day 21-26）：Win32 内存模型

### Day 21：虚拟地址空间

#### 知识范围

- 虚拟内存 vs 物理内存：MMU 页表翻译
- x86 虚拟地址空间：4GB（用户态 2GB + 内核态 2GB，或 /3GB 模式）
- x64 虚拟地址空间：128TB 用户 + 128TB 内核（理论 16EB，实际 48 位）
- 页面大小：4KB（标准）、2MB/4MB（大页）
- 页面状态：Free / Reserved / Committed
- 页面保护：PAGE_READONLY、PAGE_READWRITE、PAGE_EXECUTE_READ 等
- MEM_PRIVATE / MEM_MAPPED / MEM_IMAGE
- 地址空间布局：栈、堆、PE 映像、DLL 的典型位置
- Windows 内存管理 API 概览：VirtualAlloc、VirtualFree、VirtualQuery

#### 学习目标

- [ ] 能画出 x86 进程的 4GB 虚拟地址空间布局图
- [ ] 能区分 Reserved 和 Committed 状态的含义
- [ ] 能用 VirtualQuery 枚举进程的所有内存区域
- [ ] 能解释为什么每个进程看到的地址空间是独立的

#### 任务

1. 编写程序调用 VirtualQuery 遍历整个地址空间，输出每个区域
2. 在 System Informer 中查看同一进程的内存映射，对比输出
3. 记录：栈的地址范围、堆的地址范围、代码段地址
4. 编译 x64 版本，对比地址空间大小和布局差异
5. 在 x64dbg 中查看 Memory Map（Alt+M），验证程序输出
6. 找到 Free 区域，理解地址空间碎片化

#### Demo

```c
// day21_vmem.c
#include <windows.h>
#include <stdio.h>

int main(void) {
    MEMORY_BASIC_INFORMATION mbi;
    char *addr = NULL;

    printf("Virtual Address Space Layout:\n");
    printf("%-12s %-12s %-10s %-10s %-8s\n",
           "BaseAddr", "Size", "State", "Protect", "Type");
    printf("──────────────────────────────────────────────────────\n");

    while (VirtualQuery(addr, &mbi, sizeof(mbi))) {
        const char *state_str =
            (mbi.State == MEM_COMMIT)  ? "COMMIT" :
            (mbi.State == MEM_RESERVE) ? "RESERVE" :
            (mbi.State == MEM_FREE)    ? "FREE" : "???";

        const char *type_str =
            (mbi.Type == MEM_PRIVATE) ? "PRIVATE" :
            (mbi.Type == MEM_MAPPED)  ? "MAPPED" :
            (mbi.Type == MEM_IMAGE)   ? "IMAGE" : "";

        // 只打印非 FREE 区域（减少输出）
        if (mbi.State != MEM_FREE) {
            printf("0x%08X   0x%08X   %-8s   0x%05X  %s\n",
                   (unsigned)(size_t)mbi.BaseAddress,
                   (unsigned)mbi.RegionSize,
                   state_str,
                   (unsigned)mbi.Protect,
                   type_str);
        }

        addr = (char *)mbi.BaseAddress + mbi.RegionSize;
        if ((size_t)addr >= 0x7FFF0000) break;  // 用户态上限（x86）
    }

    // 打印关键地址
    int stack_var;
    printf("\nStack var @ 0x%p\n", &stack_var);
    printf("Heap alloc @ 0x%p\n", malloc(1));
    printf("Code (main) @ 0x%p\n", main);
    return 0;
}
```

```
典型 x86 输出（简化）：
BaseAddr     Size         State      Protect    Type
──────────────────────────────────────────────────────
0x00400000   0x00001000   COMMIT     0x00020    IMAGE    ← PE 头
0x00401000   0x0000E000   COMMIT     0x00080    IMAGE    ← .text (RX)
0x0040F000   0x00003000   COMMIT     0x00002    IMAGE    ← .rdata (R)
0x00412000   0x00001000   COMMIT     0x00004    IMAGE    ← .data (RW)
0x00413000   0x00001000   COMMIT     0x00004    PRIVATE  ← 堆
...
0x00900000   0x00100000   RESERVE    0x00001    PRIVATE  ← 栈（预留 1MB）
0x009F0000   0x00010000   COMMIT     0x00004    PRIVATE  ← 栈（已提交）
...
0x7FFD0000   0x00020000   COMMIT     0x00004    PRIVATE  ← PEB/TEB
0x7FFE0000   0x00001000   COMMIT     0x00001    MAPPED   ← SharedUserData
```

#### 验证手段

- [ ] 程序输出与 x64dbg Memory Map（Alt+M）一致
- [ ] 画出 x86 地址空间布局图，标注代码段、栈、堆、PEB/TEB
- [ ] 在 System Informer 中截图进程内存映射
- [ ] 回答：为什么 0x00000000-0x00010000 总是不可访问？（空指针保护页）

#### 可视化工具

- **x64dbg**：Memory Map 窗口（Alt+M）
- **System Informer**：进程属性 → Memory 标签页
- **draw.io**：绘制 4GB 地址空间布局图

---

### Day 22：VirtualAlloc 与内存操作

#### 知识范围

- VirtualAlloc：预留（MEM_RESERVE）和提交（MEM_COMMIT）内存
- VirtualFree：释放（MEM_DECOMMIT / MEM_RELEASE）
- 两阶段分配：先 Reserve 大块，再按需 Commit
- VirtualProtect：修改已提交页面的保护属性
- VirtualQuery：查询内存区域信息
- HeapAlloc vs VirtualAlloc：堆管理器 vs 直接虚拟内存
- 页面粒度：分配粒度 64KB（dwAllocationGranularity），提交粒度 4KB
- MEM_WRITE_WATCH：监控写入
- 实际应用：shellcode 加载（RWX 内存）、自修改代码

#### 学习目标

- [ ] 能用 VirtualAlloc 分配可执行内存并写入机器码执行
- [ ] 能区分 Reserve 和 Commit 两个阶段
- [ ] 能用 VirtualProtect 将只读页改为可写
- [ ] 能解释分配粒度（64KB）和页面大小（4KB）的区别

#### 任务

1. 用 VirtualAlloc 分配 RWX 内存，写入 `ret` 机器码（0xC3），调用它
2. 分两阶段：先 Reserve 1MB，再 Commit 第一页，验证中间状态
3. 用 VirtualProtect 修改 .rdata 节的保护属性为 RW，写入数据
4. 用 VirtualQuery 验证每次操作后的页面状态变化
5. 在 x64dbg 中观察 VirtualAlloc 返回的地址在 Memory Map 中的位置
6. 对比 VirtualAlloc 和 malloc 返回地址的差异

#### Demo

```c
// day22_virtualalloc.c
#include <windows.h>
#include <stdio.h>
#include <string.h>

int main(void) {
    // 1. 分配可执行内存，写入 shellcode
    // x86 shellcode: mov eax, 42; ret
    unsigned char shellcode[] = {
        0xB8, 0x2A, 0x00, 0x00, 0x00,  // mov eax, 42
        0xC3                            // ret
    };

    void *mem = VirtualAlloc(NULL, 4096,
        MEM_COMMIT | MEM_RESERVE,
        PAGE_EXECUTE_READWRITE);
    printf("VirtualAlloc RWX @ 0x%p\n", mem);

    memcpy(mem, shellcode, sizeof(shellcode));

    // 调用 shellcode
    int (*func)(void) = (int (*)(void))mem;
    int result = func();
    printf("shellcode returned: %d\n", result);  // 42

    // 2. 两阶段分配
    void *reserved = VirtualAlloc(NULL, 1024*1024,
        MEM_RESERVE, PAGE_NOACCESS);
    printf("Reserved 1MB @ 0x%p\n", reserved);

    // 只提交第一页
    void *committed = VirtualAlloc(reserved, 4096,
        MEM_COMMIT, PAGE_READWRITE);
    printf("Committed 4KB @ 0x%p\n", committed);

    // 验证状态
    MEMORY_BASIC_INFORMATION mbi;
    VirtualQuery((char*)reserved + 4096, &mbi, sizeof(mbi));
    printf("Page 2 state: %s (should be RESERVE)\n",
           mbi.State == MEM_RESERVE ? "RESERVE" : "OTHER");

    // 3. 修改保护属性
    DWORD old_protect;
    VirtualProtect(mem, 4096, PAGE_READWRITE, &old_protect);
    printf("Old protect: 0x%X (was RWX=0x40)\n", (unsigned)old_protect);

    // 清理
    VirtualFree(mem, 0, MEM_RELEASE);
    VirtualFree(reserved, 0, MEM_RELEASE);
    return 0;
}
```

```
x64dbg 中观察：
; VirtualAlloc 返回后，在 Memory Map 中新增一行：
; 0x00500000  4096  RWX  PRIVATE  ← 新分配的 shellcode 页

; 两阶段分配后：
; 0x00600000  4096     RW   PRIVATE  ← 已提交
; 0x00601000  1044416  ---  PRIVATE  ← 仅预留（NOACCESS）
```

#### 验证手段

- [ ] 成功执行 shellcode 并返回 42
- [ ] 截图 x64dbg Memory Map，显示 RWX 页面
- [ ] 验证两阶段分配：第二页为 RESERVE 状态
- [ ] 回答：为什么 shellcode 需要 RWX？能否先写后改为 RX？（可以，更安全）

#### 可视化工具

- **x64dbg**：Memory Map 实时观察分配/释放
- **System Informer**：对比 VirtualAlloc 前后的内存变化
- **draw.io**：绘制 Reserve → Commit → 使用 → Free 的生命周期

---

### Day 23：进程隔离与句柄

#### 知识范围

- 进程地址空间隔离：每个进程有独立的 4GB（x86）虚拟地址空间
- 进程间不可直接访问内存（除非通过 API）
- 跨进程内存操作：OpenProcess + ReadProcessMemory + WriteProcessMemory
- 句柄（Handle）：进程内对内核对象的引用
- 句柄表：每个进程维护自己的句柄表
- 常见内核对象：Process、Thread、File、Event、Mutex、Section
- NtQuerySystemInformation：枚举系统所有进程
- 进程保护：Protected Process（反作弊、DRM）
- 会话隔离：Session 0（服务）vs Session 1+（用户）

#### 学习目标

- [ ] 能用 ReadProcessMemory 读取另一个进程的内存
- [ ] 能解释为什么进程 A 的 0x401000 和进程 B 的 0x401000 是不同物理页
- [ ] 能在 System Informer 中查看进程句柄表
- [ ] 能解释句柄的进程局部性（同一句柄值在不同进程中指向不同对象）

#### 任务

1. 编写"目标进程"：在已知地址存放魔术数字，打印 PID
2. 编写"读取进程"：OpenProcess + ReadProcessMemory 读取目标
3. 编写"写入进程"：WriteProcessMemory 修改目标的变量值
4. 在 System Informer 中查看目标进程的句柄表
5. 在 x64dbg 中同时附加两个进程，对比相同虚拟地址的不同内容
6. 验证：关闭句柄后再操作会失败（ERROR_INVALID_HANDLE）

#### Demo

```c
// day23_target.c — 目标进程
#include <windows.h>
#include <stdio.h>

int secret_value = 0xDEADBEEF;

int main(void) {
    printf("PID: %lu\n", GetCurrentProcessId());
    printf("secret_value @ 0x%p = 0x%X\n", &secret_value, secret_value);
    printf("Waiting... (press Enter to exit)\n");
    getchar();
    printf("secret_value is now: 0x%X\n", secret_value);
    return 0;
}
```

```c
// day23_reader.c — 跨进程读写
#include <windows.h>
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc < 3) {
        printf("Usage: reader <PID> <address_hex>\n");
        return 1;
    }

    DWORD pid = atoi(argv[1]);
    void *target_addr = (void *)strtoul(argv[2], NULL, 16);

    // 打开目标进程
    HANDLE hProc = OpenProcess(
        PROCESS_VM_READ | PROCESS_VM_WRITE | PROCESS_VM_OPERATION,
        FALSE, pid);
    if (!hProc) {
        printf("OpenProcess failed: %lu\n", GetLastError());
        return 1;
    }
    printf("Handle to process: 0x%p\n", hProc);

    // 读取
    DWORD value = 0;
    SIZE_T bytes_read = 0;
    if (ReadProcessMemory(hProc, target_addr, &value, sizeof(value), &bytes_read)) {
        printf("Read: 0x%X (%lu bytes)\n", value, (unsigned long)bytes_read);
    }

    // 写入
    DWORD new_value = 0xCAFEBABE;
    SIZE_T bytes_written = 0;
    if (WriteProcessMemory(hProc, target_addr, &new_value, sizeof(new_value), &bytes_written)) {
        printf("Written: 0x%X\n", new_value);
    }

    CloseHandle(hProc);
    return 0;
}
```

```
运行步骤：
1. 启动 day23_target.exe → 输出 PID=12345, addr=0x00413000
2. 启动 day23_reader.exe 12345 00413000
   → Read: 0xDEADBEEF
   → Written: 0xCAFEBABE
3. 回到 target 按 Enter → 输出 "secret_value is now: 0xCAFEBABE"
```

#### 验证手段

- [ ] 成功跨进程读取 0xDEADBEEF 并写入 0xCAFEBABE
- [ ] 在 System Informer 中截图目标进程的句柄表
- [ ] 在 x64dbg 中同时打开两个进程，截图相同地址不同内容
- [ ] 回答：为什么 ReadProcessMemory 需要目标进程地址而不是本进程地址？（地址在目标进程的虚拟空间中）

#### 可视化工具

- **System Informer**：进程句柄表、内存映射
- **x64dbg**：多进程调试对比
- **draw.io**：绘制两个进程的独立地址空间 + 物理内存映射

---

### Day 24：DLL 加载机制

#### 知识范围

- DLL 加载方式：隐式链接（IAT）vs 显式加载（LoadLibrary）
- LoadLibrary / LoadLibraryEx：加载 DLL 到进程空间
- GetProcAddress：从 EAT 解析函数地址
- FreeLibrary：减少引用计数，为 0 时卸载
- DLL 搜索顺序：应用目录 → System32 → Windows → PATH
- DllMain：DLL 入口点，DLL_PROCESS_ATTACH / THREAD_ATTACH
- 加载器锁（Loader Lock）：DllMain 中的限制
- 已知 DLL（Known DLLs）：注册表中预定义的共享 DLL
- API Set（api-ms-win-*）：Windows 10+ 的 API 转发机制
- 延迟加载（Delay Load）：__delayLoad 链接器选项

#### 学习目标

- [ ] 能用 LoadLibrary + GetProcAddress 动态调用 DLL 函数
- [ ] 能解释 DLL 搜索顺序及其安全隐患（DLL 劫持）
- [ ] 能在 x64dbg 中观察 DLL 加载过程（断点 DllMain）
- [ ] 能解释 DllMain 中为什么不能调用 LoadLibrary（加载器锁死锁）

#### 任务

1. 使用 Day 18 的 DLL，编写显式加载程序（LoadLibrary + GetProcAddress）
2. 在 x64dbg 中对 DllMain 下断点，观察 DLL_PROCESS_ATTACH 调用
3. 在 x64dbg Memory Map 中观察 DLL 加载后新增的内存区域
4. 演示 DLL 搜索顺序：将 DLL 放在不同目录，观察加载哪个
5. 编写 DllMain 中调用 MessageBox 的 DLL，观察加载器锁问题
6. 用 System Informer 查看进程中已加载的 DLL 列表

#### Demo

```c
// day24_dllload.c
#include <windows.h>
#include <stdio.h>

typedef int (*MyAddFunc)(int, int);
typedef int (*MyMulFunc)(int, int);

int main(void) {
    printf("Before LoadLibrary - check x64dbg Memory Map\n");
    getchar();  // 暂停，在 x64dbg 中观察

    // 显式加载
    HMODULE hDll = LoadLibraryA("day18_mylib.dll");
    if (!hDll) {
        printf("LoadLibrary failed: %lu\n", GetLastError());
        return 1;
    }
    printf("DLL loaded at: 0x%p\n", hDll);
    printf("After LoadLibrary - check Memory Map again\n");
    getchar();

    // 解析函数
    MyAddFunc pAdd = (MyAddFunc)GetProcAddress(hDll, "my_add");
    MyMulFunc pMul = (MyMulFunc)GetProcAddress(hDll, "my_multiply");

    if (pAdd) printf("my_add(7, 8) = %d\n", pAdd(7, 8));
    if (pMul) printf("my_multiply(3, 9) = %d\n", pMul(3, 9));

    // 按序号获取（如果知道序号）
    MyAddFunc pByOrd = (MyAddFunc)GetProcAddress(hDll, MAKEINTRESOURCE(1));
    if (pByOrd) printf("By ordinal 1: %d\n", pByOrd(10, 20));

    FreeLibrary(hDll);
    printf("DLL unloaded\n");
    return 0;
}
```

```c
// day24_dllmain_demo.c — 观察 DllMain 调用
#include <windows.h>
#include <stdio.h>

BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved) {
    switch (fdwReason) {
    case DLL_PROCESS_ATTACH:
        // 在 x64dbg 中此处会断下
        OutputDebugStringA("DLL_PROCESS_ATTACH\n");
        break;
    case DLL_THREAD_ATTACH:
        OutputDebugStringA("DLL_THREAD_ATTACH\n");
        break;
    case DLL_PROCESS_DETACH:
        OutputDebugStringA("DLL_PROCESS_DETACH\n");
        break;
    }
    return TRUE;
}
```

```
x64dbg 观察 DLL 加载：
; 在 LoadLibraryA 处下断
bp kernel32.LoadLibraryA
; F8 单步进入 → 经过 ntdll!LdrLoadDll
; 在 DllMain 处断下时，观察：
; - ECX/RDX 参数（hinstDLL, fdwReason）
; - Memory Map 新增 DLL 的 IMAGE 区域
; - IAT 被填充

System Informer 中查看：
; 进程 → Modules 标签：
; day18_mylib.dll  Base=0x10000000  Size=0x6000
```

#### 验证手段

- [ ] 成功动态加载 DLL 并调用两个函数
- [ ] 在 x64dbg 中截图 DLL 加载前后的 Memory Map 差异
- [ ] 在 DllMain 断点处截图，确认 fdwReason = 1（PROCESS_ATTACH）
- [ ] 在 System Informer 中截图已加载模块列表

#### 可视化工具

- **x64dbg**：Memory Map + DllMain 断点
- **System Informer**：Modules 列表查看加载的 DLL
- **draw.io**：绘制 DLL 加载流程（LoadLibrary → 映射 → 重定位 → IAT → DllMain）

---

### Day 25：程序启动流程（CRT 初始化）

#### 知识范围

- 进程创建：CreateProcess → 内核创建进程对象 → 映射 EXE → 创建主线程
- 真正的入口点：不是 main，而是 CRT 启动代码
- x86：mainCRTStartup / WinMainCRTStartup / _DllMainCRTStartup
- 启动序列：基址重定位 → 加载器初始化 → CRT 初始化 → main
- CRT 初始化：全局对象构造、TLS 回调、stdio 初始化、命令行解析
- __argc / __argv / __environ 的来源
- atexit 注册与退出清理
- 入口点在 Optional Header 中的 AddressOfEntryPoint
- ntdll!LdrInitializeThunk → kernel32!BaseThreadInitThunk
- 静态链接 CRT vs 动态链接 CRT（ucrtbase.dll / vcruntime）

#### 学习目标

- [ ] 能在 x64dbg 中从系统断点跟踪到 main 的完整路径
- [ ] 能列出 main 之前执行的至少 5 个初始化步骤
- [ ] 能解释 AddressOfEntryPoint 指向的实际函数
- [ ] 能区分 EXE 和 DLL 的 CRT 入口（mainCRTStartup vs _DllMainCRTStartup）

#### 任务

1. 在 x64dbg 中打开程序，设置"系统断点"（Options → Preferences → Events → Entry）
2. 从 EntryPoint 开始 F8 单步，记录到达 main 之前经过的函数
3. 识别 CRT 初始化中的：TLS 回调、全局构造函数、stdio 初始化
4. 在 x64dbg Call Stack 中观察 main 之前的调用链
5. 编写含全局 C++ 对象的程序，验证构造函数在 main 前执行
6. 用 x64dbg 的 "Run until return" 快速跳过 CRT 代码到达 main

#### Demo

```cpp
// day25_startup.cpp
#include <stdio.h>
#include <windows.h>

// 全局对象 — 构造函数在 main 之前执行
class GlobalInit {
public:
    GlobalInit() {
        printf("[1] GlobalInit constructor (before main!)\n");
    }
    ~GlobalInit() {
        printf("[5] GlobalInit destructor (after main!)\n");
    }
};

static GlobalInit g_init;

// TLS 回调 — 更早执行
void NTAPI my_tls_cb(PVOID, DWORD reason, PVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        // 此时 CRT 尚未初始化，不能用 printf
        OutputDebugStringA("[0] TLS callback\n");
    }
}
#pragma const_seg(".CRT$XLB")
const PIMAGE_TLS_CALLBACK tls_cbs[] = { my_tls_cb, NULL };
#pragma const_seg()

// atexit 回调
void cleanup(void) {
    printf("[4] atexit cleanup\n");
}

int main(void) {
    printf("[2] main() started\n");
    atexit(cleanup);
    printf("[3] main() ending\n");
    return 0;
}
```

```
预期输出顺序：
[0] TLS callback          ← 最早（OutputDebugString，用 DebugView 看）
[1] GlobalInit constructor ← CRT 初始化全局对象
[2] main() started
[3] main() ending
[4] atexit cleanup         ← main 返回后
[5] GlobalInit destructor  ← CRT 清理

x64dbg 中的启动路径（x86）：
ntdll!LdrInitializeThunk
  → ntdll!_LdrpInitialize
    → kernel32!BaseThreadInitThunk
      → day25_startup.exe!mainCRTStartup   ← AddressOfEntryPoint
        → day25_startup.exe!__scrt_common_main_seh
          → TLS callbacks (.CRT$XLB)
          → day25_startup.exe!initterm     ← 全局构造
          → day25_startup.exe!main         ← 我们的代码
          → day25_startup.exe!exit
```

x64dbg 操作：
```
; 设置入口点断点
; Options → Preferences → Events → 勾选 "Entry Point"
; F9 运行 → 断在 EntryPoint
; 查看 Call Stack → 看到 BaseThreadInitThunk
; 在 main 处下断：bp main
; F9 → 到达 main
; 查看 Call Stack → 看到完整 CRT 调用链
```

#### 验证手段

- [ ] 截图 x64dbg Call Stack，显示 main 之前的 CRT 调用链
- [ ] 程序输出顺序正确：[1] → [2] → [3] → [4] → [5]
- [ ] 用 DebugView 捕获 [0] TLS 回调的 OutputDebugString
- [ ] 在 PE-bear 中确认 AddressOfEntryPoint 指向 mainCRTStartup 而非 main

#### 可视化工具

- **x64dbg**：入口点断点 + Call Stack 跟踪
- **System Informer**：查看进程线程启动地址
- **draw.io**：绘制完整启动序列图（CreateProcess → Ldr → CRT → main）

---

### Day 26：综合复习 + 第 4 周验收

#### 知识范围

- 四周知识综合：汇编 → 调用约定 → PE 格式 → 内存模型
- 从源码到运行的完整生命周期：编译 → 链接 → PE → 加载 → 执行
- 逆向工程工作流：PE 分析 → 入口点 → 字符串 → 关键函数 → 算法还原
- 调试器综合技巧：条件断点、日志断点、脚本
- 内存布局与 PE 的对应：文件节 → 内存段
- 实际工具链：x64dbg + PE-bear + System Informer + HxD + draw.io
- 为阶段 1（实际逆向）做准备的检查清单

#### 学习目标

- [ ] 能独立完成一个完整的逆向分析流程（PE 分析 → 调试 → 还原）
- [ ] 能解释一个程序从 .c 文件到运行在内存中的完整过程
- [ ] 能在 30 分钟内完成一个中等难度 crackme 的分析
- [ ] 能画出 PE 文件从磁盘到内存的完整映射图

#### 任务

1. 编写一个综合 crackme（含字符串加密、函数调用、全局状态）
2. 仅用 x64dbg + PE-bear 完成完整逆向：
   - PE-bear 分析 PE 结构（节、导入、入口点）
   - x64dbg 从入口点跟踪到 main
   - 字符串搜索定位关键逻辑
   - 单步分析算法
   - 还原 C 伪代码
3. 画出程序的完整内存布局图
4. 写出从编译到运行的完整生命周期文档
5. 完成下方验收标准
6. 整理四周笔记，标记薄弱点

#### Demo

```c
// day26_final_crackme.c — 综合挑战
#include <stdio.h>
#include <string.h>
#include <windows.h>

// 全局状态（.data 节）
int g_attempts = 3;
char g_key[16] = {0};

// 简单加密（.text 节）
void encrypt(char *buf, int len) {
    for (int i = 0; i < len; i++) {
        buf[i] ^= 0x42;
        buf[i] = (buf[i] << 1) | (buf[i] >> 7);  // ROL 1
    }
}

// 验证函数
int __stdcall validate(const char *input, int len) {
    char temp[16];
    if (len > 15) return 0;

    memcpy(temp, input, len);
    temp[len] = '\0';
    encrypt(temp, len);

    // 预期密文
    const char expected[] = {0x53, 0x71, 0x65, 0x71, 0x27, 0x00};
    return memcmp(temp, expected, 6) == 0;
}

int main(void) {
    char input[64];

    printf("=== Crackme Challenge ===\n");
    printf("PE: ImageBase=0x400000, Entry=mainCRTStartup\n");
    printf("This function (validate) uses __stdcall\n\n");

    while (g_attempts > 0) {
        printf("Enter key (%d attempts left): ", g_attempts);
        scanf("%63s", input);

        if (validate(input, (int)strlen(input))) {
            printf("SUCCESS! Key accepted.\n");
            return 0;
        }
        g_attempts--;
        printf("Wrong key.\n");
    }

    printf("Locked out.\n");
    return 1;
}
```

```
完整逆向流程：

Step 1: PE-bear 分析
  - 5 个节：.text/.rdata/.data/.rsrc/.reloc
  - 导入：kernel32 (ReadFile, WriteFile...), msvcrt (printf, scanf)
  - EntryPoint RVA: 0x1230 → mainCRTStartup
  - ImageBase: 0x400000

Step 2: x64dbg 跟踪启动
  - F9 → 断在 EntryPoint (0x401230)
  - bp main → F9 → 到达 main (0x401080)
  - Call Stack: BaseThreadInitThunk → mainCRTStartup → main

Step 3: 字符串搜索
  - "Enter key" → 定位输入循环
  - "SUCCESS" → 定位成功分支
  - 向上找到 call validate

Step 4: 分析 validate
  - 识别 __stdcall（RET 8）
  - 跟踪 encrypt：XOR 0x42 + ROL 1
  - 找到 expected 密文数组
  - 逆运算：ROR 1 + XOR 0x42 → 得到明文 key

Step 5: 内存布局
  0x400000  PE Header
  0x401000  .text (validate, encrypt, main)
  0x402000  .rdata (strings, expected[])
  0x403000  .data (g_attempts, g_key)
  0x404000  .rsrc
  0x405000  .reloc
  0x00900000 Stack
  0x00500000 Heap
```

#### 验证手段

- [ ] 不看源码，通过逆向找到正确 key
- [ ] 画出完整的 PE → 内存映射图
- [ ] 写出 validate 函数的完整 C 伪代码
- [ ] 解释 encrypt 的逆运算并手动解密得到 key

#### 可视化工具

- **x64dbg**：完整调试流程
- **PE-bear**：PE 结构分析
- **System Informer**：运行时内存验证
- **draw.io**：绘制完整的"源码→编译→PE→加载→内存→执行"流程图

---

### 第 4 周验收标准

完成以下全部项目方可进入阶段 1：

- [ ] **虚拟地址空间**：能画出 x86 进程完整布局，解释 Reserve/Commit/Free
- [ ] **VirtualAlloc**：能分配 RWX 内存执行 shellcode，理解两阶段分配
- [ ] **进程隔离**：能跨进程读写内存，解释虚拟地址的进程局部性
- [ ] **DLL 加载**：能跟踪 LoadLibrary 全过程，理解 DllMain 和搜索顺序
- [ ] **程序启动**：能列出 main 之前的完整初始化序列
- [ ] **综合逆向**：能在 30 分钟内独立完成一个中等 crackme
- [ ] **工具链**：熟练使用 x64dbg + PE-bear + System Informer + HxD
- [ ] **知识整合**：能画出从 .c 源码到内存执行的完整生命周期图

---

## 附录：四周工具速查

| 工具 | 主要用途 | 关键快捷键/操作 |
|------|----------|----------------|
| x64dbg | 用户态调试 | F8(单步) F7(步入) F9(运行) Alt+M(内存) |
| PE-bear | PE 结构分析 | 拖入文件，左侧树形浏览 |
| Visual Studio | 编译 + 源码调试 | /FA(asm) /d1reportSingleClassLayout |
| HxD | 十六进制编辑 | Ctrl+G(跳转) Ctrl+F(搜索) |
| System Informer | 进程/内存监控 | 双击进程 → Memory/Modules/Handles |
| draw.io | 绘制结构图 | 用于栈帧、PE 布局、CFG 图 |

## 附录：每日时间分配建议

```
┌─────────────────────────────────────────────────┐
│  0:00 - 0:20  阅读当日知识范围（30%）            │
│  0:20 - 1:30  动手任务 + Demo 实验（50%）        │
│  1:30 - 2:00  验证手段 + 可视化总结（20%）       │
│  2:00 - 2:30  笔记整理 + 薄弱点标记（可选）      │
└─────────────────────────────────────────────────┘
```
