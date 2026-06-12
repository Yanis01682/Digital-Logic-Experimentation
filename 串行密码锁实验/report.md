# 数字逻辑实验 7 实验报告

xxx 计00  2000000000

## 一、实验目的

1. 进一步掌握 SystemVerilog 状态机的设计方法。
2. 学习使用 FPGA 实现带有设置、验证、报警等功能的密码锁电路。
3. 熟悉低有效复位、手动时钟输入、功能仿真与上板调试的完整流程。

---

## 二、实验内容

本实验设计一个基于 FPGA 的 4 位十六进制密码锁，完成以下功能：

1. 使用 `Mode=1` 进入设置模式，依次输入 4 个 4 bit 数据设置用户密码。
2. 使用 `Mode=0` 进入验证模式，依次输入 4 个 4 bit 数据进行密码验证。
3. 若输入密码正确，则点亮 `Unlock`；若错误，则点亮 `Err`。
4. `RST` 为低有效复位信号，复位当前输入流程。

在基础要求完成后，实现了以下提高要求：

1. 增加管理员密码 `FFFF`，管理员密码也可开锁。
2. 增加报警功能：连续输错三次后点亮 `warning`，报警状态下普通密码失效，仅管理员密码可开锁并解除报警。

---

## 三、功能设计说明

### 3.1 顶层接口

本实验顶层模块 `Lock` 的接口如下：

```systemverilog
module Lock(
    input  logic       CLK,
    input  logic       RST,
    input  logic [3:0] Code,
    input  logic       Mode,
    output logic       Unlock,
    output logic       Err,
    output logic       warning
);
```

各信号功能如下：

- `CLK`：手动时钟输入，每来一个上升沿输入一位密码
- `RST`：低有效复位，复位当前输入流程
- `Code[3:0]`：当前输入的 1 位十六进制数
- `Mode`：模式控制，`1` 表示设置密码，`0` 表示验证密码
- `Unlock`：开锁指示灯
- `Err`：输错指示灯
- `warning`：报警指示灯

### 3.2 状态机设计

本设计采用 5 个状态构成有限状态机：

```text
S0 -> S1 -> S2 -> S3 -> S4
```

其中：

- `S0`：输入第 1 位
- `S1`：输入第 2 位
- `S2`：输入第 3 位
- `S3`：输入第 4 位
- `S4`：结果状态，进行密码比较并给出输出

状态机在 `S4` 保持不变，便于观察输出结果；若要重新开始一轮输入，需要再次拉低 `RST` 进行复位。

### 3.3 密码存储方式

输入密码按从高位到低位的顺序存入寄存器，即：

```text
第1次输入 -> [15:12]
第2次输入 -> [11:8]
第3次输入 -> [7:4]
第4次输入 -> [3:0]
```

因此若依次输入 `1 2 3 4`，最终保存为：

```text
16'h1234
```

该顺序更符合通常的书写习惯，也便于理解与验证。

### 3.4 默认密码与管理员密码

为了避免“未设置密码时比较对象不确定”的问题，本设计给用户密码设置默认值：

```systemverilog
logic [15:0] password = 16'h0000;
```

因此系统上电后，如果尚未进行设置，则默认用户密码为 `0000`。

同时设置管理员密码：

```systemverilog
parameter ADMIN_PASSWORD = 16'hFFFF;
```

管理员密码 `FFFF` 可在正常状态下直接开锁，也可在报警状态下解除报警并开锁。

### 3.5 报警逻辑

本设计使用 2 位计数器 `cnt` 记录失败次数：

- 每次密码验证失败，`cnt` 加 1
- 当 `cnt` 累计到 3 次失败时，置 `warning=1`
- 报警后普通用户密码失效
- 只有输入管理员密码 `FFFF`，才会清零 `cnt` 并熄灭 `warning`

复位信号 `RST` 只清除当前输入流程，不清除 `warning`、`cnt` 和 `password`，因此报警不会被普通复位绕过。

---

## 四、设计代码

### 4.1 Lock.sv（带注释代码）

