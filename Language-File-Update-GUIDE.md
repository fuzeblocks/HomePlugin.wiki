During each plugin update, **new categories or keys** may be added to the `yourLanguage.yml` language file. To ensure all translations are properly applied and the plugin runs correctly, follow this procedure:

### 🔄 Recommended steps during an update:

1. **Backup** your current `yourLanguage.yml` file if you have customized any messages.
2. **Delete** the existing `yourLanguage.yml` file from the plugin folder (usually located at `plugins/HomePlugin/yourLanguage.yml`).
3. **Restart the server** or reload the plugin. A **new, updated `yourLanguage.yml` file** will be automatically generated with all required new keys.
4. **Manually copy your custom translations** into this new file.

This prevents "missing key" errors and ensures you benefit from newly added features or messages in updates.
