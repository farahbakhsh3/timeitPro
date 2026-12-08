# timeitPro

**timeitPro** is an advanced Python function profiler with JSON logging and a Flask dashboard.

## Features

- Decorator `@timeit(runs=N, show_console=True)` to profile functions.
- Measures:
    - Execution time
    - CPU usage (%)
    - Memory usage (bytes)
    - Peak memory (bytes)
- Each run generates a **new JSON log** with incremental filename.
- Flask dashboard:
    - Displays results as **separate line charts** for each metric.
    - Dropdown to select which log file to display.
    - Dropdown to select all run details or only average result.
    - Table with detailed run information.
- Console output optional (`show_console=True/False`).

## Installation

```bash
pip install -r requirements.txt
```

Dependencies:

- Flask
- psutil

## Usage

```python
from timeitPro import timeit, run_dashboard


# Profile a function with 3 runs and console output
@timeit(runs=3, show_console=True)
def my_func():
    total = sum(range(100_000))
    return total


my_func()

# Run the dashboard
run_dashboard()
```

## JSON Logs

- Logs are saved as `timeitPro_log_000001.json`, `timeitPro_log_000002.json`, ...
- Each JSON contains all runs from a profiling session.
- Dashboard automatically lists all available log files.

## Dashboard

- Access via: `http://localhost:5000/`
- Features:
    - Dropdown to select log file
    - Dropdown to select all run details or only average result.
    - Separate line charts for execution time, CPU, memory, peak memory
    - Table of detailed runs

## Dashboard Preview

Here is an example of the timeitPro dashboard report:

![Dashboard Report](https://github.com/farahbakhsh3/timeitPro/blob/main/Images/Report.png)

## License

GNU General Public License v3 (GPLv3)


## Profiling tips and limitations

- Use `runs=1` when the function has side effects, such as writing files, sending
  requests, or modifying a database. With `runs=N`, the wrapped function is
  executed N times and only the final return value is returned.
- For repeatable comparisons, use the same input data and run the profiler under
  similar system load. Other processes can affect the measurements.
- Profiling adds overhead. Treat the reported values as diagnostic measurements,
  not as exact production timings.
- `cpu_usage_percent` is calculated from the Python process CPU-time delta divided
  by elapsed wall-clock time. It can exceed 100% when multiple CPU cores are used.
- `memory_usage_bytes` is the change in process RSS during the call; it can be
  zero or negative when memory is released. `peak_memory_bytes` is the peak
  traced Python allocation reported by `tracemalloc`, not total process memory.
- The decorator writes a JSON report after each profiling session. Ensure the
  current working directory is writable before running it.

For a quick, quiet measurement:

```python
@timeit(runs=5, show_console=False, show_average=False)
def calculate():
    return sum(range(100_000))

result = calculate()
```

The example above executes `calculate` five times, saves the measurements to a
JSON log, and returns the result from the fifth execution.