```systemverilog
module Lock(
    input  logic       CLK,
    input  logic       RST,
    input  logic [3:0] Code,
    input  logic       Mode,   // 1:set password, 0:verify password
    output logic       Unlock,
    output logic       Err,
    output logic       warning = 1'b0
);

    logic [15:0] token;              // 当前输入的4位密码缓存
    logic [15:0] password = 16'h0000;// 用户密码，默认值为0000
    logic [1:0] cnt = 2'b00;         // 输错次数计数器，记录0~3次

    parameter S0 = 3'd0,
              S1 = 3'd1,
              S2 = 3'd2,
              S3 = 3'd3,
              S4 = 3'd4;
    parameter ADMIN_PASSWORD = 16'hFFFF; // 管理员密码

    logic [2:0] state;               // 状态机当前状态

    // 主时序逻辑：
    // 1. RST为低有效复位，复位时回到S0，并清除本轮输入与输出结果
    // 2. CLK上升沿推动状态机前进，每次输入1位密码
    always_ff @(posedge CLK or negedge RST) begin
        if (!RST) begin
            state  <= S0;         // 回到初始状态
            token  <= 16'h0000;   // 清空当前输入缓存
            Unlock <= 1'b0;       // 熄灭开锁灯
            Err    <= 1'b0;       // 熄灭错误灯
            // 注意：cnt、warning、password在复位时保持不变
            // 这样普通复位不能绕过报警状态
        end
        else begin
            case (state)
                S0: begin
                    Unlock <= 1'b0;   // 开始新一轮时清除结果灯
                    Err    <= 1'b0;
                    token  <= 16'h0000; // 开始新一轮验证前清空token

                    if (Mode)
                        password[15:12] <= Code; // 设置模式：写入密码最高位
                    else
                        token[15:12] <= Code;    // 验证模式：写入输入最高位

                    state <= S1;
                end

                S1: begin
                    if (Mode)
                        password[11:8] <= Code;  // 写入第2位
                    else
                        token[11:8] <= Code;

                    state <= S2;
                end

                S2: begin
                    if (Mode)
                        password[7:4] <= Code;   // 写入第3位
                    else
                        token[7:4] <= Code;

                    state <= S3;
                end

                S3: begin
                    if (Mode)
                        password[3:0] <= Code;   // 写入最低位
                    else
                        token[3:0] <= Code;

                    state <= S4;                 // 四位输入完成，进入结果态
                end

                S4: begin
                    if (Mode) begin
                        Unlock <= 1'b1;          // 设置模式下亮灯表示设置成功
                        Err    <= 1'b0;
                    end
                    else if (!warning && (token == password || token == ADMIN_PASSWORD)) begin
                        cnt    <= 2'b00;         // 正常状态下密码正确，清除错误计数
                        Unlock <= 1'b1;          // 开锁成功
                        Err    <= 1'b0;
                    end
                    else if (warning && (token == ADMIN_PASSWORD)) begin
                        cnt     <= 2'b00;        // 报警状态下管理员密码正确
                        warning <= 1'b0;         // 清除报警
                        Unlock  <= 1'b1;         // 允许开锁
                        Err     <= 1'b0;
                    end
                    else begin
                        Unlock <= 1'b0;          // 密码错误
                        Err    <= 1'b1;          // 点亮错误灯

                        if (cnt == 2'd2) begin
                            cnt     <= 2'd3;     // 第三次失败后计数饱和
                            warning <= 1'b1;     // 点亮报警灯
                        end
                        else begin
                            cnt <= cnt + 1'b1;   // 前两次失败仅累加计数
                        end
                    end

                    state <= S4;                 // 保持在结果态，直到再次复位
                end

                default: begin
                    state <= S0;
                end
            endcase
        end
    end

endmodule
```

### 4.2 电路工作原理说明

该密码锁电路本质上是一个时序状态机。每按下一次时钟，状态机前进一步，并接收当前 `Code[3:0]` 的值。前四个状态 `S0~S3` 负责依次采集四位十六进制密码；当进入 `S4` 后，电路根据当前模式进行处理：

1. 若 `Mode=1`，则说明当前操作是设置密码，四位数据已经写入 `password`，因此点亮 `Unlock` 作为“设置完成”提示。
2. 若 `Mode=0` 且当前未报警，则输入密码 `token` 只要与用户密码 `password` 或管理员密码 `FFFF` 相同，即可开锁。
3. 若已进入报警状态，则普通密码失效，只有管理员密码 `FFFF` 才能解除报警并开锁。
4. 若密码输入错误，则点亮 `Err`，并将错误计数器 `cnt` 加 1；当连续三次出错后，点亮 `warning` 进入锁定状态。

