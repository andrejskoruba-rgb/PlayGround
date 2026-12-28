# Stillwater Carp Fishing

A self-contained, desktop-first 3D carp-fishing browser game built with Three.js and procedural geometry.

## Play

Serve the project from any static HTTP server, then open the local URL:

```bash
python3 -m http.server 3002
```

Open `http://localhost:3002` in a modern browser.

## Fishing loop

1. Cast your line with the **Cast Your Line** button or `Space`.
2. Wait for the bite alarm and rod-tip alert.
3. Strike quickly with `Space` or by tapping **Strike!**.
4. Hold `Space` or the fight button to reel; release pressure when the tension meter reaches danger.
5. Land the carp, inspect the catch, and release it safely to continue.

## Controls

- `Space`: cast, strike, or reel during a fight
- `1`: rod
- `2`: landing net
- `3`: unhooking mat
- `4`: bait
- Mouse/touch drag: look around
- Mouse wheel or pinch: zoom
- `Escape`: close dialogs

## Features

- Procedural Three.js lakeside scene with animated water and wildlife
- Complete cast, bite, strike, fight, landing, and release loop
- Bite alarms, line tension, fish energy, and overrun detection
- Catch, weight, XP, and session statistics
- Tackle setup editor and quick-kit inventory
- Responsive desktop and mobile layouts

## Files

- `index.html` — interface structure
- `style.css` — desktop, modal, and responsive visual design
- `game.js` — Three.js scene and fishing simulation
