An animated rigid body.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: Yes

> Draw: Yes

## Properties
**Sprite** sprite - Image representation.

**Vector2** hitbox - The size of the entity. The width expands at the center of its position, while the height expands upwards from its position.

**Vector2** position - The position of the entity in 2D space.

**Vector2** velocity - The current momentum of the entity. Measurement is in pixels.

## Functions

Variant<**Tile, nil**> _Entity_:isGrounded(**Map** map)
* _map_ - The map being simulated.

> Checks if the entity is standing on a tile. Returns the _Tile_, otherwise nil.

**nil** _Entity_:push(**Vector2** force)
* _force_ - Added force per second measured in pixels.

> Pushes the entity towards the given _force_.

## Events
> None

## Examples
> None