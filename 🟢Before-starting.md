# 🧩 HomePlugin – API Documentation

Welcome to the API documentation for **HomePlugin**, developed by **FuzeBlocks**. This section is intended for developers who want to integrate or interact with the plugin through their own code.

---

## 📦 Package: `fr.fuzeblocks.homeplugin.api.event`

This package contains events related to HomePlugin.

### 📘 Method: `getType()`

This method returns an enumeration (`SyncMethod`) indicating the synchronization method used by the plugin.
Possible values are:

* `MYSQL` — if you are using a MySQL database.
* `YAML` — if you are using local configuration files in YAML format.

---

## API version : [![](https://jitpack.io/v/fuzeblocks/HomePlugin.svg)](https://jitpack.io/#fuzeblocks/HomePlugin)



## 🛠️ Maven Dependency

To integrate HomePlugin into your Maven project, use [JitPack](https://jitpack.io).

### 📁 Add the repository to the `<repositories>` section:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.fuzeblocks</groupId>
    <artifactId>HomePlugin</artifactId>
    <version>Tag</version> <!-- Replace Tag with the version -->
</dependency>

```

## 🛠️ Gradle Dependency

### 📁 Add the dependency to your build.gradle file:
```xml
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.fuzeblocks:HomePlugin:Tag' // Replace Tag with the version
}
```