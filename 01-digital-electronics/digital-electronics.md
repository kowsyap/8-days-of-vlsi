# Digital Electronics

## 1. Number systems & representation

**Number Systems:** way of representing numerical values using symbols and rules. It helps in
measuring, counting, performing calculations etc.

| System | Base | Digits |
|---|:--:|---|
| Decimal | 10 | 0–9 |
| Binary | 2 | 0–1 |
| Octal | 8 | 0–7 |
| Hexadecimal | 16 | 0–F |

**Conversions**
- **Decimal → Binary:** repeated division by 2 (read remainders **bottom to top**)
- **Fractional decimal → binary:** repeated multiplication by 2 (read **top to bottom**)
- **Binary → Decimal:** multiply and accumulate each bit by its corresponding power of 2
- **Binary → Hex:** 4 binary bits map to exactly 1 hex digit
- **Hex → Binary:** replace each hex digit with its 4-bit binary equivalent
- **Binary → Octal:** 3 binary bits map to exactly 1 octal digit
- **Octal → Binary:** replace each octal digit with its 3-bit binary equivalent

**BCD (Binary Coded Decimal)**
- Each decimal digit encoded separately in 4 bits. `123 → 0001 0010 0011`
- Less efficient (more bits), but easier to display
- Used in calculators, displays

**Unsigned:** range `0 … 2ⁿ−1`
- All bits represent magnitude
- Used in counters, memory addresses

**Signed:** range `−2ⁿ⁻¹ … 2ⁿ⁻¹−1`
- Represents both magnitude and sign. **Two's complement** is the universal representation
- MSB is the sign bit: `0` = positive, `1` = negative
- Used in coordinates, balances, temperatures
- **Signed binary → decimal:** if MSB is 0, convert as unsigned. Otherwise take the 2's complement,
  convert, and prepend a minus sign

**Complements:** used to represent and manipulate signed numbers
- **1's complement:** flip all bits
- **2's complement:** 1's complement + 1

```
A − B = A + 1's(B) + carry      (end-around carry)
A − B = A + 2's(B), discard carry
```

**Why 2's complement is preferred over 1's, universally**
- 1's complement has **two representations of zero**
- Carry can simply be ignored
- Simpler complexity and sign extension
- **One adder does both addition and subtraction**, with no separate subtractor or sign-comparison
  logic. This is what actually makes it cheap in hardware, and it's the strongest answer to
  "why did hardware settle on 2's complement?"
- 8-bit range is **−128 … 127**, whereas 1's complement starts at −127

**Why the 1's complement range is symmetric and the 2's complement range isn't**

One's complement is symmetric because it **spends two patterns on zero**, leaving an even
`2ⁿ−2` to split equally. In 4 bits: 16 − 2 = 14, split 7 / 7 → **−7 … +7**.

Two's complement collapses those into a **single zero**, and the odd `2ⁿ−1` that remains
**can't split evenly**, so the spare pattern becomes the **extra negative** → **−8 … +7**.

Consequence worth remembering: **`−(−128)` overflows in 8-bit**. Negating the most-negative
number returns itself, because there is no `+128` to map onto.

**Sign extension:** to extend an n-bit two's complement value to m bits, **copy the MSB**.
`4-bit 1101 (−3) → 8-bit 11111101 (−3)`

**Zero extension:** to extend an n-bit unsigned value to m bits, **pad with 0s**.
`4-bit 0101 (5) → 8-bit 00000101 (5)`

**Character encoding**
- **ASCII:** text characters as 7-bit values, only 128 characters
- **Unicode:** every character from every writing system, written as `U+` followed by hex digits
  - **UTF-8:** 1–4 bytes, used for web, files
  - **UTF-16:** 2 or 4 bytes, used in Windows, Java, JS
  - **UTF-32:** 4 bytes, used for internal processing

**Floating point (IEEE 754)**

| | Sign | Exponent | Mantissa | Precision | Bias |
|---|:--:|:--:|:--:|---|:--:|
| Single (32-bit) | 1 | 8 | 23 | ~7 decimal digits | 127 |
| Double (64-bit) | 1 | 11 | 52 | 15–17 decimal digits | 1023 |

- **Sign bit:** positive or negative
- **Exponent:** scales the magnitude (power of 2)
- **Mantissa:** stores the precision (fractional part)

```
Value = (−1)^S × M × 2^E
```

Worked example, decimal `3.5`:
```
3.5  →  binary 11.1  →  normalise: 1.11 × 2¹
S = 0 (positive)
E = 1 + bias(127) = 128 = 10000000
M = 11000000000000000000000
```

**Special values**

| Value | Exponent | Mantissa |
|---|---|---|
| Zero | 0 | 0 |
| Infinity | all 1s | 0 |
| NaN | all 1s | ≠ 0 |
| Denormalised | 0 | ≠ 0 |

**Gray code:** binary encoding where **adjacent values differ by only one bit**
- Used in rotary encoders, ADCs, **clock domain crossing**, and FSM state encoding
- Enables error-free transitions
- **Binary → Gray:** copy the MSB, then XOR adjacent bits
- **Gray → Binary:** copy the MSB, then XOR the bit you just made with the next Gray bit

