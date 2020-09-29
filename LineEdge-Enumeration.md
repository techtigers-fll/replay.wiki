# LineEdge Enumeration
[Link to line_edge.py](https://github.com/techtigers-fll/replay/edit/master/techtigers/line_edge.py)

## Description

The `LineEdge` Enumeration is an enumeration that allows us to select which edge of a line to follow.

## How it is made

When you import the `LineEdge` enumeration, you can access the values of the enumerations by using lines like `LineEdge.RIGHT`. This holds a value of 0, for left, and 1, for right. There are 2 possible values to be used, `LineEdge.LEFT` and `LineEdge.RIGHT`.

## Where it is used

In our code, it is imported into the `Robot` class(robot.py) and used in the follow_line function. There, based on the value of 0 or 1, the robot uses the specified logic for that case, following that specific edge.

