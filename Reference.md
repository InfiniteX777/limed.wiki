These classes can only be instantiated by a service class or an ascending/ancestral class (any classes that it inherits, excluding the root class). They can only be instantiated by having a service class or an ancestral class to reference and instantiate it for you. Reference classes that were instantiated from an ancestral class will inherit their ancestor's custom properties.

> Security Level: 4

> Can be Instantiated: `ServiceClass:new(name)` or `AncestralClass:new(name)`

> Can be Referenced: Only by _Service Classes_ and _Ancestral Classes_

## Available Classes
[FontAsset](https://github.com/InfiniteX777/limed/wiki/FontAsset)

[Image](https://github.com/InfiniteX777/limed/wiki/Image) > [Quad](https://github.com/InfiniteX777/limed/wiki/Quad) > [Sprite](https://github.com/InfiniteX777/limed/wiki/Sprite)