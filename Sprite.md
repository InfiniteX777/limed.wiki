An animated image. When instantiated through `Image:sprite()`, _endFrame_ is automatically set to _fx_.

> Inheritance: [Quad](https://github.com/InfiniteX777/limed/wiki/Quad)

> Update: Yes

> Draw: Yes

## Properties
**Number** delay = 1/12 - Seconds before each frames.

**Number** timer = 0 _[read-only]_ - Time before each frames. Once this reaches the same value as _delay_, the next frame will be shown.

**Number** speed = 1 - Speed factor of the timer.

**Integer** startFrame = 0 - Starting horizontal frame.

**Integer** endFrame = 0 - Ending horizontal frame.

**Integer** direction = 1 _[read-only]_ - The direction of the animation.
* 1 = right
* -1 = left

**Boolean** loop = true - If the animation is endless.

**Boolean** playing = false - If the animation is currently playing.

**Boolean** bounce = false - If the animation should change directions after reaching the left-most or right-most frame.

## Functions
**nil** _Sprite_:play()
> Starts the animation.

**nil** _Sprite_:pause()
> Stops the animation.

**nil** _Sprite_:stop()
> Stops the animation and resets the current frame to _startFrame_.

**nil** _Sprite_:seek(Variant<**Integer, nil**> x, Variant<**Integer, nil**> y)
* _x_ - Position x. Does not change if nil.
* _y_ - Position y. Does not change if nil.

> Moves the current frame to the desired position.

## Events
_Sprite_.animationStarted()
> Fires when `Sprite:play()` is called.

_Sprite_.animationEnded()
> Fires when the animation has ended, assuming that _loop_ is not true and `Sprite:pause()` and `Sprite:stop()` was not called.

_Sprite_.animationStopped()
> Fires when `Sprite:pause()` or `Sprite:stop()` was called.

## Examples
> None