**Excess-K:** a simple way to store both positive and negative numbers in binary by adding a
fixed extra number (K) to every real value, so all results become positive.

**Bit-width sizing:** `⌈log₂N⌉` bits to hold the unsigned values `0 … N−1` (that's N distinct
values). `$clog2(N)` in Verilog, `integer(ceil(log2(real(N))))` in VHDL.

---

## 2. Boolean algebra

### Theorems

**Identity**
```
A + 0 = A        A · 1 = A
```
**Null**
```
A + 1 = 1        A · 0 = 0
```
**Idempotent**
```
A + A = A        A · A = A
```
**Complement**
```
A + A' = 1       A · A' = 0
```
**Commutative**
```
A + B = B + A            A · B = B · A
```
**Associative**
```
(A + B) + C = A + (B + C)        (A · B) · C = A · (B · C)
```
**Distributive**
```
A · (B + C) = (A · B) + (A · C)
A + (B · C) = (A + B) · (A + C)     ← doesn't work in normal algebra, easy to forget
```
**De Morgan's**
```
(A + B)' = A' · B'
(A · B)' = A' + B'
```
**Absorption**
```
A + (A · B) = A · (A + B) = A
```
**Double negation**
```
A = (A')'
```

**Consensus theorem** (or **redundancy theorem**): a Boolean algebra rule used to eliminate
redundant terms from logic expressions without altering the output.
```
A·B + A'·C + B·C = A·B + A'·C          (the B·C term is redundant)
```

**Duality principle:** a mathematical algebraic statement or identity remains valid if
operators and identity elements are systematically swapped (`+`↔`·`, `0`↔`1`). This is why the
theorems above come in pairs.

### Canonical forms

- **Minterm:** a product (AND) term containing every input variable, true or complemented. It is **1 for exactly one** input combination
- **Maxterm:** a sum (OR) term containing every input variable, true or complemented. It is **0 for exactly one** input combination

**SOP (Sum of Products):** a Boolean expression represented as the sum of one or more minterms
```
F(A, B, C) = ABC + AB'C + A'BC + A'B'C
```
**POS (Product of Sums):** a Boolean expression represented as the product of one or more maxterms
```
F(A, B, C) = (A+B+C)(A'+B+C')(A+B'+C')(A'+B'+C)
```

## 3. Minimisation

### K-map

A **Karnaugh map (K-map)** is a graphical representation of a truth table that simplifies
Boolean algebra expressions, which in turn minimises the number of logic gates needed to
implement the function, leading to a more efficient and cost-effective circuit design.

### Don't-cares

A don't-care is an input combination whose output genuinely doesn't matter. It is marked X, and
each X can be taken as **0 or 1, whichever gives the bigger groups**.

### Implicants

There are various implicants in a K-map:

- **Prime Implicants:** a rectangular group of 1, 2, 4, 8… adjacent minterms that **can't be made
  any larger**
- **Essential Prime Implicants:** those groups that cover at least one minterm that can't be
  covered by any other prime implicant
- **Redundant Prime Implicants:** the prime implicants for which each of its minterms is
  covered by some essential prime implicant
- **Selective Prime Implicants:** the prime implicants which are neither essential nor
  redundant prime implicants (also called non-essential)

<img src="images/01-kmap.png" alt="K-map with don't-cares: before, grouping and after" width="420">

### Quine–McCluskey

It's the alternate algorithmic version of a K-map, as k-maps are unusable beyond 6 variables. You can't
see adjacency in more dimensions. Q–M has no such limit.

- **get the prime implicants:** bucket minterms by 1-count, merge neighbours differing in one
  bit (that bit → dash), repeat. Anything never merged is prime.
- **pick the cover:** chart PIs against minterms, grab any PI that's alone in a column
  (essential), then cover the leftovers with the fewest remaining PIs.

### Logic depth vs width

**Depth** = how many gate levels a signal passes through. This sets delay.

**Width** = how many gates sit in parallel at each level. This sets area (gate count), and
with it power.

## 4. Gates & CMOS

**Logic gates** perform a specific logical operation on one or more binary inputs to produce a
binary output based on Boolean logic.

**Truth table:** a table representing the relationship between the inputs and output of a
logic circuit.

**Universal gates:** digital logic gates that can implement any Boolean function without
requiring other gates: **NAND** and **NOR**.

**Why NAND/NOR are cheaper than AND/OR in CMOS**

All the gates are made of CMOS. NAND/NOR are cheaper than AND/OR because by default we get
NAND/NOR, and we negate them to get AND/OR. So NAND/NOR use **4 CMOS transistors**, but
AND/OR take **6**, combining with a NOT gate (2 transistors).

```
NAND = 4T        AND = NAND + NOT = 4 + 2 = 6T
NOR  = 4T        OR  = NOR  + NOT = 4 + 2 = 6T
NOT  = 2T
```

### Fan-in and fan-out

<img src="images/08a-fan-in.png" alt="Fan-in: one gate taking 4 inputs" width="400">

<img src="images/08b-fan-out.png" alt="Fan-out: one output driving 4 gates" width="400">

**Fan-in** = how many inputs one gate accepts.

**Fan-out** = how many gate inputs one output can drive.

