# EveJS Mod Authoring Guide

This wiki is the English edition of the mod authoring guide shipped with the EvEJS Launcher.
The in-launcher copy lives at `_launcher/mods/MOD_AUTHORING.en.md`.

## Contents

- [Part 1: Preparation (once)](/wiki/part-1-preparation-once)
- [Part 2: Building a mod](/wiki/part-2-building-a-mod)
- [Part 3: Publishing to the market](/wiki/part-3-publishing-to-the-market)
- [Part 4: Review, delisting and recovery](/wiki/part-4-review-delisting-and-recovery)
- [Key cautions (🟥 bookmark this)](/wiki/key-cautions-bookmark-this)
- [Appendix A: manifest fields (`evejs-launcher.mod.json`)](/wiki/appendix-a-manifest-fields-evejs-launcher-mod-json)
- [Appendix B: a runnable loader skeleton](/wiki/appendix-b-a-runnable-loader-skeleton)
- [Appendix C: conflicts and load order](/wiki/appendix-c-conflicts-and-load-order)
- [Appendix D: ZIP layout and import rules](/wiki/appendix-d-zip-layout-and-import-rules)
- [Appendix E: how the loader is injected (the NODE_OPTIONS trap)](/wiki/appendix-e-how-the-loader-is-injected-the-node-options-trap)
- [Appendix F: pre-release checklist](/wiki/appendix-f-pre-release-checklist)
- [Appendix G: patching server source - the `__evejsMods.register` bus](/wiki/appendix-g-patching-server-source-the-evejsmods-register-bus)

---


> For **someone who wants to build a mod**: from zero to a mod that can be installed from the mod market, in **8 steps**.
> You **never modify any server file** — mods are mounted through a loader.

**What you need**: Windows 10+, an EveJS server (0.12.8 or newer), EvEJS Launcher 0.1.20+ and a GitHub account.

---

## 🎨 Colour / marker legend (read this first)

| Marker | Meaning | What to do |
| --- | --- | --- |
| 🟥 **Danger** | It will fail, error out, or cause an **irreversible** result | Never do this |
| 🟨 **Caution** | Easy to get wrong, or the result differs from what you expect | Double-check before you act |
| 🟦 **Tip** | A time saver | Feel free to use it |
| 🟩 **Recommended** | The suggested way | Just follow it |
| ✅ **Required** | You cannot continue without it | Must be done |
| ⭕ **Optional** | May be left empty | As needed |
| 🧩 **Example** | Code / config you can copy | Copy and adapt |

> GitHub Markdown, VS Code preview, Typora and friends all render these colour markers (they are emoji, **no plugin needed**).

---

## 📋 Step overview

| # | Step | Where | Rough time | Required? |
| --- | --- | --- | --- | --- |
| 1 | Check your environment (version / mods folder) | Launcher | 2 min | ✅ |
| 2 | Create your **author identity** and export `.eve-key` | Launcher | 2 min | ✅ |
| 3 | Create a **GitHub token** (classic, tick public_repo) | GitHub web | 5 min | ✅ (needed to publish and submit) |
| 4 | **Create the mod** (scaffold) | Launcher | 3 min | ✅ |
| 5 | Write your logic (`loader.js`) | Editor | depends | ✅ |
| 6 | Test locally (enable / read logs) | Launcher | 5 min | 🟩 Recommended |
| 7 | **Publish** (pack -> push to your repo -> open the review PR, one click) | Launcher | 1 min | ✅ |
| 8 | Publish an update (bump the version -> click Publish again) | Launcher | 1 min | 🟩 Recommended |
> 🟦 **Once vs every release**: steps 1-4 are once. After that every release is just **step 7** (packing, pushing to your repo and opening the review PR all happen in one click - see [Part 3](/wiki/part-3-publishing-to-the-market)).

---
