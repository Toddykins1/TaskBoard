# Contributing

Thanks for your interest in improving Now / Soon / Task Bank!

## Ways to contribute
- Report bugs or propose features by opening an issue.
- Send pull requests with improvements (UI, accessibility, performance, docs).

## Development setup
This project has no build system. Open `index.html` directly or serve it locally:

```bash
python3 -m http.server 5173   # http://localhost:5173
# or
npx serve -l 5173             # http://localhost:5173
```

## Coding guidelines
- Keep code readable and self-explanatory; prefer descriptive names.
- Avoid adding dependencies or build steps unless strictly necessary.
- Ensure UI changes remain accessible and keyboard-friendly where possible.
- Test across at least two modern browsers.

## Commit messages
- Use clear, imperative messages that describe intent, e.g. "Add keyboard shortcuts for moving tasks".

## Pull requests
- Explain the problem and the proposed solution concisely.
- Include before/after notes or screenshots for UI changes.
- Update documentation when behavior changes.
