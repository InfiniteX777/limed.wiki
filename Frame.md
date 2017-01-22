A static rigid rectangular body on the screen.

> Inheritance: [UI](https://github.com/InfiniteX777/limed/wiki/UI)

> Update: Yes

> Draw: Yes

## Properties
**Rect** offset - The direct size and position of the rectangle in pixels.

**Rect** scale - The size and position of the rectangle proportional to the screen size. This `Rect.rotation` negates the _offset's_ `Rect.rotation`. (`offset.rotation - scale.rotation`)

**Color** fillColor - Color of the rectangle.

**Color** outlineColor - Color of the outline of the rectangle.

**Image** image - Image of the rectangle. Image is stretched accordingly to the object's size.

**Boolean** hover _[read-only]_ - If the mouse is on the object or not.

## Functions
**Rect** _Frame_:rect()
> Returns the transformed _Rect_ object `offset+scale`.

## Events
_Frame_.mouseEntered(**Tuple** [arguments](https://love2d.org/wiki/love.mousemoved))
* _arguments_ - Passed arguments.

> Fires when the mouse enters the objects area.

_Frame_.mouseMoved(**Tuple** [arguments](https://love2d.org/wiki/love.mousemoved))
* _arguments_ - Passed arguments.

> Fires when the mouse is moving inside the object's area.

_Frame_.mouseLeave(**Tuple** [arguments](https://love2d.org/wiki/love.mousemoved))
* _arguments_ - Passed arguments.

> Fires when the mouse leaves the object's area.

_Frame_.mouseDown(**Tuple** [arguments](https://love2d.org/wiki/love.mousepressed))
* _arguments_ - Passed arguments.

> Fires when one of the mouse buttons were pressed inside the object's area.

_Frame_.mouseUp(**Tuple** [arguments](https://love2d.org/wiki/love.mousereleased))
* _arguments_ - Passed arguments.

> Fires when one of the mouse buttons were released inside the object's area.


_Frame_.mouseWheel(**Tuple** [arguments](https://love2d.org/wiki/love.wheelmoved))
* _arguments_ - Passed arguments.

> Fires when the mouse wheel is moved inside the object's area.

## Examples
> None