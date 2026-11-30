# QA notes

- **Single-file app, zero dependencies:** `server.js` is the whole application — it serves one inline HTML page with Node's built-in `node:http` module and nothing else; `npm start` runs it on port 3000 (overridable with `PORT`).
- **Two routes to check:** `GET /` returns the page headed "Base Code E2E", and `GET /health` returns `{"status":"ok"}` — a quick `curl` of both confirms a running instance.
- **It is an E2E test fixture:** the Base44 Base Code end-to-end tests depend on the page's exact content, so any copy or markup change should be agreed with the test suite before it ships.
