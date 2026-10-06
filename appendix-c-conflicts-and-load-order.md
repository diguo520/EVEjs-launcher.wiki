# Appendix C: conflicts and load order

| Type | How it happens | Consequence |
| --- | --- | --- |
| Declared conflict | Both manifests list each other in `conflicts` | They will not be enabled together |
| Duplicate `id` | Two folders declare the same `id` | Only one is loaded |
| Shared server module | Several loaders require the same server module | They may affect each other (the launcher warns) |
| Missing dependency | A mod listed in `requires` is not installed | That mod is not loaded |

🟦 Load order: drag cards in **Installed** to reorder; the order is stored in `_launcher/mods/mod-order.json`. `loadAfter` / `loadBefore` in the manifest take priority.

## 🟥 Several mods patching the same server file (solved by the new launcher)

When a mod **hooks `Module.prototype._compile` itself** to patch server source, two mods touching one file break each other:

- who sees the original file first depends purely on load order;
- if one of them verifies a whole-file sha256, it **fails verification** because the other one already appended content;
- observed on this setup: `自动挖矿` and `自动锁定自动集火` both append to the end of `server/src/network/tcp/handshake.js`; once the first one writes, the second sees a mismatching hash and **silently gives up** (no error, no effect).

🟩 The new launcher ships an **injection bus**: mods stop hooking anything and instead declare "which file, what to add" through `__evejsMods.register`. The bus chains them by `(slot, registration order)`, so every layer sees the **already-patched** content of the layer before it. See **[Appendix G](/wiki/appendix-g-patching-server-source-the-evejsmods-register-bus)**.
