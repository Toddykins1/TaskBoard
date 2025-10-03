# Architecture Overview

The app is implemented in a single `index.html` with inline CSS and JavaScript. It maintains an in-memory state and renders a task board with three lists: `Now`, `Soon`, and `Task Bank`.

## Core concepts
- **State**: A plain object storing task records and list orderings.
- **Render-on-change**: All mutations call a render function to produce DOM from state.
- **Drag & drop**: Native HTML5 DnD for moving tasks between lists and positions.
- **Timer**: A lightweight interval updates `Now` timers once per second when needed.

## State shape
```js
state = {
  tasks: {
    [id: string]: { text: string, textColor?: string, addedSoonAt?: number, nowEndAt?: number }
  },
  lists: { now: string[], soon: string[], bank: string[] }
}
```

## Key functions
- `addTaskToBank(text: string)`: Creates a task with a random text color and pushes it to `bank`.
- `renderAll()`: Renders `Now`, `Soon`, and `Task Bank` columns.
- `renderList(listId)`: Renders a single-column table for `now` or `soon` including placeholders.
- `renderBank()`: Renders the two-column Task Bank layout with placeholders.
- `moveTask(taskId, fromList, toList, beforeIndex)`: Moves an item between lists and positions, starting timers and stamps as needed.
- `ensureNowInterval()`: Starts a 1s interval that updates `Now` timers only while there are `Now` tasks.
- `formatMMSS(ms)`: Formats remaining milliseconds into `MM:SS`.
- `attachRowDnD(tr)`, `attachDropToRow(tr)`, `attachDropToTbody(tbody)`: Wire up native drag and drop behaviors.

## DOM helpers
- `$id(id)`: Get by id.
- `el(tag, attrs, children)`: Create and compose elements declaratively.
- `replaceChildren(node, children)`: Efficiently replace DOM children.

## Styling
The visual design uses CSS variables defined on `:root` for colors, radii, and shadows, and a cohesive gradient background. Tables rely on `position: sticky` headers and scroll containers to maintain layout.

Key variables (edit in `index.html`):
```css
:root {
  --bg: #0b0b12;
  --panel: #141423;
  --panel-2: #10101a;
  --ink: #E8E8F4;
  --accent: #ff2bd6;
  /* ... */
}
```

## Accessibility
- Regions and tables have `aria-label`s for screen readers.
- Drag-and-drop is mouse-driven; adding keyboard DnD would require custom interactions.

## Extensibility notes
- **Persistence**: Serialize `state` to `localStorage` after mutations and hydrate on load.
- **Custom timers**: Store per-task durations and allow edits from the UI.
- **Task metadata**: Tags, notes, or priority could be added to the `tasks` map.
- **Export/import**: Provide a JSON download/upload of `state`.
