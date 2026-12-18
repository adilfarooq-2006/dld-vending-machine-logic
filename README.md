# Smart Vending Machine Logic Circuit (Rs. 5 / Rs. 10 → Rs. 15)

A discrete-logic Digital Logic Design (DLD) vending machine implemented and simulated in **Proteus 8 Professional** using standard **74LS-series TTL ICs**—with zero microcontrollers or software code.

## 1. Project Overview

This circuit models a single-product vending machine priced at **Rs. 15** that accepts **Rs. 5** and **Rs. 10** coins. It tracks the running balance in real time on a dual 7-segment display, dispenses the item once the target price is met, calculates **Rs. 5 change** on overpayment (**Rs. 20**), and locks out additional coins until the system is reset.

### Key Features
* **Two Coin Inputs:** Push buttons for **Rs. 5** and **Rs. 10**, plus an active-low **Reset** button.
* **Live Balance Display:** Two `7SEG-BCD` displays showing `00`, `05`, `10`, `15`, and `20`.
* **Automated Status Indicators:**
  * **Red LED (`D1`):** Insufficient funds (`Balance < Rs. 15`)
  * **Green LED (`D2`):** Item dispensed (`Balance >= Rs. 15`)
  * **Yellow LED (`D3`):** Rs. 5 change returned (`Balance = Rs. 20`)
* **Hardware Coin Lockout:** Automatically blocks further coin inputs once Rs. 15 or Rs. 20 is reached until Reset is pressed.
* **100% Real Hardware ICs:** Built entirely with standard 74LS TTL chips, proper pull-up/pull-down resistors, and LED current-limiting resistors.

---

## 2. Core Design Trick: Unit-of-5 Scaling

Because every valid coin (`5`, `10`) and balance (`0`, `5`, `10`, `15`, `20`) is a multiple of 5, the circuit divides all values by **5** and stores the balance in **units of Rs. 5** using just **3 bits (`Q2 Q1 Q0`)**:

| Real Balance | Stored Binary (`Q2 Q1 Q0`) | Decimal Units | System State |
| :---: | :---: | :---: | :--- |
| **Rs. 0** | `000` | `0` | Initial / Reset (`Red ON`) |
| **Rs. 5** | `001` | `1` | Insufficient Funds (`Red ON`) |
| **Rs. 10** | `010` | `2` | Insufficient Funds (`Red ON`) |
| **Rs. 15** | `011` | `3` | Target Reached — Dispense (`Green ON`, Locked) |
| **Rs. 20** | `100` | `4` | Overpay — Dispense + Rs. 5 Change (`Green + Yellow ON`, Locked) |

This scaling eliminates the need for a 5-bit adder, a coin-encoder IC, and a multi-gate binary-to-BCD converter:
* Pressing **Rs. 5** feeds `0001` (1 unit) directly into `B0` of the adder.
* Pressing **Rs. 10** feeds `0010` (2 units) directly into `B1` of the adder.

---

## 3. System Block Diagram

```text
                       +-----------------------------------+
                       |   7SEG-BCD (TENS)  7SEG-BCD (UNIT)|
                       +-----------------------------------+
                                         ^
                                   (Q2, Q1, Q0)
                                         |
[Rs. 5 BTN] --+--> [U2: 74LS283] ---> [U3: 74LS174] ---> [U5: 74LS85] ---> [D1: RED (<15)]
              |    (4-Bit Adder)      (D-Register)       (Comparator)  |
[Rs. 10 BTN] -+          ^                  ^               (B = 0011) +-> [U1:B: 74LS32] -> [D2: GREEN (>=15)]
              |          |                  |                  |       |
              |          +-----(Q0..Q2)-----+                  |       +-> [D3: YELLOW (=20)]
              v                             |                  |
       [U1:A: 74LS32] ---------------> [U4:A: 74LS08] <--------+
       (Coin Trigger)                  (Coin Lockout)   (QA<B)
```

---

## 4. Detailed Functional Explanation

