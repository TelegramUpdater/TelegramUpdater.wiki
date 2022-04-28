# Frequently asked questions

Here, you may find a solution for you case. If you can't find it here, open an [Issue](https://github.com/TelegramUpdater/TelegramUpdater/issues) and ask for it.

## Dealing with handlers

### Why there are two type of handlers ( scoped and singleton ) ?

You can find your answer [here](https://github.com/TelegramUpdater/TelegramUpdater/wiki/4.-Singleton,-Scoped-%3F!)

### How can i create and add a singleton update handler manually ?

1. Choose an update handler based on your need from
    `TelegramUpdater.UpdateHandlers.Singleton.ReadyToUse`.

    Eg: you may choose `MessageHandler` to handle `Message`.

2. Create a callback function

    ```csharp
    async Task MyHandlerCallback(IContainer<Message> container)
    {
        await container.ResponseAsync("Started");
    }
    ```

    The method should take a single parameter: `IContainer<T>` where `T`
    is your update type.

3. _( Optional )_ Select a filter for your handler.
    You can entire create a filter or use one of ready to use filters at `FilterCutify`.

4. Create an instance of your handler.

    ```csharp
    var myHandlers = new MessageHandler(MyHandlerCallback, FilterCutify.Command("start"))
    ```

5. Add to updater

    ```csharp
    updater.AddSingletonUpdateHandler(myHandler);
    ```

### How do i automatically add all of my singleton handlers ?

```csharp
updater.CollectSingletonUpdateHandlerCallbacks();
```

Your callback functions should be `public`, `static` and marked with `SingletonHandlerCallback`.

You can use filter attributes on the function.

``` csharp

[Command(command:"start"), Private]
[SingletonHandlerCallback(UpdateType.Message)]
public static async Task MyHandlerCallback(IContainer<Message> container)
{
    await container.ResponseAsync("Started");
}
```

### Can i inherit from a Singleton Update Handler ?

No, Singleton handlers are all `sealed`.

> You can use Scoped handlers for that (They're `abstract`).

- If your code is function based, use `Singleton`.
- If your code is class based, use `Scoped`.
