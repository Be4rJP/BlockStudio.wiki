## Install as dependency

### Step 1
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
        <version>-SNAPSHOT</version>
    </dependency>
</dependencies>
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