**Why fan-in is limited.** In CMOS, a 4-input NAND stacks four nMOS transistors in series.
Series resistance adds up, so pull-down gets slower roughly linearly with fan-in, while the
pMOS side gets wider and adds input capacitance. Past about 4 inputs it's faster to build a
tree of small gates than one wide gate.

**Why fan-out is limited.** Every gate you connect acts like a tiny capacitor on the driver's
output. The driver has to charge all of them through the same transistor, so more loads =
slower switching. Delay grows roughly linearly with the number of loads. Push it too far and
the signal edges get so sluggish, eventually failing to meet setup time.

### Propagation delay, rise/fall, slew

**Propagation delay (t_pd)** is the maximum time from an input change until the output is
guaranteed settled at its new valid value.

**Contamination delay (t_cd)** is the minimum time from an input change until the output
starts to change.

Both are measured from **50% of the input edge to 50% of the output edge**.

In easy words:
- **Contamination delay** = when the output **starts** to move. *(earliest)*
- **Propagation delay** = when the output is **done** moving and is trustworthy. *(latest)*

**Rise time (t_r)** is how long the signal takes to climb from **10% to 90%** of its swing.

**Fall time (t_f)** is the same measurement on the downward edge, **90% to 10%**.

**Slew rate** is the same information expressed as a slope rather than a duration:
```
slew rate = ΔV / Δt      (volts per nanosecond)
```
- **positive slew** → rising edge (0 → 1), `dV/dt > 0`
- **negative slew** → falling edge (1 → 0), `dV/dt < 0`

### Power in CMOS

```
P_total = P_dynamic + P_static
```

**Dynamic power: cost of changing**

Every wire has capacitance C. Output 1 → charge from VDD. Output 0 → discharge to GND.
Nothing is recovered.
```
P_dynamic = α · C · V² · f
```
- **α** (activity factor): fraction of cycles the node toggles (0–1)
- **V² dominates.** Halve V → dynamic power drops to ¼
- Fixed by: clock gating, lower `f`, lower `V`

**Static power: cost of being idle**

Independent of switching activity.
```
P_static = V · I_leak
```
- Also rises with temperature → **thermal runaway** risk
- Fixed by: power gating (cut supply)

### Buses: tri-state and open-drain

**Problem: bus contention**
Two drivers enabled at once, one pulling high and one low, creates a short from VDD to GND.
Large current, possible damage, and `X` in simulation.

**Solution 1: tri-state buffers**
A tri-state buffer adds an enable pin and a third output state: **Hi-Z** (high impedance),
which is neither 0 nor 1 but electrically disconnected.

**Solution 2: open-drain**
Delete the pull-up transistor entirely. The output has only an nMOS pulling down, so there's no
way to drive high. Instead, a single external **pull-up resistor** holds the line high whenever
nobody is pulling it down.

## 5. Combinational blocks

**Combinational circuits** are types of digital circuits that output a binary value based on a
set of input signals.
- No feedback loop · Fixed timing · No memory · Boolean algebra · Simple design

### Decoders and encoders

**Decoder:** converts a binary code into a set of output signals. **N input lines, 2^N output lines.**
*Applications:* address decoding in memory and I/O, instruction decoding in CPUs, data
conversion, data encryption, display drivers.

**Encoder:** converts a set of inputs into a binary code. Multiple input lines, fewer output lines.
- **Priority encoder:** used when there are multiple active inputs. It gives priority to the
  highest-priority input, producing an n-bit code representing it
- **Binary encoder:** generates a binary code for each input combination, with 2^n inputs, n outputs

*Applications:* computer keyboards, priority interrupt controllers.

### Mux and demux

**Multiplexer (data selector, MUX):** selects data from multiple inputs and forwards one to a
single output line based on select signals.
- N-to-1 MUX requires **log₂(N) select lines**
- Multiplexers are **universal logic elements**
- Enable inputs allow tri-state operation

**Demultiplexer (data distributor, DEMUX):** takes a single input and forwards it to one of
multiple outputs based on select signals.
- 1-to-N DEMUX requires **log₂(N) select lines**
- *Applications:* memory address decoding, serial-to-parallel conversion, data routing

### Comparator

A comparator takes two multi-bit numbers, A and B, and tells you their relationship: equal, or
which one is bigger.

**Equality comparator:** XNOR both inputs. All bits must match, so AND all the XNOR outputs
together.

**Magnitude comparator**
- **Method A: MSB-down, bit by bit** (the "obvious" way). This is inherently sequential.
- **Method B: via subtraction** (the practical way). An ALU already has a subtractor, so
  magnitude comparison rides along for free. Compute `A − B` and read the sign and zero flags.

### Adders: the primitives

**Half-adder:** adds two 1-bit numbers producing Sum and Carry.
```
Sum   (S) = A XOR B
Carry (C) = A AND B
```

**Full-adder:** adds three 1-bit numbers (A, B, Cin) producing Sum and Cout.
```
Sum  = A XOR B XOR Cin
Cout = AB + A·Cin + B·Cin
```
- Can be built from **2 half-adders + 1 OR gate**
- Building block for subtractors, comparators, ALUs, and all arithmetic circuits

