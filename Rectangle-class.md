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

```Rectangle rec2()```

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