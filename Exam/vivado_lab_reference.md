# Vivado Lab Reference



assign 左边 -> wire
always 里面赋值 -> reg/logic
推荐统一用 logic，但同一个信号只能在一个地方赋值。(要么 assign要么 always_ff要么always_comb)

always_ff：放有记忆、随时钟变化的东西
- 计数器 
- 当前状态 state/display
- 上一拍按键 last_key
- 当前输出/显示数据 data/out
- 保存的历史值 saved
- 状态寄存器或普通数据寄存器

always_comb：当前输入决定当前输出的东西
- 选择显示哪个数据
- 统计 1 的个数
- 比较大小
- 数码管显示 0/1/数字
- LED 输出映射

统一用logic类型，但是注意ff里更新寄存器类型，comb里面只更新输出的和有关的变量

```python
set_property -dict {PACKAGE_PIN J19 IOSTANDARD LVCMOS33} [get_ports ];#外部输⼊时钟CLK
set_property -dict {PACKAGE_PIN K18 IOSTANDARD LVCMOS33} [get_ports ];#外部复位输⼊IO0

set_property -dict {PACKAGE_PIN M21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN N20 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN N22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN P21 IOSTANDARD LVCMOS33} [get_ports ];#

set_property -dict {PACKAGE_PIN P22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN T21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN U21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN R21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN R22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN P20 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN W21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN W22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN Y22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN Y21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AB22 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AA18 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AB18 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AA20 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AB21 IOSTANDARD LVCMOS33} [get_ports ];#
set_property -dict {PACKAGE_PIN AA21 IOSTANDARD LVCMOS33} [get_ports ];#

set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]
```


## SV 文件骨架模板

### 1. 最基础模块骨架

> reset一定要放在最前面！！

```systemverilog
module top_module(
    input  logic clk,
    input  logic reset,
    input  logic in1,
    input  logic in2,
    output logic out1,
    output logic [3:0] out_bus
);

    logic reg1;
    logic [3:0] reg_bus;

    always_ff @(posedge clk or posedge reset) begin
        if (reset) begin
            reg1 <= 1'b0;
            reg_bus <= 4'd0;
        end else begin
            reg1 <= in1;
            reg_bus <= reg_bus + 1'b1;
        end
    end

    always_comb begin
        out1 = reg1 & in2;
        out_bus = reg_bus;
    end

endmodule
```

### 2. 纯组合逻辑骨架

```systemverilog
module comb_example(
    input  logic [3:0] a,
    input  logic [3:0] b,
    input  logic sel,
    output logic [3:0] y
);

    always_comb begin
        y = 4'd0; // 先给默认值，避免锁存器

        if (sel) begin
            y = a;
        end else begin
            y = b;
        end
    end

endmodule
```

### 3. 时序逻辑骨架

```systemverilog
module seq_example(
    input  logic clk,
    input  logic reset,
    input  logic en,
    input  logic [3:0] d,
    output logic [3:0] q
);

always_ff @(posedge clk or posedge reset) begin
    if (reset) begin
        q <= 4'd0;
    end else begin
        if (en) begin
            q <= d;
        end
    end
end

endmodule
```

### 4. 计数器骨架

```systemverilog
module counter_example(
    input  logic clk,
    input  logic reset,
    input  logic en,
    output logic [3:0] cnt
);

always_ff @(posedge clk or posedge reset) begin
    if (reset) begin
        cnt <= 4'd0;
    end else begin
        if (en) begin
            if (cnt == 4'd9) begin
                cnt <= 4'd0;
            end else begin
                cnt <= cnt + 1'b1;
            end
        end
    end
end

endmodule
```

### 5. 分频产生 tick 骨架

```systemverilog
logic [20:0] div_cnt;//1MHz用19:0,2MHz用20:0
logic tick;

always_ff @(posedge clk or posedge reset) begin
    if (reset) begin
        div_cnt <= 21'd0;
        tick <= 1'b0;
    end else begin
        if (div_cnt == 21'd1999999) begin
            div_cnt <= 21'd0;
            tick <= 1'b1;      // tick 只保持一个 clk 周期
        end else begin
            div_cnt <= div_cnt + 1'b1;
            tick <= 1'b0;
        end
    end
end
```

### 6. 按键边沿检测骨架

按键不要直接当时钟用。始终在 `clk` 里面采样按键。

