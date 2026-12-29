# Fam vs Zombies

A lane-defense browser game where family members hold the street against zombies. Plain HTML, CSS and JavaScript in one file, with no build step.

- **Faces:** players add photos in the game. Photos stay in that browser's storage. In a family room, each player can turn on sharing, which sends their names and photos straight to the other players' browsers for that room only. Nothing is stored on a server.
- **Family room:** one player creates a room and shares its 5-letter code or link. The room lives on that player's device, so everyone waits while that page is closed. Refreshing keeps the code and the game.
- **Connection:** phones connect to each other with [PeerJS](https://peerjs.com) and its free public server. To use your own server, set `window.FAMZ_PEER = { host, port, path }` before the game script.

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000. Opening `index.html` directly also works, and there live play connects tabs of the same browser.
