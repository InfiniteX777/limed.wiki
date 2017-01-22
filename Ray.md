An imaginary line with an infinite length from an origin point towards the unit vector.

## Properties
**Vector2** origin - Origin point.

**Vector2** direction - Unit vector.

## Functions
**Ray** _Ray_:new(**Vector2** origin, **Vector2** direction)
* _origin_ - Origin point.
* _direction_ - Unit vector.

> Creates and returns a new _Ray_ object.

**Vector2** _Ray_:closest(**Vector2** point)
* _point_ - Reference point.

> Returns the closest point towards the given _point_.

Variant<**Vector2, nil**> _Ray_:circleIntersect(**Number** distance, **Vector2** point, **Number** radius)
* _distance_ - Distance from the _Ray_'s origin.
* _point_ - The location of the circle.
* _radius_ - The radius of the circle.

> Returns the point of intersection from the _Ray_ and the circle. Returns nil if no intersections.

Variant<**Tile, nil**>, **Vector2** _Ray_:hit(**Map** map, **Number** distance)
* _map_ - The map being simulated.
* _distance_ - Total length of the _Ray_.

> Returns the intersected object and the point of intersection from the _Ray_ and any objects inside the _Map_. Returns nil and the end of the _Ray_ if no intersections.

Variant<**Vector2, nil**> _Ray_:lineIntersect(**Ray** ray, **Number** dis1, **Number** dis2)
* _ray_ - The second ray to be intersected.
* _dis1_ - The length of the first ray.
* _dis2_ - The length of the second ray.

> Returns the point of intersection between two lines, otherwise returns nil.

## Examples
> None