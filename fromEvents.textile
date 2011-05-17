Creates an Observable sequence from the event values of several events dispatched by an @IEventDispatcher@

```as3
static function fromEvents(dispatcher : IEventDispatcher, eventNames : Array, 
    useCapture : Boolean = false, priority : int = 0) : IObservable
```

The _useCapture_ and _priority_ arguments will be used when adding an event listener to _dispatcher_.

h3. Remarks

The event listener will be added when a subscription starts and removed if the subscription is cancelled.

The returned sequence does not complete

The returned sequence does not error

h3. Marble Diagrams

```
event source  ──o───o───o───o──
                │   │   │   │
output        ──o───o───o───o──
```

h3. Return Value

@IObservable.<Event>@

h2. Examples

```as3
Observable.fromEvents(stage, [MouseEvent.MOUSE_DOWN, MouseEvent.MOUSE_MOVE, MouseEvent.MOUSE_UP])
    .subscribe(function(event : MouseEvent) : void
    {
        trace("The mouse did something!");
    });
```
