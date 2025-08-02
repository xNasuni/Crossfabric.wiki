# Crossfabric
<img src="https://github.com/user-attachments/assets/e29e18a7-cf85-4b2f-987c-9ff201752ad0" align="right">

Crossfabric is a library that mods can use to integrate multiversion easily!

>[!IMPORTANT]
> Crossfabric is currently in **beta** and only supports **client-side Fabric mods** for now.  
> Server-side support is planned for a future update.

> **Crossfabric only officially supports Minecraft versions 1.16.5+**

### Registering commands with Crossfabric
Crossfabric provides a `ClientCommandManager` object that lets you register an event for registering commands regardless of the Minecraft version the user is on, as well as accounting for breaking changes.

```javascript
ClientCommandManager.register(Consumer<CommandDispatcher<Object>>);
```

This example registers a command called `example` with a example suggestion provider.
```java
import ...
import win.transgirls.crossfabric.multiversion.VersionedText
import win.transgirls.crossfabric.multiversion.ClientCommandManager

public class ExampleMod implements ClientModInitializer {
    @Override public void onInitializeClient() {
        ClientCommandManager.register((dispatcher) -> {
            SuggestionProvider<Object> exampleSuggestionProvider = (context, builder) -> {
                String input = builder.getRemaining().toLowerCase();

                for (String element: List.of("hELLO", "Uwu", "cute")) {
                    if (element.toLowerCase().startsWith(input)) {
                        builder.suggest(element);
                    }
                }

                return builder.buildFuture();
            };

            dispatcher.register(literal("example")
                .then(argument("argument", string())
                    .suggests(exampleSuggestionProvider)
                    .executes(ctx -> {
                        String argument = getString(ctx, "argument")
                        MinecraftClient.getInstance().player.sendMessage(VersionedText.of("You said: %s", argument));
                        return Command.SINGLE_SUCCESS;
                    })
                )
            );
        });
    }
}
```