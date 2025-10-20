# 🧩 HomePlugin – API Documentation

Welcome to the API documentation for **HomePlugin**, developed by **FuzeBlocks**.  
This section is intended for developers who want to integrate the plugin into their own code (addons, interoperability with other plugins, automation tools, etc.).
---

## 📦 Package: `fr.fuzeblocks.homeplugin.api.event`

This package contains events exposed by HomePlugin.

### 📘 Method: `getType()`

Returns the `SyncMethod` enum indicating which storage / synchronization backend is currently active.

Possible values:

* `MYSQL` — A MySQL database is used for storing homes.
* `YAML` — Local YAML configuration files are used.

Use this to adapt your logic (e.g. async DB operations vs. lightweight file access).

---

## 📌 API Version

[![](https://jitpack.io/v/fuzeblocks/HomePlugin.svg)](https://jitpack.io/#fuzeblocks/HomePlugin)

[JavaDoc](https://fuzeblocks.github.io/HomePlugin/)

---

## 🛠️ Maven Dependency (via JitPack)

Add the JitPack repository and dependency to your `pom.xml`:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.fuzeblocks</groupId>
    <artifactId>HomePlugin</artifactId>
    <version>Tag</version> <!-- Replace Tag with the release/tag -->
</dependency>
```

---

## 🛠️ Gradle Dependency

Add JitPack in your `build.gradle` (Groovy DSL):

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.fuzeblocks:HomePlugin:Tag' // Replace Tag with the version
}
```

(For Kotlin DSL use: `maven("https://jitpack.io")` and `implementation("com.github.fuzeblocks:HomePlugin:Tag")`.)

---

> Next: Refer to the storage managers (`HomeYMLManager`, `HomeSQLManager`) and permission-based limits (`HomePermissionManager`) for practical integration examples.