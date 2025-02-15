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

All conditions inside the `VersionedMixin` annotation get calculated whether or not it should run. You can use this as an example:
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

In order for the `VersionedMixin` annotation to work, you must set the `"plugin"` attribute in your `modid.mixins.json` file to the `VersionedMixinPluginImpl` for it to work.
```json
{
  "required": true,
  "minVersion": "0.8",
  "package": "com.example.examplemod.mixin",
  "compatibilityLevel": "JAVA_8",
  "plugin": "dev.xnasuni.crossfabric.multiversion.VersionedMixinPluginImpl",
  "mixins": [
  ],
  "client": [
  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

If you need to use your own mixin plugin you can extend the `VersionedMixinPluginImpl` class and use the superclass to extend it's functionality
```java
package com.example.examplemod;

import dev.xnasuni.crossfabric.multiversion.VersionedMixinPluginImpl;

public class TestMixinPlugin extends VersionedMixinPluginImpl {
    @Override public boolean shouldApplyMixin(String className, String mixinClass) {
        if (someOtherCondition) {
            return false;
        }
        return super.shouldApplyMixin(className, mixinClass);
    }
}
```