# 8 × 1-bit Register File — Transistor-Level Design in SKY130

![Cadence Virtuoso](https://img.shields.io/badge/Cadence-Virtuoso%20IC23.1-c4122f)
![Spectre](https://img.shields.io/badge/Simulation-Spectre%2023.1-555)
![PDK](https://img.shields.io/badge/PDK-SkyWater%20SKY130%20(1.8%20V)-2f6fb3)
![Status](https://img.shields.io/badge/43--cycle%20test-0%20mismatches%20(tt%2Fss%2Fff)-2ea44f)

An 8-word × 1-bit register file designed at the transistor level in Cadence Virtuoso with the SkyWater SKY130 PDK. Every block is a custom cell built around a **dynamic master–slave D flip-flop**: the write-address decoder, the per-register load-enable logic and the read multiplexer. The register file has one synchronous write port and one asynchronous read port, uses **236 transistors**, and runs correctly at **1 GHz** at the tt, ss and ff corners.

> The decoder of this design was also laid out by hand, then verified with DRC, LVS, parasitic extraction and post-layout simulation. See the companion repository **[3-to-8 Decoder — Full-Custom Layout](https://github.com/seungyunlee118/3-to-8-Decode-VLSI-Design)**.

## Key results

| Metric | Result |
|---|---|
| Organization | 8 words × 1 bit, 1 write port + 1 read port |
| Transistor count | 236 (DEC3to8 86 + 8 × REG1 112 + MUX8 38) |
| Clock | 1 GHz, complementary CLK / CLKB |
| Functional test | 43 clock cycles, **0 mismatches** at tt, ss and ff |
| Read access time (R → Dout, max) | 197 ps (ff) · 305 ps (tt) · 496 ps (ss) |
| Decoder settling time (max) | 123 ps (ff) · 168 ps (tt) · 243 ps (ss) |
| Write clock-to-Q (tt) | 68 ps (LH) / 74 ps (HL) |
| Average power (tt, 1 GHz) | 122 µW (VDD supply only) |

## Architecture

<p align="center"><img src="docs/images/architecture.svg" width="860" alt="Register file block diagram"></p>

- **Write (synchronous).** When `WE = 1`, the decoder raises the one line `WEi` selected by `A[2:0]`, and register *i* loads `Din` at the next rising edge of `CLK`. When `WE = 0`, all eight lines stay low and every register keeps its value.
- **Read (asynchronous).** The multiplexer connects the register selected by `R[2:0]` to `Dout` as soon as `R` changes, without waiting for the clock. A read and a write can happen in the same cycle.
- **Clock.** `CLK` and `CLKB` come from two ideal complementary sources, so the two phases have no skew.

## Design decisions

**1. Hold a value by feeding Q back, not by gating the clock.**
Each register is a load-enable flip-flop: a MUX2 in front of the DFF passes `Din` when `WE = 1` and its own `Q` when `WE = 0`.
- The dynamic DFF stores data as charge on floating nodes, which leaks away if the DFF is not clocked. Reloading `Q` every cycle refreshes those nodes, so a register can hold its value for any number of cycles.
- No logic sits in the clock path, so there is no extra delay between `CLK` and `CLKB` and no risk of clock glitches.
- The cost is 6 extra transistors per register (MUX2 + INV), 14 in total.

**2. WE gates the decoder itself.** Each AND4 combines `WE` with one address combination, so `WEi = WE · (A == i)`. When `WE = 0`, no register can be written, whatever the address inputs do.

**3. The read mux is a transmission-gate tree, followed by a buffer.** Seven MUX2 cells form a 3-level binary tree (`R0` selects within pairs, `R1` between pairs, `R2` makes the final choice). The selected bit passes through three transmission gates in series. They add resistance and have no drive of their own, so two inverters restore a full-swing output without inverting the data.

**4. Sizing.** All devices use L = 0.15 µm. Inverters are 2 : 1 (nMOS 0.84 µm, pMOS 1.68 µm) to roughly balance rise and fall. The series nMOS stack of the AND4 was not widened: the decoder has 0.75 ns from an address change to the clock edge and settles in under 0.25 ns, so extra speed is not needed.

## Cell hierarchy

| Cell | Function | Transistors | Sizing (W) |
|---|---|---:|---|
| `INV` | Inverter | 2 | n 0.84 µm, p 1.68 µm |
| `AND4` | NAND4 followed by an INV | 10 | NAND4 n and p 0.84 µm |
| `MUX2` | 2 : 1 mux from two transmission gates (Y = I0 when S = 0, I1 when S = 1) | 4 | n and p 0.84 µm |
| `Project1` | Dynamic master–slave DFF (2 TGs + 2 INVs) | 8 | from the DFF design |
| `REG1` | One register: INV + MUX2 + DFF | 14 | – |
| `DEC3to8` | 3-to-8 decoder with enable: 3 INV + 8 AND4 | 86 | – |
| `MUX8` | 8-to-1 mux: 3 INV + 7 MUX2 + 2-INV output buffer | 38 | – |
| `RF8x1` | Top level: DEC3to8 + 8 × REG1 + MUX8 | **236** | – |

## Schematics

**Basic cells**

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/sch_inv.png" alt="INV schematic"><br><sub><b>INV</b></sub></td>
    <td align="center" width="40%"><img src="docs/images/sch_and4.png" alt="AND4 schematic"><br><sub><b>AND4</b>: four series nMOS, four parallel pMOS, then an INV</sub></td>
    <td align="center" width="35%"><img src="docs/images/sch_mux2.png" alt="MUX2 schematic"><br><sub><b>MUX2</b>: two transmission gates</sub></td>
  </tr>
</table>

**Storage element: dynamic DFF (8 transistors)**

<p align="center"><img src="docs/images/sch_dff_dynamic.png" width="760" alt="Dynamic DFF schematic"></p>

The master transmission gate is open while `CLK = 0`, and the slave transmission gate opens on the rising edge, so the flip-flop is positive-edge triggered.

**Register cell (REG1)**

<p align="center"><img src="docs/images/sch_reg1.png" width="760" alt="REG1 schematic"></p>

**Write-address decoder (DEC3to8)**

<p align="center"><img src="docs/images/sch_dec3to8.png" width="760" alt="DEC3to8 schematic"></p>

Three inverters make `A0B`–`A2B`. Each AND4 takes `WE` on `IN0` and one true/complement combination of `A2`, `A1`, `A0` on `IN1`–`IN3`. For example, `WE5 = WE · A2 · A1B · A0`.

**Read multiplexer (MUX8)**

<p align="center"><img src="docs/images/sch_mux8.png" width="860" alt="MUX8 schematic"></p>

**Top level (RF8x1)**

<p align="center"><img src="docs/images/sch_rf8x1.png" width="860" alt="RF8x1 top-level schematic"></p>

The blocks connect through net labels: `WE0`–`WE7` run from the decoder to the registers, and `Q0`–`Q7` run from the registers to the mux. `Din`, `CLK` and `CLKB` are shared by all eight registers.

## Verification

All simulations use Spectre in ADE Explorer, SKY130 at 1.8 V and 27 °C, with 50 ps input edges and a 5 fF load on every output.

### 1. Block tests

**Decoder.** The address inputs are `vpulse` sources whose periods double from bit to bit, so they count through all eight addresses like a binary counter. `WE` is low for the first pass and high for the second.

<table>
  <tr>
    <td align="center" width="45%"><img src="docs/images/tb_dec3to8.png" alt="Decoder testbench"><br><sub>Testbench TB_DEC3to8</sub></td>
    <td align="center" width="55%"><img src="docs/images/sim_dec3to8.png" alt="Decoder simulation"><br><sub>Address 0 → 7 twice: first with WE = 0, then with WE = 1</sub></td>
  </tr>
</table>

- With `WE = 0`, all eight outputs stay low at every address, so the enable works.
- With `WE = 1`, exactly one output is high at a time, in the order `WE0` → `WE7`: the outputs are one-hot and in the right order.
- Small spikes at some address changes stay far below the switching threshold. They are harmless in any case, because a register samples `WEi` only at the clock edge, 0.75 ns after the address changes.

**Multiplexer.** The data inputs are tied to `Q0`–`Q7 = 1 0 1 1 1 0 1 0` while `R2 R1 R0` counts from 000 to 111.

<table>
  <tr>
    <td align="center" width="45%"><img src="docs/images/tb_mux8.png" alt="MUX8 testbench"><br><sub>Testbench TB_MUX8</sub></td>
    <td align="center" width="55%"><img src="docs/images/sim_mux8.png" alt="MUX8 simulation"><br><sub>Y reproduces 1 0 1 1 1 0 1 0</sub></td>
  </tr>
</table>

The pattern was chosen so that a wiring error in the select lines would show up. If two select lines were swapped, or one were stuck at 0 or 1, at least one address would select an input with the opposite value. For example, swapping `R0` and `R2` would select `Q4 = 1` at address 001 instead of `Q1 = 0`.

### 2. Full register-file test (43 cycles)

<p align="center"><img src="docs/images/tb_rf.png" width="860" alt="TB_RF testbench"></p>

- `CLK` / `CLKB`: complementary 1 GHz sources. Rising edges fall at 0.5, 1.5, 2.5, … ns.
- `Din`, `WE`, `A2`–`A0`, `R2`–`R0`: `vpwlf` sources that read one stimulus file each. Every input changes 0.25 ns after a rising edge, so it is stable for 0.75 ns before the next edge.

**Test plan** (one vector per clock cycle; patterns are listed from register 0 to register 7):

| Phase | Time (ns) | WE | Operation | What it checks |
|---|---|:-:|---|---|
| W1 | 0–8 | 1 | Write `P1 = 1 0 1 1 0 0 1 0` to registers 0 → 7. Each cycle also reads the register written just before. | Every register can be written; read and write in the same cycle |
| R1 | 8–16 | 0 | Read registers 0 → 7. `A` and `Din` keep changing, with `Din` = inverse of the stored bit. | Read-back, and no false write while `WE = 0` |
| W2 | 16–24 | 1 | Write the complement `P2 = 0 1 0 0 1 1 0 1` in reverse order, 7 → 0. | Every register stores both 0 and 1; only the addressed register changes |
| R2 | 24–32 | 0 | Read in a scrambled order: 5, 2, 7, 0, 3, 6, 1, 4. | `Dout` follows the address, not the order of the writes |
| W3 | 32–35 | 1 | Write register 3 three times in a row (1, 0, 1) while reading register 3. | Back-to-back writes; the asynchronous read follows each write |
| R3 | 35–43 | 0 | Final read of registers 0 → 7. | Final state |

Three choices make the test hard to pass by accident:
- **`Din` is the inverse of the stored bit during reads.** Any false write would flip a register and show up immediately.
- **W2 writes the complement in reverse order.** Every register flips once, one per clock edge, from `Q7` down to `Q0`.
- **R2 reads in a scrambled order.** If the read order matched the write order, a circuit that ignored the address and simply replayed the writes would produce the same `Dout`.

**Results**

<p align="center"><img src="docs/images/sim_rf_full.png" width="900" alt="Full register-file simulation"></p>
<p align="center"><sub>0–43 ns: CLK, WE, Din, Dout and the eight stored bits Q0–Q7</sub></p>

| After phase | Stored Q0 … Q7 | Next read (address order) | Dout sequence | Result |
|---|---|---|---|:-:|
| W1 (8 ns) | 1 0 1 1 0 0 1 0 | R1 (0 → 7) | 1 0 1 1 0 0 1 0 | ✅ Match |
| W2 (24 ns) | 0 1 0 0 1 1 0 1 | R2 (5, 2, 7, 0, 3, 6, 1, 4) | 1 0 1 0 0 0 1 1 | ✅ Match |
| W3 (35 ns) | 0 1 0 1 1 1 0 1 | R3 (0 → 7) | 0 1 0 1 1 1 0 1 | ✅ Match |

`Dout` is listed in read order. For R2 it is `Q5, Q2, Q7, Q0, Q3, Q6, Q1, Q4`: the same bits as the stored word, in a different order.

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/sim_rf_w2.png" alt="Zoom on the reverse-order write"><br><sub>13–26 ns: end of R1 and the reverse-order write W2. Exactly one Q changes at each clock edge.</sub></td>
    <td align="center" width="50%"><img src="docs/images/sim_rf_w3.png" alt="Zoom on W3 and R3"><br><sub>28–41 ns: end of R2, three writes to register 3 (W3), and the final read R3</sub></td>
  </tr>
</table>

- **No overwrite of other registers.** During writes, only the addressed `Q` changes at each edge. During reads, no `Q` changes although `A` and `Din` keep switching against the stored data. The largest disturbance is a brief dip to 1.43 V for a stored 1 and a rise to 0.31 V for a stored 0, caused by coupling. Both stay far from the 0.9 V threshold and recover within a fraction of a nanosecond.
- **Back-to-back operation.** In W3, register 3 is written 1, 0, 1 on three consecutive edges (32.5, 33.5 and 34.5 ns). `Q3` follows each write, and `Dout` follows `Q3` about 0.2 ns later because the read path is asynchronous.

### 3. Timing and power at 1 GHz

| Metric | ss | tt | ff |
|---|---:|---:|---:|
| Functional check (43 cycles) | 0 mismatches | 0 mismatches | 0 mismatches |
| Decoder settling after an input change (max) | 243 ps | 168 ps | 123 ps |
| Read access, R change → Dout (max) | 496 ps | 305 ps | 197 ps |
| Write clock-to-Q, LH / HL (max) | – | 68 / 74 ps | – |
| Average power, 1–43 ns | 126.4 µW | 122.2 µW | 119.4 µW |

- **Write path.** Inputs settle 0.75 ns before the clock edge. The decoder needs at most 243 ps even at ss, which leaves about 0.5 ns for the MUX2 in front of each DFF and the DFF setup time.
- **Read path.** It is purely combinational. Its worst access time (496 ps at ss) is well below the 1 ns clock period.
- **Clock-to-Q.** At most 74 ps, close to the 60 / 77 ps of the stand-alone DFF, because each `Q` drives only one MUX2 input in its own register and one in MUX8.
- **Power.** Measured from the VDD source only. The clock lines are driven by the ideal clock sources, so their power is not included.

## Scope and limitations

- The register file is verified at the schematic level. The decoder was laid out and extracted separately ([companion repository](https://github.com/seungyunlee118/3-to-8-Decode-VLSI-Design)); the full register file was not laid out.
- The registers have no reset. Before the first write they start from arbitrary values set by the DC operating point.
- Clock power, and the setup and hold times of the register, were not characterized.

## Tools

| Purpose | Tool |
|---|---|
| Schematic entry | Cadence Virtuoso IC23.1 |
| Simulation | Spectre 23.1 in ADE Explorer |
| Technology | SkyWater SKY130, `nfet_01v8` / `pfet_01v8`, 1.8 V |
| Corners | tt (27 °C), ss, ff |

## Repository structure

```
.
├── README.md
├── cadence/
│   ├── cds.lib         # library definitions (paths from environment variables)
│   └── project/        # OpenAccess library: schematics, symbols, testbenches, ADE setups
│       ├── RF8x1  REG1  DEC3to8  MUX8          # top level and blocks
│       ├── Project1  MUX2  AND4  INV           # dynamic DFF and gates
│       └── TB_RF  TB_MUX8  TB_DEC3to8          # testbenches
├── netlist/
│   └── RF8x1.cdl       # hierarchical CDL netlist, readable without Virtuoso
├── stimulus/
│   ├── *.pwl           # input waveforms of the 43-cycle test
│   └── test_plan.txt   # address, data, expected Dout and register contents per cycle
└── docs/
    └── images/         # block diagram, schematics, testbenches, waveforms
```

### Opening the library

1. Set `SKY130_PDK_ROOT` to a Virtuoso SKY130 PDK that provides the library `sky130_fd_pr_main`. The PDK is not included here.
2. Start Virtuoso in `cadence/`. `cds.lib` defines the library `project`; keep this name, because the schematics refer to their cells by it.
3. In `TB_RF`, point the eight `vpwlf` sources (A0–A2, R0–R2, WE, Din) to the files in `stimulus/`. They store absolute paths from the original machine.
4. In the ADE setup (`maestro` view), set the model file to `sky130.lib.spice` of your PDK, section `tt`, `ss` or `ff`.

## Author

**Seungyun Lee** — VLSI Design course final project, Fall 2026
