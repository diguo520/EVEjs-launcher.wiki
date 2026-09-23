# Part 1: Preparation (once)

## Step 1 ✅ Check your environment

1. Open the launcher -> **Environment self-check**: Node.js / dependencies / client path and 6 more. Fix anything red first.
2. Confirm your EveJS server root (the folder containing `server/` and `config/`). Launcher -> **Configuration centre** shows the path currently in use.
3. Make sure the **`mods/` folder** exists. If not: Mod / Plugin -> **Create mods folder**.

🟨 **Note**: the mod folder is always `<EveJS root>/mods/<mod id>/` — do **not** put mods anywhere else, and do not rename folders to non-ASCII names.

---

## Step 2 ✅ Create your author identity (this is "who you are")

Mod / Plugin -> **Author identity** at the top:

1. The Ed25519 key pair is **generated automatically** the first time you open it (there is no button)
2. Change the **signature name** (the name people see, e.g. "Commander") -> click **Save name**
3. Click **Export key** -> save the `.eve-key` file somewhere safe (USB stick / password manager)
4. Moving to a new PC: click **Import key** and pick the `.eve-key` — the identity is restored
5. **Key folder** opens the private-key directory (`_launcher/data/mod-keys/`)

You get three things:

| Thing | Meaning | Do you need to keep it? |
| --- | --- | --- |
| **Author id** (`au-...`) | Written into the mod manifest — "this mod is yours" | Written automatically |
| **Key fingerprint** (`keyId`, 12 chars) | Used to verify signatures | Written automatically |
| **`.eve-key` file** | Contains the **private key** | 🟥 Keep it safe |

🟥 **Danger**:
- **`.eve-key` is your identity.** Lose it and you can **never sign an update again** (existing users will see "signature failed"); leak it and somebody can publish as you.
- **Never** commit `.eve-key` or `_launcher/data/mod-keys/*.key`, never send it to anyone, never put it in a ZIP.

🟩 **Recommended**: back it up somewhere different from the machine you publish from.

---

## Step 3 ✅ Create a GitHub token (used when publishing)

Publishing means the launcher acts on **your own GitHub repository** on your behalf, so it needs a token. Six sub-steps:

### 3.1 Open the right page 🟨

```
GitHub top-right avatar -> Settings -> Developer settings at the very bottom of the left bar
  -> Personal access tokens -> Fine-grained tokens -> Generate new token
```

🟥 **Do not use `Tokens (classic)`**: that page only has scopes like `repo` / `workflow` and **no** `Contents` / `Pull requests`.

### 3.2 Basic fields

| Field | What to put |
| --- | --- |
| Token name | Anything, e.g. `evejs-launcher` |
| Expiration | 90 days or custom (you regenerate it when it expires) |
| Description | Optional |

### 3.3 Resource owner and repository access

- **Resource owner**: your own account
- **Repository access**: 🟩 **All repositories** (simplest; with selected repositories only, a newly created repo is not covered and you get 404)

### 3.4 Tick the permissions (the important bit) 🟨

Scroll to **Permissions** -> expand **Repository permissions** (🟥 not Account permissions) and tick these four:

| Permission | Set to | Purpose | If you skip it |
| --- | --- | --- | --- |
| **Contents** | Read and write | Write `evejs-mod.json`, create the Release, upload the ZIP | 403 writing the listing / creating the Release |
| **Pull requests** | Read and write | Open the listing PR in step 9 | 403 on Request listing |
| **Administration** | Read and write | Let step 8 **create the repository** | `403 Resource not accessible` when creating the repo |
| **Metadata** | Read-only | GitHub ticks it automatically | — |

> 🟦 If you prefer to create the repository manually, you can skip Administration — but create the repo on GitHub first and fill `owner/repo` into **My repo** in the launcher.

### 3.5 Generate and copy

Click **Generate token** -> copy the `github_pat_...` string (🟨 it is shown **once only**).

### 3.6 Paste it into the launcher

Mod / Plugin -> **Submit mod** -> GitHub token -> paste -> **Save** (stored encrypted on this machine) -> **Check** to confirm it works.

🟨 **Note**: after changing token permissions or generating a new one, paste and save the new value again.

---
