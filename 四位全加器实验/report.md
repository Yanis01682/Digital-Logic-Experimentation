# 数字逻辑实验五实验报告：四位全加器

## 一、实验目的

1. 掌握使用 SystemVerilog 设计组合逻辑电路的基本方法。
2. 理解一位全加器、四位全加器和超前进位加法器的工作原理。
3. 学会在 Vivado 中完成工程建立、功能仿真、综合、实现、生成比特流和下载验证。
4. 理解结构化设计与模块复用的思想。
5. 学会将二进制加法结果转换为十进制，并通过带译码七段数码管进行显示。

## 二、实验内容

本实验要求设计并实现一个四位全加器，使用 Vivado 进行综合与功能仿真，并在 FPGA 实验板上完成硬件验证。

本次实验的完成顺序如下：

1. 先完成基础要求，采用结构化设计，先设计一位全加器 `full_adder`，再通过例化四个一位全加器组成四位全加器 `Adder`。
2. 在基础要求完成后，实现提高要求二，直接使用 SystemVerilog 自带的 `+` 运算完成四位全加器。
3. 在提高要求二的基础上，实现提高要求三，将结果转换为十进制表示，并通过两个带译码七段数码管分别显示十位和个位。
4. 最后在提高要求三的显示框架基础上，实现提高要求一中的超前进位四位加法器。

## 三、设计思路与工作原理

### 1. 基础要求：结构化四位全加器

基础部分采用结构化设计。首先设计一位全加器 `full_adder`，其核心逻辑如下：

```text
F = A ^ B ^ Cin
Cout = (A & B) | (Cin & (A ^ B))
```

其中，`F` 为当前位和，`Cout` 为当前位进位输出。

然后在顶层模块 `Adder` 中例化四个 `full_adder`，低位的进位输出接到高位的进位输入，形成四位逐次进位加法器。该方法结构清晰，便于理解，也符合实验要求中“结构化设计、模块复用”的目标。

### 2. 提高要求二：使用 `+` 运算实现四位全加器

提高要求二直接使用 SystemVerilog 的加法运算：

```systemverilog
assign {Cout, F} = A + B + Cin;
```

该写法将四位结果 `F` 和最高位进位 `Cout` 一次性得到，代码更加简洁，功能上与基础版一致。

### 3. 提高要求三：十进制显示

基础版和提高要求二的输出形式都是 `F[3:0]` 与 `Cout`。这两部分合起来才是完整加法结果：

```text
sum = {Cout, F}
```

其取值范围是 `0 ~ 31`。因此，如果只将 `F[3:0]` 直接接到一个带译码七段数码管上：

1. 会丢失最高位进位 `Cout`
2. 也无法得到真正的十进制显示

所以在提高要求三中，需要先得到完整结果 `sum`，再拆分为十位和个位：

```systemverilog
sum  = A + B + Cin;
tens = sum / 10;
ones = sum % 10;
```

最后分别将 `tens[3:0]` 和 `ones[3:0]` 输入两个带译码七段数码管，从而实现十进制显示。

### 4. 提高要求一：超前进位加法器

提高要求一是在提高要求三的十进制显示基础上，将内部加法核心从普通逐次进位加法器改为超前进位加法器。

普通逐次进位加法器的进位需要一级一级向高位传播。例如第 2 位必须等待第 1 位进位算出后才能继续，第 3 位又要等待第 2 位，这会带来较大的传播延时。

超前进位加法器的核心思想是提前判断每一位是否会“生成进位”或“传递进位”。

定义：

```text
P[i] = A[i] ^ B[i]
G[i] = A[i] & B[i]
```

其中：

- `P[i]` 为进位传递信号，表示该位能否把低位进位向高位传递
- `G[i]` 为进位生成信号，表示该位是否能够自行产生进位

于是各级进位可以直接展开为：

```text
C1 = G0 | (P0 & Cin)
C2 = G1 | (P1 & G0) | (P1 & P0 & Cin)
C3 = G2 | (P2 & G1) | (P2 & P1 & G0) | (P2 & P1 & P0 & Cin)
C4 = G3 | (P3 & G2) | (P3 & P2 & G1) | (P3 & P2 & P1 & G0) | (P3 & P2 & P1 & P0 & Cin)
```

和位则为：

```text
F0 = P0 ^ Cin
F1 = P1 ^ C1
F2 = P2 ^ C2
F3 = P3 ^ C3
```

这种方法不需要让进位逐级等待前一级结果，而是直接根据输入信号计算出各级进位，因此速度更快。

## 四、完整代码与注释说明

