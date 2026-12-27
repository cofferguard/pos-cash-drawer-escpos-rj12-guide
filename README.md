# POS Cash Drawer Integration Reference: ESC/POS Kick Commands, RJ11/RJ12 Solenoid Voltage & Euro Tray Sizing

Technical quick-reference maintained by **Coffer Guard** ([cgcashdrawer.com](https://www.cgcashdrawer.com/)) for POS software developers, system integrators, and retail hardware distributors across Europe and global markets.

---

## 1. Standard ESC/POS Cash Drawer Kick Command (`ESC p`)

Most thermal receipt printers (Epson TM-T88 / TM-m30, Star TSP143 / mC-Print3 in ESC/POS mode, and compatible printers) trigger an RJ11/RJ12 cash drawer through the `ESC p` pulse command.

### Command Format

```text
ASCII:   ESC   p    m    t1   t2
Hex:     1B    70   00   19   FA
Decimal: 27   112   0    25   250
```

| Byte | Parameter | Typical Value | Technical Meaning |
| :---: | :--- | :--- | :--- |
| `m` | Connector pin | `0` (`0x00`) for Pin 2, or `1` (`0x01`) for Pin 5 | Selects which DK port pin receives the drive pulse. |
| `t1` | Pulse ON time | `25` (`0x19`) = `50 ms` (units of `2 ms`); heavily loaded coin trays or some 12V solenoids commonly use `50` (`0x32`) = `100 ms` | Duration the solenoid coil is energized. |
| `t2` | Pulse OFF time | `250` (`0xFA`) = `500 ms` (units of `2 ms`) | Minimum cooldown interval before the next pulse. |

### Pulse Timing Rules

- **Too short (`< 50 ms`)**: The solenoid plunger may fail to release cleanly when the coin tray is heavily loaded. For heavy coin loads or some 12V solenoids, test `100 ms` (`t1 = 50`, `0x32`) within the receipt printer's supported pulse limits.
- **Too long or stuck HIGH**: Continuous energization overheats the solenoid coil and shortens service life. Always keep `t1` and `t2` inside your receipt printer's datasheet limits.

### Minimal Python Example (Raw Byte Payload)

```python
# Standard ESC/POS kick pulse on Pin 2 (ON = 50 ms, OFF = 500 ms)
KICK_PIN2_50MS = bytes([0x1B, 0x70, 0x00, 0x19, 0xFA])

# Extended ON pulse (100 ms) commonly used for heavily loaded coin trays or some 12V solenoids
KICK_PIN2_100MS = bytes([0x1B, 0x70, 0x00, 0x32, 0xFA])

# Alternate kick pulse on Pin 5 (if printer/drawer is wired to Pin 5)
KICK_PIN5_50MS = bytes([0x1B, 0x70, 0x01, 0x19, 0xFA])
```

---

## 2. Solenoid Voltage & RJ11/RJ12 Wiring Checklist

Voltage mismatch is the most common cause of a cash drawer failing to open during a POS rollout.

1. **Solenoid voltage is model-dependent and fixed per order (not auto-sensing)**: Coffer Guard electric drawers are factory-configured to a model-dependent fixed **9V, 12V, or 24V DC** solenoid (specified per order, not auto-sensing). Note that **5 manual push-open models have no solenoid**.
2. **Match the receipt printer's DK port output**: Most Epson TM-series and Star receipt printers supply **24V DC** on the DK port, while some compact mobile terminals or dedicated kiosks output **12V DC** or **9V DC**. Verify the printer specification before ordering.
3. **Never substitute a random telephone cord**: Telephone cords often reverse pin pairs or omit the required conductors. Verify your printer's 6P6C RJ12 DK pinout (solenoid drive pins vs drawer-status micro-switch pins) before bulk deployment.
4. **Printerless tablet / mPOS setups**: When no receipt printer is installed, select either a zero-wiring manual push-open drawer (`CG-330T` / `CG-410T`, 2-position key lock, no solenoid) or an external trigger bridge (`CG-ACC-USB`, `CG-ACC-BT`, or `CG-ACC-RS`).

---

## 3. Euro Banknote Fit & Representative Drawer Sizing

European banknotes vary significantly in width:
- `€5`: `120 × 62 mm`
- `€10`: `127 × 67 mm`
- `€20`: `133 × 72 mm`
- `€50` / `€100` / `€200` (Europa series): width `77 mm`
- First-series `€100` / `€200` / `€500`: width `82 mm`

Do not assume a 5-bill tray holds all Euro denominations flat. Always confirm compartment inner widths on the model's 2D drawing at RFQ and allow practical clearance above nominal note width:

| Representative Model | Verified Footprint (W × D × H) | Tray Configuration (Catalog Spec) | Housing / Lid & Euro Fit Guidance | Product Link |
| :--- | :--- | :--- | :--- | :--- |
| **CG-330A** | `330 × 335 × 90 mm` | `4 Bills / 5 Coins (4B5C)` | Compact steel drawer; suitable for smaller denominations (`€5`–`€10`, selective `€20`), not for flat storage of `€50+` (`77/82 mm`). Confirm compartment drawing at RFQ. | [CG-330A](https://www.cgcashdrawer.com/products/cg-330a) |
| **CG-410A (4B)** | `410 × 415 × 100 mm` | `4 Bills / 8 Coins (4B8C)` | Classic 16-inch roller drawer; 4-bill wide layout accommodates full Euro set (`€5` through `€500`, including `77 mm` and `82 mm` notes). | [CG-410A](https://www.cgcashdrawer.com/products/cg-410a) |
| **CG-410A (5B)** | `410 × 415 × 100 mm` | `5 Bills / 8 Coins (5B8C)` | Narrow 5-bill tray (`5 × 67 mm` nominal): fits `€5` (`62 mm`), zero nominal clearance on `€10` (`67 mm`), does not fit `€20+` (`72 mm+`) flat. | [CG-410A](https://www.cgcashdrawer.com/products/cg-410a) |
| **CG-460A (5B)** | `460 × 465 × 100 mm` | `5 Bills / 5 or 8 Coins` | Extra-wide 18-inch heavy roller drawer with mixed-width 5-bill slots; verify per-slot widths on the 2D drawing before specifying `€50–€500` allocation. | [CG-460A](https://www.cgcashdrawer.com/products/cg-460a) |
| **CG-170** | `460 × 170 × 100 mm` | `6/7 Vertical Bills, 8 Coins` | Shallow counter flip-top (`Steel Housing, Brushed Stainless Lid Available`); vertical standing note compartments and dedicated 170 mm lockable inner till lid option. | [CG-170](https://www.cgcashdrawer.com/products/cg-170) |
| **CG-170M** | `460 × 170 × 100 mm` | `6/7 Vertical Bills, 8 Coins` | Modular quick-swap flip-top (`Matte-Black Body`, optional `Brushed Stainless Top Lid` and OEM Ivory White custom); dedicated 170 mm lockable steel inner till cover option. | [CG-170M](https://www.cgcashdrawer.com/products/cg-170m) |
| **CG-330T / CG-410T** | `330 × 335 × 90 mm` / `410 × 415 × 100 mm` | Manual push-open (no solenoid) | Zero-wiring mechanical release with 2-position key lock for mobile, pop-up, or printerless tablet POS counters. | [Manual Drawers](https://www.cgcashdrawer.com/products/manual-push-open) |

> **Mounting & Clearance Note**: Under-counter powder-coated cold-rolled steel brackets (`CG-ACC-BRK`) are series-matched (`330/335`, `405/4042`, `410/4141`); confirm compatibility for other widths at RFQ. Always verify counter pull-out travel and rear RJ11/RJ12 plug clearance against the specific model's 2D drawing before millwork cut-outs.

---

## 4. Official Links & B2B OEM Terms

- **Website**: https://www.cgcashdrawer.com/
- **German Portal (DE)**: https://www.cgcashdrawer.com/de
- **POS Compatibility Matrix**: https://www.cgcashdrawer.com/compatibility
- **54-SKU Catalog**: https://www.cgcashdrawer.com/products
- **Technical Datasheets (270 single-page datasheets + 5 full catalogs across EN/DE/ES/FR/TR)**: https://www.cgcashdrawer.com/downloads
- **B2B MOQ, Samples & OEM/ODM Terms**: https://www.cgcashdrawer.com/b2b-ordering-moq-samples-oem-terms
- **Contact**: `sales@cgcashdrawer.com` (Factory-direct from Suzhou, China; electric models factory-rated for 1,000,000+ cycles; 3 keys standard; 100-unit silkscreen logo MOQ; 2-year standard commercial warranty with spare parts shipped in next order after photo/video verification).
