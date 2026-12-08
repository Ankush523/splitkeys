# Visual assets for the engineering article

Diagrams below are specified so a designer or the article source can produce them without inventing components. Mermaid in `BLOG_ARTICLE.md` is the source of truth for relationships. Export to SVG or PNG for Medium, LinkedIn, and Dev.to if those channels do not render Mermaid.

Do not present a diagram as a packet capture or a measured topology. These are maps of the code.

Screenshot guidance: capture from two physical phones. The README states that simulators do not discover peers. This pass did not run the app or take screenshots. Do not reuse mockups from `design-system/split-keys/MASTER.md`; that file does not match `mobile/src/theme/tokens.ts`.

## 1. Architecture diagram

**Placement:** Architecture overview, after the workspace table.

**Communicates:** Two phones. The GM phone holds `Host`, the story pack, and an in-process local seat that does not enter `NearbyRoom`. The player phone holds `Seat`. Each phone has its own `NearbyRoom` and its own `OfflineProtocol`. The line between them is Bluetooth, which the SDK carries. The app does not call a Bluetooth API by name.

**Caption:** Each phone owns one mesh SDK instance. Views for remote seats leave the GM through `NearbyRoom`. The local seat stays inside `Host`.

**Source:** Mermaid flowchart in `BLOG_ARTICLE.md` (Architecture overview). Export that diagram. Do not draw a single `NearbyRoom` shared by both phones, a TURN node, a cloud, or separate host and guest classes.

## 2. Sequence diagram: submitting a code

**Placement:** End-to-end workflow, after the prose that explains the guess is not self-judging.

**Communicates:** Player screen, `Seat`, the player's `NearbyRoom`, the player's SDK, then the GM's SDK, the GM's `NearbyRoom`, `Host`, and the GM screen. The two SDK-to-SDK arrows are labeled as delivery by the SDK over the radio. They are not an application method.

**Caption:** A guess is an intent. The next `PlayerView` is the verdict. The seat applies it when the epoch differs or `v` is newer. The GM screen updates from `onChange` before the state message is sent.

**Source:** Mermaid sequence in the article. Static export for channels that strip Mermaid. Do not collapse both phones into one `NearbyRoom` participant.

## 3. Stacked protocols diagram

**Placement:** Start of “Two protocols, stacked.”

**Communicates:** Outer envelope `{ t: "app" | "bye" | "group", … }` around an inner engine `Msg`. Mark `group` as implemented in the helper and unused on the play path.

**Caption:** The room helper’s envelope is not the game protocol. `app` carries a `Msg`. The play session sends `app` and, on leave, `bye`.

**Create separately:** A simple two-layer stack figure. Not in the repo as an image. Suggested labels only:

- Radio: `OfflineProtocol.sendMessage` (JSON string, high priority)
- Envelope: `t: app | bye | group` (`envelope.ts`)
- Engine: `Msg` tags listed in `engine/session.ts`

## 4. Star vs unused extensions

**Placement:** “What the module exports and the play path leaves off,” or beside the engineering-decisions section on relay.

**Communicates:** Three drawings side by side.

1. **Play path (what runs):** GM in the center, player phones as direct BLE neighbors, arrows only between GM and each player. Label “TTL 1, relay off.”
2. **Group mode (code present, `SessionApp` does not pass `group: true`):** GM creates a group and invites members. Label “not the escape-room session.”
3. **Relay phone (`useMeshRelay`, unmounted):** a third phone forwarding, hop limit 3, no `splitkeys-room` registration.

**Caption:** The evening is the left-hand drawing. The other two are helpers in `mobile/src/mesh/` for different products.

**Create separately.** Do not draw the relay phone as part of the default session.

## 5. BLE timing strip

**Placement:** “Why the room helper is longer than the game,” next to the constants table. The table can stand alone; the strip helps readers who skip tables.

**Communicates:** A single horizontal timeline from neighbor seen → 2 s settle → join request → retry every 8 s → give up at 90 s; a second lane for peer lost → 20 s grace → `peerDown`.

**Caption:** These delays are in `NearbyRoom`, not in the puzzle engine. They exist because a fresh BLE link drops requests and a short fade should not remove a seated player.

**Create separately** from the constants in `mobile/src/mesh/room.ts`. Do not add timings that are not in that file.

## 6. Projection vs script

**Placement:** “The engine is the authority,” after `PlayerView` is described.

