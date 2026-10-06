# Appendix B: a runnable loader skeleton

This is a **condensed version of the skeleton** the launcher's "create mod" dialog generates — all four hard rules kept, ready to edit (the fully commented version lives in `mods/<your mod id>/loader.js`):

```js
"use strict";
const path = require("path");

const TAG = "[my-mod]";
const MOD_ID = "my-mod";
const POLL_MS = 3000;
const GRACE_MS = 10000;                      // wait this long after login: the session has to be ready
const MESSAGE = "Welcome back, pilot!";

// Fill this in to patch server source (the new mechanism: report through the bus, append only).
// Leave it null when you only call server APIs.
//   target — relative to the EveJS root, forward slashes
//   marker — unique marker; the bus skips the stage when it is already present (idempotent)
//   slot   — order among patches for the same file, smaller goes first (use multiples of 10)
//   append — appended code only; never rewrite the whole file
const SOURCE_PATCH = null;
// const SOURCE_PATCH = {
//   target: "server/src/network/tcp/handshake.js",
//   marker: "// my-mod:patch",
//   slot: 40,
//   append: "// my-mod:patch\nconsole.log('[my-mod] patched');",
// };

console.log(TAG + " preload ran · pid=" + process.pid);

/** Only continue in the real server process (skip npm / wrapper processes) */
function isRealServerProcess() {
  if (process.env.EVEJS_GAMESTORE_OWNER_ROLE === "world") return true;
  const entry = (require.main && require.main.filename) || process.argv[1] || "";
  return /(^|[\\/])index\.js$/i.test(entry);
}

/** Register the source patch on the injection bus (🟥 must run synchronously, see below) */
function registerSourcePatch() {
  if (!SOURCE_PATCH || !SOURCE_PATCH.target) return;
  const bus = globalThis.__evejsMods;
  if (!bus || !(Number(bus.api) >= 1)) {
    console.log(TAG + " no injection bus (old launcher), skipping the source patch");
    return;
  }
  bus.register({
    id: MOD_ID,
    target: SOURCE_PATCH.target,
    marker: SOURCE_PATCH.marker,
    slot: SOURCE_PATCH.slot,
    apply: (source) => source + "\n" + SOURCE_PATCH.append + "\n",
  });
}
// 🟥 Register synchronously: the server requires target files during startup, so registering
//    inside setImmediate is too late (the file is already compiled and the patch will not apply)
registerSourcePatch();

setImmediate(() => {
  if (!isRealServerProcess()) return;
  if (globalThis.__myModStarted) return;      // 🟨 loaded more than once: install once
  globalThis.__myModStarted = true;
  start();
});

function start() {
  // 🟥 require("./src/...") is relative to YOUR MOD FOLDER, not the server root
  const serverRoot = path.resolve(__dirname, "..", "..", "server");
  const hubPath = path.join(serverRoot, "src", "services", "chat", "chatHub.js");
  const registryPath = path.join(serverRoot, "src", "services", "chat", "sessionRegistry.js");

  // 🟨 Wait until the server itself has these two in require.cache, then take the
  //    reference: cache hit, zero extra memory, no 456MB module graph pulled in early
  const timer = setInterval(() => {
    if (!require.cache[require.resolve(hubPath)]) return;
    if (!require.cache[require.resolve(registryPath)]) return;
    clearInterval(timer);
    run(require(require.resolve(hubPath)), require(require.resolve(registryPath)));
  }, 500);
  timer.unref();
}

function run(chatHub, sessionRegistry) {
  const seen = new Set();
  const firstSeenAt = new Map();

  const timer = setInterval(() => {
    let sessions;
    try {
      sessions = sessionRegistry.getSessions() || [];
    } catch {
      return;
    }

    const now = Date.now();
    const online = new Set();

    for (const session of sessions) {
      const characterID = sessionRegistry.resolveSessionCharacterID(session);
      if (!characterID) continue;              // not actually in game yet, wait for the next round
      online.add(characterID);
      if (!firstSeenAt.has(characterID)) firstSeenAt.set(characterID, now);
      if (seen.has(characterID)) continue;
      if (now - firstSeenAt.get(characterID) < GRACE_MS) continue;

      try {
        // some session objects only carry a lowercase charid; set it once so the send is not silent
        if (!Number(session.characterID || 0)) session.characterID = characterID;
        chatHub.sendSystemMessage(session, MESSAGE);
        seen.add(characterID);
        console.log(TAG + " sent to character " + characterID);
      } catch (error) {
        console.log(TAG + " character " + characterID + " not ready, retrying: " + error.message);
      }
    }

    // forget characters that went offline so the next login triggers again
    for (const id of Array.from(seen)) if (!online.has(id)) seen.delete(id);
    for (const id of Array.from(firstSeenAt.keys())) if (!online.has(id)) firstSeenAt.delete(id);
  }, POLL_MS);
  timer.unref();
}
```

🟨 The server APIs used above are **verified working**:

| API | Purpose |
| --- | --- |
| `sessionRegistry.getSessions()` | Online sessions (🟥 **not** `list()` — that method does not exist) |
| `sessionRegistry.resolveSessionCharacterID(session)` | The character ID (0 until the pilot is actually in game) |
| `chatHub.sendSystemMessage(session, "message")` | Send a system message to that character's local channel |

Interfaces can change between EveJS versions — check what your version exports.
