Rallipeli Beta 1 - multiplayer/chat/music upgrade

Upload all files in this ZIP directly to the GitHub Pages repository root. No folders.

Important files:
- index.html: standalone full build, works by itself.
- game.js / style.css / multiplayer.js: split editable versions.
- favicon/social/logo files: preview embeds and icon.

Changes in this build:
- Improved multiplayer update rate and remote car interpolation.
- Remote nitro and smoke effects are visible.
- Remote crash sounds still play nearby.
- Added Minecraft-style multiplayer chat.
- Added CHAT button in multiplayer.
- New longer polka/fortress-inspired procedural menu music.
- No Supabase SQL required. Uses Realtime Broadcast + Presence only.

Supabase:
Project URL and publishable key are already included in multiplayer.js.
Do not add service_role or secret keys to frontend code.