<img src="images/09-full-adder.png" alt="Full adder built from two half adders and an OR gate" width="480">

### Adder architectures

**Ripple Carry Adder (RCA):** chain of N full adders where the carry ripples LSB → MSB.
Speed **O(N)**, so delay grows linearly with width. **Smallest area.**

**Carry Lookahead Adder (CLA):** computes all carries in parallel upfront using
**generate (G = AB)** and **propagate (P = A⊕B)**, instead of waiting for the ripple.
Speed **O(log N)** with lookahead blocks. Fan-in of the lookahead logic explodes with width,
so it's normally built in **blocks of 4 bits and cascaded**.

**Carry Skip Adder:** ripple within small blocks. Each block also computes "does this block
propagate carry straight through?" and if so, skips ahead to the next block via a mux.
Speed between RCA and CLA. Good area/speed middle ground: cheap logic, real speedup at
medium widths.

**Carry Select Adder:** computes each block's sum **twice in parallel** (assuming Cin = 0 and
Cin = 1), then muxes the correct result once the real carry-in arrives.
Speed ~**O(√N)** in practice. Trades area (duplicate hardware per block) for speed.

**Carry Save Adder (CSA):** doesn't propagate carry at all. It outputs a **sum vector** and a
**carry vector** separately per bit position, deferring the final add to the end.
Speed **O(1) per stage** because there is no carry propagation delay. Used for **multi-operand addition**
(3+ numbers), e.g. inside multipliers and Wallace trees. The final result still needs one
RCA/CLA at the very end to merge the sum and carry vectors.

**Kogge-Stone Adder:** a parallel-prefix tree.
Speed **O(log N)**, the fastest prefix adder for large N.

**Brent-Kung Adder:** also a parallel-prefix tree, but built to minimise the **number of
prefix cells** rather than depth. O(log N) asymptotically like Kogge-Stone, but roughly twice
the stages, with less area.

**Rough orderings** *(implementation-dependent, so treat as intuition, not law)*
```
Speed:  Kogge-Stone > Brent-Kung > Carry Select > CLA > Carry Skip > Ripple Carry
Area:   Ripple < Carry Save < Carry Skip < Brent-Kung < CLA < Kogge-Stone < Carry Select
Balance: Brent-Kung > Carry Skip > Ripple (FPGA) > CLA > Kogge-Stone > Carry Select
```

**In practice:** synthesis tools almost always infer a ripple-carry-style adder for `a + b`
in RTL, and **on FPGA it's usually the fastest option, not the slowest**. The O(N) scaling
only bites at very large widths (64+ bits).

### ALU

A single combinational block that performs many operations (add, sub, AND, OR, XOR, shift,
compare) on the same two operand buses, with an **opcode** selecting which result comes out.

### Barrel shifter

A shifter that moves a value by **any amount, in one clock cycle**, regardless of shift distance.

Instead of one stage per possible shift amount, you build **log₂(N) stages**, each capable of
shifting by a fixed power-of-2 amount, and each stage is a mux that either shifts or passes
through based on one bit of the shift-amount control. Speed **O(log N)**.

### Parity

A parity bit makes the total number of 1s in a word either always even (**even parity**) or
always odd (**odd parity**). Parity is just the **running XOR of all bits**.
- **Generator:** compute P from the data bits, append it before sending
- **Checker:** recompute P over the received data + parity bit together.
  Result 0 → no error detected. Result 1 → a bit flipped somewhere.
- Detects only **odd** numbers of bit flips
- **Can't correct, only detect**

### Leading-zero detector (LZD / LZC)

Finds the position of the first 1 bit from the MSB, so it counts how many leading zeros
precede it.

Split the word in half. If the top half is all zero, the answer is
`top-half-width + LZD(bottom half)`. Otherwise it's `LZD(top half)`. Recurse.
This gives **O(log N)** depth. *Use:* floating-point normalisation.

### Population count (popcount / Hamming weight)

Counts the total number of 1 bits in a word, not their position, just how many.
Build it as a **tree of small adders**, each level combining more bits into a wider running sum.
*Uses:* error-correcting codes, cryptography.

## 6. Sequential fundamentals

A **sequential logic circuit** is a type of digital circuit that can store and remember
information between clock cycles. It uses memory elements, such as flip-flops or registers,
to store and update the circuit state based on inputs and previous states.

They have **state**, use **feedback**, and are **synchronous**.

- Flip-Flops · Registers · Counters · Shift Registers · State Machines

**Latch:** a basic asynchronous circuit that stores a single bit (0 or 1) and holds that value
until a new input changes it.

**Flip-flop:** a basic sequential circuit that stores a single bit and keeps holding that value
until a trigger signal makes it change.

**Latches are level-sensitive, unlike edge-triggered flip-flops.**

**Register:** a group of flip-flops used for storing and manipulating multi-bit data.
Used for storing intermediate results, holding temporary data, buffering data, control registers.

<img src="images/02-latch-vs-flop.png" alt="Latch and flip-flop outputs for the same clock and D" width="480">

### Latch and flip-flop types

**SR latch:** a bistable circuit that can store one bit using cross-coupled logic gates.