### A. Input & Conditioning Stage
* **Coin Buttons (`SW1`, `SW2`):** Wired active-high (`+5V` on the left, resistor to `GND` on the right). Both use **`470Ω` pull-down resistors (`R1`, `R2`)** instead of `10kΩ` because 74LS TTL inputs source current (~0.4 mA per input); a `10kΩ` pull-down cannot pull two TTL inputs cleanly to logic `0`, whereas `470Ω` holds them solidly LOW when idle.
* **Reset Button (`SW3`):** Wired active-low (`GND` on the left, **`10kΩ` pull-up `R3`** to `+5V` on the right). Pressing Reset pulls `U3`'s `MR` pin LOW, immediately clearing the stored balance to `000` (Rs. 0).

### B. Accumulator Loop (`U2: 74LS283` + `U3: 74LS174`)
This forms the core sequential state machine:
1. **`U3` (`74LS174` Hex D Flip-Flop)** stores the current 3-bit balance on `Q0, Q1, Q2`.
2. Those outputs feed back into the `A0, A1, A2` inputs of **`U2` (`74LS283` 4-Bit Full Adder)**.
3. Whenever a coin button is pressed, `U2` adds the coin value (`B0` or `B1`) to the stored balance (`A`) and presents the new sum on `S0, S1, S2`, which connect directly to `U3`'s data inputs `D0, D1, D2`.
4. On the rising edge of `CLK`, `U3` latches the new sum as the updated balance.

### C. Clock Generation & Coin Lockout (`U1:A: 74LS32` + `U4:A: 74LS08`)
* **`U1:A` (`74LS32` OR Gate):** Produces a HIGH pulse whenever *either* the Rs. 5 or Rs. 10 button is pressed (`COIN_5 OR COIN_10`).
* **`U4:A` (`74LS08` AND Gate):** Gates that clock pulse using the comparator's `QA<B` output:
  $$\text{CLK} = (\text{COIN\_5} + \text{COIN\_10}) \cdot (Q_{A<B})$$
  * When `Balance < Rs. 15`, `QA<B = 1`, allowing the clock pulse through to update `U3`.
  * The instant `Balance` reaches Rs. 15 (`011`) or Rs. 20 (`100`), `QA<B` drops to `0`. `U4:A` stays locked at `0`, blocking all subsequent coin presses until Reset is pressed.

### D. Decision Logic & Indicators (`U5: 74LS85` + `U1:B: 74LS32`)
**`U5` (`74LS85` 4-Bit Magnitude Comparator)** compares the stored balance `A = (0, Q2, Q1, Q0)` against the hardwired target price `B = 0011` (`3` units = Rs. 15), with cascading inputs tied to `A<B = 0`, `A=B = 1`, `A>B = 0`:
* **`QA<B` (Pin 7):** HIGH for Rs. 0, 5, 10 → lights **Red LED (`D1`)** and enables `U4:A` (coin acceptance).
* **`QA=B` (Pin 6):** HIGH for Rs. 15 → feeds `U1:B` to light **Green LED (`D2`)**.
* **`QA>B` (Pin 5):** HIGH for Rs. 20 → lights **Yellow LED (`D3`)** (Rs. 5 change) and feeds `U1:B` to also keep **Green LED (`D2`)** lit.
* **`U1:B` (`74LS32` OR Gate):** Computes `Dispense = (QA=B) OR (QA>B)` so the Green LED turns on for both exact payment (Rs. 15) and overpayment (Rs. 20).

### E. Zero-Gate Binary-to-BCD Display Mapping (`7SEG-BCD`)
For any 3-bit stored value $N = 4Q_2 + 2Q_1 + Q_0$, the actual Rupee value is:
$$5N = 20Q_2 + 10Q_1 + 5Q_0 = 10(2Q_2 + Q_1) + 5Q_0$$

This splits directly into the two decimal digits with **no extra decoder gates**:
* **Tens Digit (`2Q2 + Q1`):** Takes values `0`, `1`, or `2` (`0000`, `0001`, `0010`).
* **Units Digit (`5Q0`):** Equals `0` (`0000`) when $Q_0 = 0$, and `5` (`0101`) when $Q_0 = 1$. Wiring `Q0` to both the `4` and `1` BCD inputs produces `0` or `5` automatically.

