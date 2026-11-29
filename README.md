# GibberWear

A Wear OS companion terminal for the GibberLink protocol. The watch receives
rating prompts from the host web app, lets the wearer compose a rating
privately on the watch face, and transmits it only when the wearer commits it
with a deliberate wrist roll. It also sends simple gesture signals
(green / yellow / red) at any time.

The watch is a generic GibberLink terminal: it holds no profile logic beyond
its provisioned key and one synced heat value. All session logic lives on the
host.

**Protocol truth:** `GIBBERLINK_SPECIFICATION.md` (message formats,
provisioning, transport) and `GIBBERWEAR_RATINGS_WIDGET_SPECIFICATION.md`
(widget geometry and choreography). Live work is tracked in
`ACTIVE-QUEUE.md`.

## Transports

Two channels carry identical payload formats:

- **GibberLink ultrasound (primary):** GGWave protocol `p=4` (ultrasound
  fast), 48 kHz mono, encode volume 70. The microphone pauses while a chirp
  plays, then listening resumes.
- **Bluetooth Low Energy (fallback & mirror):** GATT service
  `0000FFF0-0000-1000-8000-00805F9B34FB`, write characteristic `...FFF1`
  (host → watch), notify characteristic `...FFF2` (watch → host).

Full `RATE` payloads are long and go over BLE; ultrasound carries the
compact high-density form (`R:<KEY>:<HASH4>:<HEX>`, one nibble per pole).

## Provisioning

The host provisions the watch over either channel:

- `CFG:<key>:<timer-sec>` (or `CFG:<key>:<name>:<timer-sec>`) sets the
  watch's identity key and check-in timer. The watch persists both and
  answers `ACK:<key>:CFG`. A keyless CFG is ignored; `CFG:ALL:...` sets the
  timer on every watch while each keeps its own key.
- `HEAT:<key>:<value>` (sent ~1.5 s after the ACK) syncs the profile's
  current heat onto the heat ring; it is not a rating and transmits nothing.
- `LPM:<key|ALL>:<0|1>` toggles Low Power Mode: with LPM on and BLE
  connected, ultrasound listening stops to save battery; if BLE drops,
  listening restarts.

## Rating flow

1. The host sends `PROG:<target>:<topic-id>:<widget>:<timeout>`; the watch
   wakes with a haptic pulse and shows that topic's widget, draft cleared.
2. The wearer composes in the **draft state** — taps, drags, and crown turns
   edit locally and transmit nothing.
3. A **wrist roll** commits: an elbow raise (gyro X held past threshold) or
   a forearm twist (gyro Y snap), detected by `WristGestureDetector` with
   rejection tuning against walking and ordinary gesturing.
4. On commit the watch sends
   `RATE:<key>:<topic-id>:<values>:<timestamp-ms>` over BLE and the compact
   form over ultrasound, flashes "✓ RATED", and speaks a short confirmation.

Discarding a draft is silent: swipe to another widget or let the prompt pass
and nothing was ever sent.

### Widgets

All geometries from the ratings widget specification are implemented
(`app/gibberwear/ui/`):

| Code | Widget | Poles | Range |
| :--- | :--- | :--- | :--- |
| `W1` / `R1` | Monopole ring | 1 | −100…+100 |
| `W1x2` / `R2` | Two concentric rings | 2 | −100…+100 |
| `W1x3` / `R3` | Three concentric rings (enjoyment, heat, endurance) | 3 | −100…+100 |
| `W2` | Split switchbox | 2 | −100…+100 |
| `W3` | Barycentric triad (simplex, renormalized to sum 100) | 3 | 0…100 |
| `W4`–`W8` | Tetrad / pentad / hexad / heptad / octad radars | 4–8 | 0…100 |

The crown fine-tunes the focused pole; touch selects and drags; swiping
cycles widgets on the watch itself (those ratings carry the placeholder
topic `debug-widget-cycle`).

## Gesture signals and check-ins

Attributed one-letter-cost signals, sent immediately (no draft):

| Gesture | Payload | Meaning |
| :--- | :--- | :--- |
| Tap / wrist flick | `<key>:TAP` | Green — all good |
| Double tap / shake | `<key>:DBL` | Yellow — caution / mixed |
| Long press / vigorous sustained shake | `<key>:HLD` | Red — stop |

Bound-wrist equivalents are built in: flick = tap, shake = double tap,
sustained shake = hold, elbow raise or forearm twist = wrist roll.

The host can also prompt a check-in: `CHK:<key|ALL>:<P>` (single haptic
pulse, ✓ ♥) or `:<T>` (double pulse, ✓ ⏱). If the provisioned timer is
non-zero, the watch additionally prompts on its own interval.

Pre-generated metric chirps (`E`/`H`/`N` + value quantised to 10s, in
`res/raw/`) remain as local audio fallbacks for the gesture signals.

## Not yet implemented

- **Choreography:** `CH_CLR` / `CH_ADD` / `CH_ARM` timed prompt schedules
  and `SYNC` time pulses are specified in the widget specification but are
  not in the watch's message handler yet (ACTIVE-QUEUE item 1).
- **Automated tests:** none yet (ACTIVE-QUEUE item 10).

## Files

- `app/src/main/java/app/gibberwear/MainActivity.kt` — UI, message handler
  (CFG / PROG / CHK / HEAT / LPM), draft state, wrist-roll commit.
- `app/src/main/java/app/gibberwear/GibberLinkEngine.kt` — GGWave ultrasound
  send/listen.
- `app/src/main/java/app/gibberwear/BleServer.kt` — BLE GATT server and
  advertiser.
- `app/src/main/java/app/gibberwear/MetricChirp.kt` — compact `R:` encoder
  (FNV-1a topic hash, nibble mapping), value quantisation, chirp lookup.
- `app/src/main/java/app/gibberwear/WristGestureDetector.kt` — IMU gesture
  and wrist-roll detection.
- `app/src/main/java/app/gibberwear/GestureSpeaker.kt` — spoken
  confirmations.
- `app/src/main/java/app/gibberwear/HapticReminder.kt` — check-in haptics.
- `app/src/main/java/app/gibberwear/ChirpPlayer.kt` — pre-generated chirp
  playback.
- `app/src/main/java/app/gibberwear/ui/` — widget geometry and rendering
  (`WidgetType`, `WidgetGeometry`, `RadialWidgets`, `PolygonWidgets`,
  `RadarWidgets`).
- `app/src/main/res/raw/chirp_*.wav` — pre-generated GGWave chirps
  (3 gesture + 33 metric-value).

## Build and run

Package `app.gibberwear`. compileSdk 35, minSdk 30, targetSdk 35. Gradle
8.13, AGP 8.13.0, Kotlin 2.1.20. Regular Compose only (no
`androidx.wear.compose` dependency).

1. Open the project in Android Studio and let Gradle sync. Point Gradle at
   **Java 21** (the Kotlin plugin cannot parse the IDE's bundled Java 25):
   set the Gradle JDK in Settings → Build Tools → Gradle, or
   `org.gradle.java.home` in `gradle.properties`.
2. The emulator does not run on ChromeOS — deploy to the physical watch.
   On the watch: Settings → Developer options → ADB debugging and Debug
   over Wi-Fi on. Then `adb pair <watch-IP>:<pairing-port>`,
   `adb connect <watch-IP>:<connect-port>`, pick the watch in the device
   dropdown, and Run.

Build outputs (`app/build/`, `.gradle/`) are git-ignored and not tracked.
