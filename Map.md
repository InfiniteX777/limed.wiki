A map sheet that can contain _Tile_, _Entity_ and _Projectile<sup>?</sup>_ objects.

> Inheritance: [Instance](https://github.com/InfiniteX777/limed/wiki/Instance)

> Update: Yes

> Draw: Yes

## Properties
**Integer** x = 32 - Total number of columns for tiles.

**Integer** y = 32 - Total number of rows for tiles.

**Number** size = 32 - Size of the tile.

**Table** background - Bottom-most image.
* **Image** image - Source.
* **Integer** parallax - distance from the screen.

**Table** mask - Top-most image.
* **Image** image - Source.
* **Integer** parallax - distance from the screen.

## Functions

Variant<**Tile, nil**> _Map_:getTile(**Integer** x, **Integer** y)
* _x_ - Coordinate x.
* _y_ - Coordinate y.

> Returns the _Tile_ in that coordinate, otherwise nil.

**nil** _Map_:addTile(**Tile** tile, **Integer** x, **Integer** y)
* _tile_ - _Tile_ object.
* _x_ - Coordinate x.
* _y_ - Coordinate y.

> Adds the _Tile_ to the coordinate. Overwrites the previous _Tile_.

**nil** _Map_:remTile(**Integer** x, **Integer** y)
* _x_ - Coordinate x.
* _y_ - Coordinate y.

> Removes the _Tile_ in the coordinate.

## Events
> None

## Examples
> None