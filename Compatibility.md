# Crossfabric
<img src="https://github.com/xNasuni/Crossfabric/raw/main/assets/overlay.png" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions 1.19+**

### Maintaining Compatibility
Since the JRE can run code from previous versions, your mod should target `Java 16` (or the minimum JRE of the minimum version you will target, in this case 1.19 uses Java 16), and you shouldn't use any features from any version above that.

You should test across all versions **of the range you want to support** (for example, 1.20→1.21.8) and make sure all your mods features work on these versions.
This might be tedious but I think it's worth it in the end, for the people using your mod.

You might need to access a lot of things via reflection if they don't exist in the base version your mod is coded in. You can use Crossfabric's `ClassUtils` for getting things via reflection while supporting yarn and obfuscated names. See a small snippet of how it's used here:
```java
package win.transgirls.crossfabric.tools;

public class TextImpl {
    public static Text translatable(String key, Object... args) {
        try {
            Class<?> textClass = ClassUtils.forName("net.minecraft.class_2561", "net.minecraft.text.Text");
            Class<?> mutableTextClass = ClassUtils.forName("net.minecraft.class_5250", "net.minecraft.text.MutableText");
        //....
```