# Appendix F: pre-release checklist

- [ ] The mod enables and works locally (tested in step 6)
- [ ] `evejs-launcher.mod.json` has the right `id` / `version` / `category`
- [ ] The version is **higher than the previous one**
- [ ] `.eve-key` is backed up (needed when changing machines)
- [ ] `mods/<id>/` contains no private keys and no personal local paths
- [ ] You ran `1) Generate and pack` -> `2) Publish to my repo` (the ZIP is downloadable from the Release page)
- [ ] First release: you ran `3) Request listing` and saw the maintainer's reply in the PR

---

**Document version**: ships with the launcher (kept in sync with `_launcher/mods/MOD_AUTHORING.en.md`).
If something is not covered here, check the launcher's **Server logs** and the red notes on the card first, then ask the maintainer with the log at hand.