由于状态机在 `S4` 会停住，因此结果会一直保持，便于在开发板上直接观察灯的状态；若要重新开始下一轮输入，需要将 `RST` 拉低一次，将状态机重新置回 `S0`。

---

## 五、管脚约束与硬件连接

本实验使用的主要约束如下：

```xdc
set_property -dict {PACKAGE_PIN J19 IOSTANDARD LVCMOS33} [get_ports CLK];
set_property -dict {PACKAGE_PIN K18 IOSTANDARD LVCMOS33} [get_ports RST];

set_property -dict {PACKAGE_PIN M21 IOSTANDARD LVCMOS33} [get_ports Code[3]];
set_property -dict {PACKAGE_PIN N20 IOSTANDARD LVCMOS33} [get_ports Code[2]];
set_property -dict {PACKAGE_PIN N22 IOSTANDARD LVCMOS33} [get_ports Code[1]];
set_property -dict {PACKAGE_PIN P21 IOSTANDARD LVCMOS33} [get_ports Code[0]];

set_property -dict {PACKAGE_PIN P22 IOSTANDARD LVCMOS33} [get_ports Mode];
set_property -dict {PACKAGE_PIN T21 IOSTANDARD LVCMOS33} [get_ports Unlock];
set_property -dict {PACKAGE_PIN U21 IOSTANDARD LVCMOS33} [get_ports Err];
set_property -dict {PACKAGE_PIN R21 IOSTANDARD LVCMOS33} [get_ports warning];
```

硬件连接关系如下：

```text
CLK      -> 时钟模块输出
RST      -> IO0
Code[3]  -> IO1
Code[2]  -> IO2
Code[1]  -> IO3
Code[0]  -> IO4
Mode     -> IO5
Unlock   -> IO6
Err      -> IO7
warning  -> IO8
```

其中 `warning` 报警灯接在 IO8。

---

## 六、软件仿真

### 6.1 仿真思路

仿真文件采用手动打拍方式输入密码。每次先设置 `Code`，再给一个 `CLK` 上升沿，从而模拟实验板上“先拨码、再按一次时钟”的操作流程。

仿真中依次验证了以下场景：

1. 设置用户密码 `1234`
2. 验证用户密码 `1234` 成功
3. 验证管理员密码 `FFFF` 成功
4. 连续三次输入错误密码 `2234`
5. 报警后再次输入普通密码 `1234`，应失败
6. 报警后输入管理员密码 `FFFF`，应成功并解除报警
7. 解除报警后再次输入普通密码 `1234`，应恢复成功

### 6.2 仿真代码

```systemverilog
`timescale 1ns / 1ps

module Lock_tb;

    logic CLK;
    logic RST;
    logic [3:0] Code;
    logic Mode;
    logic Unlock;
    logic Err;
    logic warning;

    Lock dut (
        .CLK(CLK),
        .RST(RST),
        .Code(Code),
        .Mode(Mode),
        .Unlock(Unlock),
        .Err(Err),
        .warning(warning)
    );

    task input_code(input [3:0] a, input [3:0] b, input [3:0] c, input [3:0] d);
    begin
        Code = a; #5 CLK = 1; #5 CLK = 0;
        Code = b; #5 CLK = 1; #5 CLK = 0;
        Code = c; #5 CLK = 1; #5 CLK = 0;
        Code = d; #5 CLK = 1; #5 CLK = 0;
        #5 CLK = 1; #5 CLK = 0;
    end
    endtask

    initial begin
        CLK  = 0;
        RST  = 1;
        Code = 4'h0;
        Mode = 0;

        #5 RST = 0;
        #5 RST = 1;

        Mode = 1;
        input_code(4'h1, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h1, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'hF, 4'hF, 4'hF, 4'hF);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h2, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h2, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h2, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h1, 4'h2, 4'h3, 4'h4);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'hF, 4'hF, 4'hF, 4'hF);

        #5 RST = 0;
        #5 RST = 1;
        Mode = 0;
        input_code(4'h1, 4'h2, 4'h3, 4'h4);

        #20;
        $finish;
    end

