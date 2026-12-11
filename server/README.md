# Fortnite-Douala online server

What it does: matchmaking (a match starts with 50 players or after a 20 s countdown, bots fill the empty slots),
relays the players' positions/shots/walls, and keeps the kills leaderboard.

## Run it on your computer (test)
    npm install
    npm start          (listens on port 8080)
In the game: Settings -> Game server -> `ws://localhost:8080`  (open the game from http://localhost, not from a file)

## Put it online (free): Render.com
1. Put this `server` folder in a GitHub repository.
2. Render -> New -> Web Service -> pick the repository.
3. Build command: `npm install`   Start command: `npm start`   (free plan is fine)
4. Render gives you an address like `https://douala-royale.onrender.com`.
5. In the game's `config.js` write:  `window.DF_CONFIG={server:'wss://douala-royale.onrender.com'};`  then upload the site again.

Notes
- Free hosts go to sleep after a while: the first player waits ~30 s for it to wake up (the game falls back to bots after 4.5 s, then tries again).
- The leaderboard is saved in `leaderboard.json`; free hosts may reset that file when they restart.
- The server trusts the players' game (no anti-cheat). Good for friends and small communities.
