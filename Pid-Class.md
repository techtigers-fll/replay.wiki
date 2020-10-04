# Pid Class
[Link to pid.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/pid.py)
## Description

Our Pid class takes `kp` `ki` and `kd` inputs and returns the steering.

## How it Works

The pid Class has 2 functions, and the `__init__`.

### \_\_init__

The `__init__` function has 5 class propeties. The first 3 are the kp, ki and kd. They affect how much your robot corrects for the error. The other 2 are total_error and last_error.

### Kp



### log_run_pid

The `log_run_pid` function is run at the end of every loop of the function. It will count 100 loops, and then add some loop data to the data array and reset the counter.

### stop_pid

The `stop_pid` function is run at the end of the function, after the loops. It will add a message to the data array signaling the end of the data.

### write

The `write` function runs during a time after the function finishes, likely in the Spike app. It converts the data array into csv and writes it to an external file.

## Where it is Used

Currently, the Logger Class is used nowhere in our code, because it took up too much memory. It curretly could only work for the `robot.drive` method(Robot Class), and even that needed some work. This Class is currently unfinished.
