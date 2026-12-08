# Split Keys: research notes for the engineering article

## Second-pass review (article revision)

The first draft's facts were largely right. The revision changed the writing and corrected these points:

- `Send` is one method, `send(to, msg)`. The first draft called it "two methods wide."
- "A guess is judged once" was too strong. `Host.message` always `push`es after `submit_code`. A duplicate wrong guess increments `attempts` again.
- The architecture and sequence diagrams showed one `NearbyRoom` for both phones. Each phone has its own room and its own `OfflineProtocol`. The local seat stays inside `Host`.
- `onJoinRequest` accepts every connection request while hosting. It does not inspect the service announcement. The first draft said "BLE handshake for splitkeys-room," which over-specified the check.
- `hostLost` is rendered only while `seat.view` is null. After a view exists, a dropout leaves the player on the last screen. The GM tile shows Away after the 20 second grace.
- `sendHint` sends `hint` and then `push`es a `state` that already includes the note. If `hint` is applied after `state`, the note can appear twice until the next state.
- `locksForSeat` uses `chapters[chapterIndex]` only. Chapter 2 locks are absent from the view until a correct code advances the chapter and `deliverAllClues` runs in the same `submitCode`.
- "BLE stacks do not like two advertisers" was an inference. The article now cites the comment that `stop()` returns before native teardown finishes.
- Removed the design-system mismatch and the privacy-manifest detail from the main narrative. Both remain documented below. License stays in the call to action.
- Em dashes and "no X, no Y, no Z" lists were removed from the article for the publication pass.
- The 2 second neighbor settle delays the connection request after a tap. It does not delay the join-sheet row. The first discovery query can run when the first BLE neighbor is seen. Later queries wait at least 6 seconds.

New article claims to keep checked: chapter-scoped locks, shared clues when `seat` is null, hint/state ordering, accept-all connection requests, `WaitingRoom` only before the first view.

Investigated the repository on disk (React Native app + TypeScript engine). Claims in `BLOG_ARTICLE.md` were checked against source, not against the earlier HTML note alone. The HTML note at `docs/blog/building-splitkeys-with-the-offline-protocol-sdk.html` and `docs/blog/review-notes.md` agree with the play path; this pass re-read the code and recorded a few behaviors the HTML smooths over (timer snapshot, dead `rejectToken`, unused `assign` in the UI).

No application source, dependencies, or configuration were changed.

## Repository map

npm workspaces (`package.json`): `engine` (`splitkeys-engine`), `mobile` (`splitkeys-mobile`).

| Area | Path | Role |
| --- | --- | --- |
| Game rules | `engine/pack.ts`, `engine/runtime.ts`, `engine/session.ts` | Pack schema, projections, `Host` / `Seat` protocol. Zero SDK imports. |
| Tests | `engine/session.test.ts` | `node --experimental-strip-types --test`. In-memory `Send`. No device tests. |
| Content | `content/locked-study/`, `content/test-pack/` | `meta.json` + `script.json`. Bundled by Metro JSON import. |
| Catalog | `mobile/src/content/packs.ts` | `validatePack` at first `getStoryPacks()` call. |
| App shell | `mobile/index.js`, `mobile/App.tsx`, `mobile/src/SessionApp.tsx` | Polyfill, display name, lazy session screen. |
| Bridge | `mobile/src/session/bridge.ts` | `APP_ID = 'splitkeys'`, `wireMsg`, `meshSend`, bridge factories. |
| Mesh helper | `mobile/src/mesh/*` | The only `new OfflineProtocol` call sites: `room.ts`, `relaySession.ts`. |
| UI | `mobile/src/screens/*`, `mobile/src/ui/*`, `mobile/src/theme/tokens.ts` | Home, GM, play, debrief. Geist, dark brass. |
| iOS | `mobile/ios/SplitKeys/Info.plist`, `PrivacyInfo.xcprivacy` | Bluetooth usage, Bonjour, local network, background modes. |
| Android | `mobile/android/app/src/main/AndroidManifest.xml`, `build.gradle` | `INTERNET` only in the app manifest. `com.splitkeys.app`. Release uses the debug keystore. ProGuard off. |
| Metro | `mobile/metro.config.js` | Watches `engine/`. Dual `nodeModulesPaths`. No SDK alias. |
| License | `LICENSE`, root and mobile `package.json` | MIT-0 for app code. |

Stack, from manifests: React 19.1.1, React Native 0.82.1, Node `>=20`, TypeScript 5.8, `@offline-protocol/mesh-sdk` `^0.31.0` resolved to **0.31.0** in `package-lock.json` (license field `AGPL-3.0-only`). Other app deps: AsyncStorage, keep-awake, haptic feedback, safe area, SVG, `react-native-get-random-values`.

`design-system/split-keys/MASTER.md` describes a different visual system (Orbitron, blue/orange) than `tokens.ts`. The running UI follows `tokens.ts`. Do not cite the master file as the implementation.

There is no `.env`. No mesh integration test. No CI config in the tree. `mobile` version `0.1.0`, `private: true`.

