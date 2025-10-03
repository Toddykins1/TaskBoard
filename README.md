# Now / Soon / Task Bank

A lightweight, single-file task board. Add tasks, drag them between lists, and time items you’re focusing on now. Built with vanilla HTML, CSS, and JavaScript in a single `index.html`.

- **Lists**: `Now`, `Soon`, and `Task Bank`
- **Add tasks**: type in the input and press Enter
- **Drag & drop**: reorder or move tasks across lists
- **Timer**: items moved to `Now` automatically start a 30-minute countdown

## Quick start

### Option A: Open the file directly
- Open `index.html` in a modern browser (Chrome, Firefox, Safari, Edge).

### Option B: Serve locally (recommended)
Serving avoids some font/caching quirks and mirrors production hosting.

```bash
# Using Python 3
python3 -m http.server 5173
# then open http://localhost:5173
```

```bash
# Using Node (if you have it)
npx serve -l 5173
# then open http://localhost:5173
```

## Usage
- **Add a task**: Focus the input at the top, type a task, press Enter.
- **Move tasks**: Drag any row between `Now`, `Soon`, and `Task Bank`.
- **Timer (Now)**: When a task enters `Now`, a 30:00 timer starts and updates live.
- **Soon**: Shows the time (today) or date (other days) the task was added to `Soon`.
- **Task Bank**: Holds everything else in two columns for easy scanning.

## File structure
```
.
├── index.html          # App (HTML, styles, and JS in one file)
└── docs/               # Project documentation
    ├── GETTING_STARTED.md
    ├── ARCHITECTURE.md
    ├── ...
```

## Development
This app is intentionally framework-free and has no build step.

- **Main state**: a single in-memory object: `state = { tasks: Record<string, Task>, lists: { now: string[], soon: string[], bank: string[] } }`.
- **Rendering**: `renderAll()` calls `renderList('now' | 'soon')` and `renderBank()` to rebuild the DOM.
- **Drag & drop**: Handled by `attachRowDnD`, `attachDropToRow`, and `attachDropToTbody`.
- **Timer**: `ensureNowInterval()` updates the `Now` list once per second while it has items.

### Common tweaks
- **Change the Now timer length**: In `moveTask(...)`, adjust `30 * 60 * 1000` (milliseconds).
- **Persist tasks**: Hook into `renderAll()` or the state mutations (`addTaskToBank`, `moveTask`) to read/write from `localStorage`.
- **Styling**: Update CSS variables under `:root` (colors, radius, shadows) in `index.html`.

## Commands and workflows
- **Serve locally**:
  - Python: `python3 -m http.server 5173`
  - Node: `npx serve -l 5173`
- **Linting/formatting**: Not configured. You can open the file in your editor and format.
- **Deployment**: Host the static `index.html` with any static host (GitHub Pages, Netlify, Vercel, S3, etc.).

## Accessibility
- Uses ARIA labels on tables and sections.
- Drag-and-drop currently requires a pointing device; keyboard DnD could be added in the future.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## Changelog
See [CHANGELOG.md](CHANGELOG.md).
