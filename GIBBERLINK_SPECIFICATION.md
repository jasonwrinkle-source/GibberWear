# GibberLink Protocol & Provisioning Specification
**Target Systems:** GibberWear (Wear OS Smartwatch) $\leftrightarrow$ Muse (Companion App / Web Client)  
**Document Version:** 1.3  
**Status:** Aligned with the GibberWear watch, 2026-11-15; transport primacy revised 2026-11-29 (Jason's ruling: BLE primary, GibberLink ultrasound fallback); §2 restructured 2026-11-29 into the logical message model with per-transport encodings (BLE v2 session/reliability fields adopted by Jason's ruling)  

---

## 1. Executive Summary & Objectives

The goal of this revision is to transition **GibberWear** from an un-attributed, broadcast-only utility into a **bi-directionally provisionable, multi-tenant wearable terminal**.

### Key System Principles:
1. **Primary Transport:** **Bluetooth Low Energy (BLE)** is the primary communication channel. It carries all participant-specific traffic — provisioning, prompts, and full rating payloads. (Revised 2026-11-29; GibberLink ultrasound held this place before.)
2. **Fallback Transport:** **GibberLink (Acoustic / GGWave Ultrasound)** mirrors all BLE protocol formats 1:1. It serves where BLE is unavailable — notably hosts without Web Bluetooth — and for unattributed broadcast signals that need no connection.
3. **No Hardcoded Autonomous Defaults:** The watch must **not** default to an autonomous 5-minute reminder loop. Check-in reminders are primarily initiated remotely by Muse, or governed by explicitly provisioned local timer intervals.
4. **Attributed Telemetry:** All telemetry emitted by the watch must carry a provisioned **User Identifier (`UID`)** so Muse can distinguish multiple senders in the same acoustic space.
5. **On-Watch Provisioning:** The watch receives its `UID`, display name, and operational timer parameters via a setup handshake over BLE or GibberLink.
6. **Addressed commands:** Every Muse → watch command carries an address: the provisioned profile key, or `ALL`. A command with no address is ignored. Treating a missing key as a broadcast is deprecated.
7. **Two-layer protocol:** Messages are defined once as a logical model (§2.0). BLE carries the full encoding; ultrasound carries a compact subset. Acoustic compactness never constrains the BLE encoding.

---

## 2. Message Model & Transport Encodings

The protocol is defined in two layers. The **logical model** (§2.0) defines each message once — its direction and its fields — independent of transport. Each transport then has an **encoding**: BLE carries the *full* encoding, every field explicitly present; the GibberLink ultrasound channel carries a *compact subset*, only the messages and fields its bandwidth admits. BLE is the authoritative channel: where a value could arrive by both, the BLE form is the record.

The compactness constraint belongs to the acoustic encoding only. Acoustic ultrasound via GGWave (Fast Ultrasound protocol, 48 kHz mono) operates with limited payload bandwidth (typically 8–16 bytes per burst), so acoustic payloads remain compact, ASCII-encoded, and delimiter-separated (`:`). No field is ever withheld from the BLE encoding to preserve acoustic compactness.

BLE encodings exist in two versions. **v1** is the original form of each message, as first specified. **v2** (this revision) appends the session and reliability fields of the logical model. The version is negotiated per watch at provisioning (§2E): the host speaks v2 to a watch only if the watch declared it, and a v1 watch in a v2 session receives v1 forms and answers in kind (§2A.2, legacy attribution). Acoustic encodings are unversioned — the compact subset is the same for every watch.

### 2.0 The logical model

| Message | Direction | Fields |
| :--- | :--- | :--- |
| Provisioning (`CFG`) | Muse → Watch | key, timer, display name, session id, session flag, protocol version |
| Provisioning ACK | Watch → Muse | key, protocol version |
| Rating prompt (`PROG`) | Muse → Watch | target, topic, widget, timeout, prompt id, flank, session id |
| Rating commit (`RATE`) | Watch → Muse | key, topic, per-pole values, watch timestamp, prompt id, session id, sequence number |
| Rating receipt (`RCV`) | Muse → Watch | key, prompt id + sequence number (session form) / watch timestamp (legacy form) |
| Check-in (`CHK`) | Muse → Watch | target or `ALL`, pulse kind |
| Heat sync (`HEAT`) | Muse → Watch | key, value, session id (in session) |
| Low power (`LPM`) | Muse → Watch | target, state |
| Gestures (`TAP`/`DBL`/`HLD`) | Watch → Muse | key, gesture, session id + sequence number (BLE, in session) |

