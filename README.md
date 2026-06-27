# KUKA KR10 R1100 sixx — Beckhoff TwinSAFE / FSoE Commissioning Project

TwinCAT 3 / TwinSAFE project for integrating a **KUKA KR10 R1100 sixx** (KRC4 compact,
KSS 8.3.26) with a **Beckhoff TwinSAFE safety system** over **FSoE (Safety over EtherCAT)**,
using the KUKA **EL6695-1001** EtherCAT bridge.

The project drives the KUKA safety input bits to TRUE so the robot clears its external
safety stops (NOT-HALT, Sicherheitshalt, Sicherer Betriebshalt) and enables drive motion.

---

## ⚠️ Safety note — read first

> This project was committed during **commissioning**. <!-- EDIT: confirm the line below -->
> The E-stop inputs were **forced/bypassed for functional testing** so the FSoE chain could
> be brought up without the physical E-stop wired.
>
> **Before any production use:** wire the PILZ E-stop back to the `safeAnd` block, then
> validate the full safety chain — trigger the E-stop, confirm the robot stops, and confirm
> the TwinSAFE group / `safeAnd` goes to the **SAFE** state in the online view. Do not deploy
> as-is. Forcing safety inputs disables the protective function.

---

## Hardware topology

**PLC side (TwinSAFE master)**

```
CX7000 (EtherCAT master)
  └─ EK1200
       └─ EL6910   (TwinSAFE Logic, FSoE master)
            └─ EL1904   (safe digital inputs — PILZ 2-channel E-stop + acknowledge)
                 └─ EK1110
                      └─ Box (KRC4 secondary EL6695-1001)   ← FSoE bridge, secondary side
```

**Robot side**

```
KRC4 compact (KSS 8.3.26)
  └─ SYS-X44 extension bus
       └─ EK1100
            └─ EL6695-1001 (primary)   ← configured in WorkVisual
```

The EL6695-1001 is the **KUKA-specific** variant of the Beckhoff EtherCAT bridge (note the
`-1001` suffix and KUKA logo in the WorkVisual catalog). The KRC4 is wired to the **primary**
side; the Beckhoff PLC to the **secondary** side.

---

## Software / firmware versions

| Component            | Version                                   |
|----------------------|-------------------------------------------|
| Robot                | KUKA KR10 R1100 sixx                       |
| Controller           | KRC4 compact                               |
| KSS                  | 8.3.26                                      |
| WorkVisual           | 6.0  <!-- EDIT: confirm 6.0 vs 6.1 -->     |
| TwinCAT 3 (XAE)      | Build 4026.21                              |
| CX7000 image         | TC/RTOS                                     |
| FSoE Safe Address    | **8504** (from KRC4 safety config)         |

---

## Device / alias list

**EtherCAT I/O tree (TwinCAT)**

- CX7000 (EtherCAT master)
- EK1200
- EL6910 — TwinSAFE Logic
- EL1904 — 4 safe digital inputs
- EK1110
- Box: KRC4 secondary EL6695-1001 (Module 2 = Safety Data, 8 Byte)

**TwinSAFE alias devices (TwinSafeGroup1)**

- `EL 6695-10001, 8 Bytes.sds` — robot connection, type `0x00000104` (Safety Roboter,
  Safety Data Bitf, 8 Byte). Exposes individual **named** bits (e.g. `FSOE Out D_0_NHE`).
- `EL1904, 4 digital inputs_1.sds` — safe inputs (E-stop / acknowledge)
- `ErrorAcknowledgement.sds` — group Err Ack port
- `RunStop.sds` — group Run/Stop port

---

## How it works

1. A standard PLC program (`SafetyControl` / `MAIN`) drives two GVL variables mapped
   `AT %Q*`: `RunStop := TRUE` and `ErrAck := TRUE`. These feed the TwinSAFE group's
   **Run/Stop** and **Err Ack** group ports.
2. Inside `TwinSafeGroup1`, a `safeAnd` block (`FBAnd1`) gates the output. Its inputs are
   the E-stop channels from the EL1904 (`EStop1`, `EStop2`).
3. The `safeAnd` output (`SafeOut`) is **multi-mapped** onto the robot output bits:
   `RES_1`, `NHE`, `BS`, `QBS`, `SHS1`, `SHS2`, `SBH`.
