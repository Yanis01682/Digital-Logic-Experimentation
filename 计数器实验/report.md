# 数字逻辑实验 6 实验报告

## 一、实验目的

本实验实现一个两位十进制计数器，并在提高要求中将其改为秒表。秒表使用时钟模块提供的 1MHz 时钟作为输入，通过分频得到约 1Hz 的计数节拍，使显示结果每秒加 1。同时使用开关模块上的拨动开关作为使能信号 `EN`，实现秒表的启动和暂停控制。

## 二、实验功能说明

本设计包含两个主要模块：`Counter` 和 `Decoder`。

`Counter` 是顶层模块，负责接收时钟、复位和启动/暂停信号，并维护两位十进制计数值。其中 `cnt_H` 表示十位，范围为 0 到 5；`cnt_L` 表示个位，范围为 0 到 9。计数顺序为：

```text
00 -> 01 -> 02 -> ... -> 59 -> 00
```

`Decoder` 模块负责将 4 位二进制数字译码成七段数码管的显示信号。设计中使用两个 `Decoder` 实例，分别控制十位数码管 `High` 和个位数码管 `Low`。

控制关系如下：

```text
RST = 0：异步复位，显示 00
RST = 1 且 EN = 1：秒表运行
RST = 1 且 EN = 0：秒表暂停，保持当前显示
```

## 三、设计代码

### 1. Counter.sv

```verilog
module Counter (
    input wire CLK,              // 1MHz 时钟输入
    input wire RST,              // 低电平有效复位信号
    input wire EN,               // 启动/暂停控制信号
    output reg [6:0] High,       // 十位数码管七段输出
    output reg [6:0] Low         // 个位数码管七段输出
);

    reg [3:0] cnt_H;             // 十位计数，范围 0~5
    reg [3:0] cnt_L;             // 个位计数，范围 0~9
    reg [19:0] div_cnt;          // 1MHz 分频计数器

    always_ff @(posedge CLK or negedge RST) begin
        if(!RST) begin
            cnt_H <= 0;
            cnt_L <= 0;
            div_cnt <= 0;
        end else begin
            if(EN) begin
                if(div_cnt == 20'd999999) begin
                    div_cnt <= 0;

                    if(cnt_L == 9) begin
                        if(cnt_H == 5) begin
                            cnt_H <= 0;
                            cnt_L <= 0;
                        end else begin
                            cnt_H <= cnt_H + 1;
                            cnt_L <= 0;
                        end
                    end else begin
                        cnt_L <= cnt_L + 1;
                    end
                end else begin
                    div_cnt <= div_cnt + 1;
                end
            end
        end
    end

    Decoder u1 (
        .d(cnt_H),
        .seg(High)
    );

    Decoder u2 (
        .d(cnt_L),
        .seg(Low)
    );

endmodule
```

该模块中 `div_cnt` 从 0 计数到 999999，共经过 1000000 个时钟周期。由于输入时钟频率为 1MHz，因此每计满一次约为 1 秒。计满后 `cnt_L` 加 1，若个位为 9 则向十位进位；当计数为 59 时，下一次计数回到 00。

### 2. Decoder.sv

```verilog
module Decoder (
    input wire [3:0] d,          // 输入的十进制数字编码
    output reg [6:0] seg         // 七段数码管输出，seg[6:0] 对应 A~G
);
    always_comb begin
        case (d)
            4'd0: seg = 7'b1111110;
            4'd1: seg = 7'b0110000;
            4'd2: seg = 7'b1101101;
            4'd3: seg = 7'b1111001;
            4'd4: seg = 7'b0110011;
            4'd5: seg = 7'b1011011;
            4'd6: seg = 7'b1011111;
            4'd7: seg = 7'b1110000;
            4'd8: seg = 7'b1111111;
            4'd9: seg = 7'b1111011;
            default: seg = 7'b0000000;
        endcase
    end
endmodule
```

本实验中的七段码按 `seg[6:0] = A B C D E F G` 的顺序连接。例如数字 0 显示时 A、B、C、D、E、F 亮，G 灭，因此输出为 `7'b1111110`。

## 四、管脚约束与连线说明

主要管脚连接如下：

```text
CLK  -> J19，连接时钟模块 1M 输出
RST  -> K18，连接复位输入
EN   -> AA21，连接拨动开关输出

High[6:0] -> 十位数码管 A~G
Low[6:0]  -> 个位数码管 A~G
```

数码管连接顺序为：

```text
High[6] -> A    Low[6] -> A
High[5] -> B    Low[5] -> B
High[4] -> C    Low[4] -> C
High[3] -> D    Low[3] -> D
High[2] -> E    Low[2] -> E
High[1] -> F    Low[1] -> F
High[0] -> G    Low[0] -> G
```

## 五、软件仿真

### 1. 仿真方法

正式设计中 `div_cnt` 为 20 位，计数上限为 `20'd999999`，用于把 1MHz 时钟分频为 1Hz。若在仿真中直接使用该分频值，需要等待大量时钟周期才能看到显示变化，不便于观察。

因此仿真中使用结构相同的 `Counter_sim` 模块，将分频计数器缩短为 4 位，并将计数上限改为 `4'd9`。这样每 10 个时钟周期计数值加 1，可以快速观察复位、启动、暂停和继续计数功能。

### 2. 仿真代码

```verilog
`timescale 1ns / 1ps

