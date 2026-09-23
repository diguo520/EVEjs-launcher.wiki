# Part 4: Review, delisting and recovery

## What the maintainer checks

| Check | Requirement |
| --- | --- |
| Repository ownership | Must be your own repository |
| Manifest completeness | `id` / `displayName` / `version` / `author{id,name,keyId,publicKey}` / `sizeBytes` / `sha256` (64 hex) / `downloadUrls[]` |
| ZIP location | In **your own Release** (the index repo stores no binaries) |
| Category | One of Gameplay / Economy / AI / Visuals / Tools |
| Ownership rules | `id` is first-come-first-served; `author.id` is bound to the key (a changed key is rejected) |

## Where you see the result

Launcher -> Mod / Plugin -> **My mods**:

| Card state | Meaning | What you can do |
| --- | --- | --- |
| 🟩 Listed | In the market | Publish an update |
| 🟨 Update available / local is newer | Your local version is ahead | Follow step 10 |
| 🟧 Delisted | Removed by the maintainer | The card shows the **reason**; fix it and click **Resubmit for review** |
| 🟥 Not accepted | Failed review | The card shows the **reason**; fix it and click **Resubmit for review** |
| ⬜ Local only / Draft | Not published yet | Follow steps 7 and 8 |

🟦 **My mods** only shows entries whose local folder still exists or that are still installable from the market. Once you delete the local folder, entries that only exist as review records are hidden (the header shows "hidden N").

---