4. When the group reaches **RUN** and `SafeOut` is TRUE, the bits go TRUE over FSoE, and
   the KRC4 clears its external safety stops.

---

## KUKA safety output bits (the ones that must go TRUE)

| Bit (Byte.Bit) | Name      | Meaning                          |
|----------------|-----------|----------------------------------|
| 0.0            | RES_1     | Reserved (KUKA expects HIGH)     |
| 0.1            | NHE       | NOT-HALT extern OK               |
| 0.2            | BS        | Bedienerschutz (operator guard)  |
| 0.3            | QBS       | Quittierung Bedienerschutz       |
| 0.4            | SHS1      | Sicherer Halt 1                  |
| 0.5            | SHS2      | Sicherer Halt 2                  |
| 1.1            | SBH       | Sicherer Betriebshalt            |

---

## Gotchas (the hard-won lessons)

- **FSoE Safe Address ≠ EtherCAT station address.** WorkVisual's "Allgemein" tab showed
  EtherCAT address `1002`, but the actual **FSoE Safety ID was `8504`** — found on the
  SmartPAD under **Sicherheitskonfiguration → Kommunikationsparameter → EtherCAT Safety ID**.
  The alias device's *Safe Address* (Linking tab) must match `8504` exactly. With the wrong
  value the connection sticks at `0x65 (Session)` with *"Slave reports Failsafe Value active /
  StartUp"* and never reaches `0x68 (Data)`.

- **Re-deploy and activate the KUKA-side safety config.** Even with a correct master config
  and matching address, the robot would not accept the FSoE connection until the WorkVisual
  project was **re-loaded onto the KRC4 controller**. That was what flipped the connection
  from `Session` to `Data`.

- **Use the named-bit robot alias device** (`0x00000104 - Safety Roboter, Safety Data Bitf,
  8 Byte`), *not* the imported `KUKA_KRC4` device. The named-bit device exposes individual
  bits (`FSOE Out D_0_NHE`, etc.); the imported device only exposes UINT words
  (`FSOE Data_0..3`), which you cannot map bit-wise.

- **Cross-link the connection.** On the alias device Linking tab:
  - **Input → Linked to** → Box → **Outputs** → `FSOE` (the whole 19-byte object)
  - **Output → Linked to** → Box → **Inputs** → `FSOE` (whole object)
  - Leave the **Alias Device** field empty.
  - Set **Message Size = 19 Bytes (8 Bytes Safe Data)** on both Input and Output, or you get
    a 6-vs-19-byte size mismatch when linking.

- **Connection tab settings:** Mode `FSoE master`, Type `None`, Watchdog `100 ms`,
  `COM ERR Ack` left **empty**.

- **There is no "Constant TRUE" block in TwinSAFE.** A constant-high signal is produced from
  function-block logic (e.g. a `safeAnd`/`safeOr` arrangement) — and safety FB inputs cannot
  simply be driven from a non-safe standard PLC variable the way `RunStop`/`ErrAck` can.

- **Connection state cheat-sheet (Safety Project Online View):**
  - `0x65 (Session)` / `StartUp` → handshake started, **not** exchanging data yet
  - `0x68 (Data)` → connection up, real data flowing ✅
  - Group `In Run = 1` + `safeAnd` not in SAFE → outputs actually driven

---

## Credits / reference

The Custom-FSoE-Connection wiring pattern and the multi-bit `TRUE` mapping approach were
reverse-engineered with help from
**[EspenTeigen/Kuka-KR-C4-commissioning](https://github.com/EspenTeigen/Kuka-KR-C4-commissioning)**,
which served as a working reference project for KRC4 + Beckhoff + EL6695-1001 + FSoE.

---

## Repo contents

- `*.sln` / `*.tsproj` — TwinCAT 3 solution and project
- TwinSAFE project (`TwinSafeGroup1`, alias devices, mapping)
- PLC project (`SafetyControl`, GVL, `MAIN`)

> Note: the WorkVisual `.wvs` robot-side project is configured separately on the KRC4 and is
> not part of this TwinCAT solution. FSoE Safety ID on the robot side = **8504**.
