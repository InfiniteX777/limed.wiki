An animated rigid body. The _hitbox_ width grows from the center, while the height grows upward.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: Yes

> Draw: Yes

## Properties
**Sprite** sprite - Image representation.

**Vector2** hitbox - The size of the entity. The width expands at the center of its position, while the height expands upwards from its position.

**Vector2** position - The position of the entity in 2D space.

**Vector2** velocity - The current momentum of the entity. Measurement is in pixels.

**Number** motion - Horizontal voluntary movement of the entity. The higher the number, the faster it goes. Speed is calculated per second. `motion/second`

**Number** gravity - How fast the entity falls.

Variant<**Map, nil**> map - The world the entity is in.

Variant<**Tile, nil**> ground - The tile the entity is standing on. nil if none, meaning the entity is in mid-air.

## Functions

**Rect** _Entity_:rect()

> Returns the _hitbox_ of the _Entity_ transformed to its _position_.

**nil** _Entity_:push(**Vector2** force)
* _force_ - Added force per second measured in pixels.

> Pushes the entity towards the given _force_.

## Events
> None

## Examples
> None