endmodule
```

### 6.3 仿真波形

![lab7 仿真波形](../assets/images/lab7_simulation.png)

从仿真波形中可以观察到：

1. 第一段在 `Mode=1` 时成功设置密码 `1234`，`Unlock` 亮起，表示设置完成。
2. 第二段在 `Mode=0` 时输入 `1234`，`Unlock=1`、`Err=0`，说明普通密码验证成功。
3. 第三段输入管理员密码 `FFFF`，同样能够开锁。
4. 随后三次输入错误密码后，`Err` 依次拉高，`warning` 在第三次失败后被置为 1。
5. 报警期间再次输入普通密码时，仍然失败，说明锁定功能生效。
6. 输入管理员密码 `FFFF` 后，`Unlock` 拉高且 `warning` 熄灭，说明管理员密码能够解除报警。
7. 报警解除后，普通密码 `1234` 再次恢复可用。

---

## 七、硬件测试结果

在 Vivado 中生成 bitstream 并下载到实验板后，按如下步骤进行了硬件测试：

1. 拉低 `RST` 复位，随后恢复为高电平。
2. 将 `Mode` 置为 1，依次输入 `1 2 3 4`，成功完成密码设置。
3. 将 `Mode` 置为 0，输入 `1 2 3 4`，`Unlock` 灯点亮。
4. 输入 `FFFF`，管理员密码可直接开锁。
5. 连续三次输入错误密码后，`warning` 报警灯点亮。
6. 报警状态下再次输入普通密码，无法开锁。
7. 输入管理员密码 `FFFF` 后，报警解除，普通密码恢复可用。

实际硬件现象与仿真结果一致：普通密码、管理员密码、三次失败报警、报警解除等行为与仿真波形完全对应，基础要求和前两项提高要求均已完成。

---

## 八、调试过程与问题总结

本实验在调试过程中主要遇到以下问题：

### 1. 复位极性问题

最初对 `RST` 的极性理解不够清楚。实验文档中要求 `RST` 为低有效，因此最终采用：

```systemverilog
always_ff @(posedge CLK or negedge RST)
```

并在复位分支中使用：

```systemverilog
if (!RST)
```

因此正常运行时 `RST` 必须保持为 1，仅在需要复位时短暂拉低。

### 2. 密码位序问题

起初曾出现输入 `1234` 实际保存成 `16'h4321` 的问题。最终将输入顺序改为：

```text
1 -> [15:12]
2 -> [11:8]
3 -> [7:4]
4 -> [3:0]
```

从而使输入 `1234` 能正确表示为 `16'h1234`。

### 3. `warning` 信号多重驱动问题

在中途实现报警功能时，曾尝试使用额外初始化写法，导致 `warning` 在仿真中出现过程驱动冲突。最后改为只在一个 `always_ff` 块中统一更新 `warning`，并通过声明初值：

```systemverilog
output logic warning = 1'b0;
```

避免了仿真错误。

### 4. 默认密码问题

若未设置密码就直接进入验证模式，`password` 若没有初值会导致比较对象不确定。最终将默认用户密码设置为：

```systemverilog
16'h0000
```

从而保证系统上电后即具有确定行为。

### 5. 报警状态是否应被复位清除

在提高要求实现过程中，需要注意 `RST` 只应清除当前输入流程，而不应清除 `warning` 和失败计数 `cnt`，否则普通复位即可绕过报警逻辑。最终实现中只有管理员密码才能解除报警。

---

## 九、实验结论

本实验完成了一个基于 FPGA 的 4 位十六进制密码锁设计。通过有限状态机实现了密码设置、密码验证和结果输出等基础功能，并在此基础上进一步实现了管理员密码和三次失败报警机制。

软件仿真与硬件测试结果均表明：

1. 普通密码设置与验证功能正确；
2. 管理员密码 `FFFF` 可以开锁；
3. 连续三次错误输入后，系统能够进入报警锁定状态；
4. 报警状态下普通密码失效，管理员密码可解除报警并恢复系统正常使用。

因此，本实验达到了基础要求，并完成了前两项提高要求。
