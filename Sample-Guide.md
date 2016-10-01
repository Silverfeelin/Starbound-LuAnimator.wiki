This guide will help you set up animations, by using sample images and going through all steps.

## Contents

1. [Installation](#step-1-installation)
2. [Cropping an asset](#step-2-cropping-an-asset)
3. [Setting up the animation states](#step-3-setting-up-the-animation-states)
4. [Creating the code](#step-4-creating-the-code)
5. [Applying the code](#step-5-applying-the-code)
6. [Creating the canvas item](#step-6-creating-the-canvas-item)
7. [Animate](#step-7-animate)

## Step 1: Installation

If you haven't already, install everything needed.

Go to [[Installation]], follow the steps, then return when that's done.

## Step 2: Cropping an asset
Let's make an animation for the red weasel! The red weasel was one of the first (if not the first) animations I set up. The frames can be found in `/assets/monsters/pets/weasel/parts/red.png`.

Since all frames are in the same image, you'll have to cut the image into individual frames. Here's how to do that: [[Cropping Assets]].

The frames are 32x32 in size, and here's what you should end up with:  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/weaselFrames.png)

## Step 3: Setting up the animation states

For each animation state, let's find the appropriate frames and drag them in:  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/dragFrames.png)

The frames are not listed in the right order, so let's fix that! Since we used the built-in crop function and frames are stored left to right in the asset, you can simply click on `Order`. If this is not the case, you can select each frame and use the arrow keys to shuffle them around in the list.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/orderFrames.png)

You can also change the interval for each animation state. The playback speed can be seen in the preview to the right.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/interval.png)

We don't want to loop the jump animation, so let's disable looping for this animation state. The same can be done for other animation states such as falling.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/disableLoop.png)

## Step 4: Creating the code

Once you're done with all your animations, make sure to check them all again before generating code. There's no saving built into the application so if you mess something up and close the application you'll have to repeat everything.

When generating the code, the application will ask you to save an image. You'll need this!  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/saveCanvas.png)

You are then presented with some code, which you'll need for the next step.

## Step 5: Applying the code

You'll want to put the generated code in your `/LuAnimator/scripts/luanimation.lua` file. Make sure you replace existing code in the file! Save and close the file when you're done.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/pasteCode.png)

## Step 6: Creating the canvas item

Remember that image we saved before? Let's turn that into an item. For this we'll use the Drawables Generator.

First, drag in one of the frames we started with. This will help you position the canvas later on.  
Position the frame to your liking, and note down the position values.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/positionFrame.png)

Next, select the generated canvas (it appears like a blank image). Use the position values from before.
Generate the spawn command and paste it in-game.  
![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/canvasDrawables.png)

## Step 7: Animate

With everything set up, you should be able to activate animations by pressing your key bound to animating.

If the animation does not appear in the right position, offset the canvas position in the Drawables Generator, create a new item and spawn that item. You do not need to do anything else.

![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/guide/result.png)