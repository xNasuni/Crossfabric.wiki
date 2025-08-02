# Crossfabric
<img src="https://github.com/user-attachments/assets/e29e18a7-cf85-4b2f-987c-9ff201752ad0" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions 1.16.5+**

### Versioned Mixins in Crossfabric
Crossfabric provides a `VersionedMixin` annotation that lets you control which Minecraft versions your mixins apply to.

```java
@VersionedMixin({ "list", "of", "conditions" })
```

>[!WARNING]
>When using versioned mixins, you **must** convert all refmap entries to their obfuscated mappings. For example:

```java
// Original code
@Inject(method = "close")

// Required change
@Inject(method = "method_1523(Z)V")
```

This will cause incompatibility when running it in your IDE. This currently can not be fixed, unless you want to use yarn mappings during development then convert them to obfuscated mappings on release.

<br>

Here's a simple example that limits a mixin to specific Minecraft versions:
```java
@Mixin(MinecraftClient.class)
@VersionedMixin({">=1.16.5", "<=1.18.2"})
public class ClientMixin {
    @Inject(method = "<init>", at = @At("TAIL"))
    private void injectInit(CallbackInfo ci) {
        LOGGER.info("This mixin will only run on versions from 1.16.5 to 1.18.2!");
    }
}
```

<br>

In order for the `VersionedMixin` annotation to work, you must set the `"plugin"` attribute in your `modid.mixins.json` file to the `VersionedMixinPluginImpl` for it to work.
```json
{
  "required": true,
  "minVersion": "0.8",
  "package": "com.example.examplemod.mixin",
  "compatibilityLevel": "JAVA_8",
  "plugin": "win.transgirls.crossfabric.multiversion.VersionedMixinPluginImpl",
  "mixins": [
  ],
  "client": [
  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

<br>

If you need additional functionality, you can extend the base plugin:
```java
package com.example.examplemod;

import win.transgirls.crossfabric.multiversion.VersionedMixinPluginImpl;

public class TestMixinPlugin extends VersionedMixinPluginImpl {
    @Override public boolean shouldApplyMixin(String className, String mixinClass) {
        if (someOtherCondition) {
            return false;
        }
        return super.shouldApplyMixin(className, mixinClass);
    }
}
```