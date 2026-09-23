# Key cautions (🟥 bookmark this)

| # | Item | Consequence |
| --- | --- | --- |
| 1 | 🟥 Do not submit somebody else's mod as yours (a manifest whose `author.id` is not yours is rejected by the main process) | Submission fails |
| 2 | 🟥 Never share, commit or ZIP your `.eve-key` / private key | Identity theft, or you lose the ability to update forever |
| 3 | 🟥 Do not modify any server file | Your mod breaks on other machines / after every upgrade |
| 4 | 🟥 Do not `require` huge server modules from a loader | Node memory explodes |
| 5 | 🟨 Only ever increase the version | Nobody receives your update |
| 6 | 🟨 For a new version redo `1)` (re-sign) and `2)` (re-upload) | Stale signature / the market keeps the old package |
| 7 | 🟨 Do not change the `id` after creation | Existing users see an uninstall + fresh install |
| 8 | 🟨 Keep the version in the ZIP file name | Otherwise a CDN cache may hand out the old package |
| 9 | 🟨 Use only the five fixed categories | Your mod is invisible to the market filter |
| 10 | 🟦 Install your loader once (`globalThis` guard) | Otherwise duplicate registration and repeated messages |

---
