# Blockshooter — Arena Prototype

A browser-based first-person block-style shooter prototype built with Vite, React and Three.js.

## Features
- Six selectable arenas: Mangoes, Rooftops, Dustbowl, Neon City, Snowfall and Warehouse
- First-person WASD movement and mouse look
- Multiple weapon loadouts, ammo, health, kills and credits
- Five-minute round timer and results screen
- Responsive menu and HUD

## Run locally
1. Install Node.js (LTS).
2. Run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.

## Deploy
Vercel build command: `npm run build`
Output directory: `dist`

## Prototype limitations
This is currently a local single-player prototype. It does not include online multiplayer, real player accounts, a server-backed leaderboard, persistent inventory, server-authoritative combat or production anti-cheat. Some map geometry and enemy behaviour are procedural prototype implementations.