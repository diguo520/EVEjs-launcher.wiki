# Part 4: Review, delisting and recovery

## What the maintainer checks

| Check | Requirement |
| --- | --- |
| Repository ownership | Must be your own repository |
| Manifest completeness | `id` / `displayName` / `version` / `author{id,name,keyId,publicKey}` / `sizeBytes` / `sha256` (64 hex) / `downloadUrls[]` |
| ZIP location | In **your own Release** (the index repo stores no binaries) |
| Category | One of Gameplay / Economy / AI / Visuals / Tools |
| Ownership rules | `id` is first-come-first-served; `author.id` is bound to the key (a changed key is rejected) |
| Server source patches | Mods that change server files must use `__evejsMods.register` ([Appendix G](/wiki/appendix-g-patching-server-source-the-evejsmods-register-bus)); hooking `Module.prototype._compile` yourself will be sent back — several mods hooking it cancel each other out |

## Where you see the result

Launcher -> Mod / Plugin -> **Created by me**:

| Card state | Meaning | What you can do |
| --- | --- | --- |
| 🟩 Listed | In the market | Publish an update |
| 🟨 Update available / local is newer | Your local version is ahead | [Follow step 8](/wiki/part-3-publishing-to-the-market) |
| 🟧 Delisted | Removed by the maintainer | The card shows the **reason**; fix it and click **Resubmit for review** |
| 🟥 Not accepted | Failed review | The card shows the **reason**; fix it and click **Resubmit for review** |
| ⬜ Local only / Draft | Not published yet | [Follow step 7](/wiki/part-3-publishing-to-the-market) |

🟦 **Created by me** only shows entries whose local folder still exists or that are still installable from the market. Once you delete the local folder, entries that only exist as review records are hidden (the header shows "hidden N").

---
