# Listening to Events

Any class can listen to Events by implementing `EventListener` and being registered to the EventManager by calling `EventManager.registerListener(this)`

Then, if for example you want to listen to the `KeyReleasedEvent` to check if a key was released, you have to create a public function containing the particular Event as a Parameter and annotate it with `@Event`

**In this case:** 
```java
@Event
public void onKeyReleased(KeyReleasedEvent e)
{
    Debug.info(e.getKeyCode());
}
```

The EventManager will call this function every time a `KeyReleasedEvent` is fired.

**Full Code:** [EventListeningExample](https://github.com/MattisDerBock/mdb-engine-core/blob/master/example/examples/EventListeningExample.java)

# Creating and calling custom Events

Any custom Event needs to implement `IEvent` if you want to fire a custom Event you need to call.
```java
EventManager.executeEvent(new CustomEventExample("Hello", 10));
```
with the name and parameters of your Event.

[CustomEventExample](https://github.com/MattisDerBock/mdb-engine-core/blob/master/example/examples/CustomEventExample.java)