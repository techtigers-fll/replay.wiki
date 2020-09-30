# LineSensor Enumeration
[Link to line_sensor.py](https://github.com/techtigers-fll/replay/edit/master/techtigers/line_sensor.py)

## Description

The `LineSensor` Enumeration is an enumeration that allows us to select which sensor to use in any situation.

## How it is made

When you import the `LineSensor` enumeration, you can access the values of the enumerations by using lines like `LineSensor.RIGHT`. This holds a value of 0, for left, and 1, for right. There are 2 possible values to be used, `LineSensor.LEFT` and `LineSensor.RIGHT`.

## Where it is used

In our code, it is imported into the `Robot` class(robot.py) and used in the follow_line and stop_on_color functions. There, based on the value of 0 or 1, the functions both use the logic to see which sensor to use.