| S | R | Action |
|:-:|:-:|---|
| 0 | 0 | **Hold / Memory:** retains previous state |
| 1 | 0 | **Set:** Q = 1 (stored HIGH) |
| 0 | 1 | **Reset:** Q = 0 (stored LOW) |
| 1 | 1 | **Forbidden:** unstable / undefined state |

*Applications:* debouncing, control circuits, basic memory elements.

**Gated SR:** a plain SR latch plus an **Enable (E)** input gating the S and R lines, so the
latch only responds while E is high and holds its state otherwise.

**D latch:** built by taking a gated SR latch and forcing S and R to always be complements
of each other.

| E | D | Action |
|:-:|:-:|---|
| 0 | any | **Hold** |
| 1 | 1 | **Set:** Q = 1 |
| 1 | 0 | **Reset:** Q = 0 |

**Master-slave:** chains two D latches, one enabled by the clock and one by the inverted
clock, so only one is ever open at a time. Data hops through in a single clean step exactly at
the clock edge, instead of leaking through continuously like a plain latch.

**D flip-flop:** an edge-triggered memory element that captures the value on its D input and
transfers it to Q on a clock edge. Solves the SR latch's forbidden-state problem by having only
one data input. *Applications:* registers, memory buffers, data synchronisation.

**JK flip-flop:** eliminates the forbidden state of the SR flip-flop while adding toggle.

| J | K | Action |
|:-:|:-:|---|
| 0 | 0 | Hold |
| 1 | 0 | Set: Q = 1 |
| 0 | 1 | Reset: Q = 0 |
| 1 | 1 | **Toggle:** Q flips |

Ideal for counters and frequency division.

**T flip-flop:** built by tying a JK flip-flop's two inputs together into a single **Toggle (T)**
input. `T=0` hold, `T=1` toggle. The simplest choice for frequency division and binary counting.

### Reset, preset, clock enable

**Asynchronous reset:** takes effect immediately, the instant the reset asserts, completely
independent of the clock.
- Useful for **power-on reset** before the clock is even stable/running
- **Reset release (deassertion) can happen at any random moment**, and can cause a setup/hold
  violation and trigger metastability

**Synchronous reset:** only takes effect on a clock edge, treated just like any other data input.
- No metastability risk on release
- Useless as a power-on reset if the clock isn't running yet

**The standard real-world fix:** *asynchronous assert, synchronous deassert*, with a small
reset synchronizer.

<img src="images/03-reset-synchronizer.png" alt="Reset synchronizer: asynchronous assert, synchronous deassert" width="480">

**Preset:** the mirror image of reset: instead of forcing Q to 0, it forces Q to 1. Same
async/sync distinction, same trade-offs.

**Clock enable (CE / EN):** doesn't touch the clock signal at all. The clock keeps ticking
normally. Instead it gates whether the flip-flop *updates* on that tick.
```verilog
always @(posedge clk) begin
  if (enable) Q <= D;      // no else: Q holds its value
end
```

**Gating the clock directly** (`gated_clk = clk AND enable`) creates a new, separate clock
domain for that flip-flop, with its own skew characteristics, and any glitch on the enable
signal turns directly into a glitch on the clock edge itself.

## 7. Sequential blocks

### Shift registers

**Shift registers** are versatile sequential circuits that store and transfer binary data by
shifting bits through a chain of flip-flops.

*Applications:*
- Serial-to-parallel data conversion (receiving serial data, outputting it in parallel)
- Parallel-to-serial data conversion (receiving parallel data, transmitting it serially)
- Time delays (delaying digital signals by N clock cycles)
- Sequence generation (creating pseudo-random bit patterns)
- Frequency division and counting (ring counters and Johnson counters)
- Data encryption (linear feedback shift registers for cryptographic algorithms)

| Type | Structure | Used in |
|---|---|---|
| **SISO** (Serial-In, Serial-Out) | one data input, one data output | time delays, pipelines, data synchronisation |
| **SIPO** (Serial-In, Parallel-Out) | one input, multiple outputs | serial-to-parallel converters, UART receivers, SPI/I²C interfaces, LED display drivers |
| **PISO** (Parallel-In, Serial-Out) | multiple inputs, one output | parallel-to-serial converters, UART transmitters, keyboard scanners, data transmission |
| **PIPO** (Parallel-In, Parallel-Out) | multiple inputs, multiple outputs | data buffers, temporary storage, pipeline registers in processors |
| **Bidirectional** | shifts left or right on a control signal | arithmetic (×/÷ by 2), reversible data streams, bidirectional comms |
| **Universal** | performs all four operations on control signals | general-purpose data manipulation, microprocessor peripherals, reconfigurable logic |

### Counters

**Ripple counter:** an **asynchronous** counter made by cascading T flip-flops, where the
output of one flip-flop drives the **clock** of the next. Only the first flip-flop receives the
external clock. The others are triggered by the previous stage's output, causing a "ripple".

*Why it's bad:* delays **stack like ripple-carry addition**, and the count passes through
**transient garbage states** during multi-bit transitions.

**Synchronous counter:** uses a single global clock driving all flip-flops simultaneously, so
all outputs change in parallel.

**Up/down counter:** can increment or decrement based on a direction control input (Up/Down),
instead of only counting one way.