**Communicates:** Left box, GM only: `script.json` with solutions, `attempts`, full clue table. Right box, one player: `PlayerView` fields actually in `engine/runtime.ts` (`clues` for that seat, `locks` without a solution, `team` names and roles, `timerMsLeft`, `epoch`, `v`). Arrow labeled `state`.

**Caption:** `LockView` is id, label, type, and status. The comparison to `solution` happens in `submitCode` on the GM phone.

**Create separately** from the type definitions. Do not include solution strings from the content files in a public figure.

## 7. Screenshots

Capture on device builds, dark UI, portrait. The app forces portrait on iOS (`Info.plist`).

| # | Screen | When | Placement | Caption |
| --- | --- | --- | --- | --- |
| S1 | Home | Name filled, *The Locked Study* poster selected, both actions visible | Introducing the application | Home is a name, a story, and two actions: host on this phone, or join a nearby room. |
| S2 | GM lobby | Two seats, one local, briefing button enabled | End-to-end workflow | The GM phone seats players and holds the script. “Open briefing” follows `minSeats`. |
| S3 | Join sheet | Second phone, host visible | End-to-end workflow | The sheet lists mesh service announcements (`room.hosts`), not the engine `room` message. The title is the pack title passed to `room.host`. |
| S4 | Player briefing | Phase `briefing` | Workflow | Shared dossier and role name. Clues for the seat are delivered when the GM opens the briefing; the play tabs return when the clock starts. |
| S5 | Desk and Locks | Active phase, at least one clue and one available lock | Deep dive | Desk shows that seat’s clue text. Locks show labels and a code field. No solution is on screen. |
| S6 | Team | Two or more names | Introducing the application | Names, roles, seat numbers. The footer says coordination stays in the room. |
| S7 | GM table during play | One seat Away or a hint request, checklist | Reliability | In range / Away comes from `peerUp` / `peerDown` after the helper’s grace period. Hint text is chosen in the dashboard, then carried as a `hint` message. |
| S8 | Debrief | Won, and separately lost if a second capture is cheap | Workflow | Win/loss and hint count are fields on the view the host already decided. |

**Create from the running app.** None of these screenshots are stored in the repository today (no `docs/` image files for the UI). Crop status bars if they show personal device names beyond the in-game display name.

**Do not screenshot** the design-system markdown, a simulator that never discovers a peer and present it as a joined room, or the Android debug keystore flow.

**Optional still, only if a real two-phone session is recorded:** a short loop of the join sheet populating after several seconds. Caption it as normal discovery delay (throttle and BLE), not as an error. Do not claim a specific millisecond from the video unless you measure it; the code’s floors are 2 s settle and 6 s discovery throttle.

## 8. Code figures (already excerpts, not new assets)

These stay as text in the article. If a designer sets them as figures, use the files as the image alt text.

| Excerpt | File | Placement |
| --- | --- | --- |
| `bluetoothMeshProtocolConfig` return value | `mobile/src/mesh/runtime.ts` | Encrypted sessions |
| `Envelope` union | `mobile/src/mesh/envelope.ts` | Stacked protocols |
| `state` version check | `engine/session.ts` (`cur.epoch` / `cur.v`) | Ordering |
| Example `submit_code` envelope | Illustrative JSON matching those types; code value redacted | Stacked protocols |

If the config object is shortened for layout, do not drop `internet: { enabled: false }` or the relay branch. Those lines are the point.

## 9. What not to draw

- A cloud, TURN server, or Nostr relay on the play path. Those transports are disabled in config.
- Separate `NearbyRoomHost` and `NearbyRoomGuest` classes. There is one `NearbyRoom`.
- Signed game frames. `sign` / `verify` are unused by the session.
- A mesh of players talking to each other in engine messages. Player-to-player game traffic is not in `Seat`.
- A live one-second countdown as if `TimerBar` subtracted time. It re-renders the same `msLeft` until a new view arrives.
- The word “end-to-end encrypted” as a badge unless a reviewer has the SDK’s cryptographic spec. The article’s accurate label is: encryption enabled, automatic key exchange, session primed before the helper stops nudging.

## Asset checklist before publish

- [ ] Export architecture and sequence diagrams to SVG.
- [ ] Capture S1–S8 on hardware, or publish without screenshots. Do not fake them.
- [ ] Confirm the join-sheet capture shows the pack title the GM advertised.
- [ ] Redact any solution text that appears inside a clue screenshot, or accept that the playtest script’s clues contain puzzle answers and say so in the caption.
- [ ] Alt text for every figure, written as the caption’s first sentence.
