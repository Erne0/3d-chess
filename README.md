# 3D-Chess

A playable 3D chess game in the browser, with a hand-modelled Staunton set.

- Play a friend online with an invite link (direct peer-to-peer WebRTC via Trystero, signalled over public Nostr relays), two players on one screen, or Stockfish bots from about 800 to 3200 Elo.
- Left click a piece, then a highlighted square to move or capture. Right drag rotates the view, scroll zooms.

Static site: no build step. Bots use [Stockfish.js](https://github.com/nmrugg/stockfish.js) (GPL-3.0, see `STOCKFISH-LICENSE.txt`).
