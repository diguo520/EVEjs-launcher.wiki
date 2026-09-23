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
| 3 | Create a **GitHub token** (fine-grained) | GitHub web | 5 min | ✅ (needed to publish) |
| 4 | **Create the mod** (scaffold) | Launcher | 3 min | ✅ |
| 5 | Write your logic (`loader.js`) | Editor | depends | ✅ |
| 6 | Test locally (enable / read logs) | Launcher | 5 min | 🟩 Recommended |
| 7 | **1) Generate and pack** | Launcher | 1 min | ✅ |
| 8 | **2) Publish to my repo** | Launcher | 1 min | ✅ |
| 9 | **3) Request listing** (one-off PR) | Launcher | 1 min | ✅ |
| 10 | Publish an update (bump version -> repeat 7, 8) | Launcher | 1 min | 🟩 Recommended |

> 🟦 **Once vs every release**: steps 1-4 are once. For a new version you only repeat **7 -> 8** (the step 9 PR is a one-time thing).

---
