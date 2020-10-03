# Color Enumeration
[Link to colors.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/colors.py)
## Description

Our Color Enumeration allows us to select a color to stop on, from a selection of 3 colors; Black, White, and Green.

## How it Works

By importing the `Color` enumeration, you can use enumerations like `Color.WHITE` to access the values inside that enumeration. For our enumerations, that value is a tuple containing the min and max values of the reflected light values wanted. For example, the value inside `Color.WHITE` is `(90,101)`, signifying that if the reflected light value is between 90 and 100 (This tuple is used as a range value in the function that is using it, so the last value ends 1 less than the last number), the program should stop, because the color sensor senses white. This method can be used for `Color.BLACK` and `Color.GREEN` as well.

## Where it is used

In our code, it is imported into the `Robot` class(robot.py) and used in the function `stop_on_color`. By passing the function a speed, which sensor to sense with, and a Color enumeration, the robot will stop on the specific color with the specific sensor.
