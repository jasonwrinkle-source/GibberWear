# Active Work Queue — GibberWear

> **Working Scratchpad.** This file tracks in-flight jobs, queued items, and
> open investigations for the GibberWear watch app. It is designed to be
> updated, struck through, and pruned frequently as tasks clear.
>
> This queue is also the coordination surface between Jason (primary editor,
> Android Studio) and Clawdia's lane: she records findings, investigations,
> and completed work here, and picks up items Jason marks approved.

**Maintenance rule.** When you finish or settle an item listed here, strike it
(`~~...~~`) or mark it settled as part of that same work. Prune settled batches
periodically so this list reflects only live items; the record lives in git
history and Clawdia's memory.

**Standing rules for this repo.**
- Jason is the primary editor and works in Android Studio. Clawdia edits code
  only on items marked approved in this queue; investigations, documentation,
  and queue upkeep are always in her lane.
- Builds and installs run on Jason's Chromebook / Pixel Watch. Clawdia's VM
  has no Java or Android SDK, so her verification is code inspection unless
  she records otherwise.
- **Watch copy NEVER mentions sexcapades.io.** (Standing ruling, carried from
  the Sexcapades-Web queue's GibberWear track.)
- Protocol truth is split across two repos: `GIBBERLINK_SPECIFICATION.md`,
  `GIBBERWEAR_RATINGS_WIDGET_SPECIFICATION.md`, and
  `GIBBERWEAR-HANDSHAKE-BRIEF.md` exist as copies in BOTH this repo and
  Sexcapades-Web. They were verified byte-identical on 2026-11-29. Any edit to
  one copy must land in the other in the same pass.
- Protocol rulings already standing (from the Sexcapades-Web queue, item 3):
  profile KEY is the identifier; `CHK:<profile-key>:<P|T>`; `ALL` = broadcast;
  BLE UUID `0000FFF0-0000-1000-8000-00805F9B34FB`.

---

## 1. Active Priority Queue

Each item waits for Jason's kickoff; nothing here dispatches itself.

1. **Choreography packets not implemented (watch side):**
   - `GIBBERWEAR_RATINGS_WIDGET_SPECIFICATION.md` §6.2–6.3 specifies
     pre-scheduled prompt choreography (`CH_CLR` / `CH_ADD` / `CH_ARM`) and
     periodic `SYNC` time pulses.
   - Verified 2026-11-29 by Clawdia's code inspection: `MainActivity`'s
     message handler implements CFG / PROG / CHK / HEAT / LPM — there is no
     `CH_` or `SYNC` branch.
   - *Status:* OPEN — awaits Jason's priority call. (This is the piece that
     turns Scene Setter's plan into a timed prompt schedule across a room.)

2. ~~**Host-side sending — unverified**~~ — RESOLVED 2026-11-29 (Clawdia,
   code inspection of Sexcapades-Web `app/js/scene-sentinel.js` +
   `scene-sentinel/02-watch-link.js`):
   - The host sends **CFG, CHK, and HEAT only — never PROG.** `gwSendCfg`
     sends CFG over ultrasound + BLE and waits for `ACK:<key>:CFG`;
     HEAT is sent only after a CFG ACK (~1.5 s later) and only when a heat
     value was attached to that CFG send; CHK goes targeted or `CHK:ALL`.
     No `PROG:` payload is constructed anywhere in `app/js`, and there are
     no CH_/SYNC sends either. The host code states the design intent
     (~line 1241): the app holds the clock and fires check-in pulses — the
     watch is never asked to run a timer over GibberLink.
   - The watch side handles all five inbound types (CFG/PROG/CHK/HEAT/LPM);
     PROG handling is real but has no sender.
   - *Consequence:* live rating prompts cannot work until host-side PROG
     sending is built — it belongs alongside item 1 (watch choreography)
     as a Sexcapades-Web build item, not inside this repo. This corrects
     the premise stated earlier on 2026-11-29 (and in the feasibility
     docs' GibberWear addenda) that the host pushes PROG prompts today.

3. **Receptivity pass for Indaba use:**
   - `RATE` carries one value per pole. Live *advocacy* deltas are covered;
     live *receptivity* is not in the format as specified.
   - Options: a second prompted pass over the same topic ("now rate how open
     you are to each pole") or a widget/format extension.
   - Background: feasibility addenda in Sexcapades-Web
     `docs/adaptive-indaba-feasibility-2026-11-29.md`.
   - *Status:* OPEN — design question for Jason.

4. **Phones-as-receivers track (record lives in Sexcapades-Web queue item 3):**
   - Pointer only, to avoid a second record: Jason's 2026-11-28 musings on
     phones as GibberWear receivers, local-first ratings, WiFi same-network
     live updates, and the "movers strip" live view live there.
   - RULED there: QR code is the join path and respects the roster cap
     (first 5 free, 6th gets the $5/30-day window prompt). CONFIRMED there:
     the enjoyment meter is the live aggregate of the group's Enjoyment (E).
   - *Status:* tracked in Sexcapades-Web; this repo's queue picks it up if
     watch-side work falls out of it.

5. **Design constraint (ChatGPT, relayed by Jason 2026-11-29) + protocol
   revision question:**
   - *Constraint:* the Indaba should be able to learn about the conversation
     **without making participants feel observed** — collective metacognition
     without the sense of being measured. This is a design constraint on the
     architecture, not merely a privacy policy.
   - *Clawdia's assessment (2026-11-29, from code inspection):* the
     interaction layer already serves the constraint — draft state +
     deliberate wrist-roll commit means nothing is transmitted until the
     wearer chooses the moment. The identity/telemetry layer does not:
     attribution is mandatory and persistent (provisioned UID on every
     payload, stored across restarts), `RATE` carries wall-clock
     millisecond timestamps, compact RATE values are broadcast over open
     ultrasound decodable by any receiver in the room, prompting (PROG/CHK)
     is unbounded host discretion, and the only listening off-switch (LPM)
     is host-controlled — the wearer holds no protocol-level silence.
   - *Recommendation:* revise deliberately NOW, while the protocol is young
     and no deployed data depends on it. The core (draft/commit, addressed
     commands, widgets, dual transport) is flexible enough and stays. The
     revision is narrow: (a) session-scoped ephemeral keys instead of the
     persistent profile key for session telemetry (CFG can already re-key);
     (b) round-relative timestamps (step/round id + offset) instead of
     wall-clock ms in RATE; (c) a wearer-controlled silent mode the host
     cannot override; (d) an aggregate-round contract — a prompted round
     whose host-side rule is fold-into-aggregate-and-discard, stated as a
     protocol commitment (honestly not a cryptographic guarantee: over an
     acoustic broadcast, a determined host can still attribute; the
     constraint is enforced by design + norms, not math); (e) rated values
     never chirp — ultrasound reserved for prompts/sync, values BLE-only
     (full RATE already behaves this way for size reasons); (f) prefer the
     pre-agreed choreography schedule over ad-hoc PROG pings — a published
     schedule feels like a gathering asking occasionally; free-form polling
     feels like monitoring.
   - *Status:* OPEN — awaits Jason's ruling on the revision package before
     more host-side functionality accumulates on persistent attribution.

6. **Defect fixes — ORDERED 2026-11-29 (Jason, relaying YoBiche):**
   - The five defects below are approved fix work (watch code; Jason's
     lane or an approved pass). Found 2026-11-29, spec-vs-code pass:
   - Full analysis: Sexcapades-Web
     `docs/gibberwear-reconciliation-indaba-gaps-2026-11-29.md`.
   - B1: simplex puck renders from a bipolar interpretation of 0..100
     weights — the puck never reaches a vertex; transmitted values are
     correct, the wearer's feedback is wrong. B5: PROG-then-swipe sends
     RATE under the prompted topic with a different widget's geometry;
     RATE has no widget field, so the host cannot detect it. (B1 + B5 are
     data-integrity; fix first.)
   - B2: HEAT sync overwrites pole 1 and steals focus in a live draft.
     B3: gestures double-chirp (live GGWave encoding + pre-generated WAV).
     B4: unprovisioned watch emits malformed telemetry (`:TAP`,
     `RATE::...`) — no empty-key guard on outbound sends.
   - Also from the same pass: the widget spec's abort affordance
     (hardware double-click / two-finger long-press discards the draft)
     is not implemented — there is no discard path at all (doc ref D13).
   - *Status:* ORDERED — fixes to be scheduled; B1 + B5 first.
     REPRIORITISED 2026-11-29 (Jason): **B4 (identity integrity) and
     B2 (draft protection) first** — both are prerequisites for the
     five-watch proof of concept in Sexcapades-Web
     `docs/indaba-engineering-plan-2026-11-29.md` (attribution tests
     are meaningless while a watch can speak under a default identity,
     and draft corruption would contaminate commit data). Then B1,
     B5, B3.
   - REFINED 2026-11-29 (architecture pass; full treatment in
     Sexcapades-Web `docs/indaba-unified-session-architecture-2026-11-29.md`
     §3/§9). Headline: NONE of B1–B5 needs a GibberLink change.
     - B1 (Medium): render-only. Puck weights are (v+100)/Σ(v+100) on
       0..100 composition values (PolygonWidgets.kt); puck confined to
       the central quarter of the triangle; RATE bytes correct. Fix:
       drop the +100 shift for W3. Acceptance: (100,0,0) renders at the
       vertex; transmitted values unchanged.
     - B2 (Medium-high integrity, low frequency): local state bug, not
       transport — full RATE is BLE-only, HEAT rides both transports
       into one handler. applySyncedHeat forces W3_RINGS + overwrites
       pole index 1 (HEAT_POLE=1) + steals focus, but only bites when a
       CFG/HEAT cycle lands mid-draft. Fix: park heat while a draft is
       open, apply on next idle heat-widget show. Acceptance: mid-draft
       CFG+HEAT leaves draft/focus/widget byte-identical.
     - B3 (Low-medium): transmitTelemetry sends BLE + live GGWave chirp
       + baked WAV for gestures. Fix: remove the WAV path; retire
       ChirpPlayer/WAVs. Acceptance: one gesture = one chirp = one
       host journal entry.
     - B4 CORRECTED: the watch does not emit empty-key telemetry —
       DEFAULT_PROFILE_KEY is "adam" (MainActivity.kt:63), so a
       never-provisioned watch impersonates the adam profile. Fix:
       default key → empty (gestures fall into the host's existing
       broadcast bucket per the 2026-11-08 rule), RATE requires a
       provisioned key, unprovisioned indicator on the face; host-side
       roster quarantine rides with the session runner.
     - B5 REFINED: two debug paths, neither build-gated. Hub swipe
       (cycleWidgetType) resets the topic to the placeholder —
       literally "debug-widget-cycle" — so its RATE is visibly garbage.
       Centre double-tap (toggleTriadLayout) is the dangerous one: it
       keeps topic + values while switching RINGS↔SIMPLEX, silently
       reinterpreting the draft's geometry. Fix: remove or debug-gate
       both; widget selection is the host's, via PROG. Add a
       placeholder-topic wrist-roll guard.

7. **Spec contradictions — RULED 2026-11-29 (Jason, relaying YoBiche):**
   - C1 RESOLVED: follow the GibberLink specification — keyless messages
     are ignored; broadcasts use the explicit `ALL` address (the ALL key
     exists for exactly this). The Sexcapades-Web queue item 3 ruling
     "keyless message = broadcast on receipt" is superseded; a correction
     note has been appended there.
   - C2 RESOLVED: follow the GibberLink (this repo's) specification on
     PROG timeout — accepted and stored, not yet used to dismiss. The
     widget specification's auto-dismiss wording has been corrected to
     match (2026-11-29); a dismissal rule is still owed with item 1.
   - C3 DONE 2026-11-29: widget spec §6.5 corrected — HASH4 is the low
     16 bits of FNV-1a, not "CRC16 / FNV-1a" (both copies).
   - D14 DONE 2026-11-29: the widget specification now exists in BOTH
     repos, byte-identical, under the same sync rule as the GibberLink
     specification.
   - HASH4 field width RULED 2026-11-29 (Jason): keep the 16-bit fold
     with skin-scoped resolution (measured: 20 colliding pairs across
     skins, zero within any skin); widen the field (24/32-bit) only if
     cross-skin sessions become real. No uniqueness registry.
   - §2A.3's RATE-chirp sentence CORRECTED 2026-11-29 (both copies):
     the full RATE line is BLE-only and never chirped; the compact
     form is the chirped version. Done in the same pass that added
     the §2A.4 rating receipt (item 11).
   - Transport primacy REVISED 2026-11-29 (Jason): BLE is the primary
     transport; GibberLink ultrasound is the fallback channel. Spec
     §1 principles 1–2 and §4 channel order updated in both copies
     (spec now v1.2); the GibberWear README transport list updated to
     match. Jason's note: either way a watch must be connected and
     provisioned before attributed traffic flows — the transports
     differ in the form of the connection, not in whether one exists.
   - §5 checklist CLOSED on the record 2026-11-30 (both spec copies):
     item 1 ruled by the owner — UIDs are 1–4 alphanumeric characters
     (`[A-Za-z0-9]{1,4}`); items 2–4 settled as verified against the
     code (display name never stored/rendered, so no length limit;
     acoustic synthesis is Option A, the embedded GGWave codec;
     microphone duty-cycle as built — listening whenever LPM is off
     or BLE is down). Item 5 was already settled. Implementation
     tail: the watch still accepts any non-empty CFG key; enforcing
     the ruled UID pattern is code work that rides with the item 6
     defects (alongside B4's empty-default fix).
   - *Status:* DONE 2026-11-30 — item 7 fully settled.

11. **Rating receipt (`RCV`) + watch outbox — RULED 2026-11-29 (Jason):**
    (Numbered 11 to keep §2's settled item numbers stable; it belongs
    with the §1 build items.)
    - Adopted from the Indaba room-scale addendum (§4.4–4.5 in
      Sexcapades-Web `docs/indaba-addendum-room-scale-2026-11-29.md`):
      BLE notifications are unconfirmed, and the watch currently keeps
      no copy of a committed `RATE` — a commit made while BLE is down
      is silently lost except for its compact chirp shadow.
    - The fix, now specified as GibberLink §2A.4 in BOTH repos: the
      host confirms every recorded rating with `RCV:<UID>:<TIMESTAMP_MS>`;
      the watch keeps committed RATEs in a small outbox until the RCV
      arrives and re-sends on reconnect / after a delay; the host
      records first arrival and dedups repeats by (UID, topic,
      timestamp).
    - *Status:* SPECIFIED, not built. The watch outbox is this repo's
      side; the host receipt belongs with the host session-loop build
      (Sexcapades-Web; there is no RATE consumer to acknowledge with
      yet). Build when the session loop is built, not standalone.
    - Session-mode rules RULED 2026-11-29 (Jason, via the
      reconciliation in Sexcapades-Web
      `docs/indaba-implementation-plan-2026-11-29.md` §1): in an
      Indaba session, a BLE-down watch holds its committed rating in
      the outbox and NEVER emits rating values acoustically (the
      compact chirp is suppressed in session mode); outside sessions,
      dual-transport behaviour is unchanged. Rating participation in
      an Indaba requires BLE — acoustic-only participants are a
      signals tier (pulses, gestures, metrics), and their signals are
      never merged into rating records. How the watch knows it is in
      a session (a provisioning-time CFG flag) is the one vocabulary
      micro-decision still awaiting Jason's ruling.
    - Message-model design PROPOSED 2026-11-29 (Sexcapades-Web
      `docs/indaba-ble-message-model-2026-11-29.md`, awaiting Jason's
      ruling): BLE carries a rich encoding (prompt IDs returned with
      RATE, session IDs bound at CFG, per-watch sequence numbers,
      version negotiated in CFG/ACK); the acoustic encoding stays the
      compact subset. If adopted, the CFG extension (SID + FLAGS + V)
      resolves the session-flag question above, and flank attribution
      becomes prompt-ID-exact with the ledger as state manager.
      ADOPTED 2026-11-29 (Jason, all three rulings): the GibberLink
      specification is now v1.3 in both repos — §2 restructured as the
      logical model (§2.0) with per-transport encodings; BLE v2 forms
      specified for CFG (SID + FLAGS + V), ACK (version echo), PROG
      (PID + FLANK + SID), RATE (PID + SID + SEQ), RCV (session form
      PID + SEQ), HEAT (SID in session, park rule recorded). Adopted
      is not implemented: no code speaks v2 yet; the build follows
      the Sexcapades-Web implementation plan's P1–P4 sequence.

## 2. Repo Hygiene

8. ~~**README is stale**~~ — SETTLED 2026-11-29 (Jason approved): README
   rewritten to describe the implemented two-way protocol (provisioning,
   PROG prompts, draft/wrist-roll, RATE, widgets, transports) and now
   points at this queue for live state.

9. ~~**Build artifacts committed**~~ — SETTLED 2026-11-29 (Jason approved):
   root `.gitignore` added (Gradle/build outputs, local.properties, APK/AAB)
   and the 549 tracked files under `app/build/` untracked (`git rm
   --cached`; the local files stay on disk for Android Studio). Note: the
   blobs remain in git history — a history purge is a separate, destructive
   decision and has NOT been taken.

10. **No automated tests for the protocol contract:**
   - What this means concretely: `app/src` contains only `main/` — there is
     no `test/` or `androidTest/` source set, so nothing runs the code
     except the watch itself. The pieces at risk are the pure,
     host-contract functions: `MetricChirp.encodeHighDensity` (nibble
     mapping: bipolar −100→0, 0→8, +100→15; unipolar 0→0, 100→15),
     `MetricChirp.topicHash` (FNV-1a fold), `MetricChirp.quantize`,
     `WidgetType.fromCode` (PROG widget codes), the CFG/PROG message
     parsing in `MainActivity`, and the simplex renormalization math.
   - Why it matters: the host decodes exactly what these functions encode.
     A silent change to any of them (a refactor, a "cleanup") breaks the
     wire format with no alarm — the same failure class the Sexcapades-Web
     fleet's characterization tests were built to pin before refactors.
   - The pure functions (`MetricChirp`, `WidgetType`) are plain JVM unit
     tests needing no device or emulator; the `MainActivity` parsing would
     need either extraction into a testable object or instrumented tests.
   - *Status:* OPEN — Jason asked what this item meant (2026-11-29); this
     is the explanation. Awaiting his word on whether to write them.

## 3. Verified State (Clawdia's inspection, 2026-11-29)

- Source state as inspected: `09fa714` (unchanged through HEAD `eef03b8`;
  later commits are docs/queue only). Watch implementation is substantially
  built: provisioning
  with persistence + ACK, PROG prompts, all ten widget types (W1–W8 family)
  with draft state, wrist-roll RATE over BLE + compact ultrasound form,
  GGWave engine, BLE GATT server, LPM, gesture channels (TAP/DBL/HLD).
- Spec copies in both repos byte-identical (md5-checked 2026-11-29).
