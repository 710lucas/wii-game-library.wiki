# Rectangle class

***

## Rectangle(float px, float py, float w, float h, u32 color, bool filled)

Constructor for the Rectangle class

create a rectangle with those attributes:

    Position (px, py)
    
    Width h, Height h
   
    color color

    filled true or false

```Rectangle rec(5, 5, 10, 10, 0xff0000ff, true)```

***

## Rectangle()

Constructor for the Rectangle class, it uses the default rectangle attributes

```Rectangle rec2```

No arguments

No return

***

## get_w(); and get_h();

Those functions are used to return the width and height of the rectangle, respectively

```rec.get_w();```

***

## set_w(float w); and set_h(float h);

Those functions are used to set the width and height values of a rectangle

```rec.set_w(10);```

Arguments: float number

No return

***

## set_filled(bool fill);

This function changes if the rectangle is filled or not

```rec.filled(false);```

Arguments: boolean (true or false)

No return

***

# move(x, y)

This function moves the rectangle in the x and y axis

keep in mind that positive numbers in the Y axis means the rectangle will go up

```rec.move(10, 20) //moves 10 to the right and 20 up```

arguments: x and y

no return


***

# render();

This function draws the rectangle to the screen

```rec.render();```

No arguments

No return

***

# clicked(Game game);

This function checks if the rectangle has been clicked

It uses the class Game as an argument to use the wiimote to check the position and if the A button has been pressed inside the rectangle

``` c++
Game game(); //game class used to check if the rectangle has been clicked
rec.clicked(game):

```

Arguments: Game class

Return: boolean (true or false)

***

# is_colliding(Rectangle rec2);

This function checks the collision between two rectangles (rec and rec2)

```rec.is_colliding(rec2);```

Arguments: Rectangle class

Return: boolean (true or false)

***

# side_collision(Rectangle rec2);

This function checks if two rectangles are having a side collision

```rec.side_collision(rec2)```

Arguments: Rectangle class

Return: boolean (true or false)

***

# Variables

- width
    - Default value: 10

- height
    - Default value: 10

- position
    - x -> default value: 0
    - y -> default value: 0

- color
    - Default value: 0x000000ff

- filled
    - Default value: true