**Loadable counter:** can be preset to an arbitrary starting value via a parallel Load input,
rather than always starting from a fixed reset value.

**Modulo-N counter:** counts from 0 up to N−1 then wraps to 0, instead of using its full
natural binary range (e.g. mod-10 for a BCD digit, mod-60 for seconds/minutes).

**Straight Ring Counter:** also known as a **one-hot counter**. The output of the last
flip-flop connects to the input of the first. It circulates a single one (or zero) around the ring.
```
1000 → 0100 → 0010 → 0001 → 1000
```
*Used in* control systems, FSMs.

**Twisted Ring Counter:** also known as a switch-tail ring counter, walking ring counter, or
**Johnson counter**. It connects the **complement** of the last register's output back to the
first input, circulating a stream of ones followed by zeros around the ring.
```
0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 → 0000
```
*Used in* control systems, FSMs.

**Linear Feedback Shift Register (LFSR):** a shift register that shifts bits sequentially and
creates a new input bit using an XOR function on selected previous bit positions.

## 8. Finite state machines

**Finite State Machines (FSMs)** are the fundamental building blocks of sequential digital
systems, describing how systems transition between distinct states based on inputs.

### Components
- **States:** the different conditions your system can be in
- **Inputs:** the things that can happen, or the signals the system receives
- **Outputs:** what the system does or produces
- **Transitions:** the rules for moving from one state to another
- **Initial state:** where the system begins

### Types

**Moore FSM:** decides what to output based **only on the current state**. On entering a
state it immediately produces that state's output and holds it steady until it moves on.
- "Patient worker"
- `Output = f(Current State)`
- Requires **more states**
- Preferred in counters, simple controllers

**Mealy FSM:** looks at **both current state and the input** that just arrived.
- More reactive
- `Output = f(Current State, Input)`
- **Fewer states**
- Preferred in communication protocols, pattern detectors, real-time control systems

| | Output depends on | Response |
|---|---|---|
| **Moore** | state only | **one cycle later**, clean and glitch-free |
| **Mealy** | state **and** inputs | **same cycle**, faster and with fewer states |

Mealy's straight **input-to-output combinational path can wreck timing closure**. The fix is to
**register the Mealy output**. You get Mealy's state economy with Moore's clean timing.

<img src="images/04-moore-vs-mealy.png" alt="Moore and Mealy state diagrams for detecting two 1s in a row" width="450">

A **state table** is a tabular representation of an FSM, listing all possible states and the
conditions that cause state transitions.

### Steps to design an FSM
1. Define the problem
2. Identify states
3. List inputs
4. Define transitions
5. Assign outputs
6. Choose initial state

### State encoding

**Binary**
- Values: minimum bits, `⌈log₂N⌉` per state, normal binary order
- Sequence: `A=00, B=01, C=10, D=11` (01→10 flips both bits)
- N states → `log₂N` flip-flops
- **Pros:** fewest flip-flops, most compact
- **Cons:** multi-bit transitions → glitch risk, and it needs decode logic
- *Applications:* ASIC FSMs

**Gray**
- Values: `log₂N` bits, ordered so consecutive states differ by exactly 1 bit
- Sequence: `A=00, B=01, C=11, D=10` (each step flips only 1 bit)
- N states → `log₂N` flip-flops
- **Pros:** no multi-bit transition glitches, safe for async sampling
- **Cons:** only single-bit-safe if the FSM's real transitions match this order, and it still needs
  decode logic
- *Applications:* counters, sequencers, clock-domain-crossing FSMs

**One-hot**
- Values: N bits, exactly one bit set at a time
- Sequence: `A=0001, B=0010, C=0100, D=1000`
- N states → **N flip-flops**
- **Pros:** trivial decoding (read one bit), simpler next-state logic
- **Cons:** more flip-flops, and invalid states possible (0 or 2+ bits set) need detection
- *Applications:* FPGA FSMs

### State validity

**Unreachable state:** a state included in the state machine's design that no sequence of
inputs, from any reachable starting point, can actually reach.

**Illegal state:** a state that the encoding makes representable, but which the design defines
as invalid. It should provably never occur if the FSM is working correctly.

**State minimisation:** the separate, prior step of merging any two states that are
behaviourally indistinguishable under every possible input sequence.

## 9. Timing & clocking

### The synchronous design paradigm

- Registers + combinational logic between them. One clock, all state on that clock, no
  combinational feedback.
- **Between edges the circuit can be chaotic**, with glitches and unequal arrival. Nothing is sampled
  until the edge, so none of it matters.
- Correctness collapses to one inequality per path:
  `T_clk ≥ t_cq + t_logic + t_setup − t_skew`

**Why it won**
- **Automatable:** STA verifies every path exhaustively, no simulation vectors. The whole EDA
  flow assumes it.
- Glitches become free. In async a glitch is a functional bug
- Composable (blocks connect on "registered outputs, meets timing") and testable (scan needs
  common clocking)

**Cost**
- Power: clock toggles everywhere every cycle
- Speed: limited by the *worst* path, not the average

**Async survives at:** CDC synchronizers, reset deassertion, I/O boundaries

### Timing at the flip-flop

