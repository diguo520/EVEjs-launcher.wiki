# Appendix F: pre-release checklist

- [ ] The mod enables and works locally (tested in [step 6](/wiki/part-2-building-a-mod))
- [ ] Mods that patch server source use `__evejsMods.register` ([Appendix G](/wiki/appendix-g-patching-server-source-the-evejsmods-register-bus)) instead of hooking `_compile`
- [ ] `evejs-launcher.mod.json` has the right `id` / `version` / `category`
- [ ] The version is **higher than the previous one**
- [ ] `.eve-key` is backed up (needed when changing machines)
- [ ] `mods/<id>/` contains no private keys and no personal local paths
- [ ] You clicked **Publish mod**, all four stages finished, and the ZIP is downloadable from your own Release page
- [ ] The review PR this version opened in the index repository **has been merged** (unmerged = the market still serves the previous version)
