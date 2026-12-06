# yantra-kavach-public

Public configuration for the Yantra Kavach app. **No source code lives here.**

| File | Used for |
|---|---|
| `PRIVACY.md` | Privacy policy URL for Google Play (must be publicly reachable) |
| `paylink.json` | Payment link for the non-Play (direct APK) build. Edit `url` and commit; every install picks it up, no app update needed. Never shown in the Play build. |
| `revoked.txt` | Revoked licence key ids |
| `version.json` | Latest version for the update notice in the non-Play build |

Setup: create a **public** repo named `yantra-kavach-public` under the same account and copy these files to its root.
