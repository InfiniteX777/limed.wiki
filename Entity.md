An animated _Rigid_ object.

> Inheritance: [Rigid](https://github.com/InfiniteX777/limed/wiki/Rigid)

> Update: Yes

> Draw: Yes

## Properties
**Number** motion - The horizontal movement of the entity.

**Number** slope = math.pi/2-math.pi/6 - The highest slope it can climb.

**Table** ground _[read-only]_ - A collection of _Rigid_ objects that it is standing on.

**Number** groundcount _[read-only]_ - Total number of _Rigid_ objects that it is standing on.

**String** state = "idle" - The current state of the entity.
```
"idle" - The entity is not moving at all.
"walk" - the entity is voluntarily moving.
"run" - The entity is voluntarily moving with `Entity.run = true`.
"shift" - The entity is involuntarily moving.
"jump" - The entity is moving upwards.
"fall" - The entity is moving downwards.
```

**Boolean** run = false - If the entity is running.

**Number** runMultiplier = 2 - Speed multiplier when running.

**Table** animation - A list of animation for the entity. The first item of each state is the default, while the rest will have a decreasing chance of being triggered.
* **Table** idle - Idle animation.
* **Table** walk - Walk animation.
* **Table** run - Run animation.
* **Table** shift - Shift animation.
* **Table** jump - Jump animation.
* **Table** fall - Fall animation.

## Functions

**Boolean** _Entity_:isGrounded()

> Returns true if the _Entity.groundcount_ is more than 0, otherwise false.

**nil** _Entity_:act(**String** state)
* _state_ - The next state it will try to act.

> Tries to change its state if its not in that state yet.

**nil** _Entity_:animate()

> Sets the right state for the entity.

## Events
> None

## Examples
> None