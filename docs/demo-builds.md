# Demo build (Instant Hub)

Instant Hub has a demo mode with clearly labelled sample data, for showing it
on a page that has no database and cannot reach other websites (for example a
claude.ai artifact):

```bash
VITE_DEMO=1 npx vite build -c vite.demo.config.ts
node scripts/inline-html.mjs dist-demo instant-hub.html
```

The demo code (`src/demo/mock.ts`) is only included when `VITE_DEMO=1`; the
normal build contains none of it (checked). Demo data is made up and the demo
shows a "DEMO" label.

(Berg River Farms moved to its own repository,
[kgolomoleba/Berg_river_farms](https://github.com/kgolomoleba/Berg_river_farms),
and has the same kind of demo build documented in its own README.)
