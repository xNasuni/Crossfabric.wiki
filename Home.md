# Crossfabric
<img src="https://github.com/user-attachments/assets/e29e18a7-cf85-4b2f-987c-9ff201752ad0" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions 1.16.5+**

### Pages
[Command Registration](Commands)<br>
[Versioned Mixins](Mixins)<br>
[Text Objects](Text)<br>
[JRE Compatability](Compatability)

### Maven implementation
```gradle
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}

dependencies {
    modImplementation "maven.modrinth:crossfabric:1.0.0"
    modCompileOnly "maven.modrinth:crossfabric:1.0.0:sources"
}
```

>[!WARNING]
> Before using crossfabric, make sure this is the right approach for your multiversion mod.
>
> Some devs use separate projects, modules, or branches for different versions (which can lead to duplicated code). others use tools like [Stonecutter <img src="https://avatars.githubusercontent.com/u/184820522?s=48&v=4" width="24px" align="center">](https://github.com/stonecutter-versioning/stonecutter).  
> Crossfabric is different—it's goal is to keep everything in **one jar** with minimal extra space. The user downloads a single file that works across all versions since 1.16.5.
>
> You can see Crossfabric being used in [Player Visibility](https://github.com/xNasuni/PlayerVisibility)'s source code as an example.

If you need help, please feel free to open a discussion in the [Discussions](https://github.com/xNasuni/Crossfabric/discussions) and ask for help.<br>
If you have issues with Crossfabric, please open an issue in [Issues](https://github.com/xNasuni/Crossfabric/issues) and explain what's wrong.