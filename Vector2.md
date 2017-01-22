Vector that holds 2 coordinates in 2D space.

## Methods
* Addition
* Subtraction
* Unary
* Multiplication
* Division
* Modulo
* Exponentiation
* All Relational Operators

> Can directly do arithmetic operations with another _Vector2_ object.

## Properties
**Number** x = 0 - Coordinate x.

**Number** y = 0 - Coordinate y.

**Number** mag _[read-only]_ = 0 - Magnitude. Total length of the vector.

**Vector2** unit _[read-only]_ = _Vector2_:new(_x_, _y_) - Unit vector.

**Vector2** perpendicular _[read-only]_ - The perpendicular vector of this vector.

## Functions

**Vector2** _Vector2_:new(**Number** x = 0, **Number** y = 0)
* _x_ - Coordinate x.
* _y_ - Coordinate y.

> Creates and returns a new _Vector2_ object.

**Number** _Vector2_:dot(**Vector2** b)
* _b_ - Scalar vector.

> Dot product.

**Number** _Vector2_:cross(**Vector2** b)
* _b_ - Other _Vector2_.

> Cross product for 2D (Returns the z vector in 3D vector cross product).

**Vector2** _Vector2_:lerp(**Vector2** b, **Number** delta)
* _b_ - End point.
* _delta_ - Interpolation progress (0 to 1).

> Performs a linear interpolation between two _Vector2s_.

**Rect** _Vector2_:rect(**Vector2** b)
* _b_ - Other _Vector2_.

> Instantiates a _Rect_ object with the given 2 points.

**Vector2** _Vector2_:rotateToVectorSpace(**Vector2** b, **Number** rad)
* _b_ - The center to rotate to.
* _rad_ - Angle in radian.

> Rotates the _Vector2_ around _b_ with the given _rad_.

**Number, Number** _Vector2_:components()

> Returns all of its properties.

**Vector2** _Vector2_:clone()

> Creates a copy of this object.

**String** _Vector2_:type()

> Returns the name of the API.

## Examples

```
local a = Vector2:new(5,5) -- Create a Vector2 with [5, 10] coordinates.
local b = a:clone() -- Copy a's properties, but not directly pointing to 'a'.

print(a == b) -- true
print(a.mag) -- 7.0710678118654752440084436210485
print(b.unit) -- 0.70710678118654752440084436210485, 0.70710678118654752440084436210485

a.x = 10

print(a == b) -- false

print(a:components()) -- 10, 5
print(b:components()) -- 5, 5
```