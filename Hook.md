Holds a callback function to be fired when 'hooked' to an event. (`Instance.event:connect(function)` will automatically create a _Hook_.) You can still manually create _Hooks_, but it's impractical.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: No

> Draw: No

## Properties
**function** func - The callback function.

**Table** event - The event.

## Functions

**nil** _Hook_:fire(**Tuple** arguments)
* _arguments_ - Passed arguments.

> Fires the callback and passing the given arguments.

**nil** _Hook_:disconnect()

> Disconnects the _Hook_ object from the event.

## Events
> None

## Examples
> None