module Counter_sim (
    input wire CLK,
    input wire RST,
    input wire EN,
    output reg [6:0] High,
    output reg [6:0] Low
);

    reg [3:0] cnt_H;
    reg [3:0] cnt_L;
    reg [3:0] div_cnt;

    always_ff @(posedge CLK or negedge RST) begin
        if(!RST) begin
            cnt_H <= 0;
            cnt_L <= 0;
            div_cnt <= 0;
        end else begin
            if(EN) begin
                if(div_cnt == 4'd9) begin
                    div_cnt <= 0;

                    if(cnt_L == 9) begin
                        if(cnt_H == 5) begin
                            cnt_H <= 0;
                            cnt_L <= 0;
                        end else begin
                            cnt_H <= cnt_H + 1;
                            cnt_L <= 0;
                        end
                    end else begin
                        cnt_L <= cnt_L + 1;
                    end
                end else begin
                    div_cnt <= div_cnt + 1;
                end
            end
        end
    end

    Decoder u1 (
        .d(cnt_H),
        .seg(High)
    );

    Decoder u2 (
        .d(cnt_L),
        .seg(Low)
    );

endmodule

module Counter_sim_tb;

    reg CLK;
    reg RST;
    reg EN;
    wire [6:0] High;
    wire [6:0] Low;

    Counter_sim uut (
        .CLK(CLK),
        .RST(RST),
        .EN(EN),
        .High(High),
        .Low(Low)
    );

    initial begin
        CLK = 0;
        forever #5 CLK = ~CLK;
    end

    initial begin
        RST = 0;
        EN = 0;

        #30;
        RST = 1;

        #30;
        EN = 1;

        #650;
        EN = 0;

        #200;
        EN = 1;

        #650;
        RST = 0;

        #30;
        RST = 1;

        #250;
        $finish;
    end

endmodule
```

### 3. 仿真波形

![image-20260515140232466](../assets/images/image-20260515140232466.png)

仿真波形中，`CLK` 为周期时钟信号。开始时 `RST=0`，计数器处于复位状态，`cnt_H=0`、`cnt_L=0`。随后 `RST` 变为 1，计数器退出复位。当 `EN=1` 时，`cnt_L` 依次变化为 0、1、2、3、4、5、6、7，说明计数功能正常。

在中间一段时间内，`EN` 被置为 0，此时 `cnt_L` 保持为 6，`div_cnt` 也保持不变，说明暂停功能正常。之后 `EN` 再次置为 1，计数器继续从暂停时的数值开始计数，`cnt_L` 由 6 变为 7。仿真结果表明，复位、启动、暂停和继续计数功能均符合设计要求。

`High` 和 `Low` 显示的是七段数码管编码。例如：

```text
数字 0 -> 7'b1111110 -> 十六进制 7e
数字 1 -> 7'b0110000 -> 十六进制 30
数字 2 -> 7'b1101101 -> 十六进制 6d
```

因此波形中的 `Low` 由 `7e`、`30`、`6d`、`79` 等依次变化，对应个位数码管显示 0、1、2、3 等数字。

## 六、功能测试结果

下载 bitstream 后，将时钟模块的 1M 输出连接到 `CLK`，拨动开关连接到 `EN`，复位信号连接到 `RST`。测试过程如下：

1. 令 `RST=0`，数码管显示 `00`。
2. 令 `RST=1`，退出复位。
3. 将 `EN` 拨到 1，秒表开始运行，数码管按约 1 秒一次的速度递增。
4. 将 `EN` 拨到 0，数码管保持当前显示不变，秒表暂停。
5. 再次将 `EN` 拨到 1，秒表从暂停时的数值继续计数。
6. 当计数到 `59` 后，下一次计数回到 `00`。

实际测试现象与仿真结果一致。仿真中为了便于观察，将分频上限缩短为 `4'd9`；实际硬件中使用 `20'd999999`，因此显示变化速度为每秒一次。

## 七、调试过程与问题总结

实验过程中主要遇到以下问题：

1. 复位信号极性问题  
   设计中 `RST` 为低电平有效，即 `RST=0` 时复位，`RST=1` 时正常运行。因此若复位输入平时为 0，计数器会一直停留在 `00`。调试时需要保证正常运行时 `RST` 保持为 1。

2. 数码管段线顺序问题  
   本设计中七段码顺序为 `seg[6:0] = A B C D E F G`。因此接线时应将 `High[6]` 接 A，`High[0]` 接 G，`Low` 同理。若接线顺序错误，数码管会出现乱码。

3. 仿真文件与设计文件混淆  
   `Counter.sv` 是上板综合使用的设计文件，应放在 Design Sources 中；`Counter_sim_tb.sv` 是仿真测试文件，应放在 Simulation Sources 中。带 `_tb` 的模块只用于仿真，不能作为生成 bitstream 的顶层模块。

4. 顶层模块设置问题  
   生成 bitstream 时顶层模块应设置为 `Counter`。若误将 `Decoder` 设置为顶层，Vivado 会提示约束文件中的 `CLK`、`RST`、`High`、`Low`、`EN` 等端口无法匹配，因为 `Decoder` 模块本身没有这些端口。

## 八、实验结论

本实验完成了两位十进制秒表的设计。通过 1MHz 时钟分频，秒表能够按 1 秒一次的速度从 `00` 计数到 `59`，随后回到 `00`。通过拨动开关输入 `EN`，实现了启动和暂停功能；通过低电平有效的 `RST`，实现了异步复位功能。

软件仿真和硬件测试均表明，本设计能够正确完成实验基础要求和提高要求。