### 1. 一位全加器 `full_adder.sv`

```systemverilog
module full_adder(
    input  wire A,      // 当前位加数 A
    input  wire B,      // 当前位加数 B
    input  wire Cin,    // 低位传来的进位输入
    output wire F,      // 当前位和
    output wire Cout    // 当前位进位输出
);
    // 三个输入异或得到当前位和
    assign F = A ^ B ^ Cin;

    // 当 A、B 同时为 1，或 Cin 能与 A^B 共同产生进位时，输出进位
    assign Cout = (A & B) | (Cin & (A ^ B));
endmodule
```

### 2. 基础版四位全加器 `Adder.sv`

```systemverilog
module Adder (
    input  wire [3:0] A,    // 4 位输入 A
    input  wire [3:0] B,    // 4 位输入 B
    input  wire Cin,        // 初始进位输入
    output wire [3:0] F,    // 4 位和输出
    output wire Cout        // 最终进位输出
);
    wire [2:0] C;           // 中间三级进位信号

    // 第 0 位全加器，直接接收外部 Cin
    full_adder adder0(.A(A[0]), .B(B[0]), .Cin(Cin),  .F(F[0]), .Cout(C[0]));

    // 第 1 位全加器，进位来自第 0 位
    full_adder adder1(.A(A[1]), .B(B[1]), .Cin(C[0]), .F(F[1]), .Cout(C[1]));

    // 第 2 位全加器，进位来自第 1 位
    full_adder adder2(.A(A[2]), .B(B[2]), .Cin(C[1]), .F(F[2]), .Cout(C[2]));

    // 第 3 位全加器，进位来自第 2 位，输出最终 Cout
    full_adder adder3(.A(A[3]), .B(B[3]), .Cin(C[2]), .F(F[3]), .Cout(Cout));
endmodule
```

### 3. 提高要求二 `Adder_plus.sv`

```systemverilog
module Adder_plus(
    input  wire [3:0] A,    // 4 位输入 A
    input  wire [3:0] B,    // 4 位输入 B
    input  wire Cin,        // 初始进位输入
    output wire [3:0] F,    // 4 位和输出
    output wire Cout        // 最终进位输出
);
    // 直接利用 HDL 的加法运算得到完整结果
    assign {Cout, F} = A + B + Cin;
endmodule
```

### 4. 提高要求三 `Adder_decimal.sv`

```systemverilog
module Adder_decimal(
    input  wire [3:0] A,     // 4 位输入 A
    input  wire [3:0] B,     // 4 位输入 B
    input  wire Cin,         // 初始进位输入
    output wire [3:0] tens,  // 十位数字输出
    output wire [3:0] ones   // 个位数字输出
);
    wire [4:0] sum;          // 完整加法结果，范围 0~31

    // 直接求完整加法结果
    assign sum  = A + B + Cin;

    // 将结果拆分为十位和个位，供两个带译码七段数码管显示
    assign tens = sum / 10;
    assign ones = sum % 10;
endmodule
```

### 5. 提高要求一 `Adder_decimal_cla.sv`

```systemverilog
module Adder_decimal_cla(
    input  wire [3:0] A,     // 4 位输入 A
    input  wire [3:0] B,     // 4 位输入 B
    input  wire Cin,         // 初始进位输入
    output wire [3:0] tens,  // 十位数字输出
    output wire [3:0] ones   // 个位数字输出
);
    wire [3:0] P;            // 进位传递信号
    wire [3:0] G;            // 进位生成信号
    wire [3:0] F;            // 4 位和输出
    wire C1, C2, C3, Cout;   // 各级进位
    wire [4:0] sum;          // 完整结果

    // P=1 表示该位能传递进位，G=1 表示该位能产生进位
    assign P = A ^ B;
    assign G = A & B;

    // 各级进位直接由输入信号展开得到，而不是逐级等待
    assign C1 = G[0] | (P[0] & Cin);
    assign C2 = G[1] | (P[1] & G[0]) | (P[1] & P[0] & Cin);
    assign C3 = G[2] | (P[2] & G[1]) | (P[2] & P[1] & G[0]) | (P[2] & P[1] & P[0] & Cin);
    assign Cout = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1]) | (P[3] & P[2] & P[1] & G[0]) | (P[3] & P[2] & P[1] & P[0] & Cin);

    // 每一位和由 Pi 与对应进位异或得到
    assign F[0] = P[0] ^ Cin;
    assign F[1] = P[1] ^ C1;
    assign F[2] = P[2] ^ C2;
    assign F[3] = P[3] ^ C3;

    // 组合成完整结果，再转换为十进制两位显示
    assign sum  = {Cout, F};
    assign tens = sum / 10;
    assign ones = sum % 10;
endmodule
```

