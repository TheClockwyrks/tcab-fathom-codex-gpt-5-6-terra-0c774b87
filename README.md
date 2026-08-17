# Fathom

Fathom is a browser-based bioluminescent deep-sea maze chase. Explore the dark with a growing light window, sonar corridors around corners, and evade three hunters with different senses.

## Run

```bash
npm install
npm run dev
```

Build the static site with `npm run build`; it writes a portable, relative-path build to `dist/`.

## Controls

Arrow keys or WASD swim. Space sends sonar. Shift releases ink. P or Escape pauses, M mutes, and backtick toggles the diagnostic overlay. Menus use Up/Down and Enter.

The game exposes `window.__fathom` for deterministic browser automation, including `reset`, `step`, `snapshot`, dive setup, creature posing, and input injection.
