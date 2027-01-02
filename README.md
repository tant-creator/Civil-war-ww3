# Civil War: WW3

A fictional, browser-based global strategy campaign beginning in 2027.

## Run the game
Open `index.html` in a modern browser. The game has no build step, package installation, or external runtime dependency.

## Version 1.0 features
- Responsive mobile and desktop interface.
- Ten selectable playable countries.
- Interactive schematic world regions and strategic focus.
- Turn/year progression and resource management.
- Economy, diplomacy, preparedness, public stability, research, and trade actions.
- Four campaign objectives and a strategic victory condition.
- Campaign save to browser local storage.
- New campaign / country selection and an event log.

## Deploy on Vercel
1. Sign in to Vercel and choose **Add New → Project**.
2. Import `tant-creator/Civil-war-ww3` from GitHub.
3. Use the **Other** framework preset.
4. Keep the root directory as `./`; no build command is needed.
5. Deploy. Vercel serves the root `index.html`.

## Important scope note
Version 1.0 is a complete small playable browser campaign, not a finished large-scale commercial WW3 simulation. The world map is schematic and country systems are intentionally simplified. It does not include real-time multiplayer, live geopolitical data, a detailed country-by-country map, or a native Windows client.

All conflict and readiness systems are abstract fictional game mechanics, not real-world military guidance.

## Dynamic background music
The game includes automatic theme switching and player volume/play controls. To enable audio, add your own music files that you have permission to use:

- `assets/music/menu.mp3` — main menu
- `assets/music/peace.mp3` — normal gameplay
- `assets/music/tension.mp3` — high national readiness
- `assets/music/crisis.mp3` — very low national stability

Create the `assets/music/` folder and add the four MP3 files. The game does not bundle TNO recordings or other copyrighted soundtrack audio. Use original music or recordings licensed for your game. Browsers may require the player to press **Play** before audio starts.
