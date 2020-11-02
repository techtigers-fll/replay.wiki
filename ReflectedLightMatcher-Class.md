# ReflectedLightMatcher Class
[Link to reflected_light_matcher.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/reflected_light_matcher.py)
## Description

Our `ReflectedLightMatcher` class is a hidden class used only in the `Color` enumeration. It is used to return a True or False to use in the `stop_on_color` function.

## How it Works

The `ColorMatcher` Class has 2 functions, including the `__init__`.

### \_\_init__

The `__init__` function has 2 class properties. The `self._min_value` and `self._max_value` properties are equal to the `min_value` and `max_value` inputs to the class.

### is_match

This function essentially checks if the reflected light value on the robot is between the `self._min_value` and `self._max_value` and returns True or False. 

## Where it is Used

The ReflectedLightMatcher class is used in the `Robot class`(`robot.py`), in the stop_on_color function. It takes the return from the `is_match` function, and uses it to determine 
if it is on the color.
