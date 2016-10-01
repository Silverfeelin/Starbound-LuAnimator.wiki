This guide will help you get started using the LuAnimator application and tech. For a full guide with examples, go to [[Full Guide]] instead.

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