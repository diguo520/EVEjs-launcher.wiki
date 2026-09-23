# Part 2: Building a mod

## Step 4 ✅ Create the mod (scaffold)

Mod / Plugin -> **Create mod**:

| Field | Required | Notes |
| --- | --- | --- |
| Template | ✅ | `Welcome Broadcast (Example)` (sends a welcome message, runnable) / `Blank Skeleton`. 🟩 Start with the example |
| Display name | ✅ | What players see |
| Id (folder name) | 🟩 | Generated from the name; only `a-z 0-9 - _ .`; **do not change it later** |
| Version | ✅ | Defaults to `1.0.0`; must **increase** for a new release (step 10) |
| Category | ✅ | Gameplay / Economy / AI / Visuals / Tools (the market filters on this) |
| Tags | ⭕ | Comma separated, e.g. `chat, beginner` |
| Description | 🟩 | One sentence; shown on the market card |
| Long description / Highlights | ⭕ | Written into your mod README |
| Conflicting mod ids | ⭕ | Comma separated |
| Build options | — | ☑ Restart the server (on by default), ☐ Enable right after creation, ☑ Sign right after creation |

After clicking **Create** you get:

```
mods/<your mod id>/
├─ evejs-launcher.mod.json    <- manifest (identity, version, category, dependencies)
├─ loader.js                  <- your logic
├─ loader.js.disabled         <- name while disabled (renamed to loader.js when enabled)
├─ README.md                  <- generated from the long description
└─ CHANGELOG.md               <- version history
```

🟨 **Required manifest fields** (the launcher validates them; missing ones give "manifest validation failed"):

```
schemaVersion: 3                       <- must be 3
id / displayName / version             <- id / name / version
kind: "loader"                         <- only loader can really be enabled today
restart: "game_server"                 <- none | client | game_server | launcher
activation.strategy: "loader_rename"   <- must be this
The folder must contain loader.js or loader.js.disabled
```

---

## Step 5 ✅ Write your logic (`loader.js`)

Open `mods/<your mod id>/loader.js` — a skeleton is already there. The idea is simple: **hook into modules the server already has**.

```js
// 🧩 Minimal example: send a local chat message when a player logs in
const chatHub = require('./src/services/chat/chatHub');        // path is resolved from the server root
const sessionRegistry = require('./src/services/chat/sessionRegistry');

// 🟨 Always guard: the loader runs more than once, without the guard you register twice
if (!globalThis.__myModInstalled) {
  globalThis.__myModInstalled = true;
  // hook your logic here
}
```

🟥 **Three traps you will hit**:

1. **It runs more than once** -> guard with `globalThis.__xxx` so you only install once, otherwise messages repeat and listeners pile up.
2. **Never `require` huge server modules** (the whole `server`, world models, ...) -> Node memory blows up (measured).
3. **Session properties**: custom properties on chat sessions are **not synced automatically**; read/write through the `chatHub` API or it can fail silently.

🟨 **Path rule**: `require('./src/...')` inside a loader resolves relative to the **server root**, not to your mod folder.

---

## Step 6 🟩 Test locally

1. Mod / Plugin -> **Installed** -> find your mod -> flip the switch **on** (or tick "enable right after creation")
2. Launcher -> Control deck -> **One-click start** (brings up the main server + market service)
3. Enter the game and verify
4. Reading logs when something is wrong:
   - Launcher -> **Server logs** (filter by System / Main server / Market service / Client and INFO/WARN/ERROR)
   - The server console output (visible in the launcher)

### 🔧 Troubleshooting

| Symptom | Most likely cause |
| --- | --- |
| Card says "loader.js missing" | The file was deleted or renamed |
| The switch turns itself back off | Manifest validation failed / signature was tampered with -> see the red note on the card |
| No "loading mod" line in the log | The mod is **disabled**, or a conflict skipped it |
| Nothing happens in game and no error | Your guard returns early, or a `require` path is wrong |
| Node memory explodes | You `require`d a huge server module (trap 2 above) |

---
