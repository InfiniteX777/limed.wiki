A rectangle.

## Methods
> None

## Properties
**Vector2** position - Top-left position of the rectangle.

**Vector2** size - Size of the rectangle. Size cannot be negative.

**Number** rotation - Rotation of the rectangle in radian.

**Number** area _[read-only]_ - Total area of the rectangle.

**Vector2** center _[read-only]_ - Center position of the rectangle.

**Table** corner _[read-only]_ - The corners of the rectangle.
```
corner[1] = Vector2:new() -- top left
corner[2] = Vector2:new() -- top right
corner[3] = Vector2:new() -- bottom right
corner[4] = Vector2:new() -- bottom left
```

## Functions

**Table** _Rect_:axis()

> Returns the normalized vectors of the rectangle.
```
axis[1] = Vector2:new() -- horizontal axis.
axis[2] = Vector2:new() -- vertical axis.
```

**Boolean, Vector2** _Rect_:collide(**Rect** b)
* _b_ - Other _Rect_ object.

> Checks if the two _Rect_ objects are overlapping. Returns the _Boolean_ if it collided and the overlapping _Vector2_.

**Boolean** _Rect_:contains(**TupleVariant**<**Vector2, Rect**> arguments)
* _arguments_ - Points and rectangles.

> Checks if the given points or rectangles are completely contained by the _Rect_ object. The rectangles have to be completely inside the _Rect_ object to be considered.

**Vector2, Vector2, Number** _Rect_:components()

> Returns all of its properties.

**Rect** _Rect_:clone()

> Creates a copy of this object.

**String** _Rect_:type()

> Returns the name of the API.

## Examples
> None