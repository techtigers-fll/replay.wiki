# Color Enumeration
[Link to colors.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/colors.py)
## Description

Our Color Enumeration allows us to select a color to stop on, from a selection of 3 colors; Black, White, and Green.

## How it Works

By importing the `Color` enumeration, you can use enumerations like `Color.WHITE` to access the values inside that enumeration. For our enumerations, that value is an  
object of a class, either `ColorMatcher` or `ReflectedLightMatcher`. For example, the value inside `Color.WHITE` is `ColorMatcher('white')`, and the value inside 
`Color.BLACK` is `ReflectedLightMatcher(0, 35)`. You can use color or reflected light on each case depending on which one works better. For example, the **WHITE** 
enumeration uses color and the **BLACK** and **GREEN** enumerations use reflected light. The logistics of the class's use in the `Robot` class(`robot.py`), is in the 
`ColorMatcher` and `ReflectedLightMatcher` class descriptions.

## Where it is used

In our code, it is imported into the `Robot` class(robot.py) and used in the function `stop_on_color`. By passing the function a speed, which sensor to sense with, and a 
Color enumeration, the robot will stop on the specific color with the specific sensor.
