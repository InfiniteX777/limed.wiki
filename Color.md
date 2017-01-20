The RGBA color model.

## Methods
* Addition
* Subtraction
* Multiplication (Puts the properties to unit value `number/255` before multiplying)
* Division (Puts the properties to unit value `number/255` before multiplying)
* Exponentiation
* All Relational Operators

> Can directly do arithmetic operation with another _Color_ object. Arithmetic operations with numbers ignores the _alpha_ value.

## Properties
**Number** r = 0 - Red (0-255).

**Number** g = 0 - Green (0-255).

**Number** b = 0 - Blue (0-255).

**Number** a = 255 - Alpha/Opacity (0-255).

## Functions

**Color** _Color_:new(**Number** r = 0, **Number** g = 0, **Number** b = 0, **Number** a = 0)
* _r_ - Red.
* _g_ - Green.
* _b_ - Blue.
* _a_ - Alpha/Opacity.

> Creates and returns a new _Color_ object.

**Number, Number, Number, Number** _Color_:components()

> Returns all of its properties.

**Color** _Color:clone()

> Creates a copy of this object.

## Examples

```
local a = Color:new(255,0,0) -- Create a color of [255, 0, 0, 255]. alpha is 255 if not supplied.
local b = a:clone() -- Copy a's properties, but not directly pointing to 'a'.

print(a == b) -- true

a.b = 255

print(a == b) -- false

print(a:components()) -- 255, 0, 255, 255
print(b:components()) -- 255, 0, 0, 255
```