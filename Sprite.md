# Sprite
These are all the methods supported by the Sprite class.

***

## Constructor
>
```lua
sprite Sprite( string filepath [, Layer layer = Background, Origin origin = TopLeft, int x = 0, int y = 0] )
or
sprite Sprite.create( ... )
```
>
###### Required Arguments
* **filepath** - relative path of the image file including any subdirectories
>
###### Optional Arguments
* **layer** - the [Layer](../wiki/Layers) on which the sprite should appear
* **origin** - the [Origin](../wiki/Origin) of the image
* **x** - x coordinate of the sprite
* **y** - y coordinate of the sprite
>
###### Returns
* **Sprite object** on which you can use the methods that follow


***

# Commands

These are the available commands used to animate sprites. The return value of these methods is the object itself so you can easily chain multiple commands together consecutively.
Most of the commands also have an additional _to_ version of the method which can be used when the starting values aren't important.

The commands do not have a _start time_ parameter; instead they use the global time value and their own _local time_ to calculate the required offsets. This is why you only need to pass the duration of the animation to the sprite.

Global time can be adjusted using the [Timing](../Timing) functions. This affects all objects in your script.
Every sprite also has the following methods for changing their local time:
```lua
Sprite:delay( int time )
Sprite:setDelayTime( int time )
```

All timing values are in **milliseconds** (or **ms** for short). More detailed information on timing can be found [here.](../wiki/Timing)

## Fade
>
Changes the alpha (opacity) of an object. Value must be between **0.0** (fully invisible) and **1.0** (fully visible).
>
```lua
Sprite:fade( float startalpha, float endalpha [, int duration = 0, Easing easing = Linear] )
Sprite:fadeTo( float endalpha [, int duration = 0, Easing easing = Linear] )
```
Additionally, you can use the following methods to instantly show or hide the object
```lua
Sprite:show()
Sprite:hide()
```
>
###### Required Arguments
* **startalpha** - alpha value at start
* **endalpha** - alpha value at end
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../wiki/Easing) function to use


## Move
>
Move an object across the screen. Coordinates must be integer values (whole numbers). **0, 0** is the top left corner of the screen and **640, 480** is the bottom right corner of the screen. Movement is relative to the sprite's origin.
>
```lua
Sprite:move( int sx, int sy, int tx, int ty [, int duration = 0, Easing easing = Linear] )
Sprite:moveTo( int tx, int ty [, int duration = 0, Easing easing = Linear] )
```
Additionally, the following methods are available for independent movement of each axis.
```lua
Sprite:moveX( int sx, int tx [, int duration = 0, Easing easing = Linear] )
Sprite:moveToX( int tx [, int duration = 0, Easing easing = Linear] )  
```
```lua
Sprite:moveY( int sy, int ty [, int duration = 0, Easing easing = Linear] )
Sprite:moveToY( int ty [, int duration = 0, Easing easing = Linear] )
```
>
###### Required Arguments
* **sx** - starting x coordinate
* **sy** - starting y coordinate
* **tx** - target x coordinate
* **ty** - target y coordinate
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../wiki/Easing) function to use


## Scale
>
Changes the size of an object as it appears on the screen. Scale value is a floating point number (decimal) and it defaults to **1.0**. Scaling an object to **2.0** will make it appear twice as large, likewise setting the scale to **0.5** will make it appear half it's original size. Using negative values as scale will flip the image around. Scaling is affected by the sprite's origin.
>
```lua
Sprite:scale( float startscale, float endscale [, int duration = 0, Easing easing = Linear] )
Sprite:scaleTo( float endscale [, int duration = 0, Easing easing = Linear] )
```
Additionally, the Vector Scale commands allow for independent scaling of each axis.
```lua
Sprite:vecScale( float startscale_x, float startscale_y, float endscale_x, float endscale_y [, int duration = 0, Easing easing = Linear] )
Sprite:vecScaleTo( float endscale_x, float endscale_y [, int duration = 0, Easing easing = Linear] )  
```
>
###### Required Arguments
* **startscale** - scale value at start
* **endscale** - scale value at end
* **startscale_x** - x-axis scale at start
* **startscale_y** - y-axis scale at start
* **endscale_x** - x-axis scale at end
* **endscale_y** - y-axis scale at end
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../wiki/Easing) function to use


## Rotate
>
Rotate an object. Rotation value must be a floating point number (decimal) in **radians**; it defaults to **0.0**. Exceeding 2*pi radians either way will continue rotating as many times as you'd like.
>
```lua
Sprite:rotate( float fromradians, float toradians [, int duration = 0, Easing easing = Linear] )
Sprite:rotateTo( float toradians [, int duration = 0, Easing easing = Linear] )
```
>
###### Required Arguments
* **fromradians** - rotation value at start in radians
* **toradians** - rotation value at end in radians
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../wiki/Easing) function to use


## Color
>
Changes the virtual light source color of the object. This method requires a color triple, written in decimal. The first value is red (R), the second green (G), and the third blue (B). Each can vary from ***0*** to ***255***.
>
For example, **(0,0,0)** indicates black, **(255,255,255)** indicates white (original image). Transparency is not affected.
>
```lua
Sprite:color( int sRed, int sGreen, int sBlue, int tRed, int tGreen, int tBlue [, int duration = 0, Easing easing = Linear] )
Sprite:colorTo( int tRed, int tGreen, int tBlue [, int duration = 0, Easing easing = Linear] )
```
>
###### Required Arguments
* **sRed, sGreen, sBlue** - color at start
* **tRed, tGreen, tBlue** - color at end
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../wiki/Easing) function to use