## Product behavior (from screens + engine)

- Home: name, story posters, **Host as game master**, **Join a nearby room**. Footer points at the two-phone flow.
- GM: lobby count vs `minSeats`, claim local seat, open briefing, start timer, puzzle checklist, seats with In range / Away, hint button with **hardcoded** body in `GmDashboardScreen`.
- Player: join sheet bound to `room.hosts`. Phases `won`/`lost` → debrief. `briefing` → dossier. No `view` yet → waiting / link-lost copy. **`lobby` falls through to `PlayerPlayScreen`.**
- Tabs: Desk, Bag, Locks, Team. Team copy says secrets are not on that tab. Bag is always empty (no writer besides `bag: []`).
- Local seat id `__local_seat__` never passed to `net.send` from `push` / `close` / `sendHint`.
- *The Locked Study*: 45 minutes, min 2, max 4, four `code` puzzles, two chapters, finale requires all four. README: playtest skeleton, not a finished commercial script.
- `submitCode` handles only `type === 'code'`. Other `PuzzleDef` types return `unknown_lock`.
- Stuck flag: any puzzle with `attempts >= 3` marks **every** occupied GM seat `stuck: true`.

## SDK integration map

Package import sites:

- `mobile/src/mesh/room.ts` — `OfflineProtocol`, `MeshServices`, `MessagePriority`, types `ProtocolConfig`, `ProtocolEvent`.
- `mobile/src/mesh/runtime.ts` — `OfflineProtocol`, `ProtocolConfig`.
- `mobile/src/mesh/relaySession.ts` — `OfflineProtocol`, `ProtocolEvent`.
- `mobile/src/mesh/index.ts` — re-exports `DataStore`, `ProtocolEvent`. No other caller of `DataStore`.

`SessionApp` uses `useNearbyRoom` only. It does **not** pass `group: true`. It does **not** mount `useMeshRelay`. It does **not** call `sign` / `verify`.

### Lifecycle (`NearbyRoom.start` / `stop`)

1. Status must be `idle` or `error`.
2. Generation increment; await prior `stopping`.
3. Android permissions (`permissions.ts`).
4. `new OfflineProtocol(bluetoothMeshProtocolConfig(appId, group ? 3 : 1))`.
5. `p.on('all', …)` then `p.start()`.
6. 500 ms pause; `initializeMlsWithSecureStorage()` if needed.
7. `localAddress()` polled up to 15 s.
8. Bluetooth wait up to 10 s; Android may `requestEnableBluetooth`.
9. Host: optional `meshCreateGroup` (skipped on play path), `registerService`.
10. Interval `tick` every 2 s.
11. Stop: `bye`, unregister if host, `stop`, platform pause (Android 3 s), `destroy`.

### SDK methods the helper calls

Observed call names (not a claim about uncalled SDK features):

`start`, `stop`, `destroy`, `on` / `off` (`'all'`), `isMlsInitialized`, `initializeMlsWithSecureStorage`, `localAddress`, `isBluetoothEnabled`, `requestEnableBluetooth`, `getTopology`, `getEstablishmentState`, `establishSecureSession`, `sendMessage`, `sendConnectionRequest`, `acceptConnectionRequest`, `rejectConnectionRequest`, `getIdentityPublicKey`, `signData`, `deriveAddress`, `verifySignature`, `meshCreateGroup`, `meshGetGroupInfo`, `meshInviteToGroup`, `hasPendingKeyPackage`.

`MeshServices`: `registerService`, `unregisterService`, `discoverServices`.

Events switched on: `identity_ready`, `neighbor_discovered`, `neighbor_lost`, `service_discovered`, `connection_request_received`, `connection_accepted`, `connection_rejected`, `message_received`, `group_member_added`.

Establishment strings compared in app code: `SessionConfirmed`, `SessionPending`, `HaveKeyPackage`.

### Transport config (play path, hops = 1)

From `bluetoothMeshProtocolConfig`:

- BLE enabled.
- Wi-Fi Direct enabled only when `Platform.OS === 'android'`, `autoAccept: true`.
- `internet`, `nostr`, `reticulum` disabled.
- `initialTtl` / `meshRelay.maxTtl` / `denseMaxTtl` = 1.
- `allowRelay: false`, `relayPriority: 'never'`.
- `group.relayEnabled` and `relayBroadcastEnabled` false even when hop count is raised. Group *mode* raises hops via the `relayHops` argument; it does not flip those two `group.relay*` flags.
- Encryption enabled, auto key exchange, store pending.
- Ack 10 s (12 s if relay), 8 retries, outbox and pending lifetime 180 s.

Neighbor tracking **filters to `transport === 'ble'`** (`neighbor_discovered` and topology walk). Wi-Fi Direct is enabled in config on Android and is not a source of join-sheet rows.

### Envelope and service identity

- Service id `splitkeys-room`, version `1`, capability `name`.
- Host listed only if service id and version match, id is not local, id starts with `off1`.
- Envelope tags `app` | `bye` | `group`. 16 KiB cap. Encode uses UTF-8 byte length. Decode uses JavaScript string length.
- Play path sends `app` only, plus `bye` on leave.

### Timings (all in `room.ts`)

2 s tick, 6 s min discovery interval, 20 s host TTL, 2 s neighbor settle, 8 s join retry, 90 s join timeout, 20 s peer-lost grace, re-advertise every 8 s (4 ticks), 500 ms pause after start and after bye, 3 s Android teardown wait.

## What the app implements vs what it asks the SDK to do

| Concern | Application | SDK, as used |
| --- | --- | --- |
| Puzzle rules, clues, win/loss | `engine/` | Not involved |
| Who may see a solution | Projection in `playerView` | Not involved |
| Wire envelope | `envelope.ts` | Carries the JSON string |
| Peer list stability | Grace timers, `accepted` map | Neighbor events, topology |
| Room advertisement | Service id, version, title | `MeshServices` |
| Join the radio vs join the chair | `room.join` vs `{t:'join'}` | Connection request / accept |
| Encryption session | Config + `primeSession` | `establishSecureSession`, `sendMessage` |
| Retry / ack | Config numbers + comment on `sendRaw` | Implementation not in this repo |
| Ordering of views | `epoch`, `v` | Not the app’s ordering |
| Display name | AsyncStorage | — |
| Room state persistence | None (memory) | — |
| MLS group / DataStore | Code exists, play path off | APIs called only in group mode |
| Relay phone | `MeshRelaySession`, unmounted | Same config helper with hops 3 |

## Verified capabilities (play path)

- One SDK instance per mounted `NearbyRoom`.
- Fixed app id `splitkeys`.
- BLE discovery of a versioned service; visible hosts are direct BLE neighbors.
- Automatic accept while hosting; reject if this device is not the host.
- Encrypted-session priming and high-priority `sendMessage`.
- Host-authoritative `PlayerView` / `GmView`.
- Local in-process seat excluded from the radio.
- Vacant-role clue split (`clueSeatForPlayer`), covered by unit test.
- Epoch + monotonic `v` drops stale `state` from the same host process.
- Serialized teardown with a generation guard.

## Limitations (do not describe as features)

- No room passphrase or allow-list.
- `sign` / `verify` unused by the game. No canonical JSON.
- `wireMsg` is not `parse` and is not a schema check.
- `assign` has no `from === host` check; UI does not read `assign`.
- Timer digits do not interpolate. `TimerBar`’s interval does not change `msLeft`. Host `tickTimer` pushes only when time hits zero (or when some other `push` rebuilds the view).
- `setRejectToken` is never called. Wrong-code haptics/shake do not run.
- Bag never fills. Non-`code` puzzle types are not solved.
- Hint copy is a constant in the dashboard.
- GM crash loses `RoomRuntime`. No election of a new host.
- `useMeshRelay` and group mode are not the play session.
- iOS background mode keys are declared; no JS background session was found.
- Simulators: README says they do not discover peers. No simulator-specific discovery code.
- “A few metres” is UI/README copy, not a measurement.
- Cipher suite, exact ack semantics inside the SDK, and battery/range numbers are **not** in this repo.
- Android Bluetooth permissions are requested in JS. The app manifest does not declare them. SDK manifest merge was not inspected (`node_modules` is gitignored; package metadata was read from the lockfile).

## Questions for a human

1. Should the published article mention that lobby phase renders `PlayerPlayScreen` before briefing, or should product copy be updated so the article describes a future UI? The article describes the code.
2. Is a commercial SDK license URL or contact supposed to appear? None is in the repo. The article points at the README’s wording and the docs root only.
3. Canonical blog URL, byline, and Open Graph image are not in the repo. Do not invent an `offlineprotocol.com` post URL.
4. Can marketing quote Wi-Fi Direct as a transport that carries game payloads on Android? The config enables it. The helper’s neighbor model is BLE-only. The article refuses to claim Wi-Fi Direct delivery without SDK evidence.
5. Is `initializeMlsWithSecureStorage` on the non-group path intentional for every app, or an SDK requirement we should phrase more softly? The article says identity init runs, and group membership does not.
6. Should solutions from `content/locked-study/script.json` appear in a public post? The article does not print them.
7. Confirm the README line that simulators cannot discover peers if that is still true for SDK 0.31 on current simulators. Not re-tested here.

## Editorial notes

- Strongest story: secrecy of the script, not “offline” as a mood.
- Second story: two-layer join and the BLE timings that justify `NearbyRoom` being longer than `Host`.
- Third: star vs the unused group, DataStore, and relay helpers — and why a replicated pack would leak solutions.
- Fourth: epoch/`v` above SDK retries.
- Fifth, found on this pass: the on-screen clock is a snapshot. Worth one precise paragraph so we do not claim a live countdown.
- Avoid repeating “the SDK does not know what a clue is.” Say it once, next to `LockView`.
- An HTML draft already lives at `docs/blog/building-splitkeys-with-the-offline-protocol-sdk.html`. This markdown article is a separate deliverable with the requested structure. It was not generated by editing that HTML.
