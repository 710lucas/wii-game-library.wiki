# Game class

***

## Game();

This function creates the game class

Example:

```Game g();```

It doesn't need an argument and it doesn't return nothing


***

## init();

This function initializes the things needed by GRRLIB and other wii libraries

```g.init();```

it doesn't need an argument and it doesn't return nothing

***

## update_wiimote();

This function updates some data about the wiimote each frame, like it's position, buttons pressed, etc...

Usually used inside the game loop

```g.update_wiimote()```

No argument
No return

***

## wiimote_pressed(button);

if the button is pressed, the function returns true

```g.wiimote_pressed(WPAD_BUTTON_UP)```

argument: ubyte or int button
return: true or false (boolean)

***

## wiimote_hold(button);

if the button is being held by the user, it returns true

```g.wiimote_hold(WPAD_BUTTON_A)```

argument: ubyte or int button
return: true or false (boolean)

***

## render();

This function renders everything that has been drawn to the screen 

````g.render();```

No argument

No return

***

## ir1

This contains information about where the wiimote is on the screen

```ir1.x //returns the x position of the wiimote```

public variable