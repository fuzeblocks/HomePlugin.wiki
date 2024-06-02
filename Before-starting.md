# HomePlugin API Documentation

## Package: fr.fuzeblocks.homeplugin.api.event

This package contains events related to the HomePlugin.

### 'getType()': return an enum (SyncMethode) for example, if you use MYSQL the getter will be return 'MYSQL' and for YAML is 'YAML'

## Developer reference (Maven)
To build your project against this library, simply include one of the following references in your `pom.xml`:

### 1. via `jitpack.io`
Add this to your **&lt;repositories&gt;** section:
```xml
<repository>
    <id>jitpack-repo</id>
    <url>https://jitpack.io</url>
</repository>
```

In your **&lt;dependencies&gt;** section (Replace `VERSION` with the latest release)
```xml
	<dependency>
	    <groupId>com.github.fuzeblocks</groupId>
	    <artifactId>HomePlugin</artifactId>
	    <version>Tag</version>
	</dependency>
```
## Developer reference (Gradle)

### 1. via `jitpack.io`
Artifact (Replace `Tag` with the latest release)
```gradle
	dependencies {
	        implementation 'com.github.fuzeblocks:HomePlugin:Tag' #Replace tag
	}
```


