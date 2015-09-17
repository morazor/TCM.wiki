# Animating skeletons without necromancy

Some people liked the animations of this game. So it may be nice to write a bit about it.
The animation used is the so-called "skeletal animation", which is the way 3D models are animated. The web is full of documentation about this subject.

The aim of this guide is to explain how my implementation works and how to use it. It's on MIT license, so you are free to use it in your game if you like. Also, I want this guide to be simple and down-to-earth.

### Basic concepts

This kind of animation is called "skeletal" because it works on a skeleton. The skeleton is just a tree structure made on bones. The bones are just images that can be rotated around. Basically it's like an implementation of how this thing works:

<img alt="Wooden mannequin" width="300" src="https://upload.wikimedia.org/wikipedia/commons/f/f5/Gliederpuppe.png"/>

### Should I use skeletal animation?

Maybe. Comparing it to a spritesheet animation:

PROS:

* Smoother animation: you can get 60 FPS animations.
* Animations can be combined. For example: if you have a running animation and an attack animation you can easily obtain an attack-while-running animation.
* Bones rotations can be easily modified, giving you the chance to make very responsive animations. For example: you can make your character look around or attack in any direction by rotating bones according to mouse position.

CONS:

* It's kinda heavy. For each frame of animation you have to apply animations on the skeleton and draw every bone instead of just drawing a single frame of a spritesheet.
* May be too limited. With a spritesheet you can draw everything you want, with skeletal animation you are just rotating stuff around.

### Files implementing this stuff

[utils.js](https://github.com/morazor/TCM/blob/master/js/utils.js) has some general utility functions that we will be using.

[skeleton.js](https://github.com/morazor/TCM/blob/master/js/skeleton.js) has utility functions for handling skeletons.

## Bones

Bones are just images that can be rotated around. You can actually use an image file or you can draw something on a canvas. For this game I have used canvas drawing because of the 13kB limitation.

### Drawing

I have made a simple but powerful function handling all the path drawing stuff:
 
    funciton _13Path(ctx, pathObj)

The ctx parameter is the canvas context you want to draw to. The pathObj is an object describing the path and it must be something like this:

    { c: 'red', // fill color
    p: [ // points in the path
        [ 0, 0 ],
        [ 0, 100 ],
        [ 100, 100 ],
        [ 100, 0 ]
    ]}

This draws a simple square: the p array is just a sequence of coordinates that are used as parameters for lineTo calls on the canvas context.

But the p array supports also arcs, rectangles, bezier curves. So you can draw a red square also like this:

    { c: 'red', // color
        p: [ 'rect', 0, 0, 100, 100 ]
    ]}

You can put as a first element 'rect' to draw a rectangle instead of a simple line. Arcs and bezier curves work in a similar fashion. So: how many _13Path calls you need to draw a light bulb? Just 2 of them:

    _13Path(_ctx, { c: 'yellow', p: [
    	    [100, 300],
    	    ['arc', 150, 150, 100, PI - 0.3, 0.3],
            [200, 300]
        ]});

    _13Path(_ctx, { c: '#dddddd', p: [
    	    [100, 300],
    	    [100, 350],
    	    ['bez', 100, 400, 200, 400, 200, 350],
	        [200, 300],
        ]});

[The lightbulb example on JSFiddle](http://jsfiddle.net/morazor/6tzbf8bL/1/)