# Appendix E: how the loader is injected (the NODE_OPTIONS trap)

The launcher injects your `loader.js` through Node's `NODE_OPTIONS=--require ...`, therefore:

- 🟥 **Backslashes are swallowed as escape characters** -> `C:\mods\x\loader.js` becomes `C:modsxloader.js`
- 🟨 `NODE_OPTIONS` splits on spaces, so **paths containing spaces must be quoted**

The correct form is "convert to forward slashes and wrap in double quotes" — this is exactly what the launcher builds (verified):

```js
const requireArgs = paths.map((p) => '--require "' + p.replace(/\\/g, "/") + '"').join(" ");
```

🟦 You never build this yourself — you only need to remember "do not put mod folders under non-ASCII or spaced paths" so you can recognise the symptom.
