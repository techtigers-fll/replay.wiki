[Link to color_matcher.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/color_matcher.py)
# ColorMatcher Class
## Description

Our `ColorMatcher` class is a hidden class used only in the `Color` enumeration. It is used to return a True or False to use in the `stop_on_color` function.

## How it Works

The `ColorMatcher` Class has 2 functions, including the `__init__`.

### \_\_init__

The `__init__` function has 1 class property. The `self._color_value` property is equal to the `color_value` input to the class.

### is_match

This function essentially checks if the `self._color_value` is the same as the color value on the robot, and returns True or False. 

## Where it is Used

The ColorMatcher class is used in the `Robot class`(`robot.py`), in the stop_on_color function. It takes the return from the `is_match` function, and uses it to determine 
if it is on the color.
