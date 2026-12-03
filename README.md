# PlateLED — V1

Open-source illumination for 96-well plates using blue, violet, UVA or UVB LEDs on a **9 mm grid**, with opaque partitions between wells.

- [Driver](Driver/PlateLED_Driver_500mA.kicad_pro): **220 × 150 mm**, four layers, 24 outputs, Pico 2 USB control.
- [LED panel](LED_Panel/PlateLED_96W_48V.kicad_pro): **160 × 100 mm**, 96 LEDs; **12 × 8 or 24 × 4** series strings with shared 3535 thermal-pad footprints. **Intended construction: single-sided copper on an aluminium substrate, with white soldermask and heatsink cooling.**

<p><img src="images/driver.png" width="49%" alt="Driver PCB 3D view"> <img src="images/led-panel.png" width="49%" alt="LED panel PCB 3D view"></p>

*Driver (left), LED panel (right). Package bodies are illustrative.*

## Architecture

**48 V DC → XT30 → 7 A fuse → 24 [TPS922052DYYR](https://www.ti.com/lit/ds/symlink/tps922052.pdf) regulators → common-positive LED panel.** Supply sizing: **48 V / 300 W**. A RECOM R-78HB5.0-0.5 powers the Pico 2. No reverse-polarity protection.

Per channel: **500 mA nominal full scale** with a **0.400 Ω shunt** (~520 mA at tolerance limits), **100 µH SRP1770TA-101M**, **400 kHz** (59 kΩ FSET), **2 × 10 µF / 100 V + 100 nF**, and 47 kΩ LED bleeder.

Twelve **ADIM** signals control paired outputs **CH01/13 … CH12/24**: 1 kHz logic PWM sets current amplitude, approximately **1.95 mA/step**. Two enable groups default disabled during reset/flashing. A 40-pin ribbon carries power, outputs and I²C.

The panel's **24LC02BT-I/OT EEPROM** stores LED identity, string arrangement, **maximum current**, calibration and version/CRC. Firmware must validate this profile before enabling outputs. Firmware is not included.

## Selected LEDs

Indicative Mouser prices: **€/LED, 100+ units, excluding VAT/shipping**, **3 December 2026**.

| Target | Manufacturer / selected part | Manufacturer wavelength | Absolute CW max. | Vf min / typ / max; test current | Mouser €/LED |
|---|---|---|---:|---|---:|
| 470 nm | American Bright [AB-PL3535C470-3VX3](https://www.mouser.fr/fr/ProductDetail/American-Bright-LED/AB-PL3535C470-3VX3) | 465 nm typical **dominant**; 455–475 nm | 800 mA | 2.85 / 3.10 / 3.60 V; 350 mA | 0.611 |
| 365 nm | Würth [15335337AA350](https://www.mouser.fr/fr/ProductDetail/Wurth-Elektronik/15335337AA350) | 365 nm typical **peak**; no guaranteed min/max specified | 700 mA | 3.40 / 3.80 / 4.40 V; 500 mA | 9.57 |
| 310 nm | Luminus [XBT-3535-UV-A130H-M-CB-300-00](https://www.mouser.com/en/ProductDetail/Luminus-Devices/XBT-3535-UV-A130H-M-CB-300-00?qs=IKkN%2F947nfCah%2FvUXVr1TQ%3D%3D) | 308 nm family; **300–315 nm** ordering range | **225 mA** | 5.00 / 5.60 / 7.00 V; 150 mA | [9.94](https://eu.mouser.com/fr/c/optoelectronics/led-lighting/leds-light-emitting-diodes/uv-leds/?packaging=Cut+Tape&pg=2) |
| 418 nm | Luminus [SST-10-UV-A130-G415-00](https://www.mouser.fr/fr/ProductDetail/Luminus-Devices/SST-10-UV-A130-G415-00) | 415 nm typical peak; **410–420 nm** ordering range | 1,500 mA | 2.80 / 3.20 / 4.00 V; 500 mA | 2.18 |

Thermally derate these absolute maxima; use **≤150 mA initially for UVB**. Exact 470/310/418 nm peaks are not guaranteed. Datasheets: [American Bright](https://www.mouser.com/datasheet/3/1402/1/AB_PL3535CXXX_3VX3.pdf), [Würth](https://www.we-online.com/components/products/datasheet/15335337AA350.pdf), [XBT](https://download.luminus.com/datasheets/Luminus_XBT-3535-UV-Mini-308_Datasheet.pdf), [SST-10](https://download.luminus.com/datasheets/Luminus_SST-10-UV_Datasheet.pdf).

## Light output and current estimates

Well-centre estimates assume **2 cm distance**, isolated wells, 130° emission, **70–100% transmission** and proportional light output/current. Actual plate transmission and whole-well uniformity are unknown.

| Target | Irradiance | Suggested strings | Estimated LED current | Approx. 96-LED power¹ | LED ripple at target² |
|---|---:|---|---:|---:|---|
| 470 nm | **24 mW/cm² × 10 s = 240 mJ/cm²** | 12 × 8 | **251–442 mA** | 75–132 W | **~4–7 mApp (~1–3%)**, illustrative CCM model |
| 365 nm | 2.95 mW/cm² | 12 × 8 | **16–42 mA** | 6–15 W | Not yet measured² |
| 310 nm | 190–530 µW/cm² | 24 × 4 | **16–63 mA** | 9–34 W | Not yet measured² |
| 418 nm | 6.8 mW/cm² | 12 × 8 | **51–75 mA** | 16–23 W | Not yet measured² |

¹ Typical Vf; excludes driver losses. Blue radiant power is approximated from lumens. Violet predictions are below the specified **200 mA CW range** and require characterization.

² Ripple is peak-to-peak. Model: **10–20 µF effective capacitance**, 2 Ω string differential resistance, 20 mΩ ESR. At low settings the capacitors can maintain LED current between inductor pulses; actual LED ripple and continuity remain unmeasured.

## Assembly and ordering

[mouser-order.csv](mouser-order.csv): **one driver + four panels**, including spares: **110 LEDs per wavelength**, **7 PCB headers**, **4 matching IDC sockets** (two cables). [assembly-bom.csv](assembly-bom.csv) maps parts to references and FIT/DNP populations. Separately buy **2 × [XT30PW-M from TME](https://www.tme.eu/gb/details/xt30pw-m/dc-power-connectors/amass/)**; raw ribbon cable and PSU are also excluded.

**12 channels:** fit R101–R112 (1206 0 Ω), omit R201–R212/R301–R312 and disable CH13–CH24. **24 channels:** omit R101–R112 and fit R201–R212/R301–R312. Never fit both alternatives. The BOMs use 12 channels for blue/UVA/violet and 24 for UVB. Choose the **LED-specific paste profile** before stencil export; `NoPaste` has no LED paste apertures.

## Author and licence

**© 2026 Thomas Flayols and LAAS-CNRS.** Original hardware designs and documentation are released under the **[CERN Open Hardware Licence v2 — Permissive (CERN-OHL-P-2.0)](LICENSE.txt)**.
