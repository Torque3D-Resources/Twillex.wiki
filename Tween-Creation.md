# Tween Creation

After you have [set up](https://github.com/Torque3D-Resources/Twillex/wiki/Setup) a Twillex "engine" you can make _Tweens_. In our examples, we'll assume you created a _Twillex_ engine named _myTweenEngine_.

You create _Tweens_ by calling one of several functions on your _Twillex_ engine, such as `to()`. All the creation functions (known as "factories") have the same parameters which are equivalent to the following definition for to().

`myTweenEngine.to(%duration, %target, %fields, %controls, %completionEval);`

Here `%duration` is the time from beginning to ending of the animation and `%target` is the object to affect. `%fields` is a list of object fields to tween such as color, or position or your own variables. And `%controls` are [controlling parameters](https://github.com/Torque3D-Resources/Twillex/wiki/Tween-Control-Parameters) used to express how to tween, such as repeating or easing in/out. Both `%fields` and `%controls` are typed in [Twillex Combined Argument Format](https://github.com/Torque3D-Resources/Twillex/wiki/Twillex-Combined-Argument-Format).

While there is a control param that will run a callback when the _Tween_ ends, `%completionEval` may be used to hold a string that will be evaluated when the _Tween_ ends. If you need complete control of an evaluation statement (at a slower run speed) then you can use the `%completionEval` parameter.

One last exception! While you will probably be tweening objects, if you desire to tween a global variable, you can replace the %target parameter with the string "globals". This will cause _Twillex_ to read the `%fields` as global variables, such as `$myGlobal` and even `$myPackage::someGlobal`.

## To()

`%t = myTweenEngine.to(1000, %banner, "position:100 0, rotation:-45, r:0.2");`
`%t.play();`

Here we built a _Tween_ (which will be controlled by _myTweenEngine_). It will run for 1 second (1000 milliseconds), and it will affect the `%banner` object. We see that it will vary the banner fields position, rotation, and the red component of the blendColor. We also see the position is a 2-element vector holding an x and y parameter. The Tween sits dormant until you command it to play, which we did.

## ToOnce()

Here is an example of a one-off Tween:

`%t = myTweenEngine.toOnce(500, %banner, "x:100, y:0, myVar:0.01", "yoyo:true");`

Since we wanted a one-time Tween, we used `toOnce()`.

Twillex cannot be sure what your fields will be called so it accepts them all, such as "position" or "text" or, in this case "myVar". You may get an error at run-time if the field didn't exist or wasn't a short-cut field. A short-cut field is a short name for one element of a more complicated field. For instance x represents the x component of position.

We also see a second string which holds [control parameters](https://github.com/Torque3D-Resources/Twillex/wiki/Tween-Control-Parameters) that affect the way the Tween plays out. Due to our "yoyo" param, this Tween plays to the end and then plays backwards to the beginning before it stops (all within the 500 milliseconds set for _duration_).

Note that `toOnce()` is a convenience function which calls `play()` for you and also add a parameter "_delete:true_" so that the Tween deletes itself on completion. You could have used `to()` instead, but then you would have had to have added the "delete:true" control argument yourself and also called `play()`.

## From()

Sometimes an object is already in its _end_ state -- the state you wanted to tween `to()`. For instance, perhaps you placed an object in the editor within the camera view, and you want it to flow to this location from off camera during game play. In this case, it is convenient to use `from()`. You use the same field values as you'd use for a `to()`, but now the object begins elsewhere and ends in the current state when the _Tween_ was created.

`%t = myTweenEngine.from(1000, %banner, "position:100 0, rotation:-45, r:0.2");`
`%t.play();`

Note that the position and other fields are identically set as they were in our `to()` example. This means that this _Tween_ will start the `%banner` where it would have ended with `to()` and it will move (relatively backwards) until it reaches the state of creation.

## FromOnce()

Finally, `fromOnce()` is a convenience function which does a `from()` creation but automatically starts play and then automatically deletes the Tween when complete. This is a sister function to `toOnce()` from above.