# 🧩 HomePlugin – API Documentation

Bienvenue dans la documentation de l'API de **HomePlugin**, développée par **FuzeBlocks**. Cette section est destinée aux développeurs souhaitant intégrer ou interagir avec le plugin via leur propre code.

---

## 📦 Package: `fr.fuzeblocks.homeplugin.api.event`

Ce package contient les événements liés à HomePlugin.

### 📘 Méthode : `getType()`

Cette méthode retourne une énumération (`SyncMethod`) qui indique la méthode de synchronisation utilisée par le plugin.  
Les valeurs possibles sont :

- `MYSQL` — si vous utilisez une base de données MySQL.  
- `YAML` — si vous utilisez la configuration locale en fichiers YAML.

---

##🛠️ Dépendance Maven

Pour intégrer HomePlugin à votre projet Maven, utilisez [JitPack](https://jitpack.io).

### 📁 Ajouter le repository à la section `<repositories>` :
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

##🛠️ Dépendance Gradle

### 📁 Ajouter la dépendance dans votre fichier build.gradle :
```xml
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.fuzeblocks:HomePlugin:Tag' // Remplacez Tag par la version
}
```