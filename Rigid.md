A physical object for _Map_ objects.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: Yes

> Draw: Yes

## Properties
**love.World** world = nil - The world.

**love.Body** body = nil - The body.

**love.Shape** shape = nil - The shape.

**love.Fixture** fixture = nil - The fixture.

**Image** image = nil - The image.

**Vector2** imageOffset = Vector2:new(0,0) - The offset of the image from the top-left corner.

**Vector2** imageScale = Vector2:new(1,1) - The scale of the image.

**Boolean** drawpoints = false - If the map should draw the bounding box, shape and offset from the origin.

**Boolean** platform = false - If the object should act like a platform (Only the top-side is collidable).

## Functions

**nil** _Rigid_:bake(**love.World** world, **love.Body** body, **love.Shape** shape, **love.Fixture** fixture, **Image** image)
* _world_ - The world.
* _body_ - The body.
* _shape_ - The shape.
* _fixture_ - The fixture.
* _image_ - The image.

> Registers the following components into this object.

**Number**, **Number**, **Number**, **Number** _Entity_:box()

> Returns the top-left corner (x, y) and the size (w, h) of the bounding box.

**nil** _Rigid_:destroy()

> Removes the object from its world.

## Events

_Rigid_.postUpdate(**Number** dt)
* _dt_ - Elapsed time.

> Fires after every `:update()`.

_Rigid_.beginContact(**Rigid** hit, **love.Contact** col)
* _hit_ - The object that collided.
* _col_ - The collision.

> Fires when this object collides with another object.

_Rigid_.endContact(**Rigid** hit, **love.Contact** col)
* _hit_ - The object that collided.
* _col_ - The collision.

> Fires when this object has stopped colliding with another object.

_Rigid_.preSolve(**Rigid** hit, **love.Contact** col)
* _hit_ - The object that collided.
* _col_ - The collision.

> Fires before the collision is solved.

_Rigid_.postSolve(**Rigid** hit, **love.Contact** col, **Number** normalImpulse, **Number** tangentImpulse)
* _hit_ - The object that collided.
* _col_ - The collision.
* _normalImpulse_ - Impulse applied along the normal vector.
* _tangentImpulse_ - Impulse applied along the tangent.

> Fires after the collision is solved.

## Examples
> None