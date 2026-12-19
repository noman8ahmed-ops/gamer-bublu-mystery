# Gamer Bublu: The Hollow House

A two-player online 3D cooperative mystery game.

## Characters
- Player 1: **Gamer Bublu** — uses the first supplied portrait.
- Player 2: **Smexy Nom Nom** — uses the second supplied portrait.

Portraits are used as face textures on stylized 3D avatars.

## Run locally
1. Install Node.js 18+.
2. Run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000` in two browsers.

## Deploy
The repository includes `render.yaml` for Render Blueprint deployment. Connect this repository to Render and deploy the Node web service. Share the public service URL and the in-game room code with the second player.

## Controls
- WASD / arrow keys: move
- E: investigate a nearby clue
- Chat box: message your partner
- Mobile: on-screen directional controls

## Objective
Find four clues around the mansion: The Brass Key, Torn Diary Page, Blue Memory Orb, and Hidden Portrait. Both players must join before the investigation begins. Collect all four clues to win.

## Current MVP
Includes a 3D mansion, two-player room codes, synchronized movement, server-validated clue collection, shared progress, victory condition, and text chat. Voice chat, accounts, and saved progress are not included yet.
