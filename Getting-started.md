## Install as dependency

### Step 1 - Maven
Add this to your maven pom.xml
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Be4rJP</groupId>
        <artifactId>BlockStudio</artifactId>
        <version>v1.0.2</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Step 1 - Gradle
Add this to your build.gradle:
```
repositories {
  maven {
    url 'https://jitpack.io'
  }
  dependencies {
    compile group: 'com.github.Be4rJP', name: 'BlockStudio', version: '-SNAPSHOT'
  }
}
```

### Step 2
Now add this line to your "plugin.yml":

depend: [BlockStudio]

```yaml
name: ExamplePlugin
version: 1.0
description: example plugin.
depend: [BlockStudio]
```
