# SEO and distribution

Package for the article *The script stays on the GM phone*. Do not invent a canonical URL. The repository has no published post URL, byline, or Open Graph image. Attach those at publish time.

The HTML draft at `docs/blog/building-splitkeys-with-the-offline-protocol-sdk.html` uses a different title in its `<title>` tag (“Building an offline escape room on the Offline Protocol mesh SDK”) and the same substantive framing. If both stay online, pick one canonical.

## SEO package

**SEO title:** The script stays on the GM phone: Split Keys and the Offline Mesh Protocol SDK

**Meta description:** The game master phone keeps the escape-room script. Split Keys uses the Offline Protocol mesh SDK 0.31 to send each player a private seat view over Bluetooth.

**Primary keyword:** Offline Mesh Protocol SDK

**Secondary keywords:**

- `@offline-protocol/mesh-sdk`
- Offline Protocol mesh
- host-authoritative multiplayer
- Bluetooth LE React Native
- offline escape room
- NearbyRoom
- Split Keys

**Search intent:** A developer evaluating how to integrate `@offline-protocol/mesh-sdk` for local multiplayer, especially when some state must not be replicated to every peer. Secondary intent: understanding the Split Keys architecture (GM authority, BLE room helper, envelope).

**Suggested URL slug:** `script-stays-on-the-gm-phone`

**Suggested tags:** Offline Protocol, mesh SDK, React Native, Bluetooth, host authority, mobile, peer-to-peer

**Suggested categories:** Engineering, Mobile, Networking

**Title tag length:** about 78 characters. If a CMS caps near 60, use: `Split Keys on the Offline Mesh Protocol SDK`.

**Meta description length:** about 155 characters.

Phrases deliberately avoided as primary keywords: “offline multiplayer” alone, “revolutionary mesh,” any performance number.

## Social distribution

### 1. LinkedIn

Split Keys is an escape room that runs on the phones at the table. One device, the game master’s, holds the script. The others receive a seat: their clues, the lock labels, and a status of locked, available, or solved. The solution field never leaves the GM process.

The transport is `@offline-protocol/mesh-sdk` 0.31. The play session is a one-hop Bluetooth star: the internet transport is off, relay is off, and an MLS group is available in the helper but not used for the game. A nearby-room object owns the only SDK instance, advertises `splitkeys-room`, and carries engine messages inside a small JSON envelope.

The new engineering article walks that boundary: what the engine decides, what the SDK is asked to deliver, and which mesh features the play path leaves turned off on purpose.

Read it if you are putting hidden information on a mesh, such as an answer key, a hand of cards, or fog of war, and the other phones should receive a view rather than a copy of the secrets.

`@offline-protocol/mesh-sdk` · Bluetooth · React Native

### 2. X

The combination stays on the GM’s phone. Split Keys sends everyone else a seat view over a one-hop Bluetooth session (`@offline-protocol/mesh-sdk` 0.31): encrypted JSON, relay off, no replicated script.

New engineering note: host authority, the room helper, and the mesh features the game does not turn on.

### 3. Company newsletter introduction

**Subject:** The script stays on the GM phone

Split Keys is a small escape room with a useful mesh shape. The story pack lives in one process. Players get a projection of their own seat. `@offline-protocol/mesh-sdk` 0.31 finds the other phones and delivers encrypted JSON over Bluetooth, configured as a one-hop star with the internet transport disabled.

The article is for developers integrating the SDK, not a feature list. It covers the two-layer join (radio connection vs taking a chair), the BLE timings in the room helper, and why a replicated `DataStore` of the script would publish the answers. Group mode, a relay phone, and identity signatures are in the repository and are not on the play path.

Application code is MIT-0. Embedding the SDK is AGPL-3.0-only, or a commercial license from Offline Protocol.

### 4. Medium publication description

**Subtitle / dek:** How an escape room keeps solutions in the game master’s process and uses `@offline-protocol/mesh-sdk` 0.31 to carry encrypted seat views over Bluetooth.

**Tags:** React Native, Bluetooth, Peer-to-Peer, Mobile Development, Software Architecture

**Canonical note for editors:** Technical article. No benchmarks. The app is a 0.1.0 playtest, and *The Locked Study* is a skeleton script with a 45-minute duration field. Do not add a “production case study” line.

### 5. Dev.to introduction

**Series / tags:** `#reactnative` `#bluetooth` `#architecture` `#mobile`

**Opening paragraph to paste above the fold:**

If every phone has the script, the combination is a file read. Split Keys loads the pack on the game master device and sends each player a `PlayerView`: clues for that seat, lock labels, and a status. The lock object does not include the solution. The integration is a TypeScript host and seat, a `NearbyRoom` helper that owns one `OfflineProtocol` instance per phone, and `@offline-protocol/mesh-sdk` 0.31 on a one-hop Bluetooth session with encryption enabled. MLS groups, `DataStore`, a relay session, and identity signatures are in the repo. A normal game does not turn them on.

**Canonical URL and cover image:** add when the post exists. Do not point Dev.to at a guessed Offline Protocol URL.

## Cross-posting checklist

- Use the selected H1. Keep `@offline-protocol/mesh-sdk` and `0.31` in the first screen.
- Keep the Mermaid diagrams, or replace them with the exported figures in `BLOG_VISUAL_ASSETS.md` before posting to channels that strip Mermaid.
- Keep the license sentence (MIT-0 app, AGPL-3.0-only package metadata, commercial alternative as stated in the README).
- Do not add customer logos, range claims, or a line that the session needs no radio. Bluetooth is the transport the play session starts.
- Link [Offline Protocol docs](https://www.offlineprotocol.com/docs) and [offline-app-examples](https://github.com/Offline-Protocol/offline-app-examples). Both URLs are in the repository README.
- Code excerpts must stay aligned with `mobile/src/mesh/runtime.ts` and `engine/session.ts` if the tree moves.
