# Crossfabric
<img src="https://github.com/user-attachments/assets/e29e18a7-cf85-4b2f-987c-9ff201752ad0" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions 1.16.5+**

### Using text with Crossfabric
Crossfabric provides a replacement `VersionedText` object that has two methods that works on every version it supports, making it so you don't have to worry about any of the updates on Minecraft that added a lot of incompatibilities with old code.

```javascript
VersionedText.of(String text);
VersionedText.of(String text, Object... args);
VersionedText.translatable(String key);
VersionedText.translatable(String key, Object... args);
```

You can use this language file and usage code as an example:

Example Language File
```json
{
  "text.example.message.example": "Hello %s World!"
}
```

Example Code
```java
MinecraftClient.getInstance().player.sendMessage(VersionedText.translatable("text.example.message.example", "Crossfabric"));
// Player will be sent message "Hello Crossfabric World!"
```