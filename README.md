# Hextris

A 2D puzzle game inspired by Tetris, played on a hexagon. Rotate the hex to line up **three or more blocks of the same color**. When they touch, they clear and you score. Keep blocks from overflowing the hexagon—if any side stacks too high, it’s game over.

---

## How to Play

### Goal
- **Clear blocks** by making **3 or more blocks of the same color touch** (adjacent on the hexagon).
- **Prevent game over** by not letting blocks pile up and “leave” the inner area of the outer gray hexagon. If any side of the hex has too many blocks, the game ends.

### Scoring
- When matching blocks clear, you earn: **(number of blocks cleared)² × combo multiplier**.
- **Combos:** Clear another group of the same color **before the timer runs out** (shown by the colored lines on the outer hexagon) to increase your combo multiplier and earn more points.
- Your **top 3 scores** are saved locally in your browser.

### Controls

| Action | Desktop | Mobile / Touch |
|--------|---------|-----------------|
| **Rotate hex left** | Left arrow or **A** | Tap **left** side of screen |
| **Rotate hex right** | Right arrow or **D** | Tap **right** side of screen |
| **Speed up blocks** | Hold **Down** arrow or **S** | — |
| **Pause** | **P** or **Space** | Pause button |
| **Start game** | **Enter** or click **Play** | Tap **Play** |
| **Restart (after game over)** | **Enter** or Restart button | Tap **Restart** |

### Tips
- The **colored lines** on the outer hexagon show how much time is left in your **combo window**. Clear more same-color groups before they disappear to build a higher combo and bigger scores.
- Rotate early to group same colors on one side so they clear together.
- On desktop, use **Down** or **S** to make blocks fall faster when you’re ready to clear them.

---

## Run the Game

### Prerequisites
- Node.js (v16+ recommended)

### Install and run
```bash
cd hextrix_2d
npm install
npm run dev
```
Open **http://localhost:3000** in your browser.

### Build for production
```bash
npm run build
```
Output is in the `dist/` folder. Serve it with any static file server or use:

```bash
npm run preview
```

---

## Project Structure

```
hextrix_2d/
├── index.html          # Entry HTML
├── script.js           # Game logic, rendering, input
├── style.css           # Layout and fonts
├── package.json
├── vite.config.js
└── public/
    ├── fonts/          # Exo2, Lovelo, etc.
    ├── images/         # UI (buttons, help, share, etc.)
    ├── lib/            # jQuery, keypress
    └── fa/             # Font Awesome (icons)
```

---

## Features

- **Hex-based gameplay** – Blocks move inward along the six sides of the hexagon; you rotate the hex to align colors.
- **Combo system** – Chain clears within the combo timer for multiplied score.
- **High scores** – Top 3 stored in `localStorage`.
- **Responsive** – Works on desktop and mobile with keyboard or touch.
- **Colorblind-friendly option** – Alternate color set (purple, yellow, blue, orange) for better distinction.

---

## Tech Stack

- **Vite** – Dev server and build
- **Vanilla JS** – Canvas 2D for rendering
- **jQuery** – DOM and UI
- **keypress.js** – Keyboard input
- **Font Awesome** – Icons (e.g. play button)

---

## License

Part of the threejs-game-templates collection. See repository root for license details.
