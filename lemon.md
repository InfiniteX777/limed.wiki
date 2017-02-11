Commonly used functions.

## Properties
> None

## Functions

**Number** _lemon_.clamp(**Number** a = 0, **Number** b = 0, **Number** = 0)
* _a_ - Least possible value.
* _b_ - Greatest possible value.
* _v_ - The value being assessed.

> Returns _a_ if _v_ is less than it, _b_ if _v_ is greater than it, or _v_ if it is in between.

**Table** _lemon_.table.init(**Table** t, **Tuple<String>** args)
* _t_ - The table.
* _args_ - _String_ arguments.

> Initializes the _Table_, creating _Tables_ inside it with the given _Strings_. Returns _t_.

**Table** _lemon_.table.copy(**Table** from, Variant<**Table, nil**> to, Variant<**Boolean, nil**> meta)
* _from_ - The table being copied.
* _to_ - The receiving table. Creates a new table if nil.
* _meta_ - If _true_, copies the _metatable_, as well as any other metatables inside it.

> Copies a table and overwrites any similar values. Returns _to_ table.

**Table** _lemon_.table.merge(**Table** a, **Table** b, Variant<**Boolean, nil**> overwrite)
* _a_ - Table to receive new values.
* _b_ - Table to give new values.
* _overwrite_ - If _true_, overwrites existing similar values.

> Merges two tables. Can combine functions and tables. Returns table _a_.

**Vector2** _lemon_.line.closest(**Vector2** a, **Vector2** b, **Vector2** c)
* _a_ - Start point of the line.
* _b_ - End point of the line.
* _c_ - Assessed point.

> Returns the closest point along the line to point _c_.

Variant<**Vector2, nil**> _lemon_.line.lineIntersect(**Vector2** a, **Vector2** b, **Vector2** c, **Vector2** d)
* _a_ - Start point of line A.
* _b_ - End point of line A.
* _c_ - Start point of line B.
* _d_ - End point of line B.

> Returns the intersection point between the two lines, otherwise returns nil.

Variant<**Vector2, nil**> _lemon_.line.circleIntersect(**Vector2** a, **Vector2** b, **Vector2** c, **Number** r)
* _a_ - Start point of the line.
* _b_ - End point of the line.
* _c_ - Center of the circle.
* _r_ - Radius of the circle.

> Returns the intersection point between the line and the circle, otherwise returns nil.

Variant<**Vector2, nil**> _lemon_.line.rectIntersect(**Vector2** a, **Vector2** b, **Rect** rect)
* _a_ - Start point of the line.
* _b_ - End point of the line.
* _rect_ - The rectangle.

> Returns the intersection point between the line and the rectangle, otherwise returns nil.

## Examples
> None