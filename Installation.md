## 🔧 Installation

### Installation with maven
First, add Mars' repository into ```pom.xml```:
```xml
<repositories>
    ...
    <repository>
        <id>mars</id>
        <url>https://repo.gump.dev/snapshots/</url>
    </repository>
</repositories>
```

Then, add Mars' dependency too:
```xml
<dependencies>
    ...
    <dependency>
        <groupId>dev.gump</groupId>
        <artifactId>mars</artifactId>
        <version>1.0-SNAPSHOT</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

<br>

### Installation with Gradle
First, add Mars' repository into ```build.gradle```:
```
repositories {
    ...
    mavenCentral()
    maven {
        name = 'mars'
        url = 'https://repo.gump.dev/snapshots/'
    }
}
```

Then, add Mars' dependency too:
```
    dependencies {
        ...
        compile 'dev.gump:mars:1.0-SNAPSHOT'
    }
```
(i don't know if this is right, i don't use Gradle :P)
