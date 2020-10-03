# Logger Class
[Link to logger.py](https://github.com/techtigers-fll/replay/blob/master/techtigers/logger.py)
## Description

Our `Logger Class` allows us to take the data from a function and write it to a file in csv format.

## How it Works

The Logger Class has 4 functions, and the `__init__`.

### \_\_init__

The `__init__` function has 2 class propeties. The `self._counter` variable property counts the amount of times the function's loop runs, and the `self._data` array property contains all the data from the function.

### log_start_pid

The `log_start_pid` function is run at the start of a function. The counter is reset, and the starting parameters are put into the data array.

### log_run_pid

The `log_run_pid` function is run at the end of every loop of the function. It will count 100 loops, and then add some loop data to the data array and reset the counter.

### stop_pid

The `stop_pid` function is run at the end of the function, after the loops. It will add a message to the data array signaling the end of the data.

### write

The `write` function runs during a time after the function finishes, likely in the Spike app. It converts the data array into csv and writes it to an external file.

## Where it is Used

Currently, the Logger Class is used nowhere in our code, because it took up too much memory. It curretly could only work for the `robot.drive` method(Robot Class), and even that needed some work. This Class is currently unfinished.
