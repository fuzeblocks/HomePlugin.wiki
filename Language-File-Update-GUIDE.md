# 🌐 Language Management – `/lang [update|merge|set]`

The `/lang` command lets server administrators manage, update, and switch the language files used by HomePlugin without losing custom translations.

---

## 🧩 Overview

| Subcommand | Purpose | Overwrites Existing Values? | Typical Use |
|------------|---------|-----------------------------|-------------|
| `/lang update` | Regenerate defaults and merge missing keys into the active language file | ❌ No | After plugin update |
| `/lang merge <editedFile> <latestFile>` | Merge missing keys from a reference file into a customized file | ❌ No | Offline/manual maintenance |
| `/lang set <language>` | Change active language (saved to `config.yml`) | — | Switch locale |

All merges are additive: existing keys are preserved.

---

## 🔐 Permissions

| Action | Suggested Permission Node |
|--------|---------------------------|
| Run any `/lang` subcommand | `homeplugin.admin.lang` |

(Adjust to your permission system if nodes differ.)

---

## 📘 Subcommands

### 1) `/lang update`

Creates a backup of the current active language file, regenerates a fresh default from the plugin resources, then merges only missing keys (add-only) so your custom values are preserved.

- 🔄 Pulls in new messages added by plugin updates.
- 🛡️ Keeps your customized values intact (no overwrite).
- ⚠️ Backup file name is fixed: `<lang>_backup.yml` (operation fails if it cannot create/rename to this file).
- ✅ Recommended after updating the plugin.

Usage:
```
/lang update
```

Flow:
1. Backup: `<lang>.yml` → `<lang>_backup.yml`
2. Regenerate: fresh default `<lang>.yml` from jar
3. Merge: add missing keys from backup into the regenerated file (no overwrites)
4. Report: success/failure message

---

### 2) `/lang merge <editedFile> <latestFile>`

Merges missing keys from `<latestFile>` into `<editedFile>` (no overwrites).  
Use this when you’ve compared files manually or pulled a new template from elsewhere.

Usage:
```
/lang merge en_custom.yml en_latest.yml
```

Notes:
- Paths are relative to the plugin’s data folder: `plugins/HomePlugin/`
- Order matters:
  - `<editedFile>` = your customized file (will be modified by adding missing keys)
  - `<latestFile>` = the reference/template containing any new keys
- Produces a success/failure message after attempting to save.

---

### 3) `/lang set <language>`

Sets and persists the active language in `config.yml` (and reloads the config file).

Usage:
```
/lang set fr
```

Details:
- Case-insensitive: `FR`, `fr`, `Fr` are equivalent.
- Accepted values match built-in enums (examples): `FRENCH`, `ENGLISH`, `SPANISH`.
- Updates `Config.Language` in `config.yml` and reloads the config; message files themselves are not recreated here.

---

## 🧪 Examples

| Scenario | Command | Outcome |
|----------|---------|---------|
| Add new keys after update | `/lang update` | Regenerates defaults and adds only new keys |
| Merge template into custom file | `/lang merge en_custom.yml en_latest.yml` | Adds any missing keys to your custom file |
| Switch to French | `/lang set fr` | Persists language choice to `config.yml` |
| Switch back to English | `/lang set en` | Persists language choice to `config.yml` |

---

## 🗃️ File Locations (Typical)

```
plugins/
 └─ HomePlugin/
     ├─ config.yml
     ├─ english.yml
     ├─ french.yml
     ├─ spanish.yml
     └─ english_backup.yml  (example created by /lang update)
```

File names are derived from the selected language in lowercase, for example: `english.yml`, `french.yml`, `spanish.yml`.

---

## 🛡️ Safety & Backups

| Action | Backup Behavior |
|--------|-----------------|
| `/lang update` | Creates `<lang>_backup.yml` before merging |
| `/lang merge` | No automatic backup (create one manually if needed) |
| `/lang set` | No backup (only updates `config.yml`) |

Tip: Keep customized language files version-controlled if heavily modified.

---

## ⚠️ Deprecated Manual Update Process

Old method (NOT recommended):
1. Back up `yourLanguage.yml`
2. Delete it
3. Restart server
4. Manually reapply changes

Replaced by:
- `/lang update` (intelligent, add-only merge)
- `/lang merge` (manual, controlled merge between two files)

---

## 🛠 Troubleshooting

| Problem | Likely Cause | Fix |
|---------|--------------|-----|
| New plugin messages show as raw keys | Missing new keys | Run `/lang update` |
| `/lang merge` adds nothing | No missing keys | Already up-to-date |
| `/lang set fr` “fails” to change live messages | Only `config.yml` is updated | Ensure the configured language file exists and is loaded by the plugin; restart/reload if required by your setup |
| Accented characters look wrong | Wrong file encoding | Save YAML files as UTF-8 (no BOM) |

---

## 🧬 Internal Behavior (Conceptual)

- Merge is “add-only”: compares by key path and inserts keys that are missing from the target.
- Existing keys are never overwritten (idempotent).
- `/lang update` regenerates the default `<lang>.yml`, then merges missing keys from your backup into the regenerated file.

---

## ✅ Best Practices

- Run `/lang update` after each plugin update.
- Maintain one customized file per language; avoid editing the freshly generated defaults directly.
- Store customized language files in source control for safe collaboration.
- After changing language via `/lang set`, validate a few messages to ensure the correct file is active.

---

## 📨 Need Help?

- Open an issue: https://github.com/fuzeblocks/HomePlugin/issues  
Include:
- HomePlugin version (JitPack tag)
- Java + server version (Paper/Spigot, build number)
- The two language files you tried to merge (if relevant)
- Output/messages from the `/lang` command you ran