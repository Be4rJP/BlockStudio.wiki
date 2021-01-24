## Install as dependency

### Step 1 - Maven
Add this to your maven pom.xml
```
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/Be4rJP/BlockStudio</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>be4rjp</groupId>
        <artifactId>blockstudio</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
<dependencies>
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
