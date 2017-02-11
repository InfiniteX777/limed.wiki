An image.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: No

> Draw: Yes

## Properties
**[love:Image](https://love2d.org/wiki/Image)** image - Source.

**Color** color - Image color.

**Integer** width - Image width.

**Integer** height - Image height.

**Boolean** flip = false - If the image should be flipped or not.

## Functions
**nil** _Image_:bake(**Integer** width, **Integer** height)
* _width_ - Width per frame.
* _height_ - Height per frame.

> Loads a bitmap of the image. The maximum frame is according to the given _width_ and _height_ versus the _Image_'s width and height. This is stored to a global cache, allowing other _Images_ to use it.

**Quad** _Image_:quad(**Integer** w, **Integer** h, **Integer** x, **Integer** y)
* _w_ - Width per frame.
* _h_ - Height per frame.
* _x_ - Position x.
* _y_ - Position y.

> Instantiates a _Quad_ object with the given properties. Automatically loads the frame if `Image:bake()` was not yet called.


**Sprite** _Image_:sprite(**Integer** w, **Integer** h, **Integer** x, **Integer** y)
* _w_ - Width per frame.
* _h_ - Height per frame.
* _x_ - Position x.
* _y_ - Position y.

> Instantiates a _Sprite_ object with the given properties. Automatically loads the frame if `Image:bake()` was not yet called.

## Events
> None

## Examples
> None