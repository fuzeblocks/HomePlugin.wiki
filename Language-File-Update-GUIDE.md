# 🌐 Language Management – `/lang [update|merge|set]`

The `/lang` command lets server administrators manage, update, and switch the language files used by **HomePlugin** without losing custom translations.

---

## 🧩 Overview

| Subcommand | Purpose | Overwrites Existing Values? | Typical Use |
|------------|---------|-----------------------------|-------------|
| `/lang update` | Regenerate + merge missing keys into the active language file | ❌ No | After plugin update |
| `/lang merge <editedFile> <latestFile>` | Merge missing keys from a reference file into a custom file | ❌ No | Offline/manual maintenance |
| `/lang set <language>` | Change active language (saved to `config.yml`) | — | Switch locale |

All merging operations are additive: existing keys are preserved.

---

## 🔐 Permissions

| Action | Suggested Permission Node |
|--------|---------------------------|
| Run any `/lang` subcommand | `homeplugin.admin.lang` (or equivalent admin node) |

(Adjust to your permission system if nodes differ.)

---

## 📘 Subcommands

### 1. `/lang update`

Creates a backup of the current active language file, regenerates a fresh default version, then merges **only missing keys** into your existing file.

- 🔄 Automatically includes new messages added by plugin updates.
- 🛡️ Keeps your customized values untouched.
- ✅ Recommended after updating the plugin.

Usage:
```
/lang update
```

Resulting flow (simplified):
1. Backup: `messages.yml` → `messages_backup_YYYYMMDD-HHMMSS.yml`
2. Generate: fresh default (from jar resources)
3. Merge: add missing keys into your working file
4. Report: number of keys added

---

### 2. `/lang merge <editedFile> <latestFile>`

Merges missing keys from `<latestFile>` into `<editedFile>` (no overwrites).  
Useful if you manually downloaded / compared files (e.g. from GitHub or another server).

Usage:
```
/lang merge en_custom.yml en_latest.yml
```

Notes:
- Paths are usually relative to: `plugins/HomePlugin/lang/`
- The command does NOT guess which file is the “source” vs “target”—order matters:
  - `<editedFile>` = your customized file (will be modified)
  - `<latestFile>` = the reference file containing any new keys
- Produces a summary: e.g. `Added 12 missing keys; 0 conflicts.`

---

### 3. `/lang set <language>`

Sets and persists the active language (updates `config.yml` and reloads messages).

Usage:
```
/lang set fr
```

Details:
- Case-insensitive: `FR`, `fr`, `Fr` are treated the same.
- Accepted values = available language file base names (e.g. `EN`, `FR`, `ES` if provided).
- If a language file is missing, it may be generated from defaults (depending on implementation).

---

## 🧪 Examples

| Scenario | Command | Outcome |
|----------|---------|---------|
| Add new keys after update | `/lang update` | Adds only newly introduced keys |
| Merge remote updated template into custom file | `/lang merge en_custom.yml en_latest.yml` | Custom file gains any missing keys |
| Switch to French | `/lang set fr` | Active language switches to FR |
| Switch back to English | `/lang set en` | Active language switches to EN |

---

## 🗃️ File Locations (Typical)

```
plugins/
 └─ HomePlugin/
     ├─ config.yml
     ├─ lang/
     │   ├─ messages_en.yml
     │   ├─ messages_fr.yml
     │   ├─ en_custom.yml
     │   └─ en_latest.yml
```

(Names may vary—adjust based on your distribution.)

---

## 🛡️ Safety & Backups

| Action | Backup Behavior |
|--------|-----------------|
| `/lang update` | Creates timestamped backup before merging |
| `/lang merge` | Does NOT auto-backup (create one manually if needed) |
| `/lang set` | No backup (safe; only updates active reference) |

Tip: Keep a version-controlled copy of your customized language file if heavily modified.

---

## ⚠️ Deprecated Manual Update Process

Old method (NOT recommended):
1. Back up `yourLanguage.yml`
2. Delete it
3. Restart server
4. Manually reapply changes

Replaced by:
- `/lang update` (automatic intelligent merge)
- `/lang merge` (manual controlled merge between two files)

> Use `/lang update` instead—no need to redo your customizations.

---

## 🛠 Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| New plugin messages show as raw keys | File missing new keys | Run `/lang update` |
| `/lang merge` adds nothing | No missing keys | Already up to date |
| `/lang set fr` fails | File absent or name mismatch | Ensure `messages_fr.yml` (or equivalent) exists |
| Encoding issues (accented chars) | Saved in wrong encoding | Ensure UTF-8 without BOM |

---

## 🧬 Internal Behavior (Conceptual)

- Merge compares key paths (dot notation).
- Only keys not present in target are inserted.
- Existing values are never overwritten (idempotent).
- May log counts: `Added X keys; Skipped Y existing`.

---

## ✅ Best Practices

- Run `/lang update` right after each plugin update.
- Keep one customized file per language; avoid editing the “latest” template directly.
- Use source control (Git) for large translation projects.
- After setting a language, test a few commands to confirm message loading.

---

## 📨 Need Help?

If merging appears incorrect or keys are missing:
- Open an issue: https://github.com/fuzeblocks/HomePlugin/issues
- Include:
  - HomePlugin version (JitPack tag)
  - Java + server version (Paper/Spigot, build number)
  - The two language files you tried to merge
  - Output of the merge/update command (if any)

---

Let me know if you want an automated diff tool example or a script snippet for batch localization workflows.