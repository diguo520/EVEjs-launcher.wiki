# Part 3: Publishing to the market

> **Publishing is one click**: the launcher re-signs, packs the ZIP, pushes it to your own repository (creating the repo, the Release and the upload if needed) and opens a version-review PR against the index repository, all in one go - you just watch the progress bar.
> That PR is opened for **every** version: the market only moves to your new version once it is merged.

## Step 7 ✅ Publish (one click)

Mod / Plugin -> **Publish mod** (the "Submit for review / Resubmit" button on a card in **Created by me** opens the same dialog):

1. **Select mod**: the dropdown **only lists mods you created yourself** (other people's mods never appear, so you cannot submit them by mistake)
2. Fill in the **version** and the **changelog** (the changelog goes into the index and the PR)
3. Confirm **category / tags**; **source / project URL** ⭕ optional (e.g. `https://github.com/you/your-mod`), **GitHub Releases direct link** ⭕ leave empty (the correct URL is generated during publish)
4. Tick the three declarations (your own work / no malicious code / you read the rules and listing terms)
5. Click **Publish**

Publish stays disabled until the gates at the top of the dialog are green: **author name** ([step 2](/wiki/part-1-preparation-once)), **GitHub token** ([step 3](/wiki/part-1-preparation-once)), **30 minutes between two submissions of the same mod** and **60 seconds between two publishes**. A missing item is highlighted in yellow with a button that takes you there.

### The four stages in the progress list

| Stage | What it does | Where it happens |
| --- | --- | --- |
| Pack the package locally | Re-sign -> pack the ZIP -> compute SHA256 -> build the listing | **On your machine only**: offline, no token needed |
| Prepare your source repository | Creates a public repository if you do not have one | Your own GitHub |
| Publish the Release and upload the package | Writes `evejs-mod.json` (the file the market reads) -> creates a Release (tag `v<version>`) -> uploads `<id>-<version>.zip` | Your own GitHub |
| Open the version-review PR | Opens a PR against the index repository: the first one also adds `sources.json` (the listing registration), later ones only update `mods/<id>.json` | Index repository `diguo520/EVEjs-mods` |

Outputs and ledger:

| Output | Location |
| --- | --- |
| ZIP | `_launcher/temp/export-<id>-<version>.zip` (the same file is uploaded to your Release) |
| Submission ledger | `_launcher/data/my-submissions.json` |

🟨 **Changed the code? Click Publish again**: any edit invalidates the signature, and the launcher re-signs, re-packs and pushes a new version for you.

### 🔧 Common errors at this step

| Error | Cause | Fix |
| --- | --- | --- |
| 🟥 `403 Resource not accessible by personal access token` | Token is fine-grained, or classic without public_repo | Switch to a classic token and tick **public_repo**; the index repository belongs to the maintainer and a fine-grained token cannot reach it. If you were added as a collaborator on the index repository: use a fine-grained token with `EVEjs-mods` + Contents / Pull requests = Read and write |
| 🟥 `net::ERR_INVALID_ARGUMENT` | Old launcher ZIP upload bug | Upgrade to **0.1.20+** |
| 🟥 `404` | Repository missing, or the token does not cover it | Check the owner/repo spelling; for submissions use a classic token (public_repo / repo) |
| 🟥 `GitHub token not set` | Token never saved | [Back to step 3.5](/wiki/part-1-preparation-once) |

🟩 **On success** the dialog shows the repository and Release URLs (open them to check the ZIP is there) and the card switches to **In review**.

### Review and merge

- The maintainer reviews your mod in the PR (manifest fields, category, ZIP location, version number, ...)
- **Approved (merged)**: the index CI rebuilds immediately, the market moves to your version and every launcher can find it
- **Rejected**: the maintainer replies in the PR and the card under **Created by me** turns red with the **rejection reason**

🟨 **At least 30 minutes between two submissions of the same mod**: clicking again sooner would push a duplicate Release and refresh the same PR over and over; the dialog tells you how many minutes are left and keeps the button grey until then.

🟦 After submitting, the launcher **checks the PR once more** to confirm it really opened and records its number and state in the ledger:
the card in **Created by me** shows `In review / Merged / PR closed` (this state is re-checked at most every 30 minutes, so GitHub is not hammered).

---

## Step 8 🟩 Publish an update (bump the version -> click Publish again)

1. Bump the version: edit `"version"` in `mods/<id>/evejs-launcher.mod.json` (e.g. `1.0.1`)
   🟨 You can also regenerate through **Create mod** with the same id - but **never change the id**
2. Mod / Plugin -> **Publish mod** -> pick your mod -> fill in the version and changelog -> click **Publish**
   (same repository, new tag `v1.0.1`, new ZIP `<id>-1.0.1.zip`; the same `release/<id>` branch refreshes that PR)

🟨 **Why the version must increase**: the market compares versions to decide whether an update exists. Same version = nobody is notified.

🟦 **Why the ZIP name carries the version**: jsDelivr caches branch references for up to ~12 hours; a new file name never hits the stale cache.

---
