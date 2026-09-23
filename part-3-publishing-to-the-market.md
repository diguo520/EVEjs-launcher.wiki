# Part 3: Publishing to the market

> This is exactly the `1) 2) 3)` steps inside the launcher's **Submit mod** dialog.

## Step 7 ✅ 1) Generate and pack (fully offline)

Mod / Plugin -> **Submit mod**:

1. **Select mod**: the dropdown **only lists your own mods** (other people's mods never appear)
2. Fill in the **changelog** (goes into the index and the PR)
3. Confirm **category / tags** (pre-filled from the manifest)
4. **Source / project URL** ⭕ (optional, e.g. `https://github.com/you/your-mod`)
5. **GitHub Releases direct link** ⭕ leave empty (step 8 generates the correct one)
6. Click **`1) Generate and pack`**

What this does (**offline, no token needed**):

```
re-sign -> pack the ZIP -> compute SHA256 -> build the listing
```

Outputs:

| Output | Location |
| --- | --- |
| ZIP | `_launcher/temp/export-<id>-<version>.zip` |
| Submission ledger | `_launcher/data/my-submissions.json` |
| Index shard (JSON) | Shown in the dialog, copyable |

🟨 **Note**: after changing code, click **`1)`** again — editing invalidates the signature and the launcher re-signs it for you.

---

## Step 8 ✅ 2) Publish to my repo

1. **My repo** (optional): leave empty and the launcher creates `evejs-mod-<id>`, or fill `owner/repo`
2. Click **`2) Publish to my repo`**
3. Watch the **progress bar**:

```
Verify GitHub token -> Prepare repo -> Write evejs-mod.json -> Create Release -> Upload ZIP (slowest) -> Done
   5%                 20%             40%                    60%             75%                      100%
```

It does four things for you (only touching **your own repository**, never the index repo):

1. Creates a public repository if needed
2. Writes `evejs-mod.json` (this is the file the market reads)
3. Creates a Release with tag `v<version>`
4. Uploads the ZIP named `<id>-<version>.zip`

### 🔧 Common errors at this step

| Error | Cause | Fix |
| --- | --- | --- |
| 🟥 `403 Resource not accessible by personal access token` | Token lacks permissions | Add **Administration = Read and write** (to auto-create the repo) and **Contents = Read and write**; set Repository access to All repositories |
| 🟥 `net::ERR_INVALID_ARGUMENT` | Old launcher ZIP upload bug | Upgrade to **0.1.20+** |
| 🟥 `404` | Repository missing, or the token does not cover it | Check the owner/repo spelling; set Repository access to All repositories |
| 🟥 `GitHub token not set` | Token never saved | Back to step 3.6 |

🟩 **On success** the dialog shows the repository and Release URLs — open them and check the ZIP is there.

---

## Step 9 ✅ 3) Request listing (once in your life)

Click **`3) Request listing`** -> the launcher opens a PR against the index repository (adding one line to `sources.json`).

- The maintainer reviews your mod in the PR (manifest fields, category, ZIP location, ...)
- **Approved**: after the merge CI aggregates your mod into the market within tens of minutes
- **Rejected**: the maintainer replies in the PR, and the card in your launcher's **My mods** turns red with the **rejection reason**

🟦 Afterwards, **new versions need no further PR**: you push to your own repository and the index refreshes (step 10).

---

## Step 10 🟩 Publish an update (repeat 7 -> 8)

1. Bump the version: edit `"version"` in `mods/<id>/evejs-launcher.mod.json` (e.g. `1.0.1`)
   🟨 You can also regenerate through **Create mod** with the same id — but **never change the id**
2. Mod / Plugin -> **Submit mod** -> pick your mod -> **`1) Generate and pack`**
3. **`2) Publish to my repo`** (same repository, new tag `v1.0.1`, new ZIP `<id>-1.0.1.zip`)

🟨 **Why the version must increase**: the market compares versions to decide whether an update exists. Same version = nobody is notified.

🟦 **Why the ZIP name carries the version**: jsDelivr caches branch references for up to ~12 hours; a new file name never hits the stale cache.

---
