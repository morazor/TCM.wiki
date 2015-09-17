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

![Lightbulb](http://morazor.altervista.org/js13klib/img/lightbulb.png)

### Object structure

We have an image, we have to make sure that it can rotate. Also translate may be useful. Also other things I'll explain later. The base bone object looks like this:

    {
        x: 100,
        y:  100,
        size: 100,
        rot: -0.25 * PI,
        path: [
            { c: 'red', p: [ 
            	[ 'rect', -0.2, 0, 0.4, 1 ]
            ]}
        ]
    }

Let's have a look at these properties:

* **x** and **y**: offset from the starting point.
* **size**: the length of the bone. The paths in the path object will be scaled to this size.
* **rot**: the rotation of the bone.
* **path**: an array of path objects. The paths will be scaled to the size property, so [0, 0] is the starting point of the bone and [0, 1] is the ending point of the bone. It may look messy, but it's actually useful because you can change the size of a bone and the path will scale accordingly.

Some of these things may look weird but they will become clear when we see how the skeleton works. I hope so at least.

## Skeleton

The skeleton is a tree structure made on bones. Each children bone starts where the parent end.

### Object structure

Let's add some properties to the bone object to handle children bones:

    {
        name: 'bone_0',
        x: 100,
        y:  100,
        size: 100,
        rot: -0.25 * PI,
        path: [
            { c: 'red', p: [ 
            	[ 'rect', -0.2, 0, 0.4, 1 ]
            ]}
        ],
        under: false,
        link: [ {
            name: 'bone_1',
            x: 0,
            y:  0,
            size: 70,
            rot: PI * 0.5,
            path: [
                { c: 'blue', p: [ 
            	    [ 'rect', -0.2, 0, 0.4, 1 ]
                ]}
            ]
        } ]
    };

* **name**: the name of the bone. It will be useful to get a bone by its name and not by following the path in the tree.
* **under**: if it's true the bone will be drawn behind the parent.
* **link**: the list of the children of this bone.

That's it. Let's see it actually drawn on a canvas.

### Drawing a skeleton

It's a recursive function that must translate and rotate according to the bone object, draw the image and recurse on child nodes. Nothing exceptional and it's also easier with the functions we have in the skeleton.js file.

First of all anyway we need to do some initialization on the skeleton using this function:

    _13SkelInit(_skeleton);

This function will do 2 things:

* Paths get drawn on a canvas, which is stored in the **texture** property.
* A **bones** property is created in the root bone of the skeleton. It's an object where you can find the bones by their name, for example: _skeleton.bones.bone_0 will be an array with all the bones named "bone_0"

After init we can draw the skeleton on the canvas with this function:

    _13SkelDraw(_ctx, _skeleton);

As you can see there's a red bigger rectangle at a 45° degrees angle and a smaller blue rectangle starting at the end of it and at a 90° angle with the red one.

[The two rectangles example on JSFiddle](http://jsfiddle.net/morazor/m1dn1s3t/)

![Two rectangles](http://morazor.altervista.org/js13klib/img/tworect.png)