```systemverilog
logic last_key;
logic key_rise;
logic key_fall;

assign key_rise = (last_key == 1'b0 && key == 1'b1);
assign key_fall = (last_key == 1'b1 && key == 1'b0);

always_ff @(posedge clk or posedge reset) begin
    if (reset) begin
        last_key <= key;
    end else begin
        last_key <= key;

        if (key_rise) begin
            // 检测到 0 -> 1
        end

        if (key_fall) begin
            // 检测到 1 -> 0
        end
    end
end
```

### 7. 状态机骨架

适合“按一次进入下一步”“不同模式执行不同功能”的题。

```systemverilog
logic [1:0] state;

always_ff @(posedge clk or posedge reset) begin
    if (reset) begin
        state <= 2'd0;
    end else begin
        if (key_fall) begin
            state <= (state == 2'd3) ? 2'd3 : state + 1'b1;
            // 如果题目要求循环，可以改成：
            // state <= state + 1'b1;
        end
    end
end

always_comb begin
    // 先给所有输出默认值
    out1 = 1'b0;
    out_bus = 4'd0;

    case (state)
        2'd0: begin
            // 状态 0
        end

        2'd1: begin
            // 状态 1
        end

        2'd2: begin
            // 状态 2
        end

        2'd3: begin
            // 状态 3
        end

        default: begin
            // 默认兜底
        end
    endcase
end
```

### 8. 选择输出骨架

```systemverilog
always_comb begin
    y = 4'd0;

    if (sel == 1'b0) begin
        y = a;
    end else begin
        y = b;
    end
end
```

或者：

```systemverilog
always_comb begin
    case (sel)
        2'd0: y = a;
        2'd1: y = b;
        2'd2: y = c;
        2'd3: y = d;
        default: y = 4'd0;
    endcase
end
```

### 9. 七段数码管译码骨架

如果是不带译码器的七段数码管，可以用这个：

```systemverilog
module Decoder(
    input  logic [3:0] d,
    output logic [6:0] seg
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

如果是带译码器的数码管，直接输出 4 位数值即可：

```systemverilog
assign seg_data = 4'd0; // 显示 0
assign seg_data = 4'd1; // 显示 1
```

### 10. 常用小片段

统计 8 位中 1 的个数：

```systemverilog
logic [7:0] data;
logic [3:0] cnt_one;

always_comb begin
    cnt_one = {3'b000, data[0]} + {3'b000, data[1]} +
              {3'b000, data[2]} + {3'b000, data[3]} +
              {3'b000, data[4]} + {3'b000, data[5]} +
              {3'b000, data[6]} + {3'b000, data[7]};
end
```

锁存当前值：

```systemverilog
if (key_fall) begin
    saved <= current_value;
end
```

使能更新：

```systemverilog
if (en) begin
    q <= d;
end
```

暂停保持：

```systemverilog
if (!pause) begin
    q <= next_q;
end
```

### 11. 考试可复制总骨架

```systemverilog
module exam_top(
    input  logic clk,
    input  logic reset,
    input  logic key,
    input  logic mode,
    input  logic [3:0] sw,
    output logic [7:0] leds,
    output logic [3:0] seg_data,
    output logic led_flag
);

    logic [20:0] cnt;
    logic tick;

    logic last_key;
    logic key_rise;
    logic key_fall;

    logic [1:0] state;
    logic [7:0] data;
    logic [7:0] saved;

    assign key_rise = (last_key == 1'b0 && key == 1'b1);
    assign key_fall = (last_key == 1'b1 && key == 1'b0);

    always_ff @(posedge clk or posedge reset) begin
        if (reset) begin
            cnt <= 21'd0;
            tick <= 1'b0;
            last_key <= key;
            state <= 2'd0;
            data <= 8'b0;
            saved <= 8'b0;
        end else begin
            last_key <= key;

            // 分频 tick
            if (cnt == 21'd1999999) begin
                cnt <= 21'd0;
                tick <= 1'b1;
            end else begin
                cnt <= cnt + 1'b1;
                tick <= 1'b0;
            end

            // 按键触发
            if (key_fall) begin
                state <= state + 1'b1;
                saved <= data;
            end

            // 周期更新
            if (tick) begin
                data <= data + 1'b1;
            end
        end
    end

    always_comb begin
        leds = 8'b0;
        seg_data = 4'd0;
        led_flag = 1'b0;

        leds = data;

        case (state)
            2'd0: begin
                // 状态 0 输出
            end

            2'd1: begin
                // 状态 1 输出
            end

            2'd2: begin
                // 状态 2 输出
            end

            2'd3: begin
                // 状态 3 输出
            end

            default: begin
                // 默认输出
            end
        endcase
    end

endmodule
```
