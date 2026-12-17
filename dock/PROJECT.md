# Brain Blast — Project Notes

## Overview
**Brain Blast** is a mobile-friendly 2D psychological mystery / visual novel prototype. The first playable segment introduces a mysterious disease and a researcher who believes he has found a way to fight it.

## Story premise
A disease with horrifying symptoms is disrupting society. One researcher studies brain scans from many affected people, discovers a pattern, and develops a new method to fight the infection. The opening ends in his dimly lit room, where the player can inspect a bell and a paper tray while waiting for a patient.

## Current playable scope
1. One-second VgameMaster logo splash.
2. Main menu: Story, Endless, Settings; language switch in the lower-right corner.
3. Settings: master, music, and sound volume sliders.
4. Story menu supports Continue, Load Save, and New Game when local saves exist.
5. Six save slots with overwrite confirmation.
6. Introductory text appears with a typewriter effect; tapping the dialogue box completes the current line.
7. Room scene based on the supplied wide background. The player can drag the camera horizontally without moving beyond image edges.
8. Ambient thought snippets appear about every ten seconds.
9. Bell interaction plays a generated bell-like tone and hides its hint.
10. Paper tray interaction opens a blank sheet, pauses thoughts, and shows the protagonist's “Empty...” comment.

## Controls
- Tap/click dialogue to reveal the full line, then tap again to continue.
- Drag the room to inspect it.
- Tap the bell or paper tray to interact.
- Use the flag button to switch language.

## Technical notes
- Plain HTML, CSS, and JavaScript; no build tools or external libraries.
- Runs in modern mobile and desktop browsers.
- Local saves use browser `localStorage` and are device/browser-specific.
- The music volume setting is stored for future audio implementation; this prototype has no music track yet.
- Endless mode is currently a placeholder notice.

## Asset map
- `game/assets/logo.webp`: VgameMaster logo.
- `game/assets/room.webp`: room background.
- `game/assets/papers.webp`: paper tray interaction sprite.
- `game/assets/bell.webp`: bell interaction sprite.

## GitHub Pages
Upload the contents of this archive to a repository. In repository Settings → Pages, choose the main branch and the root folder (or `/game` if publishing from that folder). If publishing from `/game`, ensure the repository layout keeps the `game` directory as the Pages source.
