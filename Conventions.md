You're free to use your own conventions, of course. but this is what I use.

# Naming
## Prefix
* `On` For regular events.
* `Once` For events using the `SendOnlyOnce` option.

## Matching
Interface, EventSender, and method names should match.
```    
interface IOnMyEventName
{
    void OnMyEventName()
}

EventSender<IOnMyEventName> OnMyEventName = new();
```
## Omissions
EventSender names may omit the event prefix, within classes that have feilds/properties of only events, and only of one type.

For example, the following class omits `On` from both `clickedButton` and `pressedKey`.
```
internal class MyEvents
{
    internal EventSender<IOnClickedButton> clickedButton;
    internal EventSender<IOnPressedKey> pressedKey;
}
```
This is acceptable where the name of the class clearly implies it holds events. calling this looks like `myEvents.pressedKey.Subscribe(this)`.

Note: doing this where the class contains events with different prefixes is a bad idea; You won't know what kind of event it is.
