```markdown
## `/lang [update|merge|set]` – Manage language files

This command allows server administrators to manage, update, and switch language files used by the plugin.

---

### 📘 Subcommands

#### `/lang update`
Creates a backup of the current language file, regenerates the default version, and merges in any missing keys **without overwriting existing customizations**.

- 🔄 Automatically merges new keys after plugin updates.
- 🛡️ Your existing custom translations are preserved.
- ✅ Recommended after plugin updates to avoid missing messages.

**Usage:**
```

/lang update

```

---

#### `/lang merge <editedFile> <latestFile>`
Merges **missing keys only** from the latest version of the language file into a manually edited one. Does **not** overwrite existing values.

- Useful for comparing and updating custom language files offline or between servers.

**Usage:**
```

/lang merge en\_custom.yml en\_latest.yml

```

---

#### `/lang set <language>`
Sets the active language used by the plugin and saves it to `config.yml`.

- Accepted values depend on the available language files (e.g., `EN`, `FR`).
- Case-insensitive.

**Usage:**
```

/lang set fr

```

---

### ⚠️ Deprecated Manual Language File Update

> The following manual process is **no longer recommended** and has been replaced by `/lang update` and `/lang merge`.

#### Deprecated steps:
1. **Back up** your current `yourLanguage.yml`.
2. **Delete** it from the plugin folder (`plugins/HomePlugin/`).
3. **Restart the server** to generate a new file.
4. **Manually reapply** your translations.

> ℹ️ Use `/lang update` instead to automatically merge new keys without losing your custom messages.
```
