## Movement
Move turtle (or whatever idc): **Arrow keys** (up, left, down, right)

## Colors
White (also can be eraser): **E**

Black: **T**

Custom color (enter a hex code) (which runs `color()`): **R**

## Filling
Begin fill: **W**

End fill: **S**

You may be wondering — how does that work?
Here's how to work it out:

1. Press **W** to start the fill. (Or, run `begin_fill()`.)
2. Draw out your shape using any method.
3. Make sure that both ends of the shape you drew in step 2 connect!
4. Press **S** to end the fill. Now the shape will be filled. (Which runs `end_fill()`.)

## Misc
Clear canvas (`clear()`): **C**

Reset (`reset()`): **A**

What's the difference between clear and reset? Clear will only erase everything on the canvas and not move you or anything; reset will clear the canvas and also move you back to the center. Reset doesn't like clear your entire data, it "resets" the canvas. The main use for resetting would be if you mashed every arrow key together and made something like this:

![image](https://user-images.githubusercontent.com/110493699/236107401-f4b1f312-3524-4bb7-822e-18919599eb4a.png)


Write text (on screen, uses `write()`): **X**

**Note:** May bug out, don't abuse it. By that I mean don't enter 356789216598721365891263895612387562139856213987561923856129836598712365 as the font size, or "jweiofjewqweyrvbioyybyuyugioey5giouy345gi3y4g53y4g5y" as the font. You get the idea here.