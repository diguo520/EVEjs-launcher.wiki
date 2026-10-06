# Appendix G: patching server source - the `__evejsMods.register` bus

🟨 Only mods that **must change server source** need this. A mod like the login greeting, which only calls server APIs, is fine with the [Appendix B](/wiki/appendix-b-a-runnable-loader-skeleton) skeleton.

The launcher injects the bus, so you just declare your patch at the end of your loader:

```js
const bus = globalThis.__evejsMods;
if (bus && bus.api >= 1) {
  bus.register({
    id: "your-mod-id",                              // same as the manifest id; used to tag the report
    target: "server/src/network/tcp/handshake.js",  // relative to the EveJS root, forward slashes
    marker: "MY_MOD_MARK",                          // unique marker: skipped when already present
    slot: 10,                                       // order among layers on one file, lower goes first
    apply: (source) => source + "\n// MY_MOD_MARK\n// your appended code goes here\n",
  });
} else {
  // no bus (legacy launcher): fall back to your own hook, or skip patching
}
```

Four rules (🟥 breaking any of them makes other mods fail for no visible reason):

| Rule | Why |
| --- | --- |
| Use `register` only - do **not** hook `Module.prototype._compile` yourself | Hooking again brings back the race for the injection point, and the bus cannot see your change |
| `apply` must **append only** - never rewrite or delete existing content | Later layers need to build on the content you produced |
| Give `marker` a unique string nobody else uses | The bus uses it to tell whether the patch is already in place, so restarts never stack |
| To verify, check the **prefix** you patched (or a length), never a whole-file sha256 | A whole-file hash can never match once layers are chained - that locks you out |

🟩 Reading the result: a log line `[EveJS-MOD] <file> 注入 N 层（A -> B 字节）` means that layer applied; `[EveJS-MOD] <id> 补丁失败，保留上一层结果：<reason>` means it was skipped, **without** affecting the other mods.

---

**Document version**: ships with the launcher (kept in sync with `_launcher/mods/MOD_AUTHORING.en.md`).
If something is not covered here, check the launcher's **Server logs** and the red notes on the card first, then ask the maintainer with the log at hand.
