# Crossfabric
<img src="https://github.com/user-attachments/assets/e29e18a7-cf85-4b2f-987c-9ff201752ad0" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions since 1.16.5**

### Pages
[Command Registration](Commands)<br>
[Text Objects](Text)<br>
[JRE Compatability](Compatability)

### Maven implementation
```gradle
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}

dependencies {
    modImplementation "maven.modrinth:crossfabric:1.0.0"
}
```