*(Note: Proteus `7SEG-BCD` pins are ordered **MSB to LSB (`8, 4, 2, 1`) from left to right**.)*

---

## 5. Finite State Machine (FSM) State Table

| Present State (`Q2 Q1 Q0`) | Balance | Next State (`Rs. 5`) | Next State (`Rs. 10`) | Red (`D1`) | Green (`D2`) | Yellow (`D3`) | Coin Lockout |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `000` | Rs. 0 | `001` (Rs. 5) | `010` (Rs. 10) | ON | OFF | OFF | Unlocked |
| `001` | Rs. 5 | `010` (Rs. 10) | `011` (Rs. 15) | ON | OFF | OFF | Unlocked |
| `010` | Rs. 10 | `011` (Rs. 15) | `100` (Rs. 20) | ON | OFF | OFF | Unlocked |
| `011` | Rs. 15 | `011` (Locked) | `011` (Locked) | OFF | ON | OFF | **Locked** |
| `100` | Rs. 20 | `100` (Locked) | `100` (Locked) | OFF | ON | ON | **Locked** |

*Pressing **Reset (`MR = 0`)** from any state asynchronously returns the circuit to `000` (Rs. 0).*

---

## 6. Components List (Bill of Materials)

| Designator | Proteus Component | Qty | Role |
| :--- | :--- | :---: | :--- |
| `U1:A`, `U1:B` | `74LS32` | 1 IC (2 gates) | Coin clock trigger OR gate & Dispense LED OR gate |
| `U2` | `74LS283` | 1 | 4-Bit Binary Full Adder |
| `U3` | `74LS174` | 1 | Hex D Flip-Flop Register (with Active-Low Clear) |
| `U4:A` | `74LS08` | 1 IC (1 gate) | Coin Lockout AND gate |
| `U5` | `74LS85` | 1 | 4-Bit Magnitude Comparator |
| Displays | `7SEG-BCD` | 2 | Tens & Units BCD 7-Segment Displays |
| `D1`, `D2`, `D3` | `LED-RED`, `LED-GREEN`, `LED-YELLOW` | 3 | Insufficient Funds, Dispense, Change Indicators |
| `SW1`, `SW2`, `SW3` | `BUTTON` | 3 | Rs. 5 Coin, Rs. 10 Coin, Reset |
| `R1`, `R2` | `RES` (`470Ω`) | 2 | TTL Pull-down resistors for coin buttons |
| `R3` | `RES` (`10kΩ`) | 1 | Pull-up resistor for active-low Reset |
| `R4`, `R5`, `R6` | `RES` (`330Ω`) | 3 | Current-limiting resistors for LEDs |

---

## 7. Pin-by-Pin Wiring Reference

