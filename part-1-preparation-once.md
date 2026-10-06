# Part 1: Preparation (once)

## Step 1 ✅ Check your environment

1. Open the launcher -> **Environment self-check**: Node.js / dependencies / client path and 6 more. Fix anything red first.
2. Confirm your EveJS server root (the folder containing `server/` and `config/`). Launcher -> **Configuration centre** shows the path currently in use.
3. Make sure the **`mods/` folder** exists. If not: Mod / Plugin -> **Create mods/ automatically**.

🟨 **Note**: the mod folder is always `<EveJS root>/mods/<mod id>/` — do **not** put mods anywhere else, and do not rename folders to non-ASCII names.

---

## Step 2 ✅ Create your author identity (this is "who you are")

Mod / Plugin -> **Token settings** at the top (author identity and the GitHub token live in the same dialog):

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

## Step 3 ✅ Create a GitHub token (needed to publish and to submit)

The launcher acts on GitHub for you: when **publishing** it writes files to your own repository, creates the Release and uploads the ZIP; when **requesting a listing** it must also fork the index repository `diguo520/EVEjs-mods` (owned by the maintainer) and open a PR. A single **classic token** covers both.

### 3.1 Open the right page 🟨

```
GitHub top-right avatar -> Settings -> Developer settings at the very bottom of the left bar
  -> Personal access tokens -> Tokens (classic) -> Generate new token (classic)
```

Follow the screenshot below (the numbers match the red circles on the page):

![GitHub classic token page: (1) Tokens (classic) (2) Generate new token (classic) (3) Note (4) Expiration (5) tick repo](github-token-classic.png)

| # | Where to click / what to fill in |
| --- | --- |
| 1 | **Tokens (classic)** in the left bar - not Fine-grained tokens above it |
| 2 | **Generate new token** -> **Generate new token (classic)** |
| 3 | **Note**: anything, e.g. `evejs-launcher` |
| 4 | **Expiration**: 90 days is fine (regenerate when it expires) |
| 5 | Under **Select scopes** tick **repo** (`public_repo` is one of its sub-items, so ticking repo covers it) |

🟥 **Do not use a fine-grained token**: its Repository access can only include repositories you have access to, so it cannot include the maintainer-owned index repository `EVEjs-mods`; forking and opening a PR both need write permission on that repository, so a fine-grained token always fails the listing with `403 Resource not accessible by personal access token`.

### 3.2 Basic fields

| Field | What to put |
| --- | --- |
| Note | Anything, e.g. `evejs-launcher` |
| Expiration | 90 days or custom (you regenerate it when it expires) |

### 3.3 Tick the scopes (the important bit) 🟨

| Scope | Tick? | Purpose |
| --- | --- | --- |
| **public_repo** | 🟩 Required | Read/write public repositories: Releases, ZIP upload, fork and PR all need it |
| **repo** | 🟨 Recommended | Includes public_repo; tick it if you also want the launcher to create repositories / manage private repos |

### 3.4 Generate and copy

Click **Generate token** -> copy the `ghp_...` string (🟨 it is shown **once only**).

### 3.5 Paste it into the launcher

Mod / Plugin -> **Token settings** -> GitHub token -> paste -> **Save** (stored encrypted on this machine; permissions are checked automatically after saving) -> done once the check passes.

> 🟦 **Why classic?** The index repository belongs to the maintainer, and a fine-grained token cannot be granted write access to it. Only authors added as a **collaborator on the index repository** can use a fine-grained token: set Repository access to `EVEjs-mods` and enable **Contents = Read and write** and **Pull requests = Read and write**.

🟨 **Note**: after changing scopes or regenerating the token, paste and save the new value again.

---
