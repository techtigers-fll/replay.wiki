# Pid Class
[Link to pid.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/pid.py)
## Description

Our Pid class takes `kp` `ki` and `kd` inputs and returns the steering.

## How it Works

The pid Class has 2 functions, and the `__init__`.

### \_\_init__

The `__init__` function has 5 class propeties. The first is an initialization of the `Timer class`(`timer.py`) as `self.clock`. The next 3 are the kp, ki and kd. They affect 
how much your robot corrects for the error. The other 2 are total_error and last_error, which are used to keep track of the total and the previous error of the pid loop.

There are also some temporary code which was built in for the unfinished `Logger Class`. This doesn't affect the actual pid, so it won't be included here. The same goes
true for the next 2 functions.

### reset

The reset function runs at the start of the function, before the loops. It resets the timer and sets last_error and total_error to 0. 

### compute_steering

The `stop_pid` function is run at the end of the function, after the loops. It will add a message to the data array signaling the end of the data.

## Where it is Used

Currently, the Logger Class is used nowhere in our code, because it took up too much memory. It curretly could only work for the `robot.drive` method(Robot Class), and even that needed some work. This Class is currently unfinished.