Field meanings that recur:

- **Session id (`<SID>`)** — a short host-issued identifier for one session, bound to the watch at provisioning and echoed by session messages thereafter. A watch ignores a session message whose `<SID>` is not its provisioned session.
- **Sequence number (`<SEQ>`)** — a per-watch, per-session monotonic counter on watch → Muse BLE messages. It gives exact dedup identity, gap detection, and ordering within the device.
- **Prompt id (`<PID>`)** — issued by Muse with every `PROG`, unique within its session (`<SID>` + `<PID>` is globally unique). The watch stores it with the draft and returns it with the commit, so a rating names the exact prompt — and therefore the session, step, topic, and flank — it answers.
- **Flank (`<FLANK>`)** — `ADV` (advocacy) or `REC` (receptivity). The watch presents the two passes differently; the field exists so the wearer knows which question they are answering.

### A. Telemetry Payloads (Watch $\rightarrow$ Muse)

All transmissions from the watch carry the provisioned `UID`.

#### 1. Instant Touch & Motion Gestures
Format: `<UID>:<GESTURE>` — in a session over BLE, `<UID>:<GESTURE>:<SID>:<SEQ>`.

| Gesture Trigger | Payload Example (`UID=J1`) | Meaning |
| :--- | :--- | :--- |
| **Tap** (Center touch or wrist flip) | `J1:TAP` | Green — all good |
| **Double Tap** (Center or shake) | `J1:DBL` | Yellow — caution / mixed |
| **Hold** (Long press or vigorous shake) | `J1:HLD` | Red — stop |

#### 2. Rating commit (wrist roll)

Taps, drags, and crown turns only edit a draft on the watch. The draft is sent once, on a deliberate wrist roll. The draft belongs to the prompt that raised it: the watch stores the `<PID>`, `<FLANK>`, and `<SID>` of the `PROG` (§2D) alongside the topic and values.

BLE v2 format:

```text
RATE:<UID>:<TOPIC_ID>:<VALUES>:<TIMESTAMP_MS>:<PID>:<SID>:<SEQ>
```

BLE v1 (legacy) format: `RATE:<UID>:<TOPIC_ID>:<VALUES>:<TIMESTAMP_MS>`

- `<VALUES>` is a comma-separated list, one integer per pole of the widget on screen, pole 0 first.
- One ring, two rings, three rings, and the switchbox (`W2`) use `-100..+100`.
- The triad simplex (`W3`) and the radar widgets (`W4` through `W8`) use `0..100`.
- `<TOPIC_ID>` is the topic from the `PROG` that raised the draft. Swiping to another widget on the watch itself (a local debug path) uses the placeholder `debug-widget-cycle` and carries no `<PID>`.

Three-ring v2 example (enjoyment, heat, endurance):

```text
RATE:eve:top-kink-impact:80,60,-20:1731638415200:P0042:K7X2QD:17
```

Those three poles are not sent as separate `E` / `H` / `N` chirps on each crown detent.

**Identity and attribution.** A v2 rating's identity is (`<SID>`, `<UID>`, `<SEQ>`); Muse records the first arrival and silently discards repeats. Its attribution is its `<PID>` — exact, never inferred from timing. A v1 rating's identity is (`<UID>`, topic, `<TIMESTAMP_MS>`), and a v1 rating received inside a session is attributed by the host's prompt ledger and labelled legacy-attributed in the record.

#### 3. Compact ultrasound form of the same commit

```text
R:<UID>:<HASH4>:<HEX_VALUES>
```

- `<HASH4>` is the low 16 bits of FNV-1a over `<TOPIC_ID>`, four uppercase hex characters.
- Each pole is one hex nibble (`0`..`F`).
- On a `0..100` widget, `0` is nibble `0` and `100` is nibble `F`.
- On a `-100..+100` widget, `-100` is nibble `0`, `0` is nibble `8`, and `+100` is nibble `F`.

The full `RATE` line goes out over BLE only — it is never chirped (it exceeds what a chirp can carry). The compact form above is the version played as an ultrasound chirp, with the same GGWave parameters as `ACK:<key>:CFG`: protocol `p=4` (ultrasound fast), 48 kHz mono, encode volume 70. The microphone is paused while the chirp plays, then listening starts again.