## 五、约束文件整理

本实验中共使用了两份约束文件。

### 1. 基础版约束文件 `lab5.xdc`

该约束文件用于基础要求和提高要求二，对应输出形式为 `F[3:0]` 和 `Cout`。

```tcl
# A input
set_property -dict {PACKAGE_PIN M21 IOSTANDARD LVCMOS33} [get_ports A[3]]   # IO1
set_property -dict {PACKAGE_PIN N20 IOSTANDARD LVCMOS33} [get_ports A[2]]   # IO2
set_property -dict {PACKAGE_PIN N22 IOSTANDARD LVCMOS33} [get_ports A[1]]   # IO3
set_property -dict {PACKAGE_PIN P21 IOSTANDARD LVCMOS33} [get_ports A[0]]   # IO4

# B input
set_property -dict {PACKAGE_PIN T21 IOSTANDARD LVCMOS33} [get_ports B[3]]   # IO6
set_property -dict {PACKAGE_PIN U21 IOSTANDARD LVCMOS33} [get_ports B[2]]   # IO7
set_property -dict {PACKAGE_PIN R21 IOSTANDARD LVCMOS33} [get_ports B[1]]   # IO8
set_property -dict {PACKAGE_PIN R22 IOSTANDARD LVCMOS33} [get_ports B[0]]   # IO9

# Cin input
set_property -dict {PACKAGE_PIN P22 IOSTANDARD LVCMOS33} [get_ports Cin]    # IO5

# F output
set_property -dict {PACKAGE_PIN AB18 IOSTANDARD LVCMOS33} [get_ports F[3]]  # IO17
set_property -dict {PACKAGE_PIN AA20 IOSTANDARD LVCMOS33} [get_ports F[2]]  # IO18
set_property -dict {PACKAGE_PIN AB21 IOSTANDARD LVCMOS33} [get_ports F[1]]  # IO19
set_property -dict {PACKAGE_PIN AA21 IOSTANDARD LVCMOS33} [get_ports F[0]]  # IO20

# Cout output
set_property -dict {PACKAGE_PIN AA18 IOSTANDARD LVCMOS33} [get_ports Cout]  # IO16

set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]
```

### 2. 十进制显示约束文件 `lab5_decimal.xdc`

该约束文件用于提高要求三和提高要求一，对应输出形式为 `tens[3:0]` 和 `ones[3:0]`。

```tcl
## Inputs: A[3:0], B[3:0], Cin

set_property -dict {PACKAGE_PIN M21 IOSTANDARD LVCMOS33} [get_ports A[3]]     # IO1
set_property -dict {PACKAGE_PIN N20 IOSTANDARD LVCMOS33} [get_ports A[2]]     # IO2
set_property -dict {PACKAGE_PIN N22 IOSTANDARD LVCMOS33} [get_ports A[1]]     # IO3
set_property -dict {PACKAGE_PIN P21 IOSTANDARD LVCMOS33} [get_ports A[0]]     # IO4

set_property -dict {PACKAGE_PIN T21 IOSTANDARD LVCMOS33} [get_ports B[3]]     # IO6
set_property -dict {PACKAGE_PIN U21 IOSTANDARD LVCMOS33} [get_ports B[2]]     # IO7
set_property -dict {PACKAGE_PIN R21 IOSTANDARD LVCMOS33} [get_ports B[1]]     # IO8
set_property -dict {PACKAGE_PIN R22 IOSTANDARD LVCMOS33} [get_ports B[0]]     # IO9

set_property -dict {PACKAGE_PIN P22 IOSTANDARD LVCMOS33} [get_ports Cin]      # IO5

## ones digit
set_property -dict {PACKAGE_PIN P20 IOSTANDARD LVCMOS33} [get_ports ones[0]]  # IO10
set_property -dict {PACKAGE_PIN W21 IOSTANDARD LVCMOS33} [get_ports ones[1]]  # IO11
set_property -dict {PACKAGE_PIN W22 IOSTANDARD LVCMOS33} [get_ports ones[2]]  # IO12
set_property -dict {PACKAGE_PIN Y22 IOSTANDARD LVCMOS33} [get_ports ones[3]]  # IO13

## tens digit
set_property -dict {PACKAGE_PIN Y21 IOSTANDARD LVCMOS33} [get_ports tens[0]]  # IO14
set_property -dict {PACKAGE_PIN AB22 IOSTANDARD LVCMOS33} [get_ports tens[1]] # IO15
set_property -dict {PACKAGE_PIN AA18 IOSTANDARD LVCMOS33} [get_ports tens[2]] # IO16
set_property -dict {PACKAGE_PIN AB18 IOSTANDARD LVCMOS33} [get_ports tens[3]] # IO17

set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]
```

