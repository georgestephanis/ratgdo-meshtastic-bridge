# PCB: garage node carrier board (v1)

⚠ **Designed, not built.** The board passes EasyEDA's DRC and every net is routed, but no board has been
fabricated, assembled or connected to an opener yet. Treat everything below as untested until someone reports back.

The board carries an **ESP32 DevKit V1 (30-pin)** in female sockets and holds the opener interface (circuit B,
three BC337 stages; see [hardware.md](hardware.md#circuit-b-bc337-npn-the-pcb-circuit)) and a 12 V → 5 V supply
underneath it. It's the garage node for either topology. Option B (ESP-NOW) needs nothing else; option A (wired)
connects the radio to H2.

- Gerbers: [`pcb/ratgdo-mesh-bridge-v1-gerber.zip`](../pcb/ratgdo-mesh-bridge-v1-gerber.zip) (EasyEDA Std export,
  upload as-is)
- Source: EasyEDA Std project "MeshtasticRatGDO" (schematic `Sheet_1`, `PCB_MeshtasticRatGDO`). It lives in
  EasyEDA's cloud, not in this repo.

## Board

| | |
|---|---|
| Size | 47 × 61.5 mm (4.48 sq in), 2 layers, 1.6 mm |
| Tracks | 0.25 mm signals; 0.5 mm for 12 V, the regulator in and out, 5V and GND |
| Pours | GND on both layers, stopping 3 mm short of the antenna edge |
| Vias | none |
| Clearance | 0.152 mm (6 mil) default, 0.2 mm on power nets; the pours keep 0.3 mm |
| Smallest drill | 0.7 mm (TO-92 and capacitor leads) |

Orientation, looking at the top:

- **Left edge:** the DevKit's antenna end. The module's PCB antenna hangs past the edge, clear of copper, for ESP-NOW range.
- **Right edge:** the DevKit's USB end, so a cable plugs in from outside a case with nothing tall in its path.
- **Bottom edge:** CN1 (opener) and CN2 (12 V in). Their wire openings face out.

⚠ The edges assume the USB connector's face sits about 6.4 mm past pin 15 and the antenna end at least 5 mm past
pin 1. DevKit clones vary; measure yours.

## Parts

| Ref | Part | Notes |
|---|---|---|
| U7 | 1×15 female header, 2.54 mm, 8.5 mm tall (e.g. PM254V-11-15-H85) | DevKit top row if the rows are **1.0 in** (25.4 mm) apart |
| U8 | same, **alternate** | Use instead of U7 if the rows are **0.9 in** (22.86 mm) apart. Fit U7 **or** U8, never both. |
| U6 | same | DevKit bottom row (VIN, GND) |
| Q1–Q3 | BC337 (TO-92) | TX, RX, obstruction |
| R1, R2 | 1k, 10k | TX base resistor, base pull-down |
| R3, R4, R5 | 47k, 10k, 10k | RX base resistor, base pull-down, collector pull-up to 3V3 |
| R6, R7, R8 | 22k ⚠, 10k, 10k | Obstruction base resistor, base pull-down, collector pull-up to 3V3 |
| D1 | 1N5819 | Reverse-polarity protection on the 12 V input |
| D2 | 1N5819 | Isolates the regulator from USB 5 V |
| U3 | 5 V 0.5 A switching regulator, 7805 SIP-3 pinout | K7805-500R3 (LCSC C382184) or R-78E5.0-0.5. The 1 A versions fit too. |
| C1, C2 | 10 µF 50 V electrolytic, 5 mm | Regulator input and output |
| CN1 | 3-pin terminal, 5.08 mm pitch | Opener RED / WHT / BLK. Either a **KF301-5.0-3P** screw terminal or a **KF2EDGR-5.08-3P** header + KF2EDGK plug; both fit the footprint. |
| CN2 | 2-pin terminal, 5.08 mm pitch | +12V / GND, same choice of part |
| H1 | 1×8 male header (optional) | All signals, for wiring a DevKit or another board by hand instead of using the sockets |
| H2 | 1×4 male header (optional) | Radio serial for option A (5V, GND, TX2, RX2) |

The resistors are axial with 10.16 mm (0.4 in) pitch. Parts under the DevKit must stay under about 11 mm (8.5 mm
socket plus the DevKit's header spacer). Resistors and TO-92s fit; the capacitors and regulator sit outside the
DevKit for that reason.

**Terminal choice:** the screw terminal (about $0.14) is simplest. The pluggable kind costs about the same once
you add the plug (≈ $0.15–0.20, estimated) and lets you unplug the board without unscrewing the opener wires.

## Connections

| DevKit pin | Net | Goes to |
|---|---|---|
| D2 (GPIO2) | BUS_TX | R1 → Q1 base. Q1 pulls RED low. |
| D4 (GPIO4) | BUS_RX | Q2 collector (RED → R3 → Q2 base) |
| D15 (GPIO15) | OBST | Q3 collector (BLACK → R6 → Q3 base) |
| TX2 (GPIO17) | MESH_TX | H1, H2 ("TX2>RXD": to the radio's serial RXD) |
| RX2 (GPIO16) | MESH_RX | H1, H2 ("RX2<TXD": from the radio's serial TXD) |
| 3V3 | 3V3 | R5, R8 pull-ups, H1 |
| VIN | 5V | D2 cathode, H1, H2 |
| GND | GND | WHITE, 12 V GND, everything else |

These match `firmware/boards/esp32-devkit-v1.yaml`, so no firmware change is needed. Every connected DevKit pin is
labelled on the silkscreen next to the socket. ⚠ Check your DevKit's pin order against those labels before
plugging it in.

## Power

```
CN2 +12V ──D1──┬── U3 in   U3 out ──┬──D2──▶ 5V ── DevKit VIN, H1/H2 5V
               C1                   C2
CN2 GND ───────┴────────────────────┴──────── GND
```

- Power the board from **either** CN2 (12 V) **or** the DevKit's USB, or both at once. D2 stops USB from feeding the
  regulator's output. ⚠ Most DevKit V1 boards also have a diode between USB 5 V and VIN, which stops 12 V-derived
  5 V from back-feeding the USB host. Check yours if you'll have both connected to a computer.
- VIN gets about 4.6 V (5 V minus D2's drop). The DevKit's 3.3 V regulator is fine with that.
- For the 12 V source, see [Powering the garage node](hardware.md#powering-the-garage-node): the battery-backup
  connector or a 12 V adapter. **Not the red wire.**

## Before ordering

1. **Meter BLACK to WHITE** on your opener (and ideally scope it). R6/R7 (22k/10k) are a guess; the obstruction
   input on the installed node reads `blocked` all the time, and the fix may be different values here. See the
   obstruction note in [hardware.md](hardware.md#circuit-b-bc337-npn-the-pcb-circuit).
2. **Measure your DevKit:** the row spacing (U7 or U8), the pin order, and the USB and antenna overhang.
3. **Check regulator stock.** The K7805-500R3 at LCSC (C382184) was out of stock in November 2026.

## Ordering

The zip is EasyEDA's Gerber export, unmodified: copper (`.GTL`/`.GBL`), solder mask (`.GTS`/`.GBS`), top
silkscreen (`.GTO`), outline (`.GKO`), a document layer (`.GDL`, not used for fabrication) and Excellon drill files.
`Drill_PTH_Through.DRL` holds all 98 holes; `Drill_PTH_Through_Via.DRL` is empty, because the board has no vias. There
is no bottom silkscreen and no paste layer, which a through-hole board doesn't need.

The copper gaps go down to 0.152 mm (6 mil) in a few places, where a track passes close to a pad or another track.
Every fab listed here can make that, but take care not to bridge those spots when soldering. Rerouting at 8 mil would
widen them.

- **[OSH Park](https://oshpark.com/)** (US, ships free, three boards per order at $5 per sq in): about **$22 for
  three** at this size. Upload the zip and check every layer in their preview, especially that the outline and both
  drill files were recognised. Their minimums are 6 mil track and gap and 10 mil drill. The tracks and drills are well above that; the default
  clearance is **exactly** 6 mil, so the board meets their gap rule with no margin. EasyEDA's DRC passed at that
  setting.
- **PCBWay / JLCPCB:** about **$18–19 landed for ten** boards to the US with the cheapest shipping (quotes from
  November 2026: $5 for the boards, about $13 shipping, 8–12 days). JLCPCB adds US duty at checkout (12.5% of the board
  value). Shipping is most of the cost; express runs $30–36. Worth it if you want more than three boards.

After ordering, check the preview's rendered silkscreen against the [Parts](#parts) table: U7 and U8 are both
populated in the drawing, but only one should get a socket.

## Assembly order

1. Resistors, then D1 and D2 (band to the marked end), then Q1–Q3 (flat face matches the outline).
2. U3, C1 and C2 (watch polarity), CN1 and CN2.
3. Power up from CN2 with **no DevKit fitted**. Check about 4.6 V between H1's 5V and GND pins.
4. The sockets: U7 **or** U8, and U6. Tip: plug the sockets onto the DevKit, set it in place, then solder, so the
   rows end up parallel.
5. Before connecting the opener, run `firmware/bench-loopback.yaml` with the fake bus from
   [hardware.md](hardware.md#bench-test-without-an-opener) wired to CN1.
