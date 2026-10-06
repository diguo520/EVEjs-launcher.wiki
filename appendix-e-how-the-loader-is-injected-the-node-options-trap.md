# Appendix E: how the loader is injected

🟩 **As of the injection bus**: the launcher puts exactly **one** `--require "<the launcher's own mod-host.js>"` into `NODE_OPTIONS`, and the bus `require`s your `loader.js` in the order listed in `_launcher/mods/mod-plan.json`. So mod folders with non-ASCII names or spaces are fine, and the launcher log line `[EveJS-MOD] loaders-done total=N failed=0 ms=X` is how long loading every mod took.

🟨 **The rest of this appendix describes the legacy "one `--require` per loader" form** (now used only as a fallback when the bus cannot be written to disk): the launcher injects your `loader.js` through Node's `NODE_OPTIONS=--require ...`, therefore:

- 🟥 **Backslashes are swallowed as escape characters** -> `C:\mods\x\loader.js` becomes `C:modsxloader.js`
- 🟨 `NODE_OPTIONS` splits on spaces, so **paths containing spaces must be quoted**

The correct form is "convert to forward slashes and wrap in double quotes" — this is exactly what the launcher builds (verified):

```js
const requireArgs = paths.map((p) => '--require "' + p.replace(/\\/g, "/") + '"').join(" ");
```

🟦 You never build this yourself — you only need to remember "do not put mod folders under non-ASCII or spaced paths" so you can recognise the symptom.
