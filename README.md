# MeshCore, explained with radios and repeaters

A friendly, playful page that explains how the [MeshCore](https://meshcore.io/) LoRa mesh works: keys and one-byte hashes, floods and learned paths, channels, room servers and air time. In English and German, with a small game around Freiburg where you write, switch repeaters off and watch the mesh find its way.

**▶ Read:** <https://nebocamin.github.io/meshcore-explained/> · **▶ Play the full game:** <https://nebocamin.github.io/meshcore-explained/meshcore-game.html>

The language follows your browser; switch with EN/DE at the top or add `?lang=de` / `?lang=en` to the link.

![The explainer page](screenshots/01-explainer.png)

| | |
|---|---|
| ![Your key, one byte of it](screenshots/02-keys.png) | ![Flood once, then direct](screenshots/03-paths.png) |

## The explainer page

`index.html` walks through MeshCore in six steps:

1. **Your key, one byte of it**: roll a radio, see its 32-byte public key and the 1-, 2- or 3-byte hash that stands for it in paths, build an advert and watch its size. A slider shows how likely two repeaters in your area share a one-byte hash.
2. **Flood once, then direct**: a small mesh with five repeaters. The first message floods, the answer brings the path back, the next message only wakes the repeaters on that path. Switch a repeater off and watch the app flood again to find a new path. A tally counts the transmissions.
3. **What the repeaters get to see**: a direct message and Public, hashtag and private channel messages, as a repeater sees them and as Mia sees them. The hashtag key and channel hash are computed with real SHA-256, the way MeshCore apps do it.
4. **Air time is precious**: a LoRa time-on-air calculator with spreading factor, bandwidth, message length and a flood vs. direct comparison, plus the EU 10 % duty cycle.
5. **What's special about it**, and the honest trade-offs.
6. **MeshCore, Reticulum, Matrix and my projects**: a comparison table, Meshy, MeshCore Open, meshcore-tui and meshcore-cli, my repeater Nebelfunk and the meshtrix/rettrix bridges.

## The game

![The MeshCore game](screenshots/04-game.png)

`meshcore-game.html` puts a small mesh around Freiburg on one screen: seven repeaters (Nebelfunk, Tuniberg, Schlossberg, Uni roof, Kandel, Rosskopf, Schauinsland), your laptop with Meshy, Mia's phone with MeshCore Open, Lena's T-Deck and a room server.

- write direct messages and watch the first one flood and the next ones go direct;
- switch repeaters off and block radio links: two direct tries fail, the last one floods and finds a new path;
- write to Lena before you have her key, let her advert, and find out that her T-Deck also needs *yours*;
- send on Public and `#freiburg`: always a flood, no ACK, the sender's name is just text;
- switch Mia off, post to the room server, let her log in again and receive the post;
- click any radio to see its contacts and learned paths, or any repeater for its counters.

The log on the left tells the story step by step; the buttons sit right below the map.

![Das Spiel auf Deutsch](screenshots/05-game-de.png)

## What is faithful to MeshCore

- Companions never repeat. Repeaters repeat every flood once, append their hash to the path and drop duplicates; the first copy to arrive wins.
- Direct packets carry the path. Only the repeater whose hash comes first repeats the packet, and it removes itself from the path.
- The first direct message floods. The recipient returns the path together with the ACK as a flood, the sender stores it, and a return path is sent back directly.
- When the ACK is missing, the app retries and floods on the last attempt, the default in the official app.
- To exchange direct messages, both sides need each other's public key (from an advert or a QR code).
- Channel messages always flood, get no ACK, and carry the sender's name as unverified text. Public uses a published key; a hashtag key is `SHA-256("#name")[:16]`, and the channel hash is the first byte of `SHA-256(key)`.
- Packet details: header `0x0A` (direct text message) and `0x15` (flooded group text), 1-byte hashes, a 2-byte MAC, AES-128.
- Room servers keep posts and push up to 32 unseen ones when a member logs in.
- Air time uses Semtech's LoRa formula with the preamble MeshCore uses (32 symbols up to SF8, 16 above).

## Simplifications

- Radio timing is idealised: no collisions, no listen-before-talk, and every hop takes the same time in the game.
- The path exchange and ACKs are shown as separate packets; the room server login is a single exchange, and pushes are not retried.
- Regions (transport codes), multi-byte paths in the game, `flood.max`, telemetry and the companion protocol are left out.
- The places are real Freiburg landmarks, but this is not the real mesh, and the hashes are made up (Nebelfunk's `f5` aside).

## Sister projects

[Reticulum, explained](https://github.com/nebocamin/reticulum-explained) and [Matrix, explained](https://github.com/nebocamin/matrix-explained) are the same kind of page for a mesh where any device can route, and for group chats copied across homeservers.

## Run it

Two self-contained HTML files, no build, no dependencies, no tracking. Open `index.html` in a browser, also offline.

## License

GPL-3.0, see [LICENSE](LICENSE). MeshCore is created by Scott at Ripple Radios and released under the MIT License; Meshy, MeshCore Open, meshcore-tui and meshcore-cli belong to their authors.
