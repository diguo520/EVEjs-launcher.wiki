# Appendix C: conflicts and load order

| Type | How it happens | Consequence |
| --- | --- | --- |
| Declared conflict | Both manifests list each other in `conflicts` | They will not be enabled together |
| Duplicate `id` | Two folders declare the same `id` | Only one is loaded |
| Shared server module | Several loaders require the same server module | They may affect each other (the launcher warns) |
| Missing dependency | A mod listed in `requires` is not installed | That mod is not loaded |

🟦 Load order: drag cards in **Installed** to reorder; the order is stored in `_launcher/mods/mod-order.json`. `loadAfter` / `loadBefore` in the manifest take priority.
