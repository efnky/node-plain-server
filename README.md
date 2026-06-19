# node-plain-server

No framework — a plain Node `http` server.

- `server.js` uses the built-in `http` module, listens on `process.env.PORT || 3000`.
- `Procfile`: `web: node server.js`.

## Expected on deploy
**No framework, `server.js` → Procfile `node server.js` → ✅ should run.** The
Procfile (and/or the `server.js` entry) gives a valid launch process.
