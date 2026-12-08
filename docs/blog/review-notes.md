# Editorial review — mesh SDK article

Reviewed against the Split Keys tree on `main` (`@offline-protocol/mesh-sdk` `^0.31.0`, `NearbyRoom` in `mobile/src/mesh/room.ts`). The previous draft is not in the working tree; this note compares that draft’s technical claims with the code, then with the revised article.

## Verdict

The previous draft cannot ship. It documents an integration this repository no longer has. The revised article at `docs/blog/building-splitkeys-with-the-offline-protocol-sdk.html` replaces it.

## What the previous draft got wrong

| Claim in the previous draft | Code on `main` |
| --- | --- |
| `@offline-protocol/sdk` and `@offline-protocol/react-native` at `0.9.0-beta.4` | Single dependency: `@offline-protocol/mesh-sdk` `^0.31.0` in `mobile/package.json`. |
| Separate `NearbyRoomHost` and `NearbyRoomGuest` classes | One `NearbyRoom`. Role is chosen by `host()`, `discover()`, and `join()`. |
| Wi-Fi LAN as a peer of BLE, plus an optional TURN relay via `useMeshRelay` | `bluetoothMeshProtocolConfig` enables BLE everywhere and Wi-Fi Direct on Android only. `internet`, `nostr`, and `reticulum` are off. `useMeshRelay` is a Bluetooth store-and-forward node (hop limit 3). `SessionApp` does not mount it. The play path sets `allowRelay: false` and `initialTtl: 1`. |
| Application messages signed with Ed25519, canonical JSON, and replay nonces | `NearbyRoom.sign` / `verify` exist and are unused by the game. Envelopes are `JSON.stringify`. Ordering is the engine’s `epoch` plus monotonic `v` on `PlayerView`. |
| Metro aliases for the SDK and a broad crypto / `TextEncoder` / `URL` / `events` polyfill set | `mobile/metro.config.js` only watches `engine/` and sets `nodeModulesPaths`. `mobile/src/polyfills.ts` imports `react-native-get-random-values`. |
| MLS group and `DataStore` as the session model | Group mode is optional on `NearbyRoom` and off in `SessionApp`. `DataStore` is re-exported and unused. The live path is encrypted 1:1 `sendMessage`. MLS identity init (`initializeMlsWithSecureStorage`) does run; that is not a group. |

Diagrams that showed host and guest classes, a TURN hop, or a signed envelope as the game frame did not match `room.ts` or `SessionApp.tsx`.

## What was weak even where the direction was right

- The opening sold “offline” in the abstract. The constraint that forces the design is narrower: solutions cannot leave the GM process, including via a replicated document.
- SDK explanations named transports and then restated them. They skipped the two-layer join (`room.join` versus engine `{ t: "join" }`), the 16 KiB envelope cap, service id `splitkeys-room`, and the BLE timings that justify the helper (2s settle, 8s re-advertise, 20s peer grace, 90s join timeout).
- Code samples were shaped like the SDK the draft remembered. The useful samples are `bluetoothMeshProtocolConfig`, the `state` version check, and the `useNearbyRoom` callback ref.
- “The SDK does not know what a clue is” is true and was repeated until it stopped informing. Once is enough, next to `PlayerView` having no solution field.
- SEO title and headings chased “offline multiplayer” without the package name or the host-authority query a reader would actually type. Several paragraphs could have been written for any mesh product.

## What the revision keeps

- The engine is the authority. Seats send intents. The host sends projections.
- The story pack is loaded on the GM device. Players receive a per-seat view.
- One SDK instance per active room. The app id is the fixed string `splitkeys`.
- Encryption is on, with automatic key exchange. Sends are queued until the session exists.
- The local GM seat (`__local_seat__`) never goes on the radio.
- License split as the README states it: application code MIT-0; embedding the mesh SDK requires AGPL-3.0-only or a commercial license.
- Physical devices are required. Simulators do not discover peers.

## What the revision adds, all from this tree

- Stacked protocols: room envelope `{ t: "app" \| "bye" \| "group" }` around engine `Msg`.
- Star versus the unused group and relay helpers, including why a replicated `DataStore` would copy solutions onto every member.
- Identity signing as an available API with the `deriveAddress` check, and an explicit statement that the game does not use it.
- `wireMsg` versus `parse`: the bridge is not the tested parser.
- iOS local-network usage strings versus the transport config that actually starts.
- Android runtime permission split (API 31+ versus fine location) and the 3s BLE teardown wait.

## Associated docs

- `docs/index.html` links the revised article.
- `README.md` mesh bullets now match `runtime.ts`. The previous “iOS: local network when on shared Wi-Fi” line overstated the session config. Info.plist still declares local-network usage; the article says so.
- No application source was changed.

## Second-pass corrections after re-reading the UI

- The engine `room` message is stored on `Seat.rooms`. No screen reads it. The join sheet lists `room.hosts` from service discovery. The article said otherwise for one draft sentence; the published table does not.
- `GmView.stuck` is a single flag, true for every occupied seat once any puzzle’s attempt count reaches three. The article does not describe a per-seat counter.
- `assign` is applied without the `from === host` check that `state`, `hint`, `full`, and `closed` use. The article does not claim the check is universal, and it does not turn that gap into a security sidebar.

## Left for publish time

- Canonical URL, byline, and Open Graph image. Inventing an `offlineprotocol.com` post URL would be worse SEO than omitting it.
- A read of the SDK’s own guide if marketing wants phrases the import list does not prove. This draft stays inside what Split Keys calls.