The compact form is a **non-session** encoding: it carries no prompt id, session id, or sequence number, because it cannot. In session mode (§2E, `FLAGS` = `S`) the watch does **not** emit it for a rating — a session commit waits in the outbox for BLE (§2A.4). Outside sessions it remains the acoustic fallback for a commit made with no BLE connection.

#### 4. Rating receipt (Muse $\rightarrow$ Watch)

BLE notifications are unconfirmed — a watch cannot tell whether its `RATE` arrived. So Muse confirms every rating it records:

```text
RCV:<UID>:<PID>:<SEQ>          (session form)
RCV:<UID>:<TIMESTAMP_MS>       (legacy form)
```

- The session form echoes the commit's `<PID>` and `<SEQ>`, so the watch can match the receipt to the exact outbox entry. The legacy form echoes the commit's `<TIMESTAMP_MS>` and is used outside sessions and for v1 commits.
- The watch keeps each committed `RATE` in a small outbox until its `RCV` arrives, and re-sends an unconfirmed `RATE` when BLE reconnects and again after a short delay. A later commit never overwrites an unconfirmed earlier one.
- A commit is not considered safely delivered until its `RCV` arrives.
- `RCV` travels over BLE only; it has no acoustic encoding. A commit made with no BLE connection stands on the compact form (§2A.3) until BLE returns and the outbox drains — outside session mode. In session mode there is no acoustic stand-in: the outbox is the only path.

*(e.g., `RCV:eve:P0042:17`, or legacy `RCV:eve:1731638415200`)*

---

### B. Remote Control & Check-In Signals (Muse $\rightarrow$ Watch)

Muse sends signals to initiate physical check-ins on the wearer.

Format: `CHK:<TARGET_UID>:<TYPE>`

| Field | Values | Description |
| :--- | :--- | :--- |
| `TARGET_UID` | Alphanumeric (e.g. `J1`, `01`, `ALL`) | Only the matching watch responds (`ALL` for broadcast). |
| `TYPE` | `P` (Pulse) | Single gentle haptic vibration pulse (150ms) + display `✓ ♥`. |
| `TYPE` | `T` (Timer) | Double haptic vibration pulse (100ms / 100ms) + display `✓ ⏱`. |

*Examples:*
- `CHK:J1:P` $\rightarrow$ Watch `J1` vibrates once with heart symbol.
- `CHK:J1:T` $\rightarrow$ Watch `J1` vibrates twice with timer symbol.
- `CHK:ALL:T` $\rightarrow$ All nearby provisioned watches trigger double check-in.

Broadcast check-ins carry no session id: they are room signals, not session data, and both transports carry them identically.

### C. Low Power Mode Toggle (Muse $\rightarrow$ Watch)

To aggressively preserve battery life, Muse can disable the watch's microphone and ultrasound decoding engine when a reliable BLE link is present.

Format: `LPM:<TARGET>:<STATE>`

| Field | Values | Description |
| :--- | :--- | :--- |
| `<TARGET>` | Profile key or `ALL` | Only the matching watch responds (`ALL` for every watch). A missing target is ignored. |
| `<STATE>` | `1` or `ON` | Enable Low Power Mode. If BLE is connected, ultrasound listening stops immediately. |
| `<STATE>` | `0` or `OFF`| Disable Low Power Mode. Ultrasound listening resumes (always on). |

The older unkeyed form `LPM:1` / `LPM:ON` is ignored.

*Behavior:* The watch persists this state. If low power mode is on and the BLE link drops, the ultrasound engine restarts so the acoustic channel can still deliver.

---

### D. Rating prompt (Muse $\rightarrow$ Watch)

BLE v2 format:

```text
PROG:<TARGET_UID>:<TOPIC_ID>:<WIDGET>:<TIMEOUT_SEC>:<PID>:<FLANK>:<SID>
```

BLE v1 (legacy) format: `PROG:<TARGET_UID>:<TOPIC_ID>:<WIDGET>:<TIMEOUT_SEC>`

The watch shows `<WIDGET>`, stores `<TOPIC_ID>` for the next wrist roll, and clears the draft. With the v2 form it also stores the `<PID>`, `<FLANK>`, and `<SID>` with the draft (§2A.2). `<TARGET_UID>` must be `ALL` or the provisioned key. `<TIMEOUT_SEC>` is accepted and not yet used to dismiss the widget. `<FLANK>` is `ADV` or `REC`; the watch presents a receptivity prompt distinctly from an advocacy prompt, so the wearer knows which question is on screen.

