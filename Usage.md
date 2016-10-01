This guide will help you get started using the LuAnimator application and tech. For a full guide with examples, go to [[Sample Guide]] instead.

If you haven't installed everything yet, please go back to [[Installation]].

## Using the Application
This section assumes you have individual frame files. If you have a single image containing multiple frames, see [[Cropping Assets]].

![Overview](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/overview.png "Application Overview")

### Setting up Animations

#### For every animation state

1. Select the animation state to set up animations for this state.
 * The `sleep` state refers to the state activated when holding <kbd>S</kbd> on the ground.
1. Drag image files into the list box to add them to the selected animation state.
 * Every subsequent image added should have the same dimensions as the first frame added.
1. Reorder frames by selecting them and using the arrow keys up and down, or order them automatically by pressing `Order`.
1. Set the animation speed by adjusting the interval.
 * The given interval is in game ticks; each game tick is 1/60th of a second.
 * As a safety measure (specifically, to decrease the load on servers), the interval has to be at least 5 game ticks.
1. Set whether the animation should loop or play once. Disabling looping is recommended for animations such as jumping and falling.

![Adding Frames](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/drag.png "Adding Frames")  
*Adding frames to the selected animation state*

#### When done

1. Generate Code.
1. Select a location to save the animation canvas to.
1. Copy the generated code into the `/scripts/luanimation.lua` file of the mod.
 * Make sure you replace the existing contents of the file entirely.

![Output](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/output.png "Output")  
*Sample output*

### Setting up the Animation Canvas
When you generated your code, you were asked to save an image. To enable animations, this image must be converted to drawables and be held by your character.

#### Recommended steps
1. Run the Drawables Generator.
1. Select one of your original frames, and position it.
1. Note down the position values.
1. Select the generated 'invisible' canvas.
1. Use the noted down position values from before.
1. Generate an item (spawn command or export).
1. Spawn the item using the command in-game, or import the item file.

## Using the Tech
To be able to see your `animations, you must hold the item created before.

If you have not bound your keys yet, please go back to [[Installation]]. Unable to use the `dash` tech? See [[Using a different Tech]].

* Press the `LuAnimator Animate` key to toggle your animations on or off.
* Press the `LuAnimator Sit` key to toggle sitting on entities on or off.
 * When enabled, you will sit on the entity nearest to your cursor.
 * You can use your movement keys to adjust your position while sitting.

## Done
Now that you're done, you might want to make your character invisible so that just the animations show up. Go to [[Making your character invisible]] for just that.