| Component | Pin(s) | Connected To |
| :--- | :--- | :--- |
| **Rs. 5 Button & `R1` (`470Ω`)** | Left / Right of Button | `+5V` / Node `COIN_5` → `R1` → `GND` |
| **Rs. 10 Button & `R2` (`470Ω`)** | Left / Right of Button | `+5V` / Node `COIN_10` → `R2` → `GND` |
| **Reset Button & `R3` (`10kΩ`)** | Left / Right of Button | `GND` / Node `RESET_N` → `R3` → `+5V` |
| **`U1:A` (`74LS32`)** | Pin `1`, Pin `2` → Pin `3` | `COIN_5`, `COIN_10` → `U4:A` Pin `1` |
| **`U4:A` (`74LS08`)** | Pin `1`, Pin `2` → Pin `3` | `U1:A` Pin `3`, `U5` Pin `7` (`QA<B`) → `U3` Pin `9` (`CLK`) |
| **`U2` (`74LS283`)** | `A0` (`5`), `A1` (`3`), `A2` (`14`), `A3` (`12`) | `Q0`, `Q1`, `Q2`, `GND` |
| | `B0` (`6`), `B1` (`2`), `B2` (`15`), `B3` (`11`), `C0` (`7`) | `COIN_5`, `COIN_10`, `GND`, `GND`, `GND` |
| | `S0` (`4`), `S1` (`1`), `S2` (`13`) | `U3` `D0` (`3`), `D1` (`4`), `D2` (`6`) *(S3, C4 unconnected)* |
| **`U3` (`74LS174`)** | `D0–D2` (`3, 4, 6`), `D3–D5` (`11, 13, 14`) | `U2` `S0–S2`, `GND` |
| | `CLK` (`9`), `MR` (`1`) | `U4:A` Pin `3`, `RESET_N` |
| | `Q0` (`2`), `Q1` (`5`), `Q2` (`7`) | Feedback to `U2` (`A0–A2`), `U5` (`A0–A2`), and Displays |
| **`U5` (`74LS85`)** | `A0–A2` (`10, 12, 13`), `A3` (`15`) | `Q0`, `Q1`, `Q2`, `GND` |
| | `B0–B1` (`9, 11`), `B2–B3` (`14, 1`) | `+5V` (B0, B1), `GND` (B2, B3) *(Target = `0011` = 3)* |
| | `A<B` (`2`), `A=B` (`3`), `A>B` (`4`) | `GND`, `+5V`, `GND` |
| | `QA<B` (`7`), `QA=B` (`6`), `QA>B` (`5`) | `U4:A` Pin `2` & `D1` / `U1:B` Pin `4` / `U1:B` Pin `5` & `D3` |
| **`U1:B` (`74LS32`)** | Pin `4`, Pin `5` → Pin `6` | `U5` Pin `6`, `U5` Pin `5` → `D2` (Green LED) |
| **TENS `7SEG-BCD`** | Pins `8, 4, 2, 1` (Left → Right) | `GND`, `GND`, `Q2`, `Q1` |
| **UNITS `7SEG-BCD`** | Pins `8, 4, 2, 1` (Left → Right) | `GND`, `Q0`, `GND`, `Q0` |
| **LEDs (`D1–D3`)** | Cathodes via `R4–R6` (`330Ω`) | `GND` |

---

## 8. Verified Simulation Test Cases

| Test Case | Input Sequence | Display Progression | Final LED States | Lockout Verified |
| :--- | :--- | :--- | :--- | :---: |
| **1. Initial Reset** | Press `Reset` | `00` | Red ON, Green OFF, Yellow OFF | Unlocked |
| **2. Exact (3 × Rs. 5)** | `Rs. 5` → `Rs. 5` → `Rs. 5` | `05` → `10` → `15` | Red OFF, **Green ON**, Yellow OFF | Locked after `15` |
| **3. Mixed (Rs. 5 + Rs. 10)** | `Reset` → `Rs. 5` → `Rs. 10` | `00` → `05` → `15` | Red OFF, **Green ON**, Yellow OFF | Locked after `15` |
| **4. Mixed (Rs. 10 + Rs. 5)** | `Reset` → `Rs. 10` → `Rs. 5` | `00` → `10` → `15` | Red OFF, **Green ON**, Yellow OFF | Locked after `15` |
| **5. Overpay (2 × Rs. 10)** | `Reset` → `Rs. 10` → `Rs. 10` | `00` → `10` → `20` | Red OFF, **Green ON**, **Yellow ON** | Locked after `20` |

---

## 9. DLD Concepts Demonstrated
* **Combinational Logic:** 4-bit binary addition (`74LS283`), 4-bit magnitude comparison (`74LS85`), gate-level control logic (`74LS32`, `74LS08`), and algebraic binary-to-BCD mapping.
* **Sequential Logic:** Positive-edge-triggered D flip-flop state register (`74LS174`) configured as a feedback accumulator with asynchronous active-low reset, realizing a 5-state Finite State Machine.
* **Hardware Interfacing:** TTL input current sourcing and pull-down resistor sizing (`470Ω`), active-low reset pull-up design (`10kΩ`), and LED current limiting (`330Ω`).