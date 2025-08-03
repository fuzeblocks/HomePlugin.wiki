## `/lang [update, merge, set]` – Manage language files

Dynamically manage the plugin’s language files.

### 📘 Available Subcommands:

- `/lang update` – Adds missing or outdated keys from the default language file to the current one.
- `/lang merge` – Merges new keys into the existing language file **without overwriting** custom values.
- `/lang set <language>` – Sets the active language (e.g., `en`, `fr`).

---

### ⚠️ Deprecated: Manual Language File Update

> This manual process is now **deprecated** due to the introduction of `/lang update` and `/lang merge`.

Previous versions of the plugin required you to manually manage the language file during updates. This is no longer necessary but is kept here for legacy users:

#### Old Manual Procedure (Deprecated):

1. **Back up** your current `yourLanguage.yml` file if you have custom messages.
2. **Delete** the old `yourLanguage.yml` file from the plugin folder (`plugins/HomePlugin/yourLanguage.yml`).
3. **Restart the server** or reload the plugin. A **new language file** will be generated with all updated keys.
4. **Manually reapply** your custom translations.

> ℹ️ You should now use `/lang update` or `/lang merge` to keep your language file up to date **without losing custom content**.