The **aperture** is the small time interval around the clock edge during which D must hold
still for the flip-flop to capture it correctly.

<img src="images/05-setup-hold-window.png" alt="Setup and hold window around the clock edge" width="480">

**Setup time (t_setup):** the minimum time the data input must remain stable and unchanged
**before** the active clock edge arrives.
- *Setup violation:* the captured value may be wrong, or the latch enters metastability and
  takes an unpredictable time to resolve
- *Fix:* slow the clock down, or shorten the combinational logic feeding D
```
T_clock ≥ t_clk-q + t_logic + t_setup − t_skew
```

**Hold time (t_hold):** the minimum time the data input must remain stable and unchanged
**after** the active clock edge arrives.
- *Hold violation:* again, wrong or metastable capture. **Crucially, this has nothing to do
  with the clock period**. It's about the relationship between the edge and the very next
  logic changes
- *Fix:* add delay to the path feeding D, so the next value doesn't arrive too soon
```
t_clk-q + t_logic ≥ t_hold + t_skew
```

**Clock-to-Q (t_clk-q):** the time from the clock edge until Q appears at the flip-flop output.

**Clock skew (t_skew):** the difference in arrival time of the clock edge at two different
flip-flops, caused by unequal wire lengths or buffering in the clock distribution network.
- **Positive** skew: receiving flop's clock arrives *later* than the sending flop's
- **Negative** skew: arrives *earlier*

**Skew is a spatial problem, and jitter is a temporal problem.**

**Clock jitter:** the cycle-to-cycle variation in when the clock edge actually arrives,
compared to where a perfectly periodic clock would place it. I.e. the **same clock, at the same
flip-flop, arriving at a slightly different time on every single cycle**.

*Caused by:* PLL/clock generator noise · power supply noise (PSN) · crosstalk · temperature
fluctuation over very short timescales.

