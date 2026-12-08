# Editor note

Title options:

1. The script stays on the GM phone
2. Host authority on a Bluetooth star: Split Keys and the mesh SDK
3. What actually crosses the radio in an offline escape room
4. Building Split Keys with `@offline-protocol/mesh-sdk` 0.31
5. One process holds the combination

**Selected title:** The script stays on the GM phone.

It names the decision the code is built around. A reader can tell this is about where the answers live, and the package name appears in the subtitle. A title built on "offline multiplayer" would fit too many products.

The post starts below. Cut this note before publication.

# The script stays on the GM phone

**Subtitle.** A game master phone keeps the escape-room script. Every other phone gets a view of one seat. This is how Split Keys uses Offline Protocol's mesh SDK to move that view over Bluetooth.

## Introduction

*The Locked Study* is two JSON files. If those files are on every phone, the desk combination is a file read. Split Keys loads them on the game master's phone and nowhere else. Each other phone receives a view of one seat: the clues written for that role, the names at the table, and a lock list marked locked, available, or solved. The lock object does not include the answer.

Those phones still have to exchange that view. A basement, a gym, or a conference Wi-Fi with a login page is a bad place to require a server you operate. [Offline Protocol](https://www.offlineprotocol.com/docs) publishes a mesh SDK for apps that need to reach nearby devices directly. Split Keys uses the React Native package `@offline-protocol/mesh-sdk` at version 0.31.0. The SDK gives each phone an address, lets the game master phone advertise a room, and carries JSON to the phone that joined.

The rules stay in a small TypeScript engine. That engine does not import the SDK. The rest of this article follows one guess from a player's thumb to the game master phone and back, and it marks the mesh helpers that exist in the repository but are not part of a normal game.

## The problem we are solving

A phone game often opens a connection to a server, or it syncs a shared document through a cloud replica. Both are sound designs when two things are true. The authority for the data can live outside the room, and every participant is allowed to hold a copy.

An escape room breaks the second condition even when the building has excellent Wi-Fi. The state that matters is the solution table, the dependency graph between puzzles, and the decision that the group has won or lost. Copying that document onto every handset would publish the answers to anyone who can read application storage.

Split Keys is built for a small group in one physical room, with a story that has to stay uneven. The phones do not need to share an access point for the session this app starts. The repository does not argue that centralized games are broken. It uses a different place for the authority: the game master's process, with the phones already in the room as the transport.

The code has to get four things right.

- A player can sit down without a copy of the story pack.
- A guess is judged on the game master phone.
- A player sees their own clues. The team tab shows names and roles. The screen tells the group to compare notes out loud.
- A short Bluetooth dropout must not invent a second game master, and it must not rewind a lock that is already solved.

Two phones are enough to playtest a four-role skeleton, because the game master device can also sit a player in memory.

The story in the tree is a playtest skeleton. *The Locked Study* has four code puzzles, two chapters, and a 45-minute duration in `content/locked-study/meta.json`. The README says this is not a finished commercial script. The engineering question is where that script lives, and which slice of it moves.

## Introducing the application

Split Keys is a React Native app for an escape room played on the phones at the table. One person hosts as game master (GM). Everyone else joins a nearby room. The default pack allows two to four seats. The README's playtest is two physical devices, Bluetooth on, within a few metres. That distance is wording in the README and in the join sheet. It is not a measured radio range.

The app is a playtest. `splitkeys-mobile` is version 0.1.0 and private. The people it is aimed at are a group that wants private clues and a spoken conversation, and developers who want a concrete example of a host-authoritative session on the mesh SDK.

A night looks like this.

1. On the home screen, set a display name. The app stores it in AsyncStorage under `splitkeys.displayName`. The GM also picks a story.
2. The GM taps **Host as game master**. That phone advertises the pack title.
3. Other phones tap **Join a nearby room**, see that title in a sheet, and join.
4. Once at least `minSeats` people are seated (2 for *The Locked Study*), the GM taps **Open briefing**. Each phone shows the shared dossier and that seat's role.
5. The GM taps **Start timer**. Players get four tabs: **Desk** for clues, **Bag**, **Locks** for a code and a hint request, and **Team** for names and roles.
6. The GM watches a checklist, who is in range, and hint requests. Sending a hint adds a short note to that seat's clues. The note text is a fixed string in `GmDashboardScreen`, not a line from the script.
7. When every puzzle listed in `finale.requires` is solved, the phase becomes `won`. If the GM clock hits zero first, the phase becomes `lost`. Debrief shows whether the group escaped and how many hints were used.

With only two phones, the GM taps **Take a seat on this phone**. That seat lives in the GM process. Its id is `__local_seat__`, and it is never sent on the radio. The second phone joins as the other player. Clues written for the empty roles are split across the people who sat down, so the four-role skeleton can still be finished. The GM switches between **GM table** and **My clues**.

`PlayerView` is the object a player phone is allowed to hold. It carries an epoch, a version, the phase, the pack title, the briefing, the current chapter title, the role name, that seat's clues, a bag list, lock descriptors, the team roster, remaining time, the room's hint count, and an `escaped` flag. `LockView` is an id, a label, a type, and a status. Wrong guesses increment an attempt map on the host. After any puzzle has been missed three times, every occupied seat on the GM view is marked stuck. The player view leaves out both the attempt count and the solution.

The bag tab reads `view.bag`. The engine sets `bag` to an empty array and never appends to it, so the tab is a placeholder. Puzzle definitions allow the types `code`, `sequence`, `combine`, and `sync_dual`. `submitCode` accepts only `type === 'code'`. Both packs in the tree use code puzzles. The other three types are declared on the puzzle object. This repository has no solver for them.

## Why offline mesh networking?

A few words get used as if they were the same thing. In this app they are not.

**Internet connectivity** is a path out of the room to some other network. The session config sets `internet`, `nostr`, and `reticulum` to `enabled: false`. A laptop running Metro, the React Native dev server, is a separate channel. The README mentions `adb reverse` so a phone can reach Metro. That path is for development. It is not how a guess reaches the GM.

**Local connectivity** is a radio between the phones in the room. The config turns on Bluetooth Low Energy on every platform. On Android it also turns on Wi-Fi Direct with `autoAccept: true`. The room helper is stricter than that config. When it hears `neighbor_discovered`, or when it reads the SDK topology, it ignores any link whose transport is not `ble`. The join sheet and the peer list are built from direct Bluetooth neighbors. `sendMessage` does not name a transport. Whether an Android Wi-Fi Direct link can carry a payload is inside the SDK, and this repository does not reimplement the SDK. iOS `Info.plist` declares local-network usage, the Bonjour services `_http._tcp` and `_offlineprotocol._tcp`, and Bluetooth background modes. Those are usage strings and capability keys. The session that actually starts is the `transports` object in the config, and that object leaves the internet transport off.

**Peer-to-peer**, in this game, means the GM phone and a player phone exchange messages addressed to each other's mesh ids. Player phones do not send engine messages to each other. The team coordinates by talking.

**Mesh networking** is the stack under that exchange: discovery, links, an optional relay, and encrypted sessions. The play session is a star. The host advertises, members join the host, and the hop limit is 1, so a phone in the middle is not asked to forward the game. The repository also contains a relay helper and an optional group mode. `SessionApp` starts neither of them. They show up later as code you can read, not as the topology of a normal night.

**Offline-first**, for this app, is a decision about data. The story pack is imported from `content/` when the app is built, and it is validated on the GM device. It is not fetched when the session starts, and it is not sent whole to players. Seats, solved ids, and the clock live in memory inside `Host`. The display name is the only value AsyncStorage holds. If the GM process dies, the room dies with it. Nothing writes `RoomRuntime` to disk.

The SDK is what makes that star possible without a server in the building. It provides an identity, Bluetooth discovery of a named service, connection accept, encrypted sends from one phone to one other phone, and events when a neighbor appears or vanishes. Puzzle rules stay in the engine.

## Architecture overview

The repository is an npm workspace with two packages.

| Path | Responsibility |
| --- | --- |
| `engine/` | Pack types, validation, room runtime, `Host` and `Seat`. It imports neither React nor the mesh SDK. Tests use `node --test`. |
| `content/` | `meta.json` and `script.json` for *The Locked Study* and a smaller test pack. |
| `mobile/` | React Native UI, the session bridge, and `mobile/src/mesh/`. That folder is where the app constructs `OfflineProtocol`. |

`SessionApp` is the screen for a live room. It owns one `NearbyRoom` for as long as the screen is mounted, builds either a `Host` or a `Seat`, and renders the GM dashboard, the player screens, or debrief. `useNearbyRoom` subscribes with `useSyncExternalStore`. Callbacks live in a ref, so a re-render does not construct a second protocol instance.

Each phone has its own room object and its own SDK instance. They meet on the radio. The local seat on the GM phone never enters that path.

```mermaid
flowchart TB
  subgraph gm [GM phone]
    GmUI[GM screens]
    Host[Host and story pack]
    Local[Local seat, in process]
    GmRoom[NearbyRoom]
    GmSDK[OfflineProtocol]
    GmUI --> Host
    Host --> Local
    Host -->|view for each remote seat| GmRoom
    GmRoom -->|engine message| Host
    GmRoom --> GmSDK
  end
  subgraph pl [Player phone]
    PlayUI[Player screens]
    Seat[Seat and latest view]
    PlRoom[NearbyRoom]
    PlSDK[OfflineProtocol]
    PlayUI --> Seat
    Seat -->|join, code, hint request| PlRoom
    PlRoom -->|app payload| Seat
    PlRoom --> PlSDK
  end
  GmSDK --- Radio[Bluetooth between the phones]
  PlSDK --- Radio
```

`SessionApp` and `mobile/src/session/bridge.ts` are the wiring omitted from the boxes. The engine's port is a `Send` interface with one method, `send(to, msg)`. Tests implement it with an in-memory queue. The app implements it with `meshSend`, which calls `NearbyRoom.send` and logs a failure. Radio timing stays outside the puzzle rules.

`NearbyRoom` also calls `MeshServices` to advertise and discover `splitkeys-room`. That call sits behind the room box, on the same SDK instance.

## Under the hood: implementation deep dive

The engine decides what a message means. The room helper decides how a flaky Bluetooth link is presented as a stable peer. The SDK decides whether the bytes can be delivered. This section walks those three layers in that order.

### The engine is the authority

`Host` validates the pack, builds a `RoomRuntime`, and chooses an epoch once when the object is constructed:

```ts
private v = 0;
private readonly epoch = Math.random().toString(36).slice(2);
```

The epoch is an id for this GM process, used so a phone can tell one run of the room from the next. It is not a cryptographic session id. Every `push` increments `v` and builds two pictures of the room. `gmView` is for the dashboard. `playerView` is built per seat, and that object is what goes on the wire. `push` skips the host's own `me.id` and `__local_seat__`. It also skips any seat whose id is not in the current peer set, so a phone that has dropped out stops receiving updates until it returns.

Seats send intents. The host is the only process that assigns a chair, compares a code with `script.puzzles[id].solution`, advances the chapter, delivers clues, and sets `won` or `lost`.

| Tag | From | What the code does |
| --- | --- | --- |
| `hello` | Seat | Host replies with `room` if this peer has no chair, or pushes state if it does. |
| `room` | Host | Title, seated count, capacity, phase. Stored on `Seat.rooms`. The join sheet does not read it. |
| `join` | Seat | In the lobby, take the next open seat and the role whose `seat` index matches. A repeat from the same peer updates the name. |
| `assign` | Host | Seat index and role. Stored on `Seat.assign`. The screen does not read it. The role on screen comes from `PlayerView`. |
| `state` | Host | A `PlayerView` for that seat. Applied only if `from` is the joined host, and only if the epoch differs or `v` is newer. |
| `submit_code` | Seat | Puzzle id and the typed string. Judged only while the phase is `active` and the puzzle type is `code`. |
| `hint_request` | Seat | Sets `hintRequested` on that seat. The GM view shows the puzzle id. |
| `hint` | Host | Appends a note to the clues the seat already has, and increments hint counts. Ignored unless `from` is the host. |
| `full`, `closed` | Host | The lobby refused the join, or the GM ended the session. Ignored unless `from` is the host. |

`state`, `hint`, `full`, and `closed` check `from === this.host`. `assign` does not. That gap is real. It does not change the screen, because the UI renders `view.roleName` from a `state` message, and `state` does have the check.

The version check is the whole ordering rule on the player phone:

```ts
} else if (m.t === 'state' && from === this.host) {
  const cur = this.view;
  if (cur && cur.epoch === m.view.epoch && cur.v >= m.view.v) return;
  this.view = m.view;
```

A repeated or reordered view from the same GM process cannot rewind a solved lock. A view from a new GM process has a new epoch, so it replaces the old one instead of being dropped as stale.

Clues are delivered on purpose, and only for the current chapter. `locksForSeat` reads `script.chapters[runtime.chapterIndex]` and maps that chapter's puzzle ids. During chapter 1 the phone does not receive chapter 2's locks at all. When a correct code finishes the chapter, `submitCode` calls `tryAdvanceChapter`, then `deliverAllClues`, then `push`. The next view carries the new chapter title, the new lock list, and the clues that belong to that chapter.

A clue with `seat: null` is shared with every occupied player. A clue with a seat number goes to that chair when the chair is filled. `clueSeatForPlayer` remaps clues for empty roles onto the people who did sit down, round-robin, which is why a two-player table can still receive a four-role script. `engine/session.test.ts` covers that redistribution with *The Locked Study*. A second test runs the small pack through join, a wrong code, a right code, a dependent lock, and escape. Both tests use the in-memory queue. Nothing in `engine/` opens a socket.

The clock follows the same rule. `beginPlay` stores `Date.now()` on the GM phone and starts a one-second timer. `tickTimer` returns a new runtime only when the remaining time is zero, and that is when the phase becomes `lost`. Until then the timer does not push a view. `timerMsLeft` is computed when a view is built. `TimerBar` also runs a one-second interval, and that interval only forces React to render again. It does not subtract from `msLeft`. The digits change when a new view arrives, for example after a guess, a hint, a peer change, or the transition to lost. They are not a local countdown. A player phone's clock cannot end the room.

### Two protocols, stacked

`NearbyRoom.send` wraps the engine message before it touches the SDK. The wrapper is small:

```ts
export type Envelope =
  | { t: 'app'; d: unknown }
  | { t: 'bye' } // sender is leaving the room
  | { t: 'group'; id: string }; // host -> member: the MLS group of this room
```

`app` carries the engine `Msg` in `d`. `bye` means the sender is leaving. `group` carries an MLS group id. MLS is the SDK's group encryption setup. The play session never sends `group`, because `SessionApp` does not pass `group: true`. Keeping the wrapper separate from `Msg` means the game protocol can change without teaching the radio layer about puzzles, and the room can add housekeeping like `bye` without adding a puzzle message for it.

`encodeEnvelope` JSON-stringifies the value, counts UTF-8 bytes with `TextEncoder`, and throws above 16 KiB (`MAX_MESSAGE_BYTES`). `decodeEnvelope` drops anything that is not a string, whose JavaScript length is already over that limit, or whose `t` is not one of the three tags. The packs in the tree are short ASCII text, so the two limits describe the same payloads. They are not the same function. UTF-8 uses at least one byte per character, so a string the encoder accepts also passes the decoder's length check. A multi-byte string can sit under the character cap and over the byte cap. The helper does not sort JSON keys.

A guess has this shape. This is the two types composed, not a line copied from a device log:

```json
{
  "t": "app",
  "d": { "t": "submit_code", "puzzleId": "p_desk", "code": "…" }
}
```

The player phone does not learn the verdict by inspecting that object. `Host.message` runs `submitCode` and then always calls `push`, including when the runtime object did not change. The seat renders whatever view comes back. A modified client can send guesses as fast as it likes. It can draw a lie on its own screen. The table's solved set still lives only in the GM process, so the lie does not spread.

The mobile bridge does not use the engine's `parse`. The envelope layer has already parsed JSON. `wireMsg` keeps the object when `t` is a string, and returns null otherwise. Unknown tags fall out of the `switch` in `Host.message` and `Seat.message`. `submitCode` calls `code.trim()` and will throw if `code` is not a string. That is enough for a cooperative room. It is not a schema.

### One SDK instance, and the config that fixes the star

`APP_ID` is the string `splitkeys` in `mobile/src/session/bridge.ts`. The room helper passes it to the SDK as `appId` and builds the service id `${appId}-room`, so the advertisement is `splitkeys-room`. The README says to use a fixed id you choose, shared by every install, rather than an id issued by a portal. `SERVICE_VERSION` is `"1"`. An announcement with any other version is ignored, which is how you would retire a broken room protocol without talking to old builds.

The play path calls `useNearbyRoom` with that app id and three callbacks. It does not pass `group: true`, so `protocolConfig` calls `bluetoothMeshProtocolConfig(appId, 1)`. This object is the session:

```ts
return {
  appId,
  profile: 'default',
  transports: {
    ble: { enabled: true },
    wifiDirect: { enabled: Platform.OS === 'android', autoAccept: true },
    internet: { enabled: false },
    nostr: { enabled: false },
    reticulum: { enabled: false },
  },
  network: { initialTtl: hops },
  meshRelay: { maxTtl: hops, denseMaxTtl: hops },
  relay: relay
    ? { allowRelay: true, relayPriority: 'always' }
    : { allowRelay: false, relayPriority: 'never' },
  group: { relayEnabled: false, relayBroadcastEnabled: false },
  encryption: { enabled: true, autoKeyExchange: true, storePending: true },
  reliability: {
    ack: { defaultTimeoutMs: relay ? 12_000 : 10_000 },
    retry: {
      maxRetries: 8,
      initialDelayMs: relay ? 400 : 300,
      maxDelayMs: relay ? 6000 : 5000,
      outboxMaxLifetimeMs: 180_000,
      pendingMessageMaxLifetimeMs: 180_000,
    },
  },
};
```

With a hop count of 1, `relay` is false, so the branch taken is `allowRelay: false` and `relayPriority: 'never'`. The ack timeout beside that branch is 10 seconds, with 8 retries, a 300 ms initial delay, a 5 second cap, and a 180 second lifetime for the outbox and for pending messages. These are the knobs the app sets. The SDK is not vendored as source here, so this article does not walk the SDK's retry loop. It reports the config, and the comment the send path relies on.

Encryption is enabled, with automatic key exchange and `storePending`. The helper does not name a cipher. After a Bluetooth neighbor appears, `primeSession` reads `getEstablishmentState`. It stops when the state is `SessionConfirmed` or `SessionPending`. When the state is `HaveKeyPackage`, it calls `establishSecureSession` and backs off, up to six times, from 100 ms toward 400 ms. The host does this when it first sees a Bluetooth neighbor, and again when it accepts a join. The joining phone does it after the host accepts.

Sends go through `sendMessage` with `MessagePriority.High`. The comment on `sendRaw` is the contract the game uses: the SDK queues the payload until the encrypted session is ready, then retries until the message is acknowledged. Split Keys does not keep a second acknowledgement list of its own.

Identity comes up inside `NearbyRoom.start` before any advertisement.

1. Start only from `idle` or `error`.
2. Bump a generation counter and wait for the previous `stop` and `destroy` to finish.
3. Call `requestNearbyPermissions()`.
4. Construct `OfflineProtocol`, then `p.on('all', this.onEvent)` before `p.start()`, so the first event is not missed.
5. Pause 500 ms. If `isMlsInitialized()` is false, call `initializeMlsWithSecureStorage()`.
6. Poll `localAddress()` for up to 15 seconds.
7. Wait for Bluetooth. If it is already on, continue. On Android, try `requestEnableBluetooth`. Otherwise poll `isBluetoothEnabled` for 10 seconds. The helper's comment says iOS reports Bluetooth as off for a moment after start.

That MLS call creates the device identity the SDK stores. It does not create a group, and it does not invite the other phones. Group mode, which does call `meshCreateGroup` and invite members, is a different branch, and the play path leaves it off.

A discovered host is listed only when `provider_peer_id` starts with `off1`. The helper's comment calls those SDK addresses. The name in the join sheet is the service capability `name`, cut to 30 characters. The GM passes `pack.meta.title` into `room.host`, which is why the sheet says "The Locked Study" rather than the host's personal name.

`sign` and `verify` wrap `signData`, `verifySignature`, `getIdentityPublicKey`, and `deriveAddress`. The comment in `signing.ts` calls the signature Ed25519. `verify` returns false unless `deriveAddress(publicKey)` equals the mesh address the caller claims. A signature from a brand new key is not treated as a signature from the neighbor you joined. The game never calls `sign` or `verify`. For game messages, authority is "the sender is the host id this seat joined," together with the SDK session on the send path.

### Why the room helper is longer than the game

`Host.peerUp` and `Host.peerDown` mean something about a chair. A Bluetooth link disappears and comes back. `NearbyRoom` is the adapter that presents a calmer peer list to the engine. The constants are the interesting part, because each one is a comment about how BLE actually behaves.

| Constant | Value | Role |
| --- | --- | --- |
| `TICK_MS` | 2 s | Housekeeping interval. |
| `DISCOVER_MIN_INTERVAL_MS` | 6 s | Discovery is throttled. The comment says the queries flood BLE. |
| `HOST_TTL_MS` | 20 s | A host that stops answering leaves the sheet. `upsertHost` keeps first-seen order so rows do not jump. |
| `NEIGHBOR_SETTLE_MS` | 2 s | The join request waits until the neighbor has been seen at least this long. |
| `JOIN_RETRY_MS` | 8 s | The request is repeated. The comment says a request on a fresh link can be lost. |
| `JOIN_TIMEOUT_MS` | 90 s | The join fails. |
| `PEER_LOST_GRACE_MS` | 20 s | A missing neighbor is not reported as `peerDown` until this expires. |
| Re-advertise | every 4 ticks | The host registers the service again, so a BLE restart does not require another tap. Four ticks is 8 seconds. |

Service discovery can gossip past a direct link. `onAnnouncement` adds a host to the visible list only when that id is already a Bluetooth neighbor. Other announcements sit in `pendingHosts`, capped at 32, until a direct link exists. `refreshDiscovery` also walks `getTopology()` and records BLE links that touch `local_user_id`, because a neighbor event can be missed.

While the status is `hosting`, every `connection_request_received` is accepted. The accept path does not read the service announcement. A phone that can speak a connection request on this mesh, while the GM is hosting, is let in. If this device is not the host, it rejects the request. There is no room password. For a table of friends that is a short join. For a public room it means anyone in Bluetooth range who is running a build with the same `appId` can take a chair.

Leaving is serialized so two native sessions do not overlap. `stop` bumps the generation, sends `bye` to current peers, waits 500 ms, unregisters the service if this device was hosting, calls `stop`, then waits 3 seconds on Android and 500 ms on other platforms before `destroy`. The comment says native BLE teardown is not finished when `stop()` resolves. The next `start` waits on `this.stopping`. The generation counter makes in-flight work from the old session give up when it notices it is stale.

Permissions match that boundary. On Android 12 (API 31) and newer the helper requests `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, and `BLUETOOTH_CONNECT`. On older Android it requests `ACCESS_FINE_LOCATION`, which is what scan required then. On iOS, `requestNearbyPermissions` returns immediately and the system prompts from the Bluetooth usage strings. The checked-in `AndroidManifest.xml` declares `INTERNET` and does not itself declare the Bluetooth permissions. JavaScript requests those before `start()`. This repository does not include the SDK's merged Android manifest, so this article does not list permissions that might arrive from the library binary.

`mobile/index.js` imports `react-native-get-random-values` before the app, so `crypto.getRandomValues` exists for the SDK. `metro.config.js` watches `engine/` and resolves modules from both the app and the workspace root. It does not alias the SDK.

While a GM session is on screen and the phase is still in progress, `SessionApp` calls `activateKeepAwake`. That asks the GM phone to stay awake. It is not a background mesh runtime. The call is wrapped in try/catch because the native module is treated as optional. iOS lists `bluetooth-central` and `bluetooth-peripheral` as background modes. The JavaScript does not implement a background session manager, and this article does not report what the radio does after the process is suspended.

### What the mesh module contains and the game leaves off

`mobile/src/mesh/index.ts` exports three capabilities `SessionApp` does not turn on. They are real code, and they solve different problems from the escape room.

**Group mode and `DataStore`.** If you pass `group: true`, the host calls `meshCreateGroup`, invites each member once `hasPendingKeyPackage` is true, and sends `{ t: 'group', id }`. The member adopts the group after the `group_member_added` event and after `meshGetGroupInfo` succeeds. The hop argument becomes 3. In `bluetoothMeshProtocolConfig` that flips `allowRelay` to true and `relayPriority` to `always`. The nested flags `group.relayEnabled` and `group.relayBroadcastEnabled` stay false in that same object. The helper's comment says the group id can be used as a `DataStore` space id. `DataStore` is re-exported and has no caller in the app. A replicated copy of the story pack would place the solutions on every member that stored the space. That is the outcome the engine is built to avoid.

**`useMeshRelay`.** `MeshRelaySession` starts the same SDK with a hop limit of 3 and `allowRelay: true`, and it does not register a service. It counts Bluetooth neighbors and forwards. It does not speak the room protocol. Nothing in the UI mounts the hook. The play config leaves relay off because the players are standing next to the host. Another hop would be a different product: a phone in the middle forwarding frames it does not need to understand. The epoch check would still drop a duplicate view, which is useful, and it would not remove the extra delay. That delay is a reason to measure the helper on hardware before treating it as the default. The internet transport stays disabled in this config as well.

**Identity signatures.** Use `sign` and `verify`, including the `deriveAddress` check, when a phone must tie a statement to a mesh address and cannot simply trust the host id. This game uses the smaller check on `state`, `hint`, `full`, and `closed`. The envelope is `JSON.stringify`, which follows key insertion order. There is no canonical encoding here for a signature to cover.

## End-to-end workflow

The same three layers show up in order when someone hosts, joins, and tries a code. Each phone has its own `NearbyRoom` and its own `OfflineProtocol`. The diagram names them separately so a send does not look like a function calling itself.

**The GM brings the room up.** The home screen calls `onHost(pack)`. `SessionApp` builds a `Host` with `meshSend(room.send)` and the pack, then calls `room.host(pack.meta.title)`. Status moves from `starting` to `hosting` after permissions, MLS identity, a local `off1…` address, Bluetooth, and `registerService('splitkeys-room', '1', { name })`. The dashboard reads `GmView`. **Open briefing** stays disabled until the seated count reaches `minSeats`. `Host.start` returns early in that case as well, so the button is not the only guard.

**A player finds that host.** `room.discover()` runs the same start sequence with role `member`. Bluetooth neighbors and throttled `discoverServices` produce `service_discovered` events. The join sheet lists `room.hosts`. It does not list `Seat.rooms`. The first discovery query can run as soon as a direct Bluetooth neighbor is seen. Later queries wait at least 6 seconds, because the helper comment says those queries flood BLE. The 2 second settle applies after the player taps a row. It delays the connection request. It does not delay the row itself. An empty sheet until that first neighbor event is normal.

**Tapping a room is two joins.** The button calls `seat.join(hostId)` and `room.join(hostId, name)`. The engine join records the host id and emits `{ t: 'join', name }` immediately. The mesh join waits out the 2 second settle, then calls `sendConnectionRequest`, and repeats every 8 seconds for up to 90. On the GM phone, `acceptConnectionRequest` records the peer, primes the encrypted session, and `onPeerJoined` calls `host.peerUp`. The radio connection makes the peer visible. The engine `join` message takes the chair. A phone can be a Bluetooth neighbor and still receive `full` once the lobby has closed or every seat is taken. The app does not wait for status `connected` before calling `seat.join`. The comment on `sendRaw` is what allows that early `join` to wait until the encrypted session exists.

**The host sends a view.** `push` sends `{ t: 'state', view }` to that peer only. Clues are not delivered until the GM opens the briefing. If a `PlayerView` exists and the phase is still `lobby`, `SessionApp` renders the play screen: an empty desk, and the locks for chapter 1. Submitting a code in that phase makes `submitCode` return `not_active`, and `Host.message` still pushes a new view. When the phase is `briefing`, the screen is the dossier. When the phase is `active`, the play screen returns, now with clues.

**The guess.** The player types a code. The seat sends an intent. The host compares it with the pack. Both screens update from the views `push` builds. The Bluetooth arrows below are the SDK's delivery, not a method this app calls by name.

```mermaid
sequenceDiagram
  participant UI as Player screen
  participant Seat
  participant PRoom as Player NearbyRoom
  participant PSDK as Player SDK
  participant GSDK as GM SDK
  participant GRoom as GM NearbyRoom
  participant Host
  participant GM as GM screen
  UI->>Seat: submitCode(puzzleId, code)
  Seat->>PRoom: send(hostId, Msg)
  PRoom->>PSDK: sendMessage app envelope
  PSDK->>GSDK: SDK delivers over the radio
  GSDK->>GRoom: message_received
  GRoom->>Host: onMessage(from, Msg)
  Host->>Host: submitCode against the pack
  Host->>GM: onChange(GmView)
  Host->>GRoom: state with PlayerView
  GRoom->>GSDK: sendMessage
  GSDK->>PSDK: SDK delivers over the radio
  PSDK->>PRoom: message_received
  PRoom->>Seat: app payload
  Seat->>UI: apply the view if the epoch differs or v is newer
```

`submitCode` trims the string and compares it with `solution`. A mismatch stores a higher attempt count and leaves `solved` unchanged. The lock stays available. `rejectToken` is passed into `CodeLock`, and `setRejectToken` is never called, so the shake animation does not run. What the player sees is the same lock on a newer view, often with the timer snapshot moved forward. A match appends the puzzle id, may advance the chapter, delivers the clues for the seats that should hold them, and sets `won` when `finale.requires` is complete. The widget does not receive a boolean. It receives the next view.

**A dropout.** `neighbor_lost` starts a 20 second timer. If the link returns first, `backInRange` cancels the timer and the engine never sees `peerDown`. If the timer fires, `onPeerLeft` calls `peerDown`. The host marks the seat disconnected and stops pushing to that id. The GM tile then reads Away. The seat sets `hostLost`. The "walk closer" copy is on `WaitingRoom`, and that screen is used only while `seat.view` is still null. Once a view exists, the player stays on the dossier or the play screen and keeps the last view. When the neighbor returns, `peerUp` runs again. If the peer already has a chair, the host pushes state. If the returning peer is the host this seat joined, the seat sends `join` again. The epoch and `v` decide whether that state replaces what is on screen.

**The end.** **End session** calls `host.close()`, which sends `closed` to remote seats, then `room.leave()`, which sends `bye` and tears the protocol down. A member that receives `bye` fails the room with the message "The host ended the session."

## Important engineering decisions

These are choices visible in the tree. The trade-offs are read from that code. Where a different design would also be reasonable, it is analysis, not a second implementation hiding in the repository.

**The script stays in one process.** A mesh SDK makes a replicated document easy to reach for. This repository even exports `DataStore` and can create an MLS group id for it. Split Keys keeps `StoryPack` inside `Host` and sends each seat a view. The cost is concrete. Kill the GM app and the solved set is gone, because `RoomRuntime` is memory. The benefit is also concrete. A member cannot sync its way to the solution. The same cut fits other games with hidden information, such as a hand of cards, fog of war, or a teacher's answer key. Replicate what every client is allowed to store. Keep the rest in one process.

**The engine is a port.** `Send` is a single method. `engine/session.test.ts` drives two seats through an in-memory queue until the room escapes. That test never opens Bluetooth or loads the SDK. The README points at the [flush](https://github.com/mizanxali/flush) project as the pattern this engine follows: host-authoritative rules, and a thin edge for the network. This repo's edge is `meshSend` plus `NearbyRoom`. The cost is `wireMsg`, which is a weaker check than `parse`. The benefit is that puzzle rules can be tested without a radio.

**One protocol instance, and a generation counter.** The helper owns the only `OfflineProtocol` for the room, waits for teardown, and ignores work whose generation is stale. The comment on the Android wait is that `stop()` returns before native BLE teardown finishes. The cost is a pause of a few seconds when you leave and host again, and three seconds of that pause on Android. The benefit is that a retry does not overlap two native sessions.

**A star, with relay written and unmounted.** One hop matches a table that can hear the host. The reliability block uses the shorter ack timeout in that mode. `useMeshRelay` is the extension for a larger space, and it is not mounted, which is easier to see than a flag buried in a screen. Turn it on when a middle phone should forward frames. Leave it off while everyone is in one radio neighborhood of the GM.

**Automatic accept.** The host accepts every connection request while it is hosting. That matches a 90 second join among friends. It is a poor fit for a public room. A passphrase would be an application message, checked in `Host.message` before a chair is granted. The SDK connection could stay automatic. The seat would not. That check does not exist today.

**The local seat is a function call.** A two-phone playtest needs a player on the GM device. Modeling that player as a mesh peer of the same phone would put clues on the radio for no benefit, and it would make the GM UI wait to discover itself. `__local_seat__` is handled inside `Host`. `push` skips it. Clue redistribution for empty roles stays in the engine, next to the tests, and does not care which phones are nearby.

**Ordering sits above the SDK's retries.** An acknowledgement answers whether a frame reached the peer. It does not answer whether the frame is still the room. The epoch and `v` drop a stale `state` from the same GM process. The epoch comes from `Math.random()`, which is a reasonable tie-break between two runs of one process. It is not an authenticator.

**Callbacks go through a ref.** `useNearbyRoom` reads options once when it constructs the room, and reads callbacks from a ref after that. Session status can update without restarting Bluetooth. The bridge is created once, on the first effect, and `me()` is captured then. `room.localId` is still empty in the initial snapshot, because `host()` or `discover()` has only just been called. Routing does not use that snapshot. The sender id on `message_received` is the peer id stored on the seat. `Host.me.id` is only an id that `push` and `close` skip. An empty string does not collide with an `off1…` address or with `__local_seat__`. It would start to matter if a later change treated `me.id` as the mesh identity.

## Reliability, security, and edge cases

This section is the list of limits that change how the earlier sections should be read.

**Encryption.** The play config enables encryption, automatic key exchange, and `storePending`. The helper calls `establishSecureSession` until the establishment state is pending or confirmed, and it sends at high priority under the queue-until-session comment. This repository does not contain the SDK's cryptographic specification. A cipher name, a forward-secrecy proof, or a threat model would be a guess. MLS identity initialization runs on every start. MLS group membership does not run on the play path.

**Who can join.** While the GM is hosting, `onJoinRequest` accepts every connection request. It does not check a password, a list of allowed keys, or a signature. The practical controls are physical proximity, the shared `appId`, and the decision to tap host. That matches a playtest among friends. It is not an access-control design for untrusted neighbors.

**What a joined peer can do.** They can send `join`, `submit_code`, and `hint_request`. The host ignores `submit_code` from an id that has no seat. It applies a solution only when the phase is active and the puzzle is an available code lock. Other phones accept `state` only from the host they joined, so a player cannot broadcast a fake solved lock that the table will believe. The modified client can still draw anything on its own screen.

**Delivery.** The reliability object sets an ack timeout, a retry schedule, and 180 second lifetimes. The helper comment says the SDK queues and retries until acknowledgement. `meshSend` logs a failed send. Several paths in the room helper swallow errors from `bye` and from accept with an empty `catch`. The app does not keep its own queue of engine messages on disk. There is no test in which a killed radio delivers a guess exactly once. A duplicated view is harmless because of `v`. A duplicated `submit_code` calls `submitCode` again. A second copy of a correct code hits `already_solved` and still pushes. A second copy of a wrong code increments `attempts` again.

**Hints can double.** `sendHint` transmits a `hint` message and then calls `push`, which transmits a `state` whose clues already include that note. The seat appends the `hint` onto its current view, and it also replaces the view when `state` arrives. If `state` is applied last, the player sees one copy. If `hint` is applied after `state`, the note is appended onto a view that already contains it. The next `state` cleans that up. The app does not sequence the two messages beyond sending `hint` first.

**Disconnects.** After 20 seconds the GM tile shows Away and the host stops pushing to that id. The chair is kept. Coming back in range runs `peerUp` and, on the host, a fresh `push`. The player "link lost" screen is only shown before the first view. There is no election of a new GM if the host process dies.

**Time and wrong codes.** Only the GM interval can move the phase to `lost`. Between events the on-screen timer holds the last `timerMsLeft`, even though `TimerBar` re-renders every second. A wrong code does not shake the field.

**Size.** One envelope, 16 KiB, JSON. The shipped clues are short text. The clue type allows `text`, `image`, or `audio`, and an image clue of any real size would not fit in one message.

**Other gaps, each in one place.** `wireMsg` checks the tag and stops there. `assign` is stored from any sender and ignored by the UI. `stuck` on the GM view is true for every occupied seat once any puzzle reaches three attempts, rather than a per-seat count. `Seat.rooms` is updated and unused by navigation.

**Platform.** The README says simulators do not discover peers, and that a mesh playtest needs physical devices. The application code has no simulator branch that implements discovery, so that limit is project documentation together with how BLE works in practice. It is not a unit test. `PrivacyInfo.xcprivacy` reports no tracking and an empty collected-data array, with required-reason entries for user defaults, file timestamps, and system boot time. The game's own on-device persistence is the display name. What `initializeMlsWithSecureStorage` writes is the SDK's concern, and this article does not inventory it.

## What developers can learn

Copy the split, not the theme.

Keep the rules that must stay true in a module `node --test` can run. That module should decide who may see which fact, who may change it, and how a newer snapshot replaces an older one. Put the radio in one object that owns the only SDK instance in the process. Give that object a small envelope. Let the inner messages be your protocol.

On the evidence of this repository, the SDK is asked to do four jobs.

1. Provide a stable local address (`localAddress`, filtered to the `off1` prefix in this helper) after MLS identity init.
2. Discover a service you register. Here that is `MeshServices` and `splitkeys-room` at version `1`.
3. Hold an encrypted session between two phones (`encryption` in the config, `establishSecureSession`, `sendMessage`) across a link that drops and returns.
4. Deliver events for neighbors, connection requests, and inbound messages. Subscribe before `start()`.

Use a hop limit of 1 and `allowRelay: false` when everyone who matters can hear the authority directly. Use `useMeshRelay` when another phone should forward frames. Use `group: true` and `DataStore` only after you have decided that every member may store the document. Use `sign` and `verify`, with the `deriveAddress` check, when the receiver cannot trust the sender id and you have a canonical encoding. This envelope does not provide one.

The integration order that matches `NearbyRoom.start` is short. Pick one `appId` for every install. Request permissions before `new OfflineProtocol`. Subscribe, start, then wait until identity and Bluetooth are actually up. Budget seconds. Advertise a versioned service, and on the client show a peer only after a direct link exists. Decide your own accept policy. This app accepts every request while hosting. Prime the secure session when a key package is waiting, and send application payloads through the SDK's queue unless you have measured a reason to add another. Keep "the link is up" separate from "this person has taken a chair." Split Keys does that with `room.join` and with `{ t: 'join' }`. Project a view per recipient from one authority, and stamp it so reordering cannot rewind the UI. Tear the protocol down on one path, and wait until native Bluetooth has finished before you construct another instance.

The engine tests protect the rules. They do not replace two phones. The README's bar for the mesh is physical devices, with Bluetooth on, and Metro running if you are developing.

## What's next?

What you can run from this repository today is a host-authoritative room of code puzzles, with chapters, hints, a GM clock, a briefing, and a debrief. The session is one encrypted hop over the mesh SDK, with Bluetooth discovery and the timings above. A local seat and vacant-role clue sharing make a two-phone playtest of the four-role skeleton possible. MLS groups, `DataStore`, a three-hop relay session, and the identity `sign` / `verify` helpers are in `mobile/src/mesh/` and are not on the play path.

What you should not describe as done is a room that survives the GM app being killed, a timer that moves between views, a visible rejection when a code is wrong, solvers for the other puzzle types, items in the bag, a passphrase or an allow-list, or multi-hop play as the default evening. Mounting the relay helper, or turning on group mode, would still need a hardware test. The Android release build still signs with the debug keystore. The 45-minute field in the pack meta is a duration. The README's "skeleton" wording is about the script. Those are different facts. Range, throughput, battery cost, and iOS background behavior are not measured in the tree.

A sensible next change inside this codebase is to persist the host runtime, and to validate `Msg` at the bridge with something closer to `parse`. Both can be tested without a radio. A different product can reuse `NearbyRoom` as the session edge and keep that product's secrets in its own host process.

## Conclusion

Put the answers in one process. Use the mesh to move the view.

Split Keys is that pattern, running as an escape room on the phones in the room. The game master phone holds *The Locked Study*. `@offline-protocol/mesh-sdk` 0.31 finds the other phones and carries each seat's view over a one-hop Bluetooth session, with encryption turned on and with relay left off. A late or repeated view can be ignored because it has a version. A lost link can pause a seat. The code, as written, does not create a second copy of the script, and it does not appoint a second game master.

## Call to action

If you are building a session that should work in the room you are standing in, start with the mesh SDK docs at [offlineprotocol.com/docs](https://www.offlineprotocol.com/docs) and with the nearby-room patterns in [offline-app-examples](https://github.com/Offline-Protocol/offline-app-examples). The package this app depends on is `@offline-protocol/mesh-sdk` 0.31.0. The files to read beside those docs are `mobile/src/mesh/room.ts`, `mobile/src/mesh/runtime.ts`, and `engine/session.ts`.

The published package metadata for the SDK is AGPL-3.0-only. The project README also says embedding it requires that license or a commercial license from Offline Protocol. The escape-room engine and the application code in this repository are MIT-0. Read both before you copy the helper into something you ship.

Run it the way the radio works. Use two physical phones, with Bluetooth on, one host, and one join. Simulators are for the UI. The mesh session is for devices that can hear each other.

---

*Primary sources: `mobile/src/mesh/room.ts`, `runtime.ts`, `envelope.ts`, `hosts.ts`, `permissions.ts`, `signing.ts`, `useNearbyRoom.ts`, `relaySession.ts`, `mobile/src/session/bridge.ts`, `mobile/src/SessionApp.tsx`, `engine/session.ts`, `engine/runtime.ts`, `engine/pack.ts`, `engine/session.test.ts`, `mobile/package.json`, `package-lock.json`, `README.md`. SDK behavior described here is the surface this app calls and the `ProtocolConfig` it passes. It is not a specification of SDK internals that this repository does not contain.*