`PROG` has no session acoustic encoding: rating participation is BLE-only. The v1 form may still be chirped outside sessions for non-session use.

| Widget code | Layout |
| :--- | :--- |
| `W1`, `R1`, `W1X1` | 1 concentric ring |
| `W1X2`, `R2` | 2 concentric rings |
| `W1X3`, `R3` | 3 concentric rings (enjoyment, heat, endurance) |
| `W2` | Split switchbox |
| `W3` | Barycentric triad |
| `W4` .. `W8` | Tetrad, pentad, hexad, heptad, octad |

*Example:* `PROG:eve:top-dietary-heptad:W7:90:P0043:ADV:K7X2QD`

### E. Device Provisioning / Programming Setup (Muse $\rightarrow$ Watch)

Used during initial onboarding or pairing to configure the watch without physical UI entry, and at the start of every session to bind the watch to that session.

Muse sends this today (v1 forms):

```text
CFG:<KEY>:<TIMER_SEC>
```

Also accepted, when the middle field is not an integer:

```text
CFG:<KEY>:<DISPLAY_NAME>:<TIMER_SEC>
```

The v2 form appends the session and version fields to the long form:

```text
CFG:<KEY>:<DISPLAY_NAME>:<TIMER_SEC>:<SID>:<FLAGS>:<V>
```

| Parameter | Type / Constraints | Description |
| :--- | :--- | :--- |
| `<KEY>` | Short ASCII key | Profile key the watch puts on every outgoing payload (e.g. `eve`, `adam`). For a session, this is the participant's ephemeral session key. |
| `<DISPLAY_NAME>` | Optional ASCII | Accepted in the longer form. Not shown on the watch yet. May be empty in the v2 form. |
| `<TIMER_SEC>` | Integer (seconds) | **`0`** disables the local reminder.<br>**`> 0`** is the reminder interval (e.g. `300` = 5 min). |
| `<SID>` | Short ASCII | The session this provisioning binds the watch to. Absent outside sessions. |
| `<FLAGS>` | ASCII letters | `S` = session mode: rating values are never emitted acoustically; commits wait in the outbox for BLE (§2A.3–4). Absent = non-session behaviour. |
| `<V>` | Integer | The protocol version Muse speaks (`2` for this revision). |

*Examples:*
- `CFG:eve:300` $\rightarrow$ Key `eve`, 5-minute local reminder.
- `CFG:eve:0` $\rightarrow$ Key `eve`, reminders only when Muse sends `CHK`.
- `CFG:J1:Jason:0` $\rightarrow$ Key `J1`, timer off. `Jason` is ignored until the face shows a display name.
- `CFG:s4-07::0:K7X2QD:S:2` $\rightarrow$ Session key `s4-07`, bound to session `K7X2QD`, session mode on, host speaks v2.
- `CFG:ALL:300` $\rightarrow$ Every watch sets its timer to 300 seconds and keeps its own key. Each watch answers `ACK:<its key>:CFG`.
- `CFG:300` or `CFG:` with no key is ignored.

#### Provisioning Handshake Acknowledgment (Watch $\rightarrow$ Muse)
When the watch successfully parses and persists the `CFG` message, it immediately emits:
```text
ACK:<UID>:CFG:<V>
```
The `<V>` echoes the highest protocol version the **watch** speaks; a v1 watch omits it and is treated as version 1. Muse negotiates per watch: it uses v2 encodings with a watch only when that watch's ACK declared version 2. *(e.g., `ACK:J1:CFG:2`)*, allowing Muse to confirm that programming succeeded and which protocol the watch speaks.

#### Heat sync (Muse $\rightarrow$ Watch)
After the heat-popover setup is confirmed, Muse sends the profile's current heat about 1.5 seconds later:

```text
HEAT:<KEY>:<VALUE>            (legacy / non-session)
HEAT:<KEY>:<VALUE>:<SID>      (in session, over BLE)
```

`<VALUE>` is an integer from −100 to +100. The watch sets the heat ring (pole 1 on W1x2 and W1x3) and keeps that value across restarts. It does not transmit a rating or an ACK. `<KEY>` must be `ALL` or the provisioned profile key. A missing key is ignored. In session, a `HEAT` whose `<SID>` is not the watch's provisioned session is ignored. A `HEAT` that arrives while a rating draft is open is **parked** — stored, not applied to the open draft — and applied when the draft resolves.

