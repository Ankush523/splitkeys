# Fact check: engineering article

## Revision against the first draft

| First-draft wording | Revised article | Status |
| --- | --- | --- |
| `Send` is two methods wide | `Send` has one method, `send(to, msg)` | Corrected. `engine/session.ts` interface `Send`. |
| A guess is judged once | Judged on the GM phone. `push` still runs after every `submit_code`. A duplicate wrong code increments attempts. | Corrected. `Host.message` case `submit_code`. |
| One `NearbyRoom` in the sequence diagram | Separate player and GM rooms, each with an SDK instance. Radio hop labeled as SDK delivery, not an app method. | Corrected. Matches `SessionApp` on each device. |
| Anyone who completes the BLE handshake for `splitkeys-room` is accepted | While hosting, every `connection_request_received` is accepted. The handler does not read the service id. | Corrected. `NearbyRoom.onJoinRequest`. |
| Link-lost copy during play | "Walk closer" is `WaitingRoom`, used only when `seat.view` is null. After a view exists the last screen stays up. GM shows Away after 20 seconds. | Corrected. `SessionApp.tsx` branch order. |
| Hint is just another message | `sendHint` sends `hint`, then `push` sends `state` whose clues already include the note. Order on the wire can duplicate the note until the next state. | Added. `Host.sendHint`, `Seat.message` hint branch, `cluesForSeat`. |
| Chapter advance mentioned in passing | `locksForSeat` reads only `chapters[chapterIndex]`. The same `submitCode` that advances the chapter calls `deliverAllClues` before `push`. | Added. `engine/runtime.ts`. |
| BLE stacks do not like two advertisers | Teardown wait is attributed to the comment on `stop()`: native BLE teardown is not finished when `stop()` resolves. | Corrected. `room.ts` `stop`. |
| Empty join sheet blamed on the 2 second settle | The 2 second settle delays `sendConnectionRequest` after a tap. The first `discoverServices` can run as soon as a BLE neighbor is noted. Later queries are at least 6 seconds apart. | Corrected. `sendJoinRequest`, `refreshDiscovery`. |

Claims below still apply to the revised article unless a row above replaces them.

Audit of important claims in `BLOG_ARTICLE.md`. Status values:

- **Verified** — the cited file shows this directly.
- **Documented** — the repository states it (README or UI copy) and this pass did not re-run devices to confirm.
- **Inference** — a conclusion from the code, labeled as such in the article or narrowed below.
- **Not in repo** — must not be stated as fact. Listed so a later edit does not add it.

SDK package source is not vendored. Behavior inside `@offline-protocol/mesh-sdk` beyond the methods called and the `ProtocolConfig` fields set is **not in repo** unless the app comment or config is quoted as the app’s contract.

## Product and repository

| Claim | Evidence | Status |
| --- | --- | --- |
| Workspace is `engine` + `mobile` | `package.json` `workspaces` | Verified |
| App is React Native 0.82.1, React 19.1.1 | `mobile/package.json` | Verified |
| Mesh dependency `^0.31.0`, lockfile 0.31.0, license `AGPL-3.0-only` | `mobile/package.json`, `package-lock.json` `node_modules/@offline-protocol/mesh-sdk` | Verified |
| Application license MIT-0 | `LICENSE`, root `package.json` | Verified |
| README also offers a commercial SDK license | `README.md` Licensing | Verified as README text. Commercial terms are not in the repo. |
| Mobile version 0.1.0, private | `mobile/package.json` | Verified |
| Android release uses debug keystore; ProGuard disabled | `mobile/android/app/build.gradle` `enableProguardInReleaseBuilds = false`, release `signingConfig signingConfigs.debug` | Verified |
| Bundle id `com.splitkeys.app` | `build.gradle` `applicationId`, `namespace`. README for iOS. | Verified on Android. iOS bundle id is `$(PRODUCT_BUNDLE_IDENTIFIER)`; README says `com.splitkeys.app`. |
| *The Locked Study* is 45 min, 2–4 seats, four code puzzles, two chapters | `content/locked-study/meta.json`, `script.json` | Verified |
| Copy is a playtest skeleton, not a finished commercial script | `README.md` Content | Documented |
| Display name key `splitkeys.displayName` | `mobile/App.tsx` | Verified |
| No `.env` in tree | search / `.gitignore` mentions `.env` but no env file is tracked in the file list | Verified for tracked files |
| Design-system master does not match tokens | `design-system/split-keys/MASTER.md` vs `mobile/src/theme/tokens.ts` | Verified |
| iOS portrait only, new architecture flag | `Info.plist` `UISupportedInterfaceOrientations`, `RCTNewArchEnabled` | Verified for the plist. Android new-arch flag not asserted. |
| Keep-awake during live GM session | `SessionApp.tsx` `activateKeepAwake` when mode is `gm` and phase is not won/lost | Verified |
| Privacy manifest: no tracking, empty collected-data array | `PrivacyInfo.xcprivacy` | Verified |

## Authority and messages