***

# Toggles

These are special commands which have no explicit duration; therefore they do not have any transition animations. They are active from when you enable them until you disable them again or until all other commands have finished running.

## Horizontal flip
>
This toggle will flip the object horizontally (NOT the same as rotating the object 180 degrees, i.e., pi radians).
>
```lua
Sprite:setHorizontalFlip( bool flipped )
```
>
* **flipped** - a boolean value indicating whether the image should be flipped (_true_ for flipped, _false_ for normal)

## Vertical flip
>
This toggle will flip the object vertically.
>
```lua
Sprite:setVerticalFlip( bool flipped )
```
>
* **flipped** - a boolean value indicating whether the image should be flipped (_true_ for flipped, _false_ for normal)

## Blend mode
>
This toggle changes the way images are rendered onto the screen.
Currently only two blend modes are supported therefore this is a toggle instead of a regular command.
>
```lua
Sprite:setBlendMode( BlendMode mode )
```
>
* **mode** - a BlendMode to use. Value can be one of the following:
 * **Blend** - the default. Image uses alpha blending.
 * **Additive** - image uses additive color blending.

***

# Loops

It's very common to have some actions in Storyboarding repeat themselves a fixed number of times. For instance, you may want to have an object to fade in and out constantly during a certain playtime. While LSGE's scripting language already has support for loops, it would be extremely inefficient to use them to add a lot of commands to an object as it would result in huge storyboard filesizes, especially when using many objects. In this case, it would be best to use a **loop** (called a **loop region** in LSGE).

Loops are created by starting a new loop region. All commands inside that loop region will be repeated a desired number of times. Note that a loop region only affects the sprite it was started on; issuing commands on other sprites is completely independent of this loop region. Loop regions cannot be nested inside themselves or events.

While in a loop region, the sprite switches to a new timeline called the _region time_. This works like sprite's _local time_. You can move through the timeline by using the ```Sprite:delay()``` and ```Sprite:setDelayTime()``` methods and all commands issued will take region time into account when calculating offsets. When you end a loop region, the object's timeline will switch back to local time.

> To begin a loop region, use the following method:
```lua
Sprite:beginLoopRegion( int repetitions )
```
>
* **repetitions** - an integer value (whole number) indicating how many times the commands inside the loop should repeat
>
You may issue as many commands as you want after starting a loop region. All commands issued on this sprite will now be repeated automatically.
>
To end a loop region, use the following method:
```lua
Sprite:endLoopRegion()
```
>


***

# Events

In addition to the "implicit" player feedback via the separate Pass/Fail layers, you can use one of several triggers to cause a series of events to happen whenever a condition is fulfilled within a certain time period. In LSGE these are called **Events**.

Similarly to loops, events are created by starting a new event region. All commands inside the event region will be executed when the event's trigger condition is met. Events cannot be nested inside themselves or loop regions.

Events also use a timeline called the _region time_. You can move through the timeline by using the ```Sprite:delay()``` and ```Sprite:setDelayTime()``` methods and all commands issued will take region time into account when calculating offsets. When you end an event region, the object's timeline will switch back to local time.

Unlike other commands, events require you to explicitly specify a time period during which they can be activated.

> To begin an event region, use the following method:
```lua
Sprite:beginEventRegion( string event, int starttime, int endtime )
```
>
* **event** - a string which describes the trigger condition for this event. This string must be in the format _"HitSound[SampleSet][AdditionsSampleSet][Addition][CustomSampleSet]"_. For more information on trigger conditions visit the following URL: https://osu.ppy.sh/wiki/Storyboard_Triggers#Trigger_.28T.29_Command
* **starttime** - start of the time period during which the event is active
* **endtime** - end of the time period during which the event is active
>
You may issue as many commands as you want after starting an event region. All commands issued on this sprite will be executed when the trigger condition is met.
>
To end an event region, use the following method:
```lua
Sprite:endEventRegion()
```

***

# Utility methods

These methods are here should you ever need to use them. Practical use cases may be limited.

>
```lua
Sprite:clone()
-- returns an exact copy of the sprite, including all commands issued so far.
```
```lua
Sprite:destroy()
-- removes this sprite from the storyboard. The sprite will not appear in the final generated code.
```
```lua
Sprite:setFilepath(filepath)
-- changes the image used by the sprite.
```
```lua
Sprite:setLayer(layer)
-- changes the layer of the sprite
```
```lua
Sprite:setOrigin(origin)
-- changes the origin of the sprite
```
```lua
Sprite:clearCommands()
-- removes all commands issued to this sprite up until this point
```

***

# Accessors

These methods can be useful if want to retrieve a certain value from a sprite, like position or rotation.
>
```lua
int Sprite:getDelayTime()
int Sprite:getX()
int Sprite:getY()
float Sprite:getAlpha()
float Sprite:getScale()
table { x, y } Sprite:getVectorScale()
float Sprite:getRotation()
bool Sprite:isFlippedHorizontally()
bool Sprite:isFlippedVertically()
BlendMode Sprite:getBlendMode()
table { r, g, b } Sprite:getColor()
string Sprite:getFilepath()
Layer Sprite:getLayer()
Origin Sprite:getOrigin()
```