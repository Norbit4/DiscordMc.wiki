# API

How to start?

**Gradle**
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```

```gradle
dependencies {
    implementation 'com.github.Norbit4:DiscordMc:v1.4.0'
}
```

**Maven**
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```xml
<dependency>
    <groupId>com.github.Norbit4</groupId>
    <artifactId>DiscordMc</artifactId>
    <version>v1.4.0</version>
</dependency>
```

* add plugin DiscordMc to depends:

```yml
#plugin.yml
depend:
  - DiscordMc
```

# 

**Ex methods**:

* *Get DiscordPlayer object:*

```java

//get player by UUID
DiscordPlayer discordPlayer = DiscordMcAPI.getDiscordPlayer(player.getUniqueId());

boolean sync = discordPlayer.isSync(); //discord name -> ex: BORBI

String discordName = discordPlayer.getDiscordName(); //discord name with # numbers -> ex: BORBI#2685

String discordFullName = discordPlayer.getDiscordFullName();

String discordId = discordPlayer.getDiscordId(); //discord id #

discordPlayer.sendDiscordMessage("Test message"); //send private message in discord
```

* *Is Sync:*

```java

boolean isSync = DiscordMcAPI.playerIsSync(p.getUniqueId());
```

* *Remove sync:*

```java

DiscordMcAPI.removeSync(player.getUniqueId());
```