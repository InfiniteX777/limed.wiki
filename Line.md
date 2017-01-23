A line formed by two points, represented by _Vector2s_.

## Properties
**Vector2** a - point A. Start point.

**Vector2** b - point B. End point.

**Vector2** direction _[read-only]_ - The unit vector from _a_ to _b_. `(b-a).unit`

**Number** mag _[read-only]_ - The total length of the line.

## Functions
**Line** _Line_:new(**Vector2** a, **Vector2** b)
* _a_ - Start point.
* _b_ - End point.

> Creates and returns a new _Line_ object.

**Vector2** _Line_:closest(**Vector2** point)
* _point_ - Reference point.

> Returns the closest point towards the given _point_.

Variant<**Vector2, nil**> _Line_:circleIntersect(**Vector2** point, **Number** radius)
* _point_ - The location of the circle.
* _radius_ - The radius of the circle.

> Returns the point of intersection from the _Line_ and the circle. Returns nil if no intersections.

Variant<**Vector2, nil**> _Line_:lineIntersect(**Line** _line_)
* _line_ - The second line to be intersected.

> Returns the point of intersection between two lines, otherwise returns nil.

Variant<**Vector2, nil**> _Line_:rectIntersect(**Rect** rect)
* _rect_ - The rectangle to be intersected.

> Returns the point of intersection from the _Line_ and the _Rect_ object, otherwise returns nil.

Variant<**Tile, nil**>, **Vector2** _Line_:mapIntersect(**Map** map)
* _map_ - The map being simulated.

> Returns the intersected object and the point of intersection from the _Line_ and any objects inside the _Map_. Returns nil and the end of the _Line_ if no intersections.

## Examples
> None