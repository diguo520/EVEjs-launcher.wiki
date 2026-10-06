# Part 2: Building a mod

## Step 4 ✅ Create the mod (scaffold)

Mod / Plugin -> **Create mod**:

| Field | Required | Notes |
| --- | --- | --- |
| Template | ✅ | `Welcome Broadcast (Example)` (sends a welcome message, runnable) / `Blank Skeleton`. 🟩 Start with the example |
| Display name | ✅ | What players see |
| Id (folder name) | 🟩 | Generated from the name; only `a-z 0-9 - _ .`; **do not change it later** |
| Version | ✅ | Defaults to `1.0.0`; must **increase** for a new release ([step 8](/wiki/part-3-publishing-to-the-market)) |
| Category | ✅ | Gameplay / Economy / AI / Visuals / Tools (the market filters on this) |
| Tags | ⭕ | Comma separated, e.g. `chat, beginner` |
| Description | 🟩 | One sentence; shown on the market card |
| Long description / Highlights | ⭕ | Written into your mod README |
| Conflicting mod ids | ⭕ | Comma separated |
| Build options | — | ☑ Restart the server (on by default), ☑ Enable right after creation (on by default), ☑ Sign right after creation (on by default) |

After clicking **Create** you get:

```
mods/<your mod id>/
├─ evejs-launcher.mod.json    <- manifest (identity, version, category, dependencies)
├─ loader.js                  <- your logic
├─ README.md                  <- generated from the long description
└─ CHANGELOG.md               <- version history
```

🟨 `loader.js` only lands as `loader.js.disabled` when you **untick** "Enable right after creation" (it is ticked by default, so the default output is a loadable `loader.js`). To switch later, use the switch on the **Installed** page — that switch is exactly this rename.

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

Open `mods/<your mod id>/loader.js` — the skeleton is already there and 🟩 **the skeleton itself is a runnable minimal example** (it sends a local chat message 10 seconds after a pilot logs in). Just edit it.

🟥 **Four hard rules** (the skeleton already follows all of them; dropping any one of them breaks things):

| Rule | Why |
| --- | --- |
| `setImmediate` + entry check (`process.env.EVEJS_GAMESTORE_OWNER_ROLE === "world"`, or the entry is `index.js`) | `NODE_OPTIONS` is inherited down npm -> server, so every wrapper process loads your file too; without the check you run in the wrong process |
| **Never `require` huge server modules** (`chatHub` pulls in about 456MB / 645 modules) | Wait until it shows up in `require.cache`, then take the reference: cache hit, zero extra memory |
| `timer.unref()` | So timers do not keep the process alive |
| Guard with `globalThis.__xxx` so you install **once** | The loader runs more than once, otherwise messages repeat and listeners pile up |

🟨 **Path rule (the one people get wrong)**: `require("./src/...")` inside a loader resolves relative to **your own mod folder**, **not** the server root — written like that it throws `MODULE_NOT_FOUND`. Compute the server root first:

```js
const path = require("path");
const serverRoot = path.resolve(__dirname, "..", "..", "server");
const hubPath = path.join(serverRoot, "src", "services", "chat", "chatHub.js");
// 🟨 do not require it here — wait until the server has loaded it, full form in [Appendix B](/wiki/appendix-b-a-runnable-loader-skeleton)
```

🟨 **Session properties**: custom properties on chat sessions are **not synced automatically**; read/write through the APIs `chatHub` / `sessionRegistry` export or it can fail silently.

🟩 Mods that **patch server source** (rather than just calling APIs) go to **[Appendix G](/wiki/appendix-g-patching-server-source-the-evejsmods-register-bus)** — do not hook `Module.prototype._compile` yourself.

---

## Step 6 🟩 Test locally

1. Mod / Plugin -> **Installed** -> find your mod -> flip the switch **on** (or tick "enable right after creation")
2. Launcher -> Control deck -> **One-click start** (brings up the main server + market service)
3. Enter the game and verify
4. Reading logs when something is wrong:
   - Launcher -> **Server logs** (filter by System / Main server / Market service / Client and INFO/WARN/ERROR)
   - The server console output (visible in the launcher)
5. 🟩 **Check whether it loaded, and how long it took**: search the server output for `[EveJS-MOD]`:
   - `loader 就绪 <your mod> 3ms` -> your loader was loaded; `loader 失败 ... :: <reason>` means it failed
   - `loaders-done total=14 failed=0 ms=1086` -> total time to load every mod
   - `<file> 注入 N 层（A -> B 字节）` -> a bus patch applied
   - `<id> 补丁失败，保留上一层结果：<reason>` -> that layer was skipped (**without** affecting other mods)

   🟨 Per-process details and every layer outcome are written to `_launcher/logs/mod-load-report.json` — use it when you need to know who changed a file.

### 🔧 Troubleshooting

| Symptom | Most likely cause |
| --- | --- |
| Card says "loader.js missing" | The file was deleted or renamed |
| The switch turns itself back off | Manifest validation failed / signature was tampered with -> see the red note on the card |
| No "loading mod" line in the log | The mod is **disabled**, or a conflict skipped it |
| The log shows `MODULE_NOT_FOUND` | `require("./src/...")` was treated as relative to the server root — it is actually relative to your mod folder (see Step 5) |
| Nothing happens in game and no error | Your guard returns early, or a `require` path is wrong |
| Node memory explodes | You `require`d a huge server module (trap 2 above) |

---