| Claim | Evidence | Status |
| --- | --- | --- |
| Engine does not import the SDK or React Native | `engine/*.ts` imports are `./pack.ts`, `./runtime.ts`, node test imports | Verified |
| `PlayerView` / `LockView` have no solution field | `engine/runtime.ts` type `LockView`, `PlayerView` | Verified |
| Solutions compared only in `submitCode` | `engine/runtime.ts` `submitCode` | Verified |
| Only `type === 'code'` is judged; other types return `unknown_lock` | `submitCode` | Verified |
| `bag` initialized `[]` and never appended | `engine/session.ts` seat init; `runtime.ts` only copies `bag`. Grep shows no other writers. | Verified |
| Stuck is global once any puzzle has 3 attempts | `gmView` `Object.entries(runtime.attempts).some(([, n]) => n >= 3)` applied to each occupied seat | Verified |
| Local seat id `__local_seat__`, skipped by `push`, `close`, and remote `sendHint` | `engine/session.ts` | Verified |
| Vacant-role clues redistributed | `clueSeatForPlayer`, `deliverCluesForSeat`; test `two seated players receive redistributed clues` | Verified |
| Epoch is `Math.random().toString(36).slice(2)`; `v` increments in `push` | `Host` fields and `push` | Verified |
| Stale `state` dropped when same epoch and `cur.v >= m.view.v` | `Seat.message` | Verified |
| `state`, `hint`, `full`, `closed` require `from === this.host` | `Seat.message` | Verified |
| `assign` does not check `from` | `Seat.message` branch `m.t === 'assign'` | Verified |
| No screen reads `seat.assign` or `seat.rooms` | Grep: `assign` only in `session.ts` and the test. `rooms` only on `Seat`. Join sheet uses `room.hosts`. | Verified |
| `wireMsg` checks `t` is a string; tests use `parse` | `bridge.ts`, `session.ts` `parse`, `session.test.ts` | Verified |
| Engine message tags and directions in the article table | `export type Msg` and `Host.message` / `Seat` methods | Verified |
| Hint body in the GM UI is a fixed string | `GmDashboardScreen.tsx` `sendHint(..., 'Look again at the evidence…')` | Verified |
| `setRejectToken` never called | `SessionApp.tsx` declares state; grep shows no `setRejectToken(` call | Verified |
| `TimerBar` interval updates unused tick state and formats the `msLeft` prop | `mobile/src/ui/Timer.tsx` | Verified |
| Host timer interval pushes only when `tickTimer` returns a new object, which is the `lost` transition | `tickTimer`, `Host.startTimer` | Verified |
| Player clock cannot set phase to `lost` | Only `tickTimer` sets `lost`; it runs on `Host` | Verified |
| Lobby phase with a view renders `PlayerPlayScreen` | `SessionApp.tsx` branch order: no view → waiting; briefing → dossier; else play screen | Verified |
| Tests cover join, wrong code, dependent lock, escape, and redistribution; in-memory network | `engine/session.test.ts` | Verified |
| README cites flush as the host-authoritative pattern | `README.md` References | Documented. Flush internals were not read. |

## Mesh SDK integration

