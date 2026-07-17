# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **Microsoft Bot Builder SDK** (2016-era). It has two independent stacks:

- `Node/` — Node.js SDK (`botbuilder`), calling SDK (`botbuilder-calling`), and runnable examples. **This is the only stack that runs in Cursor Cloud (Linux).**
- `CSharp/` — .NET Framework 4.6 SDK/samples built with MSBuild + NuGet and hosted via IIS Express. **Cannot be built/run here** (no Windows/MSBuild/mono/dotnet). Skip it; it is Windows-only.

### Node services and how to run them

- **`botbuilder` core** (`Node/core`): the SDK library. `lib/` is precompiled and committed; TS source is in `src/` (no build script wired up). Tests: `cd Node/core && npm test` (mocha).
- **`botbuilder-calling`** (`Node/calling`): calling/IVR SDK. Tests: `cd Node/calling && npm test`.
- **Examples** (`Node/examples/*`): each is a standalone bot run with `node app.js`. `restify` for the HTTP examples resolves from `Node/node_modules` (installed via `npm install` in `Node/`).
  - `hello-ConsoleConnector` — reads stdin, replies in the console. Quickest hello-world.
  - `hello-ChatConnector` — restify HTTP bot on port `3978`, endpoint `POST /api/messages`.

### Non-obvious gotchas

- **Console bot exits too fast when piping input**: `ConsoleConnector` calls `process.exit()` on the `quit` line synchronously, which can kill the process before the async reply prints. When scripting it, add a delay: `(echo hello; sleep 2; echo quit) | node app.js`.
- **HTTP bot auth**: `ChatConnector` only dispatches unauthenticated when the request body has top-level `"channelId":"emulator"` AND no `MICROSOFT_APP_ID`/`MICROSOFT_APP_PASSWORD` are set. `channelId` must be at the top level of the JSON body (not just inside `address`), otherwise you get HTTP 401. Real channels require Bot Framework credentials.
- **HTTP bot replies go outbound**: the bot POSTs its reply to the `serviceUrl` in the message (the Bot Connector), not back on the same HTTP response (which returns `202 Accepted`). To observe a reply locally, point `serviceUrl` at a mock HTTP server; the bot POSTs to `/v3/conversations/<id>/activities` with `{"type":"message","text":"..."}`.
- **`Node/core` and `Node/calling` unit tests are stale**: they reference removed v2 APIs (`builder.DialogCollection`, `TextBot.processMessage()`), so ~7 tests fail against the committed v3 `lib/`. This is pre-existing, not an environment problem.
- **`Node/calling` cannot load on Linux**: `lib/CallSession.js` does `require('./workflow/prompt')` but the file is `Prompt.js`. This case-mismatch works on Windows (case-insensitive FS) but throws `MODULE_NOT_FOUND` on Linux. Pre-existing code bug; the core SDK and examples are unaffected.

### Optional / external (not needed for local dev)

Bot Framework portal registration, LUIS, Skype/calling channels, and ngrok are only needed for full cloud/channel E2E (see `Node/examples/demo-skype*/app.js`). Local hello-world testing does not require them.