*Example:* `HEAT:eve:40`

---
## 3. Watch Runtime Behavior & State Machine

```mermaid
stateDiagram-v2
    [*] --> Unprovisioned: App First Launch
    
    Unprovisioned --> Unprovisioned: Receive Non-matching Signals (Ignored)
    Unprovisioned --> Provisioned: Receive CFG:<KEY>:<TIMER_SEC>
    
    state Provisioned {
        [*] --> IdleListening
        
        IdleListening --> ReactiveCheckIn: Receive CHK:<UID>:<TYPE>
        ReactiveCheckIn --> IdleListening: Haptic pulse + visual icon (3s)
        
        IdleListening --> AutonomousTimer: If TIMER_SEC > 0 and timeout elapsed
        AutonomousTimer --> IdleListening: Haptic double pulse (✓ ⏱)
        
        IdleListening --> Transmitting: Tap, flip, shake, hold, or wrist roll
        Transmitting --> IdleListening: Emit TAP / DBL / HLD, or RATE on a roll
    }
    
    Provisioned --> Provisioned: Receive new CFG (Overrides config)
```

### Persistence
- Configuration parameters (`UID`, `displayName`, `timerSec`) must be stored in on-device persistent storage (`SharedPreferences` or `EncryptedSharedPreferences`).
- App cold-starts retain the last provisioned configuration.

---

## 4. Multi-Channel Transport Architecture

### Channel 1: Bluetooth Low Energy (Primary)
- Carries the **full encodings** of §2 (v2 where negotiated, v1 otherwise).
- **Service UUID:** `0000FFF0-0000-1000-8000-00805F9B34FB` (GibberLink BLE Service)
- **Characteristics:**
  - **Telemetry TX (Notify):** Emits outgoing attributed payloads (`eve:TAP`, `RATE:eve:...`).
  - **Control RX (Write):** Accepts incoming commands (`CFG:...`, `CHK:...`, `LPM:...`, `PROG:...`, `HEAT:...`).
- Payload parsing logic is identical between BLE and GibberLink.

### Channel 2: GibberLink Ultrasound (Fallback & Redundancy)
- Carries the **compact acoustic subset** of §2 only.
- **Protocol:** GGWave Audio (Fast Ultrasound mode, center carrier frequency ~18–20 kHz).
- **Sampling Rate:** 48 kHz mono.
- **Hardware Requirements:**
  - Watch Speaker for transmission.
  - Watch Microphone (`android.permission.RECORD_AUDIO`) active in foreground for listening.

---

## 5. Coordination & Alignment Checklist for Muse

Before finalizing implementation, please confirm the following protocol details:

1. [x] **UID Character Set & Length:** Confirm whether `1–4` alphanumeric characters (e.g. `[A-Za-z0-9]{1,4}`) is sufficient for your database schema.
   - Settled (owner ruling, 2026-11-30): confirmed — UIDs are 1–4 alphanumeric characters (`[A-Za-z0-9]{1,4}`). Implementation note: the watch's CFG handling currently accepts any non-empty key; enforcing this pattern is code work, tracked with the watch defects in the GibberWear queue.
2. [x] **Display Name Length:** Confirm maximum length (recommended: max 8–10 characters to fit cleanly above Wear OS dial rings).
   - Settled (verified against the code, 2026-11-30): not applicable — the longer CFG form's display name is parsed but never stored or rendered; the watch face shows only the profile key, uppercased. No display-name length limit is needed.
3. [x] **Acoustic Synthesis on Watch:** 
   - *Option A (Recommended):* Embed GGWave native C++ library via NDK on the watch to synthesize dynamic `<UID>:...` WAV audio in real time.
   - *Option B:* Muse sends pre-computed sound tokens or restricts UIDs to a fixed static table.
   - Settled (verified against the code, 2026-11-30): Option A — the GGWave native codec is embedded and used on the watch (GibberLinkEngine).
4. [x] **Microphone Duty-Cycle:** Does Muse expect the watch to continuously listen in the foreground, or only during active sessions / pairing modes to preserve watch battery?
   - Settled (verified against the code, 2026-11-30): as built — the watch listens whenever low-power mode is off or BLE is disconnected; listening stops in low-power mode with BLE connected, and when the app pauses.
5. [x] **Confirmation Handshake:** The watch sends `ACK:<key>:CFG` over ultrasound and BLE after it saves a `CFG` message.
