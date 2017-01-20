A static rigid rectangular body on the screen.

> Inheritance: [UI](https://github.com/InfiniteX777/limed/wiki/UI)

> Update: Yes

> Draw: Yes

## Properties
**Table** position - The position of the object on the screen.
* **Vector2** offset - Offset in pixels.
* **Vector2** scale - Offset by screen size.

**Number** rotation - Angle in radian.

**Table** size - Size of the rectangle.
* **Vector2** offset - Size in pixels.
* **Vector2** scale - Size by screen size.

**Color** fillColor - Color of the rectangle.

**Color** outlineColor - Color of the outline of the rectangle.

**Image** image - Image of the rectangle. Image is stretched accordingly to the object's size.

**Boolean** hover _[read-only]_ - If the mouse is on the object or not.

## Functions
**Vector2, Vector2** _Frame_:rect()
> Returns the top-left point and the bottom-right point of the rectangle.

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