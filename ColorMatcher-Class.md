# ColorMatcher Class
[Link to color_matcher.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/color_matcher.py)
## Description

Our `ColorMatcher` class is a hidden class used only in the `Color` enumeration. It is used to return a True or False to use in the stop_on_color function.

## How it Works

The Pid Class has 2 functions, and the `__init__`.

### \_\_init__

The `__init__` function has 5 class propeties. The first is an initialization of the `Timer class`(`timer.py`) as `self.clock`. The next 3 are the kp, ki and kd. They affect 
how much your robot corrects for the error. The other 2 are `total_error` and `last_error`, which are used to keep track of the total and the previous error of the pid loop.

There are also some temporary code which was built in for the unfinished `Logger Class`. This doesn't affect the actual pid, so it won't be included here. The same goes
true for the next 2 functions.

### reset

The reset function runs at the start of the function, before the loops. It resets the timer and sets `last_error` and `total_error` to 0. 

### compute_steering

The `compute_steering` function runs during the loops to calculate the PID. It first sets `elapsed_time` and `error_change` to the starting values. Inside a If 
`elapsed_time` condition, it sets the `error_change` condition to (error - `last_error`)/`elapsed_time`. This essentially defines `error_change` as the slope of error and `last_error`. Then, it 
sets the `total_error` to `last_error` * (`elapsed_time` / 1000000) + `total_error`. This sets `total_error` to the `last_error` + some time + `total_error`. Then the function sets
`last_error` to error, and creates the steering to error, `error_change`, and `total_error` multiplied by kp, kd, and ki respectively, and adds them together. Finally, the
function returns the negative value of the steering so that it works in our functions.

## Where it is Used

The Pid class is used in the `Robot class`(`robot.py`), in the drive, follow_line, and turn functions.
