Handles user input.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: No

> Draw: No

## Properties
**Table** modifier _[read-only]_ - If any shift, CTRL or ALT keys are being held by the user.

## Functions

**Boolean** _InputService_:isShift()
> Returns if any of the shift keys are being held by the user.

**Boolean** _InputService_:isCtrl()
> Returns if any of the CTRL keys are being held by the user.

**Boolean** _InputService_:isAlt()
> Returns if any of the ALT keys are being held by the user.

## Events

_InputService_.keyDown(**String** key, **String** scancode, **Boolean** isrepeat)
* _key_ - Character key representation.
* _scancode_ - Scan code of the key.
* _isrepeat_ - If the key press is being repeated by the system.

> Fires when a key is pressed.

_InputService_.keyUp(**String** key, **String** scancode)
* _key_ - Character key representation.
* _scancode_ - Scan code of the key.

> Fires when a key is released.

_InputService_.mouseDown(**Integer** x, **Integer** y, **Integer** button, **Boolean** istouch)
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _button_ - 1: primary/left; 2: secondary/right; 3: middle. Other buttons may give different numbers.
* _istouch_ - If the application is used via touchscreen.

> Fires when one of the buttons of the mouse are pressed.

_InputService_.mouseUp(**Integer** x, **Integer** y, **Integer** button, **Boolean** istouch)
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _button_ - 1: primary/left; 2: secondary/right; 3: middle. Other buttons may give different numbers.
* _istouch_ - If the application is used via touchscreen.

> Fires when one of the buttons of the mouse are released.

_InputService_.mouseMoved(**Integer** x, **Integer** y, **Integer** dx, **Integer** dy, **Boolean** istouch)
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _dx_ - Distance from the previous coordinate x.
* _dy_ - Distance from the previous coordinate y.
* _istouch_ - If the application is used via touchscreen.

> Fires Fires when the mouse is moved.

_InputService_.mouseWheel(**Integer** x, **Integer** y)
* _x_ - Horizontal motion.
* _y_ - Vertical motion.

> Fires when the mouse wheel is moved.

_InputService_.touchDown(**light_userdata** id, **Integer** x, **Integer** y, **Integer** dx, **Integer** dy, **Number** pressure)
* _id_ - Unique identier for the touch press.
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _dx_ - Distance from the previous coordinate x. Since this is the first touch press, this is always 0.
* _dy_ - Distance from the previous coordinate y. Since this is the first touch press, this is always 0.
* _pressure_ - How hard it is being pressed. If the device is not touch-sensitive, it will return 1.

> Fires when a touchscreen is touched.

_InputService_.touchUp(**light_userdata** id, **Integer** x, **Integer** y, **Integer** dx, **Integer** dy, **Number** pressure)
* _id_ - Unique identier for the touch press.
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _dx_ - Distance from the previous coordinate x.
* _dy_ - Distance from the previous coordinate y.
* _pressure_ - How hard it is being pressed. If the device is not touch-sensitive, it will return 1.

> Fires when a touchscreen is released.


_InputService_.touchMoved(**light_userdata** id, **Integer** x, **Integer** y, **Integer** dx, **Integer** dy, **Number** pressure)
* _id_ - Unique identier for the touch press.
* _x_ - Coordinate x.
* _y_ - Coordinate y.
* _dx_ - Distance from the previous coordinate x.
* _dy_ - Distance from the previous coordinate y.
* _pressure_ - How hard it is being pressed. If the device is not touch-sensitive, it will return 1.

> Fires when a touch press is moved.

## Examples
> None