| Claim | Evidence | Status |
| --- | --- | --- |
| Only `room.ts` and `relaySession.ts` construct `OfflineProtocol` | Grep `new OfflineProtocol` | Verified |
| Play path does not pass `group: true` | `SessionApp.tsx` `useNearbyRoom({ appId, callbacks })` | Verified |
| Play path does not mount `useMeshRelay` | Grep `useMeshRelay` — definition and export only | Verified |
| `DataStore` re-exported, no caller | `mesh/index.ts`; no other matches | Verified |
| `sign` / `verify` unused by UI and engine | Definitions on `NearbyRoom` / hook; no other call sites | Verified |
| `APP_ID` `splitkeys`; service id `` `${appId}-room` ``; version `'1'` | `bridge.ts`, `room.ts` constructor, `hosts.ts` | Verified |
| Host address filter `off1` prefix | `hostFromAnnouncement` | Verified |
| Config: BLE on; Wi-Fi Direct Android-only autoAccept; internet, nostr, reticulum off | `runtime.ts` `bluetoothMeshProtocolConfig` | Verified |
| Play hops 1 → `allowRelay: false`, `relayPriority: 'never'`, ack 10s, 8 retries, 180s lifetimes | `protocolConfig` calls `bluetoothMeshProtocolConfig(appId, group ? 3 : 1)` and the return object | Verified |
| Group option uses hop 3 and therefore `allowRelay: true` | same function, `relay = hops > 1` | Verified for the helper. Not used by `SessionApp`. |
| `group.relayEnabled` and `relayBroadcastEnabled` stay false in this config helper | `runtime.ts` | Verified |
| Neighbor handling ignores non-BLE transports | `onEvent` `neighbor_discovered`, `refreshDiscovery` topology loop | Verified |
| Wi-Fi Direct therefore does not feed the join sheet | Inference from the filter above plus config enabling the transport | Inference, stated as such in the article. Payload-on-Wi-Fi-Direct is **not in repo**. |
| Encryption flags and `primeSession` states | `runtime.ts`; `room.ts` `primeSession` | Verified as app logic. Cipher algorithm **not in repo**. |
| `sendMessage` priority High; comment says queued until session then retried until ack | `room.ts` `sendRaw` | Verified as comment + call. SDK queue implementation **not in repo**. |
| Subscribe `'all'` before `start()` | `room.ts` `start` | Verified |
| MLS identity init if not initialized | `room.ts`, `relaySession.ts` | Verified |
| MLS group APIs only on `options.group` | `host()`, `inviteMembers`, `adoptGroup` | Verified |
| Discovery throttle, settle, join retry, timeout, peer grace, host TTL, 16 KiB, Android 3s teardown | constants and `stop` in `room.ts` | Verified |
| Decode limit is string length; encode limit is UTF-8 bytes | `envelope.ts` | Verified |
| Auto-accept while hosting; reject if not host; ignore if not yet hosting | `onJoinRequest` | Verified |
| No passphrase | No check in `onJoinRequest` or `Host.message` for a secret | Verified |
| `bye` on leave; member fails the room | `stop`, `onMessage` `envelope.t === 'bye'` | Verified |
| Generation counter and await previous teardown | `start` / `stop` | Verified |
| Callback ref so rerenders do not rebuild the room | `useNearbyRoom.ts` | Verified |
| `me()` captured once before `localAddress` resolves | `SessionApp` effect with `started` ref calls `me()` then `room.host` / `discover` | Inference about timing: `localId` is `''` in the initial snapshot (`IDLE` plus empty `localId`). The effect does not wait for identity. Routing uses SDK sender ids. | Verified structure; “often empty” is the initial state, not a log. |
| Android permission split API 31 vs fine location | `permissions.ts` | Verified |
| iOS permission function is a no-op | `requestNearbyPermissions` returns unless Android | Verified |
| App manifest declares `INTERNET` and not the Bluetooth permissions | `AndroidManifest.xml` | Verified for this file. Merged SDK manifest **not in repo**. |
| Info.plist Bluetooth purpose strings, Bonjour `_offlineprotocol._tcp` and `_http._tcp`, local network, bluetooth background modes | `Info.plist` | Verified |
| Those plist keys do not by themselves enable the internet transport | Transport flags are in `runtime.ts` | Verified |
| Polyfill is only `react-native-get-random-values` | `polyfills.ts`, imported from `index.js` | Verified |
| Metro does not alias the SDK | `metro.config.js` | Verified |
| One room instance per `SessionApp` mount; leave on unmount | `useNearbyRoom` cleanup `room.leave` | Verified |
| Join button calls `seat.join` and `room.join` | `SessionApp.tsx` `JoinSheet` `onPick` | Verified |
| Join sheet copy “within a few metres” | `SessionApp.tsx` `JoinSheet` | Verified as copy |
| Simulators do not discover peers | `README.md` | Documented. Not re-tested. |
| Two physical phones for mesh playtest | `README.md` | Documented |

## Reliability claims the article refuses

| Tempting claim | Why it is absent |
| --- | --- |
| End-to-end encryption with a named cipher, or a proof of forward secrecy | Config enables encryption and auto key exchange. No algorithm in app source. |
| Guaranteed delivery, exactly-once guesses | Retry config and a comment. Duplicate `submit_code` would re-enter `submitCode`. No app outbox. |
| Authenticated players | Auto-accept. `sign`/`verify` unused. |
| Offline forever / works with radios disabled | BLE must be on. `waitForBluetooth` fails the session otherwise. |
| Multi-hop play in the shipped session | `allowRelay: false` on the play path. Relay helper unmounted. |
| Background mesh continuity | Plist background modes exist. No JS session manager. Not measured. |
| Production-ready, store listing, or commercial 45-minute experience | Version 0.1.0, debug release signing, README skeleton wording. |
| Measured range, latency, battery | No numbers in the repo. |
| `DataStore` replication semantics | Type re-export and comments only. |

## Inference log (kept in the article, should stay qualified)

1. **Wi-Fi Direct may or may not carry `sendMessage` on Android.** Config enables it. The helper never selects a transport. Article says the join list is BLE-only and does not claim Wi-Fi Direct payload delivery.
2. **SDK queues until the encrypted session exists.** This is the comment on `sendRaw`, consistent with `storePending: true`. Article attributes it to that contract, not to a reading of SDK source.
3. **A replicated `DataStore` of the pack would leak solutions.** The helper comments say group id is a DataStore space id. The article’s point is: if the document *is* the pack, members would hold solutions. It does not claim to have run `DataStore`.
4. **Empty `Host.me.id` is harmless for routing.** `push` skips `me.id`. An empty string does not equal an `off1` peer id. Not a tested scenario.
5. **Killing the GM process loses the room.** State is in memory; no save of `RoomRuntime`. Process-death behavior of the OS was not executed in this pass.

## Review result

The article’s technical claims are either tied to a file above or explicitly marked as README/UI copy or as outside the repo. No performance numbers, production deployments, or cryptographic guarantees were added.

If `mobile/src/mesh/runtime.ts` or `engine/session.ts` changes, re-check the config block, the `state` version check, and the unused-feature section before republishing.