*Types:*
- **Period jitter:** one cycle's length vs nominal
- **Cycle-to-cycle jitter:** difference between adjacent cycles (critical for DDR)
- **Long-term / accumulated jitter:** drift after N cycles
- **Random jitter:** Gaussian, thermal noise, only probabilistically bounded (spec'd as RMS)
- **Deterministic jitter:** bounded, from crosstalk/PSN, often pattern-correlated

Directly eats into setup slack, and also worsens hold margin if an edge arrives early.
```
Setup slack = T_clock − t_jitter − (t_clk-q(max) + t_logic(max) + t_setup − t_skew)
```

### Slack

Slack is simply *how much timing margin do I have left?* It is (time available) − (time needed).

```
Setup slack = T_clock − (t_clk-q(max) + t_logic(max) + t_setup − t_skew)
Hold  slack = (t_clk-q(min) + t_logic(min)) − (t_hold + t_skew)
```

<img src="images/06-flop-to-flop-path.png" alt="Register-to-register path with setup, skew and slack" width="480">

- **Worst Negative Slack (WNS):** the single most-violated path on the whole chip
- **Total Negative Slack (TNS):** the sum of all negative slacks across every violating path

**Critical path:** the path with the worst (least, most negative) setup slack. Literally the
path that decides the maximum clock frequency the chip can run at.

**Metastability:** when a flip-flop, due to a setup/hold violation, gets stuck at an invalid
voltage between 0 and 1 for an unpredictable amount of time before randomly settling to one state.

## 10. Memory fundamentals

**RAM** can be read and written during normal operation.

**ROM** is read-only during normal operation (written once, at manufacture or via a separate
programming step).

**Volatile** memory loses its contents when power is removed (SRAM, DRAM).
**Non-volatile** memory retains contents without power (ROM, flash).

**6T SRAM:** SRAM's 6 transistors latch the bit via feedback and never forget it while
powered. Fast, no refresh, but large and expensive.

**1T1C DRAM:** 1 transistor + 1 capacitor stores charge that leaks away over time. Tiny and
cheap, but needs periodic refresh and is slower.

**Address decoding:** an address bus is fed into decoders that assert exactly one word line
(row) and route data through exactly one set of bit lines (column), selecting one unique
memory cell/location.

**Word line / bit line:** the word line selects an entire row of cells to connect to their bit
lines at once. Each bit line carries the data for one column, read or written only when its
row's word line is active.

**Sense amplifiers:** small differential amplifiers that detect and amplify the tiny voltage
difference a memory cell produces on the bit lines during a read, turning a weak signal into a
clean digital 0 or 1.

**Single- vs dual-port:** single-port memory allows only one read or write access per cycle.
Dual-port allows two independent accesses simultaneously, at the cost of roughly double the
cell area.

**Register file structure:** an array of small, fast storage cells (often SRAM-like) with
multiple read ports and one or few write ports, addressed by register number rather than a
memory address, built for very low latency, single-cycle access inside a CPU datapath.

## 11. Hazards & glitches

**What is a hazard:** an unintended, momentary glitch on a circuit's output caused by a single
input change reaching the output through **two or more paths of different delay**.

- **Static-1 hazard:** output should stay at 1 through a transition but briefly dips to 0
- **Static-0 hazard:** output should stay at 0 through a transition but briefly spikes to 1
- **Dynamic hazard:** output should switch cleanly once (0→1 or 1→0) but **oscillates several
  times** before settling. Requires three or more unequal-delay paths, so it mainly shows up in
  multi-level logic.

**Harmless on synchronous data paths.** The receiving flip-flop only samples D once, after the
entire clock period has let the glitch settle. Anything that resolves before that instant is
invisible, so glitches can be ignored.

**Fatal on clock, async reset/preset, and async datapaths.** None of these have a clock edge
standing between the glitch and its effect, so any transition, real or accidental, is acted on
immediately.

**Fix: add a consensus (redundant) term.** This is a logically redundant product term that doesn't
change the truth table but stays asserted during the exact transition where the original terms
would otherwise glitch, bridging the gap.

<img src="images/07-static-1-hazard.png" alt="Static-1 hazard and the consensus term that fixes it" width="480">

---

## Quick revision

### Numbers and formulas
- 2's complement negation: flip all bits, add 1
- Signed n-bit range: −2ⁿ⁻¹ … 2ⁿ⁻¹−1 (asymmetric, because zero sits on the positive side)
- IEEE 754 single: 1 / 8 / 23, bias 127 · double: 1 / 11 / 52, bias 1023
- Binary→Gray: copy MSB, XOR adjacent · Gray→Binary: copy MSB, XOR with previous *result*
- 4 bits ↔ 1 hex digit · 3 bits ↔ 1 octal digit
- 2's complement is cheap because **one adder does add *and* subtract**
- `⌈log₂N⌉` bits holds `0 … N−1`
- De Morgan: `(A+B)' = A'·B'` · `(A·B)' = A'+B'`
- Consensus: `AB + A'C + BC = AB + A'C`
- Half adder: `S = A⊕B`, `C = A·B` · Full adder: `Sum = A⊕B⊕Cin`, `Cout = AB + A·Cin + B·Cin`
- Transistor counts: NOT 2T · NAND/NOR 4T · AND/OR 6T
- `P_dyn = α·C·V²·f`, and **V² dominates**
- Moore = f(state) · Mealy = f(state, input)
- Ring = N states · Johnson = 2N states, from N flops

**Timing**
```
Setup:       T_clk ≥ t_cq + t_logic + t_setup − t_skew
Hold:        t_cq + t_logic ≥ t_hold + t_skew
Setup slack = T_clk − t_jitter − (t_cq(max) + t_logic(max) + t_setup − t_skew)
Hold slack  = (t_cq(min) + t_logic(min)) − (t_hold + t_skew)
Fmax        = 1 / (t_cq + t_logic + t_routing + t_setup)
```

### Traps
- **Hold has nothing to do with the clock period.** Slowing the clock never fixes a hold violation
- **Positive skew helps setup but hurts hold.** This is the sign people invert
- **Glitches are free on synchronous data paths, fatal on clock / reset / async paths.** Nothing
  stands between the glitch and its effect there
- **Ripple counters pass through transient garbage states** during multi-bit transitions
- **Mealy outputs are combinational from the input**, so they inherit every glitch on it and are
  hard to time at a module boundary
- **A don't-care is a promise, not an "undefined".** The built circuit outputs something
  definite for that input. You only gave up saying which
- **SR latch `S=R=1` is forbidden** because the state is unstable or undefined

### Rules of thumb
- **Async assert, sync deassert** for reset. An async *release* can violate setup/hold and cause
  metastability
- **Use a clock enable, never gate the clock in fabric.** Gating creates a new clock domain, and
  any glitch on the enable becomes a glitch on the clock edge itself
- **Fan-in above ~4 → build a tree** of narrow gates, not one wide gate
- **Binary encoding → ASIC · one-hot → FPGA** (FPGA flops are cheap, LUT depth is the cost)
- **Ripple-carry is fine on FPGA.** Dedicated carry chains make it fast. Hand-coded CLA is
  usually worse there
- **Register module outputs.** This makes timing composable across boundaries
- **Every group on a K-map must contain at least one real 1.** A group of only don't-cares is
  wasted logic

## Terminology
| Term | Means |
|---|---|
| **Aperture** | the window around the clock edge where D must not change (setup + hold) |
| **Slack** | timing margin left: (time available) − (time needed) |
| **WNS / TNS** | worst single negative slack on the chip / sum of all negative slacks |
| **Critical path** | the path with the worst setup slack, which sets Fmax |
| **Metastability** | flop stuck between 0 and 1 for an unpredictable time after a setup/hold violation |
| **Transparency** | a latch passing D straight through while its enable is active |
| **Skew** | same edge, different places (spatial) |
| **Jitter** | same place, different times (temporal) |
| **Implicant / prime implicant** | any legal K-map group / one that can't be merged any larger |
| **Essential prime implicant** | covers a minterm no other prime implicant covers |
| **One-hot** | encoding where exactly one bit is set per state |
| **Universal gate** | NAND or NOR. Either alone can build any function |
| **Setup / hold violation** | data changed too close before / after the edge |
| **Recovery / removal** | the reset analogues of setup / hold on deassertion |

## Sources
- [ChipVerify: Digital Fundamentals](https://chipverify.com/digital-fundamentals)
- Harris & Harris, *Digital Design and Computer Architecture*, Ch. 1–3 and 5
