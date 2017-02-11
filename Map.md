A map that contains the [world](https://love2d.org/wiki/World).

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: Yes

> Draw: Yes

## Properties
**love.world** world = nil - The world.

**Table** queue _[read-only]_ - Queued functions to be called after updating the _world_.

**Table** bodies _[read-only]_ - All _Rigid_ objects are stored here.

**Table** fixtureToRigid _[read-only]_ - Used to take the _Rigid_ objects with _love.fixture_ as key.

## Functions

**Rigid** _Map_:add(**Rigid** rigid)
* _rigid_ - The object being added.

> Adds the _Rigid_ object to the world. Returns _rigid_.

**love.PolygonShape** _Map_:entityShape(**Number** x, **Number** y)
* _x_ - Width.
* _y_ - Height.

> Creates a diamond-like shape, specifically used for entities.

**Rigid** _Map_:rigid(**love.Body** body, **love.Shape** shape, **love.Fixture** fixture, **Image** image)
* _body_ - The body.
* _shape_ - The shape.
* _fixture_ - The fixture.
* _image_ - The image.

> Creates a _Rigid_ object with the following components. Returns the _Rigid_ object.

**Entity** _Map_:entity(**love.Body** body, **love.Shape** shape, **love.Fixture** fixture, **Image** image)
* _body_ - The body.
* _shape_ - The shape.
* _fixture_ - The fixture.
* _image_ - The image.

> Creates an _Entity_ object with the following components. Returns the _Entity_ object.

**Rigid** _Map_:chain(**Image** image, **Boolean** static, **Number** x, **Number** y, Tuple<**Number**> points)
* _image_ - The image.
* _static_ - Whether the object is static or dynamic.
* _x_ - The center position x of the object. This is not counted as a vertex of the chain.
* _y_ - The center position y of the object. This is not counted as a vertex of the chain.
* _points_ - Set of points. This must be a multiple of 2 (x and y) and no less than than 4 (must form a line).

> Returns a _Rigid_ object with a chain-like shape. The shape is a _love.EdgeShape_ if the points is exactly 2, otherwise a _love.ChainShape_.

**Rigid** _Map_:circle(**Image** image, **Boolean** static, **Number** x, **Number** y, **Number** r)
* _image_ - The image.
* _static_ - Whether the object is static or dynamic.
* _x_ - The center position x of the object.
* _y_ - The center position y of the object.
* _r_ - The radius of the circle.

> Returns a _Rigid_ object with a circle shape.

**Rigid** _Map_:rectangle(**Image** image, **Boolean** static, **Number** a, **Number** b, **Number** c, **Number** d)
* _image_ - The image.
* _static_ - Whether the object is static or dynamic.
* _a_ - The center position x of the object.
* _b_ - The center position y of the object.
* _c_ - The width of the rectangle.
* _d_ - The height of the rectangle.

> Returns a _Rigid_ object with a rectangle shape.

**nil** _Map_:postUpdate(**Function** callback)
* _callback_ - The function to be called.

> Hooks a callback function to be called after the world is done updating. You cannot update while the world is updating. This is useful for adding changes through events.

## Events
> None

## Examples
> None