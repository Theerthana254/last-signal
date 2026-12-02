# Last Signal

A top-down mini battle royale that runs in your browser. Drop in with 19 bots, loot weapons, and stay inside the shrinking zone until you are the last signal standing.

**Play it:** https://YOUR-USERNAME.github.io/last-signal/

## Features

- 20-player match: you against 19 bots with their own aiming, looting and zone-avoidance behaviour
- Four weapons with different feel: pistol, SMG, shotgun and rifle
- Health pickups scattered around the arena, and rocks for cover
- A safe zone that shrinks and moves across five phases, with growing damage outside it
- **Rule shifts:** every time the zone closes, a random rule applies for that phase (ice floor, speed surge, or normal)
- HUD with alive count, kills, zone timer, kill feed, minimap, health bar and current weapon
- Touch controls for phones and mouse and keyboard controls for desktop
- Best placement and win count saved in your browser

## Controls

| Action | Desktop | Phone |
| --- | --- | --- |
| Move | W A S D or arrow keys | Drag with the left thumb |
| Aim | Mouse | Drag with the right thumb |
| Fire | Hold the mouse button | Hold the right thumb drag |
| Pause | P or Esc | II button |

## Run it locally

No build step or dependencies. Download `index.html` and open it in any modern browser.

## Deploy with GitHub Pages

1. Push `index.html` to a repository.
2. Go to **Settings, then Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Open `https://YOUR-USERNAME.github.io/REPO-NAME/` after a minute or two.

## Tech

- HTML5 Canvas and vanilla JavaScript in a single file
- Google Fonts (Chakra Petch) for the interface text
- `localStorage` for saved stats

## Roadmap

- Sound effects and music
- Ammo and reloading
- Bots that use cover and loot more intelligently
- More weapons, rule shifts and arena layouts
- Online leaderboard

## License

Add a license of your choice (for example MIT) before sharing the code publicly.
