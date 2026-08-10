# 4-Bit Synchronous Up Counter using Verilog

## 📌 Project Overview

This project implements a **4-bit synchronous up counter** using Verilog HDL.

The counter increments its binary value by one on every rising edge of the clock when the enable signal is HIGH.

A 4-bit counter can represent 16 different states:

```text
0000 to 1111
```

Therefore, it counts from:

```text
0 to 15
```

and then rolls over to zero.

---

## 🎯 Objective

The objective of this project is to design and verify a 4-bit synchronous up counter.

The project demonstrates:

* Sequential logic
* Binary counting
* Clocked state transitions
* Enable control
* Reset operation
* Counter rollover
* Testbench verification

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
4-Bit-Up-Counter/
│
├── README.md
├── src/
│   └── up_counter_4bit.v
│
├── testbench/
│   └── tb_up_counter_4bit.v
│
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Width | Description           |
| ------ | ----: | --------------------- |
| CLK    | 1-bit | Clock signal          |
| RESET  | 1-bit | Asynchronous reset    |
| ENABLE | 1-bit | Enables counting      |
| COUNT  | 4-bit | Current counter value |

---

## ⚙️ Working Principle

The counter operates on the rising edge of the clock.

When:

```text
RESET = 1
```

the counter is cleared:

```text
COUNT = 0000
```

When:

```text
RESET = 0
ENABLE = 1
```

the counter increments:

```text
COUNT = COUNT + 1
```

---

## 🔢 Counting Sequence

The complete counting sequence is:

```text
0000
0001
0010
0011
0100
0101
0110
0111
1000
1001
1010
1011
1100
1101
1110
1111
0000
```

This corresponds to:

```text
0 → 1 → 2 → 3 → ... → 15 → 0
```

---

## 🔄 Counter Rollover

When the counter reaches:

```text
1111
```

which represents decimal `15`, the next increment produces:

```text
0000
```

This happens because the counter is only 4 bits wide.

---

## 🔒 Enable Operation

When:

```text
ENABLE = 0
```

the counter holds its current value.

Example:

```text
COUNT = 1010
ENABLE = 0
```

After multiple clock cycles:

```text
COUNT = 1010
```

The counter does not change.

---

## 🧪 Testbench

The testbench verifies:

* Reset operation
* Counting from 0 to 15
* Counter rollover
* Enable functionality
* Hold operation

A complete 4-bit counting cycle is tested.

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o up_counter_sim src/up_counter_4bit.v testbench/tb_up_counter_4bit.v
```

### Run

```bash
vvp up_counter_sim
```

---

## 📋 Expected Output

```text
================================================
             4-BIT UP COUNTER TEST
================================================
 TIME | RESET | ENABLE | COUNT
-----------------------------------------------
  16  |   0   |   1    | 0001
  26  |   0   |   1    | 0010
  36  |   0   |   1    | 0011
  46  |   0   |   1    | 0100
  56  |   0   |   1    | 0101
  66  |   0   |   1    | 0110
  76  |   0   |   1    | 0111
  86  |   0   |   1    | 1000
  96  |   0   |   1    | 1001
 106  |   0   |   1    | 1010
 116  |   0   |   1    | 1011
 126  |   0   |   1    | 1100
 136  |   0   |   1    | 1101
 146  |   0   |   1    | 1110
 156  |   0   |   1    | 1111
 166  |   0   |   1    | 0000

================================================
```

---

## 📚 Concepts Demonstrated

* Synchronous counter
* Sequential logic
* Clock
* Reset
* Enable
* Binary counting
* State transitions
* Rollover
* Non-blocking assignments
* Testbench development
* Functional verification

---

## 🚀 Applications

Counters are used in:

* Digital clocks
* Frequency division
* Timers
* Event counters
* Digital measurement systems
* Control systems
* Microprocessors
* Communication systems

---

## 🔄 Why Is It Called Synchronous?

The counter changes state only in response to the clock edge.

All state changes are synchronized with:

```verilog
posedge clk
```

Therefore, it is a synchronous counter.

---

## 🚀 Future Improvements

This project can be extended to:

* 4-bit down counter
* Up/down counter
* 8-bit counter
* Modulo-N counter
* Ring counter
* Johnson counter
* Frequency divider
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module up_counter_4bit (
    input  wire       clk,
    input  wire       reset,
    input  wire       enable,
    output reg  [3:0] count
);

    always @(posedge clk or posedge reset) begin

        if (reset)
            count <= 4'b0000;

        else if (enable)
            count <= count + 4'b0001;

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_up_counter_4bit;

    reg clk;
    reg reset;
    reg enable;

    wire [3:0] count;

    up_counter_4bit DUT (
        .clk(clk),
        .reset(reset),
        .enable(enable),
        .count(count)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin

        clk    = 1'b0;
        reset  = 1'b1;
        enable = 1'b0;

        $display("================================================");
        $display("             4-BIT UP COUNTER TEST");
        $display("================================================");
        $display(" TIME | RESET | ENABLE | COUNT");
        $display("-----------------------------------------------");

        // Reset
        #10;

        reset = 1'b0;
        enable = 1'b1;

        // Count from 0 to 15
        repeat (16) begin
            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    | %b",
                $time,
                reset,
                enable,
                count
            );
        end

        // Test hold operation
        enable = 1'b0;

        repeat (3) begin
            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    | %b  <- HOLD",
                $time,
                reset,
                enable,
                count
            );
        end

        $display("================================================");

        $finish;

    end

endmodule
```
# 4-BIT SYNCHRONOUS UP COUNTER SIMULATION RESULTS

RESET = 1
COUNT = 0000

After reset release:

COUNT = 0001
COUNT = 0010
COUNT = 0011
COUNT = 0100
COUNT = 0101
COUNT = 0110
COUNT = 0111
COUNT = 1000
COUNT = 1001
COUNT = 1010
COUNT = 1011
COUNT = 1100
COUNT = 1101
COUNT = 1110
COUNT = 1111
COUNT = 0000

ENABLE = 0

COUNT = 0000  <- HOLD
COUNT = 0000  <- HOLD
COUNT = 0000  <- HOLD

================================================
Simulation completed successfully.
==================================
