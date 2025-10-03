# Getting Started

This project is a single static `index.html` that provides a minimal task board with three lists.

## Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Python 3 or Node.js if you prefer to serve files locally

## Run locally
### Option A: Open directly
Double-click `index.html` to open it in your browser.

### Option B: Serve with a local HTTP server
```bash
# Python 3
python3 -m http.server 5173
# open http://localhost:5173
```

```bash
# Node (no install needed)
npx serve -l 5173
# open http://localhost:5173
```

## Use the board
1. Type a task into the input at the top and press Enter.
2. Drag tasks between `Now`, `Soon`, and `Task Bank`.
3. When a task enters `Now`, a 30-minute countdown starts automatically.

## Next steps
- Customize colors in `index.html` under the `:root` CSS variables.
- Change the Now timer length by editing `30 * 60 * 1000` in `moveTask(...)`.
- Add persistence with `localStorage` by saving `state` when it changes and restoring it on page load.