## 六、软件仿真结果

在 Vivado 中对基础版四位全加器进行了功能仿真。仿真波形中共给出了四组输入输出，其中第一组为全零输入，后面三组分别对应 `3 + 5 + 0`、`15 + 1 + 0` 和 `10 + 6 + 1` 三组测试。

从仿真图中可以直接读出：

1. `A=0000, B=0000, Cin=0` 时，输出 `F=0000, Cout=0`
2. `A=0011, B=0101, Cin=0` 时，输出 `F=1000, Cout=0`，即 `3 + 5 + 0 = 8`
3. `A=1111, B=0001, Cin=0` 时，输出 `F=0000, Cout=1`，即 `15 + 1 + 0 = 16`
4. `A=1010, B=0110, Cin=1` 时，输出 `F=0001, Cout=1`，即 `10 + 6 + 1 = 17`

仿真结果与理论值完全一致，说明基础版四位全加器设计正确，也为后续提高要求的实现提供了可靠基础。

软件仿真截图如下：

![](../assets/images/20260508134349332.png)说明：从仿真波形可以看到，四组输入依次为 `0000 + 0000 + 0`、`0011 + 0101 + 0`、`1111 + 0001 + 0` 和 `1010 + 0110 + 1`，对应输出分别为 `0`、`8`、`16` 和 `17`。

## 七、硬件测试结果及与仿真的比较

完成综合、实现和比特流生成后，将设计下载到 FPGA 实验板中，并连接开关模块、时钟模块以及带译码七段数码管模块进行硬件验证。

本次上板测试采用了三组典型输入：

1. `3 + 5 + 0`，数码管显示 `8`
2. `15 + 1 + 0`，数码管显示 `16`
3. `10 + 6 + 1`，数码管显示 `17`

这说明实验电路已经能够正确完成十进制显示功能。其中：

- `3 + 5 + 0 = 8`
- `15 + 1 + 0 = 16`
- `10 + 6 + 1 = 17`

这些硬件结果与软件仿真中得到的加法规律是一致的，说明基础要求、提高要求二、提高要求三以及在其基础上实现的超前进位版本均能够正确工作。

硬件测试照片如下：

![硬件测试结果3](../assets/images/622057d10db8b76cefec1aed7a6a8e76.jpg)

## 八、调试中遇到的问题及解决方法

1. 一开始对十进制显示的理解不够清楚，曾经疑惑在采用十进制显示后是否还需要单独保留 `Cout` 输出。后续分析后明确：十进制显示时应先构造完整结果 `{Cout, F}`，再转换为十位和个位，因此不需要把 `Cout` 再作为一个单独显示信号输出。

2. 一开始不清楚带译码七段数码管的输入方式，曾误以为可以直接将 `F[3:0]` 接入数码管。后来认识到，`F[3:0]` 只表示低四位，而完整结果范围是 `0 ~ 31`，因此必须先拆分为十位和个位，再分别输入两个带译码七段数码管。

3. 初始阶段对超前进位逻辑理解不够清晰，不明白其与普通逐次进位加法器的区别。通过引入进位传递信号 `P` 和进位生成信号 `G`，并将各级进位展开成组合逻辑表达式后，理解了超前进位的本质是减少进位逐级传播带来的延时。

4. 在 Vivado 使用过程中，需要区分 `Design Sources`、`Simulation Sources` 和 `Constraints` 的作用。设计文件用于实现硬件逻辑，仿真文件用于功能验证，约束文件用于端口与 FPGA 外部引脚的绑定。

## 九、实验总结

通过本次实验，我系统掌握了四位全加器的设计、功能仿真、综合实现和硬件下载验证流程。

基础要求部分使我理解了结构化设计和模块复用的思想；提高要求二让我体会到使用 HDL 自带加法运算可以简化代码；提高要求三让我进一步理解了十进制显示的实现方法，认识到不能直接使用 `F[3:0]` 驱动数码管，而必须先对完整结果进行十位和个位拆分；提高要求一则让我理解了超前进位加法器通过 `P`、`G` 信号提前计算进位的原理。

本次实验不仅加深了我对加法器逻辑原理的理解，也让我更加熟悉 Vivado 中仿真、约束和 FPGA 上板调试的完整流程。
