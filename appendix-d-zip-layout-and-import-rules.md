# Appendix D: ZIP layout and import rules

### ZIP layout (both work, layout two is recommended)

```text
layout one: manifest at the root       layout two: wrapped in one folder (recommended)
my-mod.zip                             my-mod.zip
├── evejs-launcher.mod.json            └── my-mod/
├── loader.js.disabled                     ├── evejs-launcher.mod.json
└── README.md                              ├── loader.js.disabled
                                           └── README.md
```

The launcher finds the package root automatically; a ZIP containing **several** mod packages is rejected (one at a time).

### Rules when somebody imports your ZIP

| Rule | Notes |
| --- | --- |
| Install location | `<EveJS root>/mods/<manifest id>` (illegal id characters become `-`) |
| Initial state | **Force-disabled** (`loader.js` is renamed back to `loader.js.disabled`); the user enables it |
| Name clash | An existing folder with the same name -> import rejected |
| Missing manifest | No `evejs-launcher.mod.json` in the ZIP -> rejected |

### 🟨 Size

The mod page computes each mod's **recursive disk usage**. Ship only what is needed at runtime — 🟥 never include your source repo, `node_modules`, screenshots